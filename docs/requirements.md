# Personal Project Management App — Requirements (Draft 1)

Status: **Draft — under refinement. Nothing is being built yet.**

## 1. Purpose

A single-user, local project management tool for tracking projects and issues, with a polished UI for me and an MCP interface so GitHub Copilot (desktop app / CLI) can read, create, update, comment on and move issues through workflow stages.

## 2. Goals / Non-goals

**Goals**
- Fast, attractive UI for managing projects and issues day to day.
- First-class AI-agent access: Copilot can work issues end-to-end via MCP.
- Trivial to run: one `docker compose up`, data survives restarts.
- Data I own, easy to back up and inspect.

**Non-goals**
- Multi-user, auth/roles, collaboration, real-time sync, cloud hosting.
- Replacing GitHub Issues / Jira; no two-way sync with them (for now).
- Mobile apps, notifications, integrations beyond MCP.

## 3. Decisions so far

| Area | Decision |
|---|---|
| Backend language | Rust |
| Deployment | Local, Docker (Compose), single user |
| Agent integration | MCP server (primary) |
| Target clients | GitHub Copilot desktop app and Copilot CLI |
| Data model | Multiple projects, each containing issues |
| Agent permissions | Full CRUD on issues (plus stage moves, comments) |
| Frontend | TypeScript SPA (framework TBD, e.g. React/Svelte + Tailwind) served by the Rust backend |
| Workflow | Stages customisable per project (default set provided) |
| v1 issue extras | Sub-issues / links, due dates & estimates |
| Safeguards | Soft delete / trash. (Bearer token, full audit/undo, per-project read-only: not requested for v1 — revisit) |

## 4. Functional requirements

### 4.1 Projects
- FR-P1: Create, rename, archive, delete projects.
- FR-P2: Each project has a short key (e.g. `WEB`) used for issue IDs (`WEB-12`).
- FR-P3: Each project has a workflow (ordered stages). Default: Backlog → To Do → In Progress → In Review → Done. *(Per-project customisable? — open question)*

### 4.2 Issues
- FR-I1: Fields: key/ID, title, description (Markdown), stage, priority, labels, created/updated timestamps.
- FR-I2: Create, edit, delete (soft delete / trash?) issues.
- FR-I3: Move issue between stages (drag-and-drop in UI; tool call for Copilot).
- FR-I4: Comments / activity log per issue (distinguishing "me" vs "Copilot" as author).
- FR-I5: Filter, sort and full-text search (by project, stage, label, priority, text).
- FR-I6: Optional fields under consideration: due date, estimate, assignee-type (me / Copilot), parent/sub-issues, links between issues. *(see open questions)*

### 4.3 UI
- FR-U1: Kanban board per project (columns = stages), drag-and-drop.
- FR-U2: List/table view with filters and sort.
- FR-U3: Issue detail view/panel with Markdown editing and preview.
- FR-U4: Cross-project "my work" view (everything in progress / due).
- FR-U5: Light + dark theme; keyboard shortcuts for common actions (new issue, search, move stage).
- FR-U6: Activity feed showing recent changes, including those made by Copilot.

### 4.4 Copilot / MCP interface
- FR-M1: MCP server exposed from the running container over HTTP (Streamable HTTP), reachable at a localhost URL I can add to Copilot's MCP config. Stdio bridge only if a client requires it.
- FR-M2: Tools (draft list): `list_projects`, `get_project`, `list_issues` (filters), `get_issue`, `search_issues`, `create_issue`, `update_issue`, `delete_issue`, `move_issue`, `add_comment`, `list_stages`.
- FR-M3: Resources/prompts (optional): issue as a Markdown resource; a "work on this issue" prompt template that bundles issue context + acceptance criteria.
- FR-M4: Every agent change is recorded in the activity log with actor = `copilot`.
- FR-M5: Tool descriptions and schemas must be clear enough for an LLM to use correctly without extra instructions.

## 5. Non-functional requirements

- **Platform**: Docker image(s) built from the repo; `docker compose up` starts everything; works on my machine (OS: *TBC*).
- **Persistence**: Embedded SQLite (single file) on a Docker volume / bind mount. Schema migrations versioned in the repo.
- **Security**: Bind to `127.0.0.1` only. Optional static bearer token for the MCP/API endpoint (default on? — open question). No external network calls required at runtime.
- **Performance**: Instant-feeling UI for up to ~10k issues; sub-100 ms API responses locally.
- **Backup/export**: One-command export of all data (JSON and/or Markdown); DB file is trivially copyable.
- **Observability**: Structured logs to stdout; a `/healthz` endpoint.
- **Quality**: Automated tests for API + MCP tools; CI-friendly build; formatted/linted (`cargo fmt`, `clippy`).

## 6. Candidate architecture (for discussion, not final)

- **Backend**: Rust, `axum` + `tokio`; `sqlx` (or `rusqlite`/`sea-orm`) over SQLite; REST/JSON API for the UI.
- **MCP**: official Rust MCP SDK (`rmcp`) mounted on the same server, sharing the same service layer as the REST API so UI and agent behave identically.
- **Frontend** (decision needed):
  - (a) Rust/WASM (Leptos or Dioxus) — one language, but smaller ecosystem for polished drag-and-drop/UI kits.
  - (b) TypeScript SPA (React/Svelte + Tailwind/shadcn) served as static files by the Rust server — most polish for least effort, two languages.
- **Packaging**: multi-stage Dockerfile (build frontend + Rust binary → slim runtime image), `compose.yaml` with a persistent volume, one exposed port on localhost.

## 7. Open questions

*Resolved: frontend (TypeScript), per-project workflow, v1 issue extras, soft delete.*

1. **Workflow rules**: any transition rules (e.g. can't skip stages, "Done" requires a comment), or free movement?
2. **Link semantics**: which link types (blocks / blocked-by / relates-to / duplicates)? Can sub-issues nest more than one level?
3. **Frontend framework**: React vs Svelte vs other — any preference or experience?
4. **Copilot as an assignee**: should an issue be markable as "ready for Copilot" so it can query only those? Should Copilot's work (e.g. branch/PR links, summary) be attachable to the issue?
5. **Repo linkage**: should a project link to a local repo path / GitHub repo URL so Copilot has context on where to work?
6. **Trash retention**: keep soft-deleted items forever, or auto-purge after N days?
7. **Auth on the endpoint**: localhost-only binding is assumed sufficient — confirm.
8. **Host OS & Docker setup** (Mac / Windows / Linux; Docker Desktop vs engine) and whether Copilot runs on the host (so it hits `localhost:PORT`).
9. **Import/export**: need to import existing issues (e.g. from GitHub Issues, CSV) at the start?
10. **Look & feel**: any apps you like the feel of (Linear, Height, Trello, Notion)? Density, colour, animation preferences?
11. **Attachments/images** in issues, or text-only?
12. **Time tracking / reporting** (burndown, cycle time), or out of scope?
13. **Scale & lifespan**: roughly how many issues/projects over what timeframe?

## 8. Milestones (rough, to be refined after requirements are settled)

1. Skeleton: Rust server, SQLite + migrations, Docker/Compose, health check.
2. Core domain + REST API: projects, stages, issues, comments, activity log.
3. MCP server with the full tool set; verify end-to-end from Copilot CLI.
4. Frontend: board, list, issue detail, search.
5. Polish: themes, shortcuts, export/backup, docs.
