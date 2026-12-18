# v0.7.0-dev45

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev45
- Card live box: the tool line scrolls with the text in one grey block (AN-091)
- Search: order multi-word ranking arguments by SQL placeholder (AN-090)
- UI: 最近更新 sort, status order, in-session search, thinking-first folds (AN-090)
- AN-089 S4: keep cached agent releases in a directory per tag
- Server: fall back to the release host at once after a cache download failure (AN-089 S2)
- AN-089 A7: honour a selected Codex profile in the Windows sandbox default
- AN-089: ParseChecksums unit tests; redact llmtest errors (A6, A8)
- Keep old OpenCode provider and Codex session credentials across gateways (AN-089 A1-A3)
- Agent release cache: remember verified files, limit per IP, survive panics (AN-089)
