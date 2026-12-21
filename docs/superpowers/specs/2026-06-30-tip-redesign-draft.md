# Tip — Redesign Brainstorm Draft (WORKING DOC)

> **Status:** DRAFT / baseline record. Original intent is preserved; current status and
> deviations are recorded in §10a.
> **Date started:** 2026-06-30
> **Resume point:** Sub-projects **00–05** are implemented in code on Zig 0.17: naming
> charter (00), ULID ids + error taxonomy (01), SQLite foundation (02), storage handle +
> tasks table (03), `complete`/`start` CLI (04), and the ZON config system + config
> commands (05, with deviations). Sub-project **01** details are in
> [2026-07-02-01-id-strategy-error-taxonomy-design.md](2026-07-02-01-id-strategy-error-taxonomy-design.md)
> (decisions E1–E8). See §10 for the current baseline and the next sub-project.
> See [Open Questions](#open-questions--resume-here) at the bottom.

This file captures **everything** discussed so far so nothing is lost: the product vision,
the brutal review, the full decomposition into small checkbox plans, every naming suggestion
(code + flags), locked decisions, and where we stopped.

---

## 1. What we're building (the vision, from the docs)

A password + task manager called **Tip**, built in **Zig 0.17** (uses the `std.Io` async model).

```
                         ╭──────────────╮
                         │    Vault     │  (work / personal / finance)
                         │  + metadata  │  encrypted at rest, auto-lock
                         ╰──────┬───────╯
                  ┌─────────────┴─────────────┐
            ╭─────▼─────╮               ╭──────▼──────╮
            │ Passwords │               │    Tasks    │
            │ +history  │               │ +tags +due  │
            │ +tags     │               │ +assigned   │
            ╰───────────╯               ╰─────────────╯

   Backends:  SQLite (the store)   │   Remote (HTTP server)   │   JSON = export/import ONLY
   Crypto: AES-256-GCM + Argon2id     Audit log + breach checks
```

- Data organized into **vaults**; each vault holds passwords + tasks.
- Encrypted at rest: **AES-256-GCM** + **Argon2id** key derivation; master password never stored.
- **Companion HTTP server** (REST API, JWT/OAuth) for remote mode + team sharing + sync.
- Future: web app, browser extension, TOTP, breach checks, import from 1Password/Bitwarden/LastPass.

### Current reality (snapshot at draft time, 2026-06-30 — see §10a for today's state)
- **821 lines of Zig.** Only the **task manager + JSON storage** existed at the time.
- Files:
  - `src/main.zig` — CLI entry, arg parsing via `flags` dep.
  - `src/core/task.zig` (654 lines) — task CRUD, dispatch, rendering, tests.
  - `src/core/models.zig` — `Task` struct.
  - `src/storage/json.zig` — `open_data_dir`, `load_tasks`, `save_tasks`.
  - `src/utils/generate.zig` — `uuid()` (misnamed; see naming).
  - `build.zig` — version gen from zon, auto-test-runner that globs `src/**/*.zig`.
- Dependency: `flags` (github.com/spikenardco/flags.zig).
- Tests: **11/11 passing** on Zig 0.16 (`zig build test --summary all`).
- `/usr/local/zig` is **0.16.0**.

### Docs present (under `docs/`)
ARCHITECTURE.md, CLI_REFERENCE.md, DOCUMENTATION_INDEX.md, FEATURES.md (1488 lines),
ROADMAP.md, SERVER_API.md, ZIG_IMPLEMENTATION_GUIDE.md (2532 lines).

> ⚠️ **Docs caveat:** ZIG_IMPLEMENTATION_GUIDE.md code uses **old Zig APIs** (`std.fs.cwd()`,
> `std.json.stringify(writer)`, `ArrayList.init(allocator)`) and references `zqlite` loosely.
> The real code uses the new **0.16 `std.Io`** model. **Do not copy-paste the guide.**

---

## 2. Locked decisions

| # | Decision | Status |
|---|----------|--------|
| D1 | **SQLite is THE storage backend.** | LOCKED |
| D2 | **JSON is demoted to export/import ONLY** (no longer a storage mode). | LOCKED |
| D3 | **zqlite** (karlseguin/zqlite.zig) is the SQLite dependency. Bundles its own sqlite3.c amalgamation — no system libsqlite3 or link_libc needed by the consumer. | LOCKED |
| D4 | Build **all scopes**, but as **many small implementation plans as possible**, each with checkboxes. | LOCKED |
| D5 | Do sub-project **00 (naming charter) first**, **design only** — no code yet. Flow per item: design → rename-where-needed → redesign → spec → plan → next. | LOCKED |
| D6 | **Identifier casing = snake_case for functions** (option B). User explicitly prefers snake_case. | LOCKED |
| D7 | **Full identifier table adopted** (see §6). Dropped the separate "type-like consts" row; the Types row covers `Color`/`Task`. | LOCKED |
| D8 | **Boolean prefixes** (`is_`/`has_`/`can_`/`should_`) apply to internal fields and bool-returning functions. **CLI flags are exempt.** | LOCKED |
| D9 | **Value constants use lowercase `snake_case`** (matches Zig std, e.g. `ns_per_s`). | LOCKED |
| D10 | **Flag rules:** `--title` everywhere; `--desc` canonical with `--description` as a hidden alias; `show` for read (not `get`); `add` for adding items, with `vault add` for vault creation. | LOCKED, superseded by SP06 for vaults |

### All sub-project 00 questions resolved
Nothing left open in the naming charter. Remaining open items live in later sub-projects
(ID format in 01, crypto/SQLite interaction in the crypto sub-project, key-session model thereafter).

---

## 3. Brutal review (the whole product)

### Scope risk (biggest)
Docs describe a Bitwarden-sized product (vaults, E2E crypto, SQLite, HTTP server, web app,
browser extension, breach checks, importers, calendar, burndown, recurring tasks, dependencies,
subtasks, Slack notifications). Code is a **todo list**. **YAGNI ruthlessly**; park everything
non-core until the foundation ships.

### Hard problems the docs hand-wave
1. **Key session across processes.** Every `tip` run is a fresh process. "auto-lock / unlock /
   20s delay between attempts" imply a *session* surviving between invocations → needs a
   background agent, OS keyring, or an encrypted on-disk session token with TTL. **No design exists.**
   This is the hardest part of the whole product.
2. **Encryption + SQLite interaction.** If SQLite is the only store, how is it encrypted? Three
   very different paths:
   - (a) **SQLCipher** — whole-db encryption, needs a special C build.
   - (b) **App-level encrypted BLOB columns** — metadata leaks (row counts, timestamps, names).
   - (c) **Encrypt everything as one blob** — defeats the point of SQLite.
   Undecided; it shapes the entire schema. (Tracked in the crypto sub-project.)
3. **ID strategy is contradictory.** Docs show `--id=1` (integers); code generates time+random
   hex that **isn't a real UUID** (function misnamed `uuid`). Pick one: SQLite `rowid`, **ULID**,
   or **UUIDv7** (time-sortable). Touches every table + command. (Sub-project 01.)
4. **Schema migrations.** SQLite-only means we own schema evolution forever → need a
   `schema_version` table + migration runner from day one. (Sub-project 02.)
5. **`std.Io` (0.16 async) vs blocking C SQLite.** SQLite is synchronous blocking C; the async Io
   buys nothing there. Fine for a CLI — just be aware.

### Structural / correctness gaps in current code
- **Non-atomic writes.** `save_tasks` truncates then writes `tasks.json` → crash mid-write = data
  loss. (Moot once SQLite, but JSON *export* must still be atomic: temp + rename + fsync.)
- **No concurrency safety** in JSON mode (last-writer-wins). SQLite fixes this.
- **`mark_complete` exists + is tested but has NO `complete` subcommand wired up** — users can't
  complete a task today. Also no `start`.
- **Ambiguous-prefix matching duplicated 3×** (delete/show/edit) and **inconsistent**: `edit_task`
  returns the first prefix match with **no ambiguity check** → can edit the wrong task.
- **`priority: ?Priority = .low`** default contradicts the "no priority" display logic (treats null
  as none, but new tasks serialize as `.low`).
- **Silent error swallowing** everywhere (`catch {}`, `catch continue`, `catch return`).
- **Whole-file rewrite per op** is O(n) (fine small, bad large) — SQLite fixes.

### Missing from the docs entirely
- **Config file** design (referenced by `tip config set`, never specified).
- **Audit log** schema (promised, no model). Folds into sub-projects 06/10.
- **Soft delete / archive** column (you mention archiving completed tasks).
- **Backup/restore** for SQLite (file copy vs `VACUUM INTO` vs export).
- **Error taxonomy** (replace `catch {}` swallowing with a real error set + messages).
- **Testing strategy** — use in-memory SQLite (`:memory:`) per plan; current tests use tmpDir.

---

## 4. Naming analysis — CODE identifiers (brutal)

> Convention chosen: **snake_case functions** (D6). Types stay PascalCase.

| Current | Issue | Suggested |
|---|---|---|
| `generate.uuid()` | **Misleading** — not a UUID (timestamp + random hex concat) | `generate_id()` / `new_short_id()` (final form depends on ID strategy, sub-project 01) |
| `execute_commands()` | Vague verb + plural; actually dispatches one command | `dispatch_task_command()` / `run()` |
| `T: TaskArgs` (param) | `T` reads as a *type* param; it's a value | `args` |
| `color()` | Returns an ANSI escape string, not a `Color` | `ansi_code()` |
| `Color.reset` | `reset` isn't a color — two concepts conflated | rename enum `Ansi`, or split reset out |
| `priority_label()` | Returns a glyph `↑ / - / ↓`, not a label | `priority_glyph()` (mirror `status_icon`) |
| `unix_timestamp()` | OK but verbose | `now_seconds()` |
| `load_tasks` / `save_tasks` | fine as functions; become handle methods once SQLite | `store.load_tasks()` etc. (sub-project 03) |
| `open_data_dir` | fine | keep |

---

## 5. Naming analysis — CLI FLAGS (the real inconsistencies)

| Problem | Today | Decision needed / proposed fix |
|---|---|---|
| Same field, two flag names | `task add --name` vs `task edit --title` | **`--title` everywhere** (matches the model field) |
| Abbrev vs full, inconsistent | code `--desc`, docs `--description` | Standardize **`--desc`** (offer `--description` as alias) |
| Two verbs, one action | code `task show`, docs `task get` | Pick **one** (`show` = CRUD-read, or `get`) — not both |
| Create verb differs per noun | `vault init`, `password add`, `task add` | Use **`add`** (or `new`) consistently across all nouns |
| Switch verb | `vault switch` | `switch` ok; `use` reads better — just be consistent |
| ID semantics | docs `--id=1` vs hex string in code | One ID format, documented (sub-project 01) |
| Negative flags | `--no-numbers`, `--no-symbols`, `--no-ambiguous` | Acceptable CLI idiom; keep but document the pattern |
| Doc copy-paste bug | "tip password category list" appears inside the **Task** Categories section in FEATURES.md | fix docs |

### Global flags already drafted in CLI_REFERENCE.md (review during sub-project 05)
`--config=<path>`, `--mode=<local|remote>`, `--storage=<json|sqlite>` (note: `--storage` becomes
moot/limited once JSON is export-only — D2), `--vault=<name>`, `--verbose`, `--quiet`, `--help`,
`--version`.

---

## 6. Sub-project 00 — Naming & Conventions Charter (DONE)

**Goal:** a decisions-only charter, plus a small checkbox plan to apply the renames to existing
task code later. Zero new behavior. This section is now the charter of record.

### Identifier convention table (FINAL — D6, D7, D8, D9)

| Kind | Rule | Example |
|---|---|---|
| Functions | `snake_case` | `add_task`, `load_tasks` |
| Variables / params | `snake_case` | `task_id`, `created_at` |
| Struct fields | `snake_case` | `due_date`, `completed_at` |
| Types (struct/enum/union) | `PascalCase` | `TaskArgs`, `Status`, `Color`, `Task` |
| Enum members | `snake_case` | `.in_progress`, `.high` |
| Value constants | `snake_case` | `max_title_len`, `ns_per_s` |
| Error sets / members | `PascalCase` set + member | `error.EmptyTitle` |
| Booleans (fields + bool fns) | affirmative `is_`/`has_`/`can_`/`should_` prefix | `is_locked`, `has_due_date` |
| Files / modules | `snake_case.zig` | `task.zig`, `json.zig` |

Two buckets, no third case: `PascalCase` means "this is a type," `snake_case` means everything
else. Types cover the old "type-like consts" cell, so that row is gone (D7).

Booleans get the affirmative prefix **in code only**. CLI flags keep their own UX conventions
(`--verbose`, not `--is_verbose`) (D8).

### Flag rules (FINAL — D10)

| Rule | Decision |
|---|---|
| Title field | `--title` everywhere (matches the model field); drop `add --name`. |
| Description | `--desc` is canonical; `--description` is a hidden alias. |
| Read verb | `show` (pairs with `list`; `get` is reserved for the future HTTP layer). |
| Create verb | `add` for adding items to a vault. SP06 supersedes the earlier `vault init` wording with `vault add`. |

### Renames this charter implies (applied in the 00 plan, not now)

| Current | Becomes | Note |
|---|---|---|
| `generate.uuid()` | (deferred) | Final id name is decided in sub-project 01. |
| `execute_commands()` | `dispatch_task_command()` | dispatches one command, singular. |
| `color()` | `ansi_code()` | returns an ANSI escape string. |
| enum `Color` | `Ansi` | `reset` is not a color. |
| `priority_label()` | `priority_glyph()` | returns a glyph, mirrors `status_icon`. |
| `unix_timestamp()` | `now_seconds()` | shorter, clearer. |
| `T: TaskArgs` param | `args` | `T` reads as a type param. |
| flag `add --name` | `--title` | see flag rules above. |

### 00 deliverables
- [x] Confirm identifier table + boolean and constants sub-decisions.
- [x] Lock the flag-naming rules from §5 (title/desc/show/add verb).
- [x] Record the charter (this section is it; user chose to keep it inline rather than a separate spec file).
- [x] Write and execute the rename plan (`docs/superpowers/plans/2026-06-30-naming-charter-renames.md`).

---

## 6a. Coding conventions

A few rules from [TigerStyle](https://tigerstyle.dev/) worth adopting. The
rest (static allocation, zero dependencies, 70-line functions) is overkill
for a CLI tool.

### Error handling

- **No silent `catch {}`.** Propagate the error or print it.
  - ✗ `list_task(io, dir) catch {};`
  - ✓ `list_task(io, dir) catch |err| { std.debug.print("list failed: {}\n", .{err}); };`
  - ✓ `list_task(io, dir) catch return;`
- **Assert programmer mistakes; return user mistakes.** If only a bug can
  cause a bad value, assert it. If the user typed something wrong, return an
  error.
  - ✗ `if (title.len == 0) return error.EmptyTitle;`
  - ✓ `assert(title.len > 0);`
- **Print the real error, not a placeholder.**
  - ✗ `catch { std.debug.print("Failed to add task\n"); return; };`
  - ✓ `catch |err| { std.debug.print("Failed to add task: {}\n", .{err}); return; };`

### Comments

- **Say why.** Code says what; comments say why. Focus on non-obvious parts:
  prefix matching, ID truncation, ordering invariants. Skip the obvious.

---

## 7. Full decomposition map (all scopes → tiny checkbox plans)

Each box = one short spec + one checkbox plan. Dependencies flow top-down. Ship one at a time.

```
FOUNDATION (first; unblocks everything)
 00  Naming & conventions charter  (flags + identifiers)        ← DONE
 01  ID strategy (ULID / UUIDv7) + error taxonomy                ← DONE (deviations)
 02  SQLite foundation: dep, build wiring, open, migrations      ← DONE (deviations)
 03  Storage handle API + Tasks table (kill JSON storage)        ← DONE (deviations)
 04  Wire complete/start; unified prefix-match + ambiguity        ← complete/start DONE; prefix UX deferred

DATA & UX
 05  Config system + global flags (--vault/--config/--verbose...) ← DONE (deviations)
 06  Vaults (table, FK, vault cmds, --vault selection, default)
  07  Export/Import (JSON, atomic, merge, dry-run)
 08  Task filters/search/stats (FTS, list filters)
  09  Tags & categories
  (Custom fields — dropped from roadmap)

SECURITY (the hard middle)
  10  Crypto core: AES-256-GCM + Argon2id + encrypted columns
  11  Key-session model: unlock/lock/auto-lock across processes

PASSWORDS
  12  Password CRUD + history (5 versions)
  13  Password generation (lengths/passphrase/charsets)
  14  Strength + audit (weak/duplicate/age)
  15  Clipboard copy w/ timeout
  16  Breach check (HIBP k-anonymity)

REMOTE (largest, last)
 17  HTTP server skeleton + JWT auth
 18  REST endpoints (vaults/tasks/passwords)
 19  Sync engine + conflict resolution
 20  OAuth (GitHub/Google)

FUTURE / PARKED (YAGNI until core ships)
 web app, browser extension, TOTP, calendar, recurring tasks,
 dependencies, subtasks, templates, notifications, password sharing
```

Notes:
- **Audit log** folds into 06/10. **Testing** (in-memory SQLite) is a standing requirement in
  every plan, not its own box.
- The handle/`Store` API designed in 03 should be shaped so passwords/vaults slot in later
  *without* re-plumbing `allocator`/`io`/`db`/`vault_id` through every call (the param-bloat fix).

---

## 8. Storage API direction (for sub-project 03, captured now so we don't forget)

Replace threading `(allocator, io, dir, ...)` through every function with a **handle** that owns
context. Target ergonomics:

```zig
// one handle carries context; methods drop allocator/io/db/vault_id params
var vault = try Vault.open(gpa, io, .{ .name = "personal" });  // sqlite-backed
defer vault.close();

try vault.tasks.add(.{ .title = "x", .priority = .high });   // was 5 params → 1
const list = try vault.tasks.list(.{ .status = .pending });  // filter in SQL
try vault.tasks.complete(id);
```

- Unify the 3× duplicated prefix-match into one helper returning a typed result:
  `find_by_prefix(id) -> union { none, one: usize, many }` so ambiguity handling is identical
  across edit/delete/show/complete.
- Index lookups by id (SQLite PK / index) instead of linear scans.
- ⚠️ The `Storage(comptime T)` vtable in ZIG_IMPLEMENTATION_GUIDE.md **re-introduces param bloat**
  (every method takes `allocator` *and* `vault_id`). Prefer the handle shape above.

---

## 9. Reference facts (verified this session)

- **Zig version:** `/usr/local/zig` → **0.17.0**; `minimum_zig_version = "0.17.0"` in `build.zig.zon` (project version `0.2.0`).
- **Tests:** 21/21 pass (`zig build test --summary all`); tests live in the source files and `src/tests.zig` imports them.
- **Dependencies:** `flags` (spikenardco/flags.zig) and `zqlite` (karlseguin/zqlite.zig), pinned in `build.zig.zon`; `build.zig` also parses `build.zig.zon` for the version string.
- **zqlite** ([karlseguin/zqlite.zig](https://github.com/karlseguin/zqlite.zig)) — lightweight Zig wrapper
  around SQLite. Bundles its own sqlite3.c amalgamation (no system libsqlite3 needed). Install via
  `zig fetch --save git+https://github.com/karlseguin/zqlite.zig`, then in build.zig:
  `const zqlite_dep = b.dependency("zqlite", .{...}); exe.root_module.addImport("zqlite", zqlite_dep.module("zqlite"));`
- SQLite is **public domain** (vendoring also fine if we ever drop the wrapper).
- zqlite provides comptime bind-param checks via struct field names, `Row`/`Rows` iterators,
  `Blob` marker type, and a `Pool` for thread-safe connection pooling.

---

## 10. Open questions / RESUME HERE

Sub-projects **00–05** are complete in code (several with deviations recorded in each
spec's baseline record). Sub-project 05 (config) is implemented. All 21 tests pass.

**Next actions:**
- Continue with sub-project 06 (vaults).
- Decide separately whether prefix matching and ambiguity UX (04) should be added; the
  current baseline uses exact IDs only.
- `--verbose`/`--quiet` are loaded from config and flags, but task output does not read
  them yet.

### Process reminder (how we're working)
Per item: **design → rename-where-needed → redesign → spec → plan → implementation → baseline
record.** One brainstorming question at a time.

### 10a. Current baseline record (2026-12-21)

- **Toolchain:** Zig **0.17.0**; `zig build test --summary all` reports **21/21 tests passing**.
- **SP00:** naming renames are applied. The charter remains the source of intent. Later
  refactors renamed the task dispatcher to `dispatch(tasks, args)` in `src/core/task.zig` and
  moved the CLI declarations; the `Ansi` enum and `ansi_code`/color helpers were replaced by
  `status_icon`, `status_label`, `priority_glyph`, `priority_label` in `src/utils/ansi.zig`.
- **SP01:** ULID generation and grouped error descriptions/exit mapping are implemented.
  `generate_id(io)` returns a value `[26]u8` and uses `io.random`. `errors.zig` now also owns
  the config errors (`UnknownConfigKey`, `ConfigAlreadyExists`, `ConfigTooLarge`, `ParseZon`),
  mapped to exit code 4. `main.zig` renders errors via `exit_with_error`
  (`errors.describe`/`errors.exit_code`); parser errors exit directly with code 2.
  `AmbiguousPrefix` stays mapped to exit code 4 and is unused because lookup is exact-ID.
- **SP02:** zqlite, WAL, embedded migrations, and in-memory tests are implemented.
  `db.open(path)` sets `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 5000`, and
  `PRAGMA journal_mode = WAL`; directory resolution lives in `src/storage/dir.zig`.
  Migration startup reads `PRAGMA user_version`, applies the explicit
  `001_create_tasks.sql` migration in one `BEGIN IMMEDIATE` transaction, and reaches
  version 1. Existing `_schema_version` databases are intentionally unsupported.
- **SP03:** `src/core/vault.zig` defines `Vault { conn: zqlite.Conn, tasks: task.Tasks }`;
  `Vault.open(allocator, io, data_path)` creates the data dir, opens `tip.db`, runs migrations.
  `task.Tasks` (in `src/core/task.zig`) stores the connection, allocator, and `std.Io`, and
  provides `add`, `edit`, `list`, `delete`, `get`, `complete`, `start`, `show`. Lookup is
  exact-ID (`WHERE id = ?`); no `LIKE` prefix matching exists. JSON storage is deleted.
  `src/utils/output.zig` renders tables and detail fields.
- **SP04:** `complete` and `start` variants are wired in `TaskArgs` and dispatch by exact ID.
  The SQL updates set `status` and `updated_at = unixepoch()`; `completed_at` is not set and no
  confirmation line is printed. Prefix matching and ambiguity UX remain deferred.
- **SP05:** `src/core/config.zig` implements a ZON config (`Config { verbose, quiet,
  default_vault }`) via `ConfigStore` and the `tip config init|show|get|set|reset` commands.
  `main.zig` loads the config, applies `--verbose`, `--quiet`, `--config`, and `--vault`
  overrides, and dispatches. There is no `mode` key or `--mode` flag, and task output does not
  consume the loaded config yet.
