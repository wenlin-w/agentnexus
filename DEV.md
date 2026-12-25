# v0.7.0-dev66

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev66
- clicompat: after a model switch Kimi's /compact is a notice, not its own words (AN-168 with AN-171)
- User guide: when the CLIs automatic compaction leaves alone don't compact on their own (AN-168)
- clicompat: small windows end their turns, with no compaction loop (AN-167)
- OpenCode isn't told a window it would compact under its own prompt in (AN-167)
- Deleting a session for good deletes what the relay kept of its requests (AN-172)
- AN-171's model-switch test: its account gives no window (AN-167)
- Relay log: one-case keys without separators too; every error text redacted before it is cut
- AN-168 review 3: what was sent is kept only for Codex and Kimi; a hot takeover waits for the held messages to go
- A model switch with an ACP CLI: the resumed process is told the new model's window (AN-167)
- Relay log: take more kinds of keys out of an error text, keep what is worth reading (AN-170 follow-up)
- AN-168 review 2: Kimi waits only for a compaction it began, no check left behind, held messages kept
- AN-168 review: messages wait for the compaction, Kimi's turn lasts as long, our own skip is no error
- Codex's guessed window (272k) in one place: protocol.CodexGuessedWindow (AN-167)
- Windows under the input limit; switches that change Codex's catalog or happen while busy (AN-167)
- DSH compacts with any window; Kimi isn't told an output limit (AN-167)
- AN-168 review: no repeated compaction, no refusal for the user, check against what was sent, the cache's life from the reply
- DSH: what the price table doesn't give stays 128,000 / 8,192 (AN-167)
- Codex's base prompt: its source and license, how to add a version, a log line (AN-167)
- Automatic compaction: one list of the CLIs it is for, shown on the settings page (AN-168)
- DSH: tell it the window only with the output limit (AN-167)
- Automatic compaction goes by the account: any CLI on an Anthropic account that can compact from outside (AN-168)
- clicompat: each CLI compacts by the context window it is told (AN-167)
- Every CLI is told its model's real context window and compacts by it (AN-167)
- A release whose manifests differ stays refused (AN-165 review)
- AN-165 review: a refused install must stay refused; random stress of the downloader
- Install test with real programs, for any system (AN-165)
- Upgrades: a machine whose download failed tries again as soon as the main service has its package (AN-165)
- Download test: the losing source may be let go before it is asked (AN-165)
- Upgrades: the main service fetches the agents' packages by itself, and a machine takes the faster source (AN-165)
