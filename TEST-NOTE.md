# Test note: Milestone 3, small task list

Tested in headless Chromium with made-up data.

| Check | What was done | Result |
|---|---|---|
| Add nonblank text | Added "Buy milk", "  Read guide  ", "<b>bold</b>" | Three tasks added, spaces trimmed, tags shown as plain text |
| Boundary: blank input | Submitted spaces only | Nothing added, message shown |
| Delete | Deleted the middle task | Only that task removed |
| Save and reload | Refreshed the page | Remaining two tasks returned |
| Empty list | Deleted all, refreshed | List stayed empty |

## What changed
Completed the two TODOs in app.js, added a message for blank input or a failed save, and added spacing for the Delete button.

## One decision (rewrite in your own words)
Task text is inserted with textContent, so typed HTML is displayed as text and never run.

## One thing I learned
TODO: write your own.
