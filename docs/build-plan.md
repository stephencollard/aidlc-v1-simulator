# Flo — Build Plan (v1)

Flo is the working name of the personal project management app described in [`requirements.md`](requirements.md).

Companion to [`requirements.md`](requirements.md). Status: **plan only, nothing built yet.**

## 1. Guiding principles

1. **One service layer, two front doors.** The REST API (for the Svelte UI) and the MCP server (for Copilot) both call the same Rust domain/service functions, so rules (sub-issue depth, soft delete, activity logging) are written and tested once.
2. **De-risk the unknown first.** The least certain piece is "Copilot desktop app/CLI talking to an MCP server in a Podman container on macOS". Prove that in a day-one spike before building anything else.
3. **Keep it small.** Scale is <10 projects × <30 active issues. Prefer simple code (SQLite, integer ordering, no caching, no pagination machinery) over scalable code.
4. **Always runnable.** Every milestone ends with `podman compose up` producing a working app.

## 2. Architecture

```
 ┌────────────── macOS host ──────────────┐
 │  Copilot (desktop / CLI)               │
 │     │  MCP over HTTP                   │
 │     ▼                                  │
 │  127.0.0.1:7878 ──────────────┐        │
 │  Browser (Svelte SPA) ────────┤        │
 │ ┌──────── Podman machine VM ──▼──────┐ │
 │ │ container: flo                  │ │
 │ │  axum server                       │ │
 │ │   ├─ /            static Svelte SPA│ │
 │ │   ├─ /api/*       REST (JSON)      │ │
 │ │   ├─ /api/events  SSE (live UI)    │ │
 │ │   └─ /mcp         MCP (streamable) │ │
 │ │        │                           │ │
 │ │   service layer ── SQLx ── SQLite  │ │
 │ │        └── attachments on disk     │ │
 │ │  named volume: /data               │ │
 │ └────────────────────────────────────┘ │
 └────────────────────────────────────────┘
```

### 2.1 Technology choices

| Concern | Choice | Notes |
|---|---|---|
| HTTP server | `axum` + `tokio` + `tower-http` | static files, tracing, compression |
| DB | SQLite via `sqlx` (compile-time-checked queries, migrations in `migrations/`) | WAL mode, foreign keys on, FTS5 for search |
| MCP | official Rust SDK `rmcp`, Streamable HTTP transport mounted at `/mcp` | verify current crate API at M0 |
| Live updates | Server-Sent Events at `/api/events` | broadcast channel fed by the service layer, so Copilot's changes appear in the open UI instantly |
| Errors/logging | `thiserror`, `tracing` (JSON logs to stdout) | |
| Frontend | Svelte 5 + TypeScript, SvelteKit with `adapter-static` (SPA mode, `ssr = false`) | built to static files, embedded into or copied beside the binary |
| Styling/UI | Tailwind CSS + headless components (e.g. bits-ui / shadcn-svelte), `svelte-dnd-action` (or similar) for board drag-and-drop | Linear-like: dense, keyboard-first |
| Markdown | `marked` + sanitiser (DOMPurify) for rendering; textarea/CodeMirror editor with paste/drag image upload | |
| Container | Multi-stage `Containerfile`, `compose.yaml`, Podman rootless | |

### 2.2 Storage

- **SQLite file** at `/data/app.db` on a **Podman named volume** (lives on the VM's native filesystem). Avoid bind-mounting a macOS folder for the DB: SQLite locking over the VM file share is unreliable.
- **Attachments** at `/data/attachments/<uuid>` (random name, original filename kept in DB), streamed to disk on upload and streamed back on download. No size limit (per requirements); uploads are never buffered fully in memory.
- **Backup/export**: `GET /api/export` produces a zip (JSON dump + attachments). A `make backup` helper wraps `podman volume export`. Restore is documented and tested.

### 2.3 Actor attribution

Requests to `/api/*` are stamped `actor = user`; requests to `/mcp` are stamped `actor = copilot`. Every mutation writes an activity row with the actor. No auth (localhost-only; compose publishes `127.0.0.1:7878:7878`).

## 3. Data model (SQLite)

```
projects     id, key (unique, e.g. WEB), name, repo_path (text, nullable),
             next_issue_number, archived_at, created_at, updated_at
stages       id, project_id, name, position, kind ('open'|'done'), created_at
             -- 'kind' lets the dashboard treat "done" stages as inactive
issues       id, project_id, number (unique per project → "WEB-12"),
             title, description_md, stage_id, position (order within stage),
             priority ('none'|'low'|'medium'|'high'|'urgent'),
             due_date, estimate_hours (REAL), ready_for_copilot (bool),
             parent_id (nullable, FK issues), deleted_at (nullable),
             created_at, updated_at
labels       id, project_id, name, colour
issue_labels issue_id, label_id
issue_links  issue_a, issue_b, created_at         -- "relates to"; stored with a<b so it is symmetric; cross-project allowed
work_links   id, issue_id, kind ('branch'|'pr'), url, label, status, created_at
comments     id, issue_id, actor ('user'|'copilot'), body_md, created_at, edited_at
attachments  id, issue_id, comment_id (nullable), filename, mime, size_bytes,
             storage_path, created_at, deleted_at
activity     id, issue_id (nullable), project_id (nullable), actor, action,
             detail_json, created_at
saved_views  id, name, filter_json, position, created_at
issues_fts   FTS5 over title + description_md (+ comments)
```

**Domain rules enforced in the service layer (and covered by tests)**
- Issue key = `project.key` + `number`; numbers are never reused.
- Sub-issues: one level only. A parent must be top-level, in the same project; an issue that has children cannot itself become a child.
- Moving between stages is unrestricted. Moving a parent does not move children.
- Deleting a stage requires a target stage for its issues. A project must always have ≥1 stage.
- Soft delete: setting `deleted_at` on an issue cascades to its sub-issues; trash is kept forever; restore reverses it; "delete permanently" is a separate, explicit action (UI confirm; also available to Copilot as it has full CRUD, but clearly named `purge_issue`).
- Archived projects are hidden from default lists but remain readable and restorable.
- Dashboard "active" = not deleted, project not archived, stage kind ≠ `done`.

## 4. Interfaces

### 4.1 REST (UI-facing, JSON, under `/api`)
Resources: `projects`, `projects/:id/stages`, `projects/:id/labels`, `issues` (list with filter query params, plus nested comments/links/work-links/attachments), `issues/:id/move`, `trash`, `views`, `search`, `activity`, `attachments/:id` (download), `export`, `events` (SSE), `healthz`.

### 4.2 MCP tools (Copilot-facing, at `/mcp`)

| Tool | Purpose |
|---|---|
| `list_projects` | Projects incl. key, name, **repo_path**, stages |
| `list_issues` | Filters: project, stage, priority, label, due-before, `ready_for_copilot`, has_pr, parent, text |
| `get_issue` | Full issue by key (e.g. `WEB-12`): description, sub-issues, links, work links, comments, attachments (metadata) |
| `search_issues` | Full-text search |
| `create_issue` / `update_issue` | All fields incl. parent, estimate, due date, labels |
| `move_issue` | By key to stage name or id (any stage) |
| `delete_issue` / `restore_issue` / `purge_issue` | Soft delete, restore, permanent |
| `add_comment` | Author recorded as `copilot` |
| `set_ready_for_copilot` | Toggle flag |
| `add_work_link` / `remove_work_link` | Branch / PR links |
| `add_link` / `remove_link` | "relates to" between issues, cross-project |
| `list_attachments` / `get_attachment` / `add_attachment` | Read images/files (images returned as MCP image content, text files as text, others as base64 or a description), upload from Copilot |

Stage management (create/rename/reorder/delete) is **UI-only** and deliberately not exposed over MCP; Copilot can read stages and move issues between them.

Design rules: names and descriptions written for an LLM; issues addressed by human key (`WEB-12`); responses are compact structured JSON plus a short Markdown summary; errors are actionable ("stage 'Doing' not found; valid stages: …").
Also provide one MCP **prompt**, `work_on_issue(key)`, that assembles issue context + project repo path + instructions to move the issue to In Progress, link the branch/PR, and comment a summary when done.

**Copilot client config (to be verified in M0 against the current Copilot desktop/CLI docs)**: a remote/HTTP MCP server entry pointing at `http://localhost:7878/mcp`.

## 5. Frontend plan (Svelte)

Layout: left sidebar (projects, saved views, trash), top bar with Cmd+K command palette, main area.

Views:
1. **Board** per project — columns = stages, cards show key, title, priority, labels, due date, ready-for-Copilot badge, PR/branch indicator, sub-issue progress. Drag-and-drop between any columns; stage management inline.
2. **Dashboard** — all active issues across projects; combinable filter bar (project, stage, priority, label, due, ready-for-Copilot, has PR/branch, text); group/sort options; **save current filter as a named view** → appears in sidebar.
3. **Issue detail** — slide-over panel and full page: Markdown description, sub-issues, "relates to" links (cross-project picker), work links, estimate/due/priority/labels, comments with actor badge, attachments (drag/paste, image preview), activity history.
4. **Trash** — list with restore / permanent delete.
5. **Project settings** — name, key, repo path, stages, labels, archive.
6. **Activity feed** — recent changes, Copilot actions highlighted.

Cross-cutting: dark/light theme (system default), keyboard shortcuts (`C` new issue, `/` search, `[`/`]` move stage, `Cmd+K`), optimistic updates, SSE-driven refresh, typed API client generated from or kept in sync with the REST schema (e.g. `utoipa` → OpenAPI → generated TS types).

## 6. Packaging & running (Podman on macOS)

- **Containerfile** (multi-stage): (1) Node stage builds the Svelte SPA; (2) Rust stage builds the release binary (dependency caching via `cargo-chef` or a dummy-build layer); (3) slim runtime (Debian-slim or distroless), non-root user, `/data` volume, healthcheck on `/healthz`. Native arm64 on Apple Silicon.
- **compose.yaml**: one service `flo`, port `127.0.0.1:7878:7878`, named volume `flo-data:/data`, `restart: unless-stopped`.
- **Make targets**: `make up`, `make down`, `make logs`, `make backup`, `make restore`, `make dev` (hot-reload: `cargo watch` + Vite dev server proxying to the API).
- Document: `podman machine init/start`, `podman compose up -d --build`, optional auto-start of the machine at login.
- Known Podman-on-Mac considerations to check in M1: rootless port publishing to `127.0.0.1`, `podman compose` provider choice, named-volume location/export, machine restarts keeping the volume.

## 7. Repository layout (proposed)

```
flo/                        # root of the new dedicated repository
  Containerfile
  compose.yaml
  Makefile
  backend/                  # Cargo workspace
    crates/
      domain/               # types, rules, service layer, repository traits
      store/                # sqlx + migrations + FTS
      api/                  # axum routes, SSE, static serving
      mcp/                  # rmcp tools wrapping the service layer
      app/                  # main binary: config, wiring
  frontend/                 # SvelteKit (adapter-static)
  docs/                     # requirements, build plan, Copilot setup, runbook
```
(A single crate with modules is acceptable if a workspace feels heavy; the important part is the domain layer having no HTTP/MCP dependencies.)

## 8. Milestones and acceptance checks

| # | Milestone | Deliverables | Done when |
|---|---|---|---|
| **M0** | **Integration spike** (~½–1 day) | Throwaway Rust container exposing a Streamable-HTTP MCP server with one `ping`/`list_projects` stub tool, run under Podman on the Mac | Copilot CLI **and** the Copilot desktop app each add the server and successfully call the tool. Findings recorded in `docs/copilot-setup.md`; if the desktop app cannot use HTTP MCP, decide on a stdio bridge (small `mcp-remote`-style shim) now. |
| **M1** | Skeleton | Cargo workspace, axum server, SQLite + first migration, `/healthz`, Containerfile, compose, Makefile, CI-style `fmt`/`clippy`/`test` script | `podman compose up` serves a placeholder page; data volume survives `down`/`up`; rebuilds are reasonably fast. |
| **M2** | Domain + REST | All tables/migrations, service layer with the rules in §3, activity log, FTS, REST endpoints, SSE, export | Unit tests cover every domain rule (sub-issue depth, stage deletion, soft delete cascade, links symmetric/cross-project); API integration tests pass against an in-memory SQLite; manual `curl` walkthrough works. |
| **M3** | MCP server | Full tool set + `work_on_issue` prompt wired to the same service layer; actor = `copilot` | Scripted MCP-client tests pass for each tool; **from Copilot**: list projects, find "ready for Copilot" issues, read one with attachments, move it, add a PR link and a comment, create a sub-issue, soft-delete and restore — all visible in the activity log. |
| **M4** | UI shell + board | SvelteKit app, layout, theme, API client, project CRUD, board with drag-and-drop, quick-create, SSE refresh | Create a project, create/move issues by dragging; a change made by Copilot appears in the open browser without reload. |
| **M5** | Issue detail | Markdown editor, sub-issues, "relates to" picker, work links, estimates/due dates/labels/priority, comments, attachments (upload, preview, download), activity history | All issue fields round-trip UI ↔ API ↔ MCP; a large file uploads without memory spikes; an image pasted in the editor renders inline and is readable by Copilot. |
| **M6** | Dashboard, saved views, trash | Cross-project dashboard with filters, saved views in sidebar, search, Trash view with restore/purge, Cmd+K palette, shortcuts | Any filter combination returns results instantly; saved views persist across restarts; trash restore brings back sub-issues too. |
| **M7** | Polish & hand-off | Visual polish toward Linear-feel, empty/error states, accessibility pass, backup/restore verified, README + Copilot setup + runbook | Fresh-machine walkthrough from the README works end-to-end (build, run, connect Copilot, backup, restore). |

Milestones M4–M6 can overlap with M3 if work is split, but M0 → M1 → M2 → M3 is the critical path.

## 9. Testing & quality

- **Domain/service**: unit tests per rule; property-style tests for ordering and cascade behaviour.
- **Store**: migrations run from empty and from the previous schema in CI.
- **API/MCP**: integration tests that start the app on an ephemeral port with a temp DB; MCP tests use an MCP client to exercise every tool and error message.
- **Frontend**: component tests (Vitest + Testing Library) for filters/board logic; a handful of Playwright end-to-end flows (create → drag → comment → attach → save view → trash → restore).
- **Lint/format**: `cargo fmt`, `cargo clippy -D warnings`, `eslint`, `prettier`, `svelte-check`.
- **Manual Copilot checklist** run at M3 and M7.

## 10. Decisions (settled)

1. **Code location**: a new dedicated repository (not this one, which holds the unrelated Learning Lab). This planning material (`requirements.md`, `build-plan.md`) is to be copied into the new repo's `docs/`.
2. **App name**: **Flo** — image `flo`, compose service `flo`, volume `flo-data`, crate/binary `flo`.
3. **Port**: **7878** (published as `127.0.0.1:7878`).
4. **Stage management**: **UI-only**; not exposed to Copilot over MCP.
5. Still defaulted, not discussed: latest stable Rust and current Node LTS.

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Copilot desktop app lacks HTTP MCP or has odd config requirements | M0 spike; stdio bridge fallback; document exact config |
| Podman-on-Mac networking/volume quirks (port publishing, machine restarts, volume location) | Check in M0/M1; named volume rather than bind mount; documented runbook |
| `rmcp` API churn | Pin versions; isolate MCP code in its own crate behind the service layer |
| Agent mistakes with full CRUD (bad deletes/edits) | Soft delete with indefinite trash, activity log shows actor and details, `purge_issue` clearly named, export/backup easy |
| Large attachments (no limit) filling disk | Stream to disk; show storage used in settings; documented volume location |
| Rust build times in containers | Layer caching / cargo-chef; `make dev` runs natively on the host for iteration |
| SQLite + SSE + concurrent MCP calls | WAL mode, short transactions, single writer pool sized appropriately |

## 12. Out of scope for v1 (explicitly)

Multi-user/auth, sync, import, reporting/burndown/time tracking, notifications, mobile, issue types, transition rules, other link types, GitHub two-way sync.
