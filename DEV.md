# v0.7.0-dev80

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev80
- Test: the next message waits for the failed start's process to be gone, not a status from before (AN-289, failed under -race)
- Texts as proposed to Wang Wenlin: 写错了, a sentence of its own for a place not said, and Chinese for Codex's other errors meanwhile (AN-288)
- Only approved words where Codex's are left out: the place unknown, C without it; its errors meanwhile, the session's text (AN-288)
- A configuration Codex says only in its error is told apart as well (AN-288, 鲁班's review)
- Codex's words and stderr kept out whatever they say once its configuration can't be read (AN-288, 毕昇's review)
- A resume that failed keeps the conversation unless the CLI said it is gone (AN-289)
- A config.toml Codex can't read is said as such, once, without its line (AN-288)
- OpenCode's command notes: only below the state directory, no pipe waited for, its database only read (AN-271)
- After a /compact the conversation's size isn't known, not the one before it (AN-286)
- A switch to a model the conversation may not fit is asked about first (AN-286)
- OpenCode: from a slash command again (AN-271)
- Tests: e2e's copied store checked as the server's is; the old process watched as long as before
- Tests: the lost-message tests wait side by side; two tests no longer fail by chance
- race-par: internal/agent in two shards (AN-284)
- Tests: one empty store is made, each test copies it (AN-284)
- TestRestartSilentDirAtRestSaid waits for the session to be at rest
- A conversation over the window told as such for Codex and OpenCode too; OpenCode's failed /compact said (AN-287)
- DSH 0.4 keeps the last messages as they are, as 0.3 does (AN-285)
- DSH's compaction settings go by the release its session runs (AN-285)
- Note what takes maxTokens' place without DSH 0.3 (AN-285)
- DSH 0.4 compacts where 0.3 does, and forgets no message for it (AN-285)
- Tests: 49 slow ones that share nothing run at the same time (AN-284)
