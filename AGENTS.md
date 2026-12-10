# x-not-interested-userscript

A single userscript, `x-not-interested.user.js`, for ScriptCat, Tampermonkey
and Violentmonkey. It adds a sad-face **Not interested** button beside each X
post's More menu. One click picks **Not interested in this post**, then
**This post isn't relevant** in that same post's follow-up panel.

This repo is a child of the `chirag127/userscripts` collection. The
collection builds the install catalog; this repo owns only the script.

## Commands

There is no `package.json`, build step, CI workflow or automated test suite.

Syntax check (the only automated check):

```sh
node --check x-not-interested.user.js && echo OK
```

Healthy output:

```text
OK
```

Then test by hand on an X timeline in a userscript manager.

## Layout

- `x-not-interested.user.js`: the whole userscript (one IIFE).
- `okf/`: knowledge bundle. Start at [okf/index.md](okf/index.md).
- `LICENSE`: MIT.

## Constraints

- Drive X's native UI only. No direct API requests and no `@grant`.
- Start feedback only when the user clicks the button. No floating launchers
  or unsolicited panels.
- Never choose "Show fewer posts from...". Only the exact relevance label.
- Look for the follow-up only inside the original post's timeline cell.
- Any pointer or key input, navigation, or post replacement cancels a
  pending action.
- English menu text is required. Other languages show a notice.
- Bump `@version` in the metadata block for every released change. The
  manager updates from the raw `main` URL (`@updateURL`).
- Keep the free feature free. Do not add paid services or API keys.

## Knowledge

Architecture, commands and design decisions live in `okf/`
([okf/index.md](okf/index.md), OKF v0.3). Update notes in place; Git holds
history. Do not create `log.md` or `CLAUDE.md`.
