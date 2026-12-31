# v0.7.0-dev95

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev95
- Antigravity CLI 1.6.7 (tested), with the compatibility test fix it needed (a9dfc7b8)
- Compatibility test: Antigravity 1.6.7's words on a finished compaction aren't taken for a request to compact
- Claude Code sessions given to another user: the dialog and the guide say the directory's memory goes too
- UI test: the login test counts what the page asks, and waits for no idle network
- OpenCode 2: a subagent run again before its end was seen: the first run ends as it did, the second has its own card
- OpenCode 2: a subagent run again is the second call's from the start
- ZCode: a subagent asked to run in the background is known as a task (AN-370)
- ZCode: a parked subagent isn't over: what it says after its wait is shown (AN-370)
- ZCode: a subagent that works on is shown so in its launch's card (AN-370)
- Antigravity: a command the user stopped stays one card (AN-369)
