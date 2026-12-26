# v0.7.0-dev75

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev75
- Tests: a restart is waited for to its end (a directory was left behind)
- Tests: the waits of leave and of a setting are changed before any test reads them (a race under -race)
- Compatibility test: DSH's subagent may not write when it asks: its sandbox is read-only then
- leavebypass: a mode set in a turn counts from the next one in agy (AN-225, review)
- Antigravity CLI: a session an earlier release set to skip the questions while it ran is started anew too (AN-235)
- Tests: set to skip the questions in a turn and back: the next command is asked about (AN-225)
- Antigravity CLI: a session taken over that still skips the questions says so (AN-225)
- USER-GUIDE: what skipping all questions means in Antigravity CLI (AN-225)
- Antigravity CLI: set to skip all questions while it runs, a session is started anew for it (AN-225, AN-235)
- Antigravity CLI: a session that skips all questions runs its commands outside the sandbox again (AN-225)
- A takeover marks the next run a successor only from the service's run (AN-232)
- Only a yes is handed on to the next run (AN-232)
- Windows: a run logs at start whether it is the service's and why (AN-232)
- A takeover tells the next run whether it is the service's, in the state (AN-232)
- MCP tools: a call without a required argument says what is missing and what isn't known (AN-233)
- serviceChain: no depth limit, a long-running machine has dozens of takeovers (AN-232)
- Windows: only the service's own run counts as the service, and nothing it starts inherits the marks (AN-232)
- A Codex record whose backup can't be kept isn't rewritten: the move fails (AN-227)
- Tests: the real-model tests keep their workspaces in the real home's .cache (compatHome); test-home.sh: a path with spaces, a sentinel per package, why nothing is cached (AN-222, review)
- Tests: the outbox journal a test opens is closed when it ends, so that its directory goes on Windows too (AN-222)
- A session that waits to ask again isn't said to be stuck while the server isn't connected (AN-225, review)
- Restoring an archive closes it before removing it: on Windows the archive went on being listed (AN-230)
- What is said of permission modes uses the page's names; shorter words for a restart that waits (AN-225)
- Tests: a test that makes its own home sets USERPROFILE too (testhome.SetHome), which Go takes for the home on Windows (AN-222)
- Codex: a turn that can't be started leaves its settings to the next (AN-226, review)
- Takeover: not when a model request began while a message was waited for (AN-224, review)
- A session that still asks nothing says so once, and is tried again further and further apart (AN-225, review)
- A restart that waits to ask again is tried again when its settings weren't had while the messages were held (AN-225, review)
- Takeover: a message on its way is waited for before the model requests are held (AN-224, review)
- A session's snapshot is of its latest reply, whichever is saved last (AN-228)
- Codex: a turn is counted for the model it runs with, not one set meanwhile (AN-226)
- Antigravity CLI asks again once a session that skipped all questions is set so (AN-225)
- Tests: every package's tests in user directories of their own; make test fails when one writes into the user's (AN-222)
- A model or permission mode set reaches the CLI before the message sent after it (AN-224)
