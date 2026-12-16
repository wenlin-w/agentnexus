# v0.7.0-dev30

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev30
- Codex reasoning fix: keep a turn's input for the resend up to 4 MB (was 16)
- Codex takeover: an adopted state's empty maps are made (nexus-agent crashed)
- MCP: list_active_users, an admin-only tool listing the users active lately
- list_sessions: recovering_conversation while a Codex conversation is repaired
- Codex invalid_encrypted_content: fix it automatically, once
- list_sessions: pending messages, busy since, last activity, user-active hold
- TestAdoptDev29State: the test binary is the CLI (runs on Windows too)
- Codex: reasoning another upstream can't decrypt (invalid_encrypted_content)
- Takeover: a state frozen by dev29 (no call) is adopted
- Upgrade errors: the server log gets the cleaned text too
- ACP tool calls show their command (Kimi, OpenCode, ZCode, DSH)
- Upgrade errors: the host, not the signed URL; a short header line
