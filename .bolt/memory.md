# Project memory

## Product intent & audience

- Learning management dashboard ("CodeCraftHub") for tracking courses; single-user tooling against a local backend.
- Frontend only: one self-contained HTML file (embedded CSS/JS), vanilla JavaScript, no frameworks, no database. Backend expected at `http://localhost:5000/api/courses`.
- Core operations: list, create, edit (modal), delete courses. Fields: name, description, target_date (YYYY-MM-DD), status ("Not Started" | "In Progress" | "Completed"); id and created_at are read-only from backend.

## Brand personality & voice

- Professional, focused developer-tool tone; header copy: "CodeCraftHub: Your Learning Management Platform".
- Feedback messages are friendly and user-oriented (e.g., graceful "could not load courses" fallback when backend is offline).

## Visual design & UX direction

- Purple/amber theme: primary `#8B5CF6` (`.btn-primary`), success `#F59E0B` (`.btn-success`), danger `#EF4444` (`.btn-danger`).
- Layout: Add Course form at top, course list below as a clean table; Edit/Remove buttons per course row.
- Loading spinner for fetch/save operations; success/error banners after each API operation.
- Client-side validation of required fields with user-friendly error messages.
- Responsive for mobile; edit modal closes via Cancel, outside click, and Escape.

## Decisions, constraints & rationale

- All state lives in the backend API; the frontend performs no persistence and makes no assumptions about a database.
- Inline vs. modal editing: modal was chosen for edit, per implemented behavior.
- Error handling is centralized around fetch calls so backend downtime degrades gracefully rather than breaking the page.

## Open questions & assumptions

- Assumed backend is already running locally on port 5000; no auth required at present.
- Status values and field constraints are fixed to the API contract; no pagination/filtering requested yet — could be added if course list grows.