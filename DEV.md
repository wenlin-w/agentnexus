# v0.7.0-dev38

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev38
- ui-test: status-subs waits for the tab's reload before clicking
- AN-060: clicompat follow-ups — stop/archive step, permission modes, deny, question and plan
- Card view: cards glide to their new place instead of jumping (AN-061)
- Upgrade stagger: a legacy wait is not an upgrade in flight; re-arm on reconnect (AN-058 review)
- MCP: create_session takes an account_id; list_api_accounts lists them (AN-059)
- Upgrade: stagger automatic installs and retry transient downloads (AN-058)
- Status subscriptions: pin the busy-status echo, guard report sources (AN-054 re-review)
- 自动审批: refuse zoned addresses, note the proxy, more tests (AN-057 re-review)
- Status subscriptions: allow LAN URLs, add the 设置 → 状态订阅 page (AN-054)
- Status subscriptions: echo guard on every status, not only idle (AN-054 re-review)
- Status subscriptions: narrower loop guard, non-public ranges, audit (AN-054 review)
- 自动审批: fixes from review (AN-057)
- MCP: subscribe to sessions' status changes (AN-054)
- 自动审批: vault and SSH asks are shown at once and judged meanwhile (AN-057)
- 自动审批: a user-chosen model decides approvals (AN-057)
- AN-056: a pack starts over when a session file vanishes while it is read
