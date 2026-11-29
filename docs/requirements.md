# Personal Project Management App — Requirements (Draft 1)

Status: **Draft — under refinement. Nothing is being built yet.**

## 1. Purpose

A single-user, local project management tool for tracking projects and issues, with a polished UI for me and an MCP interface so GitHub Copilot (desktop app / CLI) can read, create, update, comment on and move issues through workflow stages.

## 2. Goals / Non-goals

**Goals**
- Fast, attractive UI for managing projects and issues day to day.
- First-class AI-agent access: Copilot can work issues end-to-end via MCP.
- Trivial to run: one `podman compose up` (or equivalent single command), data survives restarts.
- Data I own, easy to back up and inspect.

**Non-goals**
- Multi-user, auth/roles, collaboration, real-time sync, cloud hosting.
- Replacing GitHub Issues / Jira; no two-way sync with them (for now).
- Mobile apps, notifications, integrations beyond MCP.

## 3. Decisions so far

| Area | Decision |
|---|---|
| Backend language | Rust |
| Deployment | Local, containerised with Podman on macOS, single user |
| Agent integration | MCP server (primary) |
| Target clients | GitHub Copilot desktop app and Copilot CLI |
| Data model | Multiple projects, each containing issues |
| Agent permissions | Full CRUD on issues (plus stage moves, comments) |
| Frontend | TypeScript SPA (framework TBD, e.g. React/Svelte + Tailwind) served by the Rust backend |
| Workflow | Stages customisable per project (default set provided) |
| v1 issue extras | Sub-issues / links, due dates & estimates |
| Safeguards | Soft delete / trash, kept forever. (Bearer token, full audit/undo, per-project read-only: not requested for v1 — revisit) |
| Frontend framework | Svelte (SvelteKit in SPA mode or plain Svelte + Vite) |
| Workflow rules | None — issues can move freely between any stages |
| Links | Single link type: "relates to". Sub-issues: one level only (issue → sub-issue; sub-issues cannot have children) |
| Copilot flag | Issues can be marked "ready for Copilot"; agents can filter on it |
| Agent work links | Branch and PR links attachable to an issue (URL + label; MCP-writable) |
| Repo linkage | Each project links to a local repo path (stored as metadata/context for Copilot; the app does not read or modify the repo) |
| Host environment | macOS, Podman (rootless, via Podman machine VM); Copilot runs on the host and connects to a published localhost port |
| Look & feel | Linear-style: fast, dense, keyboard-first, clean dark/light themes |
| Attachments | Images and file attachments supported on issues (stored on the volume) |
| Dashboard | Cross-project dashboard to see all tasks and filter quickly; no reporting/burndown/time tracking |
| Scale | <10 projects, <30 active issues each (small: no pagination/perf engineering needed beyond basics) |

## 4. Functional requirements

### 4.1 Projects
- FR-P1: Create, rename, archive, delete projects.
- FR-P2: Each project has a short key (e.g. `WEB`) used for issue IDs (`WEB-12`).
- FR-P3: Each project has its own workflow (ordered, editable stages: add, rename, reorder, remove). Default: Backlog → To Do → In Progress → In Review → Done. Removing a stage requires reassigning its issues.
- FR-P4: Each project stores a local repo path (e.g. `~/code/myapp`) surfaced to Copilot via MCP as context.
- FR-P5: Moving an issue is unrestricted: any stage to any other stage.

### 4.2 Issues
- FR-I1: Fields: key/ID, title, description (Markdown), stage, priority, labels, created/updated timestamps.
- FR-I2: Create, edit, delete (soft delete / trash?) issues.
- FR-I3: Move issue between stages (drag-and-drop in UI; tool call for Copilot).
- FR-I4: Comments / activity log per issue (distinguishing "me" vs "Copilot" as author).
- FR-I5: Filter, sort and full-text search (by project, stage, label, priority, text).
- FR-I6: Due date and estimate (estimate unit TBC, e.g. points or t-shirt size).
- FR-I7: Sub-issues: an issue may have sub-issues, one level deep only. Sub-issues can be staged/moved independently and show progress on the parent.
- FR-I8: Links: "relates to" between any two issues (symmetric, across projects allowed? — see open questions).
- FR-I9: "Ready for Copilot" flag on issues, toggleable in UI and via MCP; filterable.
- FR-I10: Attach branch and PR links (URL, optional label/status) to an issue.
- FR-I11: Attach images and files to issues and comments (drag/paste in the editor; inline image preview; download). Stored on the persistent volume with metadata in SQLite; size limit TBC.
- FR-I12: Soft delete: deleting moves an issue (and its sub-issues) to a Trash view, kept indefinitely, with restore and explicit "delete permanently".

### 4.3 UI
- FR-U1: Kanban board per project (columns = stages), drag-and-drop.
- FR-U2: List/table view with filters and sort.
- FR-U3: Issue detail view/panel with Markdown editing and preview.
- FR-U4: Dashboard: all issues across all projects in one view with fast, combinable filters (project, stage, priority, label, due date, ready-for-Copilot, has PR/branch) and text search; saved filters/views are a nice-to-have.
- FR-U5: Linear-inspired design: light + dark theme, command palette (Cmd+K), keyboard shortcuts for common actions (new issue, search, move stage), snappy optimistic updates.
- FR-U7: Trash view with restore.
- FR-U6: Activity feed showing recent changes, including those made by Copilot.

### 4.4 Copilot / MCP interface
- FR-M1: MCP server exposed from the running container over HTTP (Streamable HTTP), reachable at a localhost URL I can add to Copilot's MCP config. Stdio bridge only if a client requires it.
- FR-M2: Tools (draft list): `list_projects`, `get_project`, `list_issues` (filters), `get_issue`, `search_issues`, `create_issue`, `update_issue`, `delete_issue`, `move_issue`, `add_comment`, `list_stages`, `restore_issue`, `add_link`, `remove_link`, `add_work_link` (branch/PR), `set_ready_for_copilot`, `list_attachments`/`get_attachment`, `add_attachment`. `list_issues` supports a `ready_for_copilot` filter. Project info returned includes the local repo path.
- FR-M3: Resources/prompts (optional): issue as a Markdown resource; a "work on this issue" prompt template that bundles issue context + acceptance criteria.
- FR-M4: Every agent change is recorded in the activity log with actor = `copilot`.
- FR-M5: Tool descriptions and schemas must be clear enough for an LLM to use correctly without extra instructions.

## 5. Non-functional requirements

- **Platform**: OCI image built from the repo, run on macOS with Podman (Podman machine VM; `podman compose` or `podman-compose`/Quadlet-free simple `podman run`). Must work rootless, avoid Docker-only features, and publish a port bound to `127.0.0.1`. Volume mounts must work through the Podman VM on macOS.
- **Persistence**: Embedded SQLite (single file) on a Podman named volume (or bind mount). Schema migrations versioned in the repo.
- **Security**: Bind to `127.0.0.1` only. Optional static bearer token for the MCP/API endpoint (default on? — open question). No external network calls required at runtime.
- **Performance**: Instant-feeling UI at expected scale (<10 projects, <300 active issues, plus trash and attachments); sub-100 ms API responses locally.
- **Backup/export**: One-command export of all data (JSON and/or Markdown); DB file is trivially copyable.
- **Observability**: Structured logs to stdout; a `/healthz` endpoint.
- **Quality**: Automated tests for API + MCP tools; CI-friendly build; formatted/linted (`cargo fmt`, `clippy`).

## 6. Candidate architecture (for discussion, not final)

- **Backend**: Rust, `axum` + `tokio`; `sqlx` (or `rusqlite`/`sea-orm`) over SQLite; REST/JSON API for the UI.
- **MCP**: official Rust MCP SDK (`rmcp`) mounted on the same server, sharing the same service layer as the REST API so UI and agent behave identically.
- **Frontend** (decision needed):
  - **Decided: Svelte** SPA (+ Tailwind, with a small headless component set and a drag-and-drop library) built to static files and served by the Rust server. TypeScript preferred.
- **Packaging**: multi-stage Containerfile (build Svelte frontend + Rust binary → slim runtime image), `compose.yaml` with a persistent volume, one exposed port on localhost.

## 7. Open questions

*Resolved: frontend (TypeScript), per-project workflow, v1 issue extras, soft delete.*

1. **Cross-project links**: may "relates to" links connect issues in different projects? (Assumed yes.)
2. **Estimate unit**: points, t-shirt sizes, or hours?
3. **Auth on the endpoint**: localhost-only binding is assumed sufficient — confirm.
4. **Import**: do you need to import existing issues (GitHub Issues, CSV) at the start? (Not yet answered.)
5. **Attachment limits**: any max file size, and should Copilot be able to read attachments (e.g. screenshots) via MCP? (Assumed yes.)
6. **Repo path across the Podman VM**: the app only stores the path as text for Copilot, so no mount is needed — confirm that is enough (vs. the app reading repo info such as the current branch).
7. **Saved filters**: do you want saved dashboard views, or just fast ad-hoc filters?
8. **Interpretation check**: I read "one extra level" as sub-issues one level deep (no sub-sub-issues) and "beach links" as branch links — correct?

## 8. Milestones (rough, to be refined after requirements are settled)

1. Skeleton: Rust server, SQLite + migrations, Podman/Compose, health check.
2. Core domain + REST API: projects, stages, issues, comments, activity log.
3. MCP server with the full tool set; verify end-to-end from Copilot CLI.
4. Frontend: board, list, issue detail, search.
5. Polish: themes, shortcuts, export/backup, docs.
