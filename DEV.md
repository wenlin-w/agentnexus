# v0.7.0-dev37

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev37
- AN-055: 管理's 保存 saves the tab that is shown
- AN-055: a dialog tab's row is as tall as its content
- Codex WS account switch: refuse any new request on a stale socket (AN-053 review)
- Codex: a live account switch closes the WebSocket to the old account (AN-053)
- clicompat: bump Claude Code 2.1.348 → 2.1.351
- Card error flag: not while the next turn runs; rewind clears it (AN-052)
- User guide: where unread shows and when a session counts as read (dev37, AN-051)
- Web: a closed session no longer marks new messages read (AN-051)
- make race: split by package and shard for parallel runs
- ui-test: archived-view checks the plain reload too
- AN-048: e2e check that ACP sessions stopped or archived mid-turn end exited
- ui-test: archived sessions open read-only (archived-view suite, AN-045 option B)
- User guide: archived sessions open read-only (dev37, AN-045 option B)
- Web: open archived sessions read-only from 已归档 (AN-045 option B)
- AN-048: a running ACP session stopped or archived settles at exited
- Archived sessions are read-only on the server (AN-045 option B)
