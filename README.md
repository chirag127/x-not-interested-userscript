> Maintained in [chirag127/x-not-interested-userscript](https://github.com/chirag127/x-not-interested-userscript). [Install](https://raw.githubusercontent.com/chirag127/x-not-interested-userscript/main/x-not-interested.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# X — Not interested quick button

[Install](https://raw.githubusercontent.com/chirag127/x-not-interested-userscript/main/x-not-interested.user.js) in ScriptCat, Tampermonkey, or Violentmonkey.

Adds a sad-face **Not interested** button beside each post's More menu. On narrow screens, the button shows only the icon; its accessible label and tooltip retain the full action name. New posts receive buttons as the feed loads.

Clicking opens that post's native X menu and selects **Not interested in this post**, then automatically clicks **This post isn’t relevant** in that same post's follow-up panel. X handles feedback and any native undo. The script makes no direct API requests and never starts feedback until you click its button.

Requires X's English menu text (straight and curly apostrophes are supported). Some posts, including your own posts, may not offer this action. If unavailable, a notice appears and the More menu remains available. The follow-up is checked for up to three seconds within the original post's timeline cell; **Show fewer posts from…** and other posts' feedback are never selected. Close any existing menu before using the shortcut. Further pointer or keyboard input, navigation, or replacement with another post cancels a pending shortcut.
