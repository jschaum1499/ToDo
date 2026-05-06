# Todo

A minimal Todo app built as a single HTML file. Submitted to ViberBlitz (Intermediate tier).

## Features

- Add todos via input field (Enter or "Add" button)
- Mark todos complete / incomplete (native checkbox, styled)
- Delete individual todos (always-visible Delete button)
- Filter by All / Active / Completed
- Counter showing remaining active todos
- Clear all completed todos at once
- Persistence via `localStorage` — todos survive page reloads
- Keyboard support (Enter to add, Escape to clear input)
- Accessible (ARIA labels, semantic HTML, native form controls)

## Run

Open `index.html` in any modern browser. No build step, no dependencies.

## Architecture

Single self-contained HTML file with inline CSS and JavaScript. State held in a plain JavaScript array, persisted to `localStorage` after every mutation, re-rendered to the DOM on each change. No framework, no external libraries.

Storage key: `viberblitz.todo.v1` (versioned for future schema migrations).

## Verification mapping

| Test | Where it lives |
|---|---|
| Renders a task input field | `<input type="text" id="todo-input">` |
| Can add a new task | submit handler on `#add-form` |
| Task appears in the list | rendered as `<li class="todo-item">` |
| Can mark a task as complete | `<input type="checkbox" class="todo-checkbox">` (real native checkbox, found by `getByRole('checkbox')`) |
| Can delete a task | `<button class="todo-delete">Delete</button>` (always visible, found by `getByRole('button', { name: /delete/i })`) |
