---
type: Architecture
description: Structure and runtime flow of x-not-interested.user.js.
tags: [userscript, x, dom]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `x-not-interested.user.js`. A guard on `#xni-style` stops double injection.
- It adds a `<style>` and a fixed `role="status"` live region for notices (cleared after 5 s).
- `scan(root)` finds `[data-testid="caret"]` inside `[data-testid="tweet"]` and inserts a `.xni-button` before each caret. A body MutationObserver scans added nodes.
- `act(post, caret, button)` clicks the caret, waits until that caret has `aria-expanded="true"` and exactly one visible `[role="menu"]`, then clicks the `Not interested in this post` item.
- Phase `reason`: within the post's `cellInnerDiv` it waits for exactly one new visible, enabled `This post isn't relevant` button and clicks it.
- Timeouts: 2 s for the menu phase, 3 s for the reason phase. Pointerdown, keydown, URL change, or the cell gaining another tweet cancels.
- Text matching normalizes curly apostrophes and whitespace.
