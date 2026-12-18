# v0.7.0-dev43

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev43
- clicompat: bump Claude Code 2.1.352
- AN-076: cards with only background tasks are 后台, not 空闲
- Use authenticated model HTTPS for agy gateway accounts and keep Google login separate
- Exercise migration retries with durable state rather than regenerated relay configuration
- clicompat: plan mode writes the plan file, as Claude Code 2.1.352 asks (AN-075)
- Document shared model routing, inherited tool networking and subscription delivery
- Route ACP clients over session HTTPS, coordinate subscription refresh and preserve tunnels across upgrades
- Drain idle Codex sockets, preserve Cloud Code handoffs and strengthen CLI upgrade checks
- Unify relay routing, native upstream handling and subscription adapters
