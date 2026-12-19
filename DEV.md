# v0.7.0-dev52

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev52
- AN-119: report the transport again after a reconnect (Welcome)
- AN-117 UI: hide the restore checkbox when the target has no archive; toast wording
- AN-120: show on a session card how many child sessions are running
- AN-116: StopNow checks the process is still running before signalling
- AN-119: USER-GUIDE note for the transport row and the ws badge
- AN-118: 已退出 sorts and groups with 空闲 in 按状态
- AN-119: the composer's ws badge follows session updates
- AN-116: a codex thread without a rollout counts as deleted
- AN-117 ui-test: the 彻底删除 confirm says 无法恢复
- AN-119: show whether a session's model requests use WebSocket
- AN-117 web UI: a stale archive GET does not redraw a new 本机记录 block
- AN-117 web UI: 会话设置 → 本机记录 and the switch-agent restore checkbox
- AN-116: delete progress feedback and faster 彻底删除
- AN-117: archive the old CLI's native record when a session switches agents
- Model domains status: show agents whose roots are not applied yet (AN-115)
- AN-116: native record delete (彻底删除) for agy and the ACP CLIs
- AN-115: fix the model-domain admin page UI
- AN-114: review fixes
- Model domains: report the applied roots, count Codex loopback, and fix save/status details (AN-115)
- AN-114: mcp-confirm ui-test waits for the resolved card
- AN-114: MCP redesign — session settings, library and market tools with web confirmation
- AN-111: keep the thread continue cache per session, with an LRU session cap
