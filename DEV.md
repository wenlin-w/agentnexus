# v0.7.0-dev72

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev72
- Tests: a ZCode subagent's call never told to have ended, over a takeover; clicompat asks for one card, one result and what the command said (AN-209)
- ZCode: a subagent's call shown by its own id keeps its result when neither id is told to have ended (AN-209)
- ZCode: only an ask by the subagent's own id is taken for its call told twice (AN-209, 墨子's review)
- ZCode: a call of the main agent's taken for a subagent's told twice is taken apart (AN-209, 墨子's review)
- ZCode's call told twice: also over a takeover, and one end only (AN-209)
- ZCode: a subagent's call passed on first, then shown by its own id, is one card (AN-195)
- TestRestartFlagToldInOrder: a hold that is never reached fails at once; the held word is the older flag (墨子's review)
- AN-197: a test that holds a flag's word between read and send
- TestRestartFlagAlignRace: one store for all rounds
- RELAY.md: a request over the snapshot limit is not checked for a thread continue (AN-204)
- clicompat: agy's subagent step ends on Windows too (AN-206)
- agy's compatibility run asks git whether the setting is in force (AN-203)
- Account test: only the managed Codex starts without plugins (AN-203)
- Compatibility runs check that commands get the git setting (AN-203)
- Keep git from saving the relay proxy's credentials (AN-203)
- AN-198: a reconnect mid-restart keeps later changes; flags go to the agent connected now
- AN-198: 重启会话 offline says it restarts as the machine is back
- AN-198: a change made while the machine is offline flags the restart too
