# v0.7.0-dev32

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev32
- Card view and overlay: dialog semantics, focus return, accessible names, contrast (AN-036)
- Card view: a needs-action flag that reads as a flag; focus kept across rebuilds
- Card view: no stray "null" on a card's live line or footer
- Card view: titled cards in a fixed order, updated in place; the tab strip goes
- Card view: every session in one grid, the conversation in an overlay
- AN-032: give the race target a 20-minute timeout
- prefs: a failed save is not retried in a loop
- User guide: Kimi/OpenCode/ZCode/DSH fall back to the Claude default account
- API accounts: a local ACP CLI falls back to the user's Claude default
- prefs: save at once, follow the system without JS, per-account tests
- User guide: dev32 — card order without activity, and the diagram for cards
- AN-028: the terminal's surface follows the theme
- User guide: dev32 — the card view and appearance settings (first draft)
- Session summary: the page hears the line as it changes
- Sessions: a stored last line, and pending/busySince in the list
- Appearance settings: theme, text size, code/terminal size, mono font
