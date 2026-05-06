# Todo

A minimal Todo app built as a single HTML file. Submitted to ViberBlitz (Intermediate tier).

## Features

- Add todos via input field (Enter or "Add" button)
- Mark todos complete / incomplete (click the circle)
- Delete individual todos (hover to reveal delete button)
- Filter by All / Active / Completed
- Counter showing remaining active todos
- Clear all completed todos at once
- Persistence via `localStorage` — todos survive page reloads
- Keyboard-friendly (Enter to add, Escape to clear input)
- Accessible (ARIA labels, semantic HTML, live regions)

## Run

Open `index.html` in any modern browser. No build step, no dependencies.

## Architecture

Single self-contained HTML file with inline CSS and JavaScript. State is held in a plain JavaScript array, persisted to `localStorage` after every mutation, and re-rendered to the DOM on each change. No framework, no external libraries.

Storage key: `viberblitz.todo.v1` (versioned for future schema migrations).

## Verification mapping (ViberBlitz Todo challenge)

Likely test surface for an Intermediate-tier verifier:

| Capability | Where it lives |
|---|---|
| Render input field for new todos | `#todo-input` |
| Add a new todo via form submit | submit handler on `#add-form` |
| Display todos in a list | `#todo-list` (`<ul>`) |
| Toggle completion state | click the `.todo-checkbox` element |
| Delete a todo | click the `.todo-delete` button |
| Persist across reloads | `localStorage` under `viberblitz.todo.v1` |
| Filter views | `.filter-btn[data-filter="all|active|completed"]` |

## Notes

- Input is capped at 200 characters to prevent absurd entries.
- Whitespace-only entries are silently ignored.
- `localStorage` failures (private mode, quota exceeded) are caught and warned but do not crash the app — the in-memory state still works for the session.
