# v0.7.0-dev13

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- A finished turn is pushed unless the page showing it was used in the last minute
- App notifications: catch up on what was missed, retract what was answered
- android: 1.1.1 (a page that didn't load gets a reload button)
- Drop the code kept for older nexus-agents, servers and CLIs
- nexus-agent is always the server's version: no minimum, no manual upgrade
- Gemini CLI copies bring their own Node.js: nothing to install on the machine
- README: make clicompat and how CLI versions are chosen
- make clicompat: the newest CLIs against our adapters and relay before a release
- Sessions run nexus-agent's own copy of their CLI, at the tested version
- nexus-agent keeps its own copies of the CLIs, at exact versions
- A model switched to with another window restarts the session, after the turn if busy
- Price table from models.dev: official prices and windows, aliases, every CLI told
- A process stopped on purpose isn't reported as failing
