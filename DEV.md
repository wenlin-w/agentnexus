# v0.7.0-dev65

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev65
- DSH: read damaged and newer logs, and pin the model of old sub-agents (AN-171 review)
- A resumed OpenCode or DSH conversation runs on the session's model (AN-171)
- Relay log: a native request's JSON error reply gives its message; the same refusal again stays quiet for 10 minutes (AN-170)
- Relay to Anthropic: no adaptive thinking for Claude models before 4.6 (AN-169)
- Relay: keep a Chat seal's thinking once when its sealed form holds it (AN-164)
- e2e: the switch stub refuses a thread it doesn't have with 400, as the API server does (AN-164)
- Codex compacts on accounts of other APIs (AN-166)
- Model domain test: wait for the agent's report, not for the device to look online
- Relay: bound the kept Chat seals by size too; ChatUsage's comment (AN-164)
