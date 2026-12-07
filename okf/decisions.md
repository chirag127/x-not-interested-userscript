---
type: Reference
description: Design decisions evident in the code and README.
tags: [decisions, safety]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Drive X's native UI only; no direct API requests. X handles feedback and undo.
- Refuse to start while any menu is open, since X renders menus in a shared portal.
- Search for the follow-up only inside the original timeline cell, never the whole timeline.
- Never choose "Show fewer posts from..."; only the exact relevance label.
- Any user input or navigation cancels a pending action.
- English menu text is required; other languages show a notice.
