# Sub-project 02 — SQLite Foundation Implementation Plan

> **Status:** IMPLEMENTED WITH DEVIATIONS. The plan is historical; see the spec baseline record.

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wire SQLite into the build, add a `db.zig` connection module, and establish the migration runner with embedded `.sql` files.

**Architecture:** zqlite dependency fetched and wired in `build.zig` for both the exe and test modules. A new `db.zig` opens/creates `tip.db` in the platform data directory with WAL mode. A `migrate.zig` runner applies numbered `.sql` migrations from `src/internal/database/migrations/`, each in its own transaction.

**Tech Stack:** Zig 0.16 when written (the project now builds on Zig 0.17), `std.Io` async model, `zqlite` dependency, `zqlite.open()` API.

> **Baseline note:** `db.open(path)` takes a NUL-terminated path and sets foreign keys ON,
> busy timeout 5000, and WAL. Directory resolution is external. Only migration version 1
> (`001_create_tasks.sql`) exists; the runner applies pending migrations in one
> `BEGIN IMMEDIATE` transaction.

## Global Constraints

- **Zig version:** 0.17.0 now (`minimum_zig_version = "0.17.0"`); this plan was written on 0.16.0. Use the new `std.Io` APIs.
- **Identifier casing:** functions/vars/fields = `snake_case`; types = `PascalCase`; enum members = `snake_case`.
- **zqlite API:** `zqlite.open(path, flags)` for connections, `conn.exec(sql, params)` for statements (2 args), `conn.row(sql, params)` returns `?Row` for single-row queries, `conn.rows(sql, params)` returns `Rows` for multi-row queries. Row column access: `row.int(0)`, `row.text(1)`, `row.nullableInt(2)`, etc.
- **Exit codes from sub-project 01:** `0` ok · `1` internal · `2` usage · `3` not found · `4` validation — not yet used here; these modules return errors, `main.zig` will render them.
- **Tests:** `zig build test --summary all` from repo root. Test files are imported by `src/tests.zig`; add new test files there.
- **No global state.** Every function takes the allocator/io/db explicitly.
- **Out of scope:** Tasks table schema (03), Store handle API (03), JSON storage removal (03), prefix matching (04).

---

### Task 1: Add zqlite dependency and wire into build

**Files:**
- Modify: `build.zig.zon`
- Modify: `build.zig`

**Interfaces:**
- Consumes: none (pure build system)
- Produces: `@import("zqlite")` available in all test files and the exe

- [x] **Step 1: Add zqlite to the dependency manifest**

Run (from repo root):

```bash
zig fetch --save git+https://github.com/karlseguin/zqlite.zig
```

This adds a `.dependencies.zqlite` entry to `build.zig.zon`. There is no hash known ahead of time — `zig fetch` computes and saves it. The resulting entry will look similar to:

```zon
.zqlite = .{
    .url = "git+https://github.com/karlseguin/zqlite.zig#946d77c526258760b52836187af32d1a192c5d36",
    .hash = "...",
},
```

Verify the file parses: `zig build` (will fail on missing module — expected, that's next).

- [x] **Step 2: Wire zqlite module into exe build**

In `build.zig`, after the `flags` dependency block, add:

```zig
const zqlite = b.dependency("zqlite", .{
    .target = target,
    .optimize = optimize,
}).module("zqlite");
```

In the exe root module, add zqlite to the imports:

```zig
.imports = &.{
    .{ .name = "flags", .module = flags },
    .{ .name = "version", .module = version_module },
    .{ .name = "zqlite", .module = zqlite },
},
```

- [x] **Step 3: Wire zqlite module into test build**

The test module currently has no imports. Change it to include zqlite:

```zig
const all_tests = b.addTest(.{
    .root_module = b.createModule(.{
        .root_source_file = test_entry,
        .target = target,
        .optimize = optimize,
        .imports = &.{
            .{ .name = "zqlite", .module = zqlite },
        },
    }),
});
```

- [x] **Step 4: Verify build**

```bash
zig build
```

Expected: builds `tip` binary with no errors (zqlite is linked, no source references it yet).

```bash
zig build test --summary all
```

Expected: PASS — all existing tests still pass (no new tests yet).

- [x] **Step 5: Commit**

```bash
git add build.zig.zon build.zig
git commit -m "build: add zqlite dependency"
```

---

### Task 2: Database module (`db.zig`)

**Files:**
- Create: `src/internal/database/db.zig`
- Test: `src/internal/database/db.zig` (tests live in same file)

**Interfaces:**
- Consumes: `allocator`, `io`, `environ` for platform data directory resolution; `zqlite` import for `zqlite.open`.
- Produces: `pub fn open(allocator: std.mem.Allocator, io: std.Io, environ: std.process.Environ) !zqlite.Conn`

- [x] **Step 1: Write the failing tests**

Create `src/internal/database/db.zig` with ONLY the tests:
 
```zig
const std = @import("std");
const zqlite = @import("zqlite");

test "open memory returns a working db" {
    var db = try zqlite.open(":memory:", zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode);
    defer db.deinit();

    // Prove it works
    try db.exec("CREATE TABLE t (x INTEGER)", .{});
    try db.exec("INSERT INTO t VALUES (42)", .{});
    const row = (try db.row("SELECT x FROM t LIMIT 1", .{})) orelse unreachable;
    try std.testing.expectEqual(@as(i64, 42), row.int(0));
}
```

- [x] **Step 2: Run tests to verify they fail**

```bash
zig build test --summary all
```

Expected: the test PASSES (it doesn't use `open` yet, just the zqlite API directly). Note: if it fails with a linker error, ensure `libsqlite3` is available or zqlite bundles its own C source.

- [x] **Step 3: Write the `open` function and a dedicated test**

Replace the file contents with the implementation AND tests:

```zig
const std = @import("std");
const zqlite = @import("zqlite");
const builtin = @import("builtin");

/// Opens (or creates) the SQLite database at the platform data directory.
/// WAL mode is enabled for better concurrent-read performance.
pub fn open(allocator: std.mem.Allocator, io: std.Io, environ: std.process.Environ) !zqlite.Conn {
    var env_map = try std.process.Environ.createMap(environ, allocator);
    defer env_map.deinit();

    const base = switch (builtin.os.tag) {
        .linux => blk: {
            if (env_map.get("XDG_DATA_HOME")) |xdg| {
                break :blk try std.fs.path.join(allocator, &.{ xdg, "tip" });
            }
            const home = env_map.get("HOME") orelse return error.HomeDirMissing;
            break :blk try std.fs.path.join(allocator, &.{ home, ".local", "share", "tip" });
        },
        .macos => blk: {
            const home = env_map.get("HOME") orelse return error.HomeDirMissing;
            break :blk try std.fs.path.join(allocator, &.{ home, "Library", "Application Support", "tip" });
        },
        .windows => blk: {
            const appdata = env_map.get("APPDATA") orelse return error.AppDataDirUnavailable;
            break :blk try std.fs.path.join(allocator, &.{ appdata, "tip" });
        },
        else => @compileError("unsupported OS"),
    };
    defer allocator.free(base);

    // Ensure directory exists
    var dir = try std.Io.Dir.cwd().createDirPathOpen(io, base, .{});
    defer dir.close(io);

    const db_path = try std.fs.path.join(allocator, &.{ base, "tip.db" });
    defer allocator.free(db_path);

    // Convert to C string for sqlite
    const c_path = try allocator.dupeZ(u8, db_path);
    defer allocator.free(c_path);

    var db = try zqlite.open(c_path, zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode);

    try db.exec("PRAGMA journal_mode = WAL", .{});
    return db;
}

test "open memory returns a working db" {
    var db = try zqlite.open(":memory:", zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode);
    defer db.deinit();

    try db.exec("CREATE TABLE t (x INTEGER)", .{});
    try db.exec("INSERT INTO t VALUES (42)", .{});
    const row = (try db.row("SELECT x FROM t LIMIT 1", .{})) orelse unreachable;
    try std.testing.expectEqual(@as(i64, 42), row.int(0));
}
```

- [x] **Step 4: Run tests to verify they pass**

```bash
zig build test --summary all
```

Expected: PASS — both db tests pass.

- [x] **Step 5: Commit**

```bash
git add src/internal/database/db.zig
git commit -m "feat: add sqlite database connection module"
```

---

### Task 3: Migration runner + task `.sql` migration

**Files:**
- Create: `src/internal/database/migrations/001_create_tasks.sql`
- Create: `src/internal/database/migrate.zig`
- Test: `src/internal/database/migrate.zig` (tests live in same file)

**Interfaces:**
- Consumes: `zqlite.Conn` from Task 2 and explicitly embedded SQL migrations.
- Produces: `pub fn run_migrations(conn: zqlite.Conn) !void`
- Data: `001_create_tasks.sql` contains the task schema and final `PRAGMA user_version = 1`.

- [x] **Step 1: Create the first migration file**

Create `src/internal/database/migrations/001_create_tasks.sql`:

```sql
CREATE TABLE tasks (
    id TEXT PRIMARY KEY NOT NULL,
    title TEXT NOT NULL CHECK (length(trim(title)) > 0),
    description TEXT,
    status TEXT NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'in_progress', 'completed')),
    priority TEXT CHECK (priority IS NULL OR priority IN ('low', 'medium', 'high')),
    due_date INTEGER,
    assigned_to TEXT,
    created_at INTEGER NOT NULL,
    updated_at INTEGER,
    completed_at INTEGER
);

PRAGMA user_version = 1;
```

The migration is the version-one task schema. Numbered migrations must set `PRAGMA user_version` to their own contiguous version as their final statement.

- [x] **Step 2: Write the failing tests**

Create `src/internal/database/migrate.zig` with ONLY tests first:

```zig
const std = @import("std");
const zqlite = @import("zqlite");
const migrate = @import("migrate.zig");

test "migrations run from scratch" {
    var conn = try zqlite.open(":memory:", zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode);
    defer conn.deinit();

    try migrate.run_migrations(&conn);

    const version_row = (try conn.row("PRAGMA user_version", .{})) orelse unreachable;
    try std.testing.expectEqual(@as(i64, 1), version_row.int(0));
}

test "migrations are idempotent" {
    var conn = try zqlite.open(":memory:", zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode);
    defer conn.deinit();

    try migrate.run_migrations(&conn);
    try migrate.run_migrations(&conn);

    const version_row = (try conn.row("PRAGMA user_version", .{})) orelse unreachable;
    try std.testing.expectEqual(@as(i64, 1), version_row.int(0));
}
```

- [x] **Step 3: Run tests to verify they fail**

```bash
zig build test --summary all
```

Expected: compile error — `run_migrations` not defined yet.

- [x] **Step 4: Write the migration runner**

Prepend the implementation above the tests in `src/internal/database/migrate.zig` (keep `const std` and `const zqlite` at top):

```zig
const std = @import("std");
const zqlite = @import("zqlite");

/// Ordered list of migration SQL embedded at compile time.
/// Each migration is a numbered `.sql` file in the migrations directory.
const migrations = [_][*:0]const u8{
    @embedFile("migrations/001_create_tasks.sql"),
};

fn read_schema_version(conn: zqlite.Conn) !usize {
    const row = (try conn.row("PRAGMA user_version", .{})) orelse return error.StorageFailure;
    defer row.deinit();

    const version = row.int(0);
    if (version < 0) return error.UnsupportedSchemaVersion;
    return @intCast(version);
}

pub fn run_migrations(conn: zqlite.Conn) !void {
    try conn.execNoArgs("BEGIN IMMEDIATE");
    errdefer conn.rollback();

    const current_version = try read_schema_version(conn);
    if (current_version > migrations.len) return error.UnsupportedSchemaVersion;

    for (current_version..migrations.len) |version| {
        try conn.execNoArgs(migrations[version]);
        if (try read_schema_version(conn) != version + 1) {
            return error.InvalidMigrationVersion;
        }
    }

    try conn.commit();
}
```

- [x] **Step 5: Run tests to verify they pass**

```bash
zig build test --summary all
```

Expected: PASS — both migration tests pass.

- [x] **Step 6: Commit**

```bash
git add src/internal/database/migrations/001_create_tasks.sql src/internal/database/migrate.zig
git commit -m "feat: add migration runner with embedded sql files"
```

---

## Self-Review

**Spec coverage (against [2026-07-03-02 design](../specs/2026-07-03-02-sqlite-foundation-design.md)):**
- F1 zqlite dependency → Task 1 Step 1.
- F2 embedded `.sql` files → Task 3 (via `@embedFile`).
- F3 SQLite schema version → Task 3 runner (`PRAGMA user_version`).
- F4 numbered `NNN_*.sql` files → Task 3 Step 1 (`001_create_tasks.sql`).
- F5 one transaction around the migration batch → Task 3 Step 4.
- F6 in-memory tests → Task 3 Steps 2/5 (`zqlite.open(":memory:", zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode)`).
- F7 WAL mode → Task 2 Step 3 (`PRAGMA journal_mode = WAL`).

**Placeholder scan:** none — every code step contains full code and exact commands.

**Type consistency:** `open(allocator, io, environ) !zqlite.Conn` consistent across Task 2. `run_migrations(db: *zqlite.Conn) !void` consistent across Task 3. `zqlite.open(":memory:", zqlite.OpenFlags.Create | zqlite.OpenFlags.EXResCode)` used identically in all test steps.

## Baseline record (2026-12-21)

- Toolchain is Zig 0.17.0; `zig build test --summary all` reports 21/21 tests passing.
- `src/internal/database/db.zig` exposes `open(db_path: [:0]const u8) !zqlite.Conn`.
  It sets `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 5000`, and
  `PRAGMA journal_mode = WAL`. It does not resolve directories.
- `src/core/vault.zig` joins the data dir with `tip.db` and calls `db.open`.
- `src/internal/database/migrate.zig` embeds only `001_create_tasks.sql`, runs pending
  migrations in one `BEGIN IMMEDIATE` transaction, rejects future versions, checks the
  resulting `PRAGMA user_version`, and rolls back on error.
- Platform directory resolution is in `src/storage/dir.zig` as `data_dir_path` / `config_dir_path`,
  returning owned path strings.
