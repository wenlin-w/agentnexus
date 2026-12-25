# v0.7.0-dev68

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev68
- The place of a deleted session isn't drawn anew with every change (AN-178 review)
- The session list: background tasks still running count as 运行中 (AN-178)
- AN-184 review: pushes of a tag numbered in Notify's order (before its goroutine); a retry only to a subscription still the user's, by a valid login
- Command times: a background task's end stops its commands' counts; a request without a tool id is the latest such command's (AN-186 review)
- AN-180 review: endCompact decides its notice in one hold of the lock; the user's own cancel at once; a late completed said
- tool-time: room for a slow machine in the running times (AN-186)
- A command's card says how long it ran: 400ms, 1.2s, 2′18″, 28:03′18″ (AN-186)
- A session handed over isn't "deleted"; the list keeps the focus (AN-178 review)
- AN-184 review: a place in the push semaphore is never lost; a push never tried is told; a newer push of the tag or a retraction ends an older one waiting; errors always retried
- The files panel's head stays on one line in a narrow panel (AN-178)
- A session's dialog dragged wide shows wider text too, up to 1120px (AN-178)
- AN-184: push timings are the Notifier's own; the slow-subscription test waits for its background sends (a race in the test)
- AN-180: Kimi's words on a refused automatic compaction are never shown
- A session can be maximized: a part of the page, with the session list beside it (AN-178)
- Web Push: a push service not reached (DNS, connect, TLS handshake: nothing sent) is tried again, up to 3 tries, per subscription; logs name the host only (AN-184)
- Codex: a sub-agent over before its call is known gets its result; usage after an old takeover (AN-182, review)
- Deleting a session ends its approval requests (AN-182, review)
- Codex: the state is told after a takeover from an older nexus-agent, whatever it was (AN-182)
- Codex: after a takeover from an older nexus-agent, the sub-agents at work are found (AN-182)
- The late-answer look-ups go by the events' type column (AN-183 review)
- ui-test late-permission: sw.js runs in Node, the page's policy forbids it there (AN-183)
- A phone's notification says why its answer was refused; an offline machine isn't a refusal (AN-183 review)
- An idle session is idle again when only a late answer made it 运行中 (AN-183)
- Page: the totals take usage that comes after a turn; no empty task text on a sub-agent's card (AN-182)
- Codex: a sub-agent's thread is not the session's own (AN-182)
- Markdown page policy: both schemes for the same host when the server can't tell http from https (AN-179, review)
- md.js: replies keep backslashes as written (Windows paths), escapes only in documents; \| in a table cell everywhere; preview origin http on plain-http servers (AN-179, review)
- md.js: linear YAML key highlighting and table separator matching, list items with U+2028/2029, blocked-picture links by a Set (AN-179, review)
- Switching the model while a session is stopping says so, not two errors (AN-183)
- A late answer to a permission request changes nothing (AN-183)
- Files panel: Markdown formatted by default with a remembered 排版/源码 switch, links and pictures by folder; open .md in a browser tab from every entry point; user guide, ui-test (AN-179)
- clicompat: the parallel run is opt-in (CLICOMPAT_PARALLEL=1) until it has three clean runs
- clicompat: the serial run records its passes too
- clicompat: the parallel run prints how long each job took
- A closed session's pushes are no longer held back (AN-181)
- One Markdown renderer (md.js) for replies, the files panel and the browser tab; more syntax, highlighting, the tab's viewer (AN-179)
- Preview: a Markdown file opens in a browser tab as our own page, drawn by md.js under a strict policy (AN-179)
- #10's hint by device again: the computer's and the phone's version of the approved text, each only on its own (AN-176)
- ui-test: approved buttons per rule, cli_exited without buttons, client_limit 重启会话 only in Claude Code sessions (AN-176)
- Error rules: a failed request's report explains an error for 2 minutes only; the compaction overflow flag and its rule in one write; RelayError comment says what is reported (AN-176, review)
- Error rules say the approved texts word for word; buttons as approved, 重启会话 only in Claude Code sessions for a client limit (AN-176)
- ui-test: error explanations, 重来上一条 with and without a reply, banner, phone width, admin rule editor, 重启会话 (AN-176)
- relay.error as its own message, only to a server whose Welcome says so; 重启会话 says it stops the old process now and restarts with the next message (AN-176)
- Error rules: the refused hint names the message's 从这条重新来 icon (AN-176, with AN-177)
- Page: error explanation and buttons by rule, error banner, admin rule editor with try-it; user guide (AN-176)
- Error rules on the server: built-in rules file, admin overrides, recognition by kind, upstream type, words, status (AN-176)
- nexus-agent: report failed model requests (status, error type/code, APIs) and give its own session errors fixed kinds (AN-176)
- Message icons lie over the bubble's top left corner, the time stays put (AN-177)
- One's own message: a bar of icons on hover instead of ⋯ (AN-177)
- protocol: relay.error, the relay's and nexus-agent's own error codes, an event's help id (AN-176)
- Error help: one table on the server, shown by the page with its buttons and the original folded (AN-176)
