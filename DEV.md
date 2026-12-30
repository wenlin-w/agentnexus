# v0.7.0-dev91

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev91
- Sessions run Antigravity CLI 1.6.6 and ZCode 4.2.4 (zcode-acp 0.120.5)
- Docs: no CLI path of one's own in README and RELAY either (AN-362)
- Docs and a comment: the machine's own CLI is gone (AN-362)
- USER-GUIDE: no CLI path of one's own any more (AN-362)
- Sessions run the tested CLIs only: no paths in agent.json (AN-362)
- install.ps1: what is said when Windows doesn't let nexus-agent run (AN-361)
- UI test: the login test waits for the page before it to be done asking (AN-354)
- Page: at opening, a list the first drawing hadn't is drawn; so are the cards after logging in again (AN-360)
- Page: the cards aren't drawn again at opening when nothing changed (AN-360)
- UI test: the service worker installs and updates from the compressed file (AN-360)
- Page: the version history is fetched at opening only for a version not seen yet (AN-360)
- Log: an answer that is slow to draw is drawn less often while it streams (AN-360)
- Server: the page's own files are sent compressed, whatever is in front (AN-360)
- AN-361: the other reputation codes count as blocked by policy, too
- AN-361: install.ps1 explains a program blocked by policy
- nofile: list the open files by name only (AN-358)
- A left request: MCP parameters, the vault's first secret, a first account
- Windows: a takeover can be tried again after its new process didn't start
- macOS: processes started don't get the resolver's socket (AN-358)
- A left request: clear_session, an archive deleted, the default account too
- What was begun for a request is finished though it is left
