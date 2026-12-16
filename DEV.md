# v0.7.0-dev31

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev31
- User guide: the no-restart upgrade and what it waits for; SSH agent no longer blocks it
- Machine page: the nexus-agent section's upgrade sentence in the normal font, not monospace
- AN-014 follow-up: once the server falls back to a restart, say why it waits too
- User guide: the Codex invalid_encrypted_content error and its automatic repair
- AN-013: an accept loop always runs after a called-off takeover
- Machine page: the nexus-agent section's upgrade sentence in the normal font, not monospace
- AN-014 follow-up: once the server falls back to a restart, say why it waits too
- User guide: dev31 — Kimi's Git Bash on Windows, OpenCode on Windows, UI details
- AN-013: the no-socket test hands its instance over as a process would
- AN-013: cancel the pipe instance a server is waiting on now
- Install command: no breaks inside a word; a long one scrolls in its box
- AN-013: a Windows SSH agent that survives a called-off takeover
- CLI versions: Antigravity 1.5.32, ZCode 0.118.1 (make clicompat)
- AN-013: end a Windows agent's listener wait when a takeover is called off
- CLI downloads: one progress line that updates in place, not twenty
- AN-014: show on the machine page why an agent's switch waits
- AN-013: hand a session's SSH agent over in a Windows takeover
- Composer chips: the » / « ring in the page's background, not a white square
- Kimi on Windows without Git Bash: say what to do, find a bash.exe Kimi misses
- Composer: 中断 beside the chip row, not over it; hidden on phones while idle
- Codex reasoning fix: no exit line while it runs, and the cause said once
- OpenCode copy/move on Windows: relocate its forward-slash paths (the resumed session hung)
- Codex reasoning fix: an older nexus-agent's unclassified error gets the prompt too
- Web UI: tab rows with « » instead of scrollbars; dialogs scroll under their title bar; terminal's last column
- ZCode 0.118.0 (make clicompat)
- clicompat.sh: drop the package-lock code from the Claude Code/Codex/agy block
- Relay handover tests: a live connection crosses the takeover on every OS
