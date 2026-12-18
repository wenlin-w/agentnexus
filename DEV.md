# v0.7.0-dev44

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev44
- Document model routing, Windows sandbox defaults and verified update delivery
- Use native model providers, protect handoffs and serve verified agent updates
- clicompat test: check permission modes with the plain write command
- Server: a session idle with background tasks is background, not idle (AN-086)
- clicompat: bump zcode to 0.118.3+4.2.1 and dsh to 0.3.0-rc.4
- Takeover state V:2 with required features and helper protocols (AN-085 #5)
- Relay CA and server hardening (AN-085 #7)
- Takeover drain closes the idle Codex sockets once, not on every poll (AN-085 #6)
- Session card: a repaint keeps the scrolled text where it was (AN-079)
- AN-085: Google subscription refresh tries the next device when a job never started, and a failing device goes last
- Session card: up to 15 lines of the latest reply, scrolling inside the card (AN-079)
- AN-082: log each relayed model request; name the upstream in its errors
- Relay: translated requests declare the upstream API's own CLI (AN-081)
- ChatGPT refresh: retry an unconfirmed exchange once with the same token (AN-085)
- agy: the real Google token only on Cloud Code's /v1internal: methods (AN-083)
- AN-084: Windows self-update never leaves nexus-agent.exe missing
- AN-080: take a running CLI over even when its copy is gone; keep copies in use
- Document model routing, subscription refresh, tool access and live upgrades in README
- Fold the steps between answers into one line, the same on the card (AN-078)
