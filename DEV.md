# v0.7.0-dev85

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev85
- User guide: the CLI versions sessions run now
- clicompat: bump ZCode to 0.120.1+4.2.1
- clicompat: the one download makes the package-lock of a new DSH or ZCode release
- Test: a compaction asked for late isn't taken for one sent to a process to be restarted
- An account edited, not only one chosen, holds the messages after it until the process has it (AN-319, 鲁班's review)
- clicompat: the cross-CLI steps are told which CLIs they are for
- Test: a held message is counted as shown (AN-319)
- Test: the waiting limit's waits for what it checks, not for a fixed time
- Comment: what sharing out the places to wait by logon session doesn't cover
- Test: the real Codex and Claude Code take the message after an account switch on that account, Antigravity on the model (AN-319)
- Tests: the compaction given on the connection just gone is seen, and a stopped fill's fetches are waited for
- The relay's peer check is tried again after a failed self-test, and only so many connections wait for a token
- Test: messages held for a changed account are said when their session is archived (AN-319)
- User guide: messages wait for any CLI's model, account or permission mode that takes a restart (AN-319)
- A message after a changed account, model or permission mode waits for the process that has it, whichever CLI (AN-319)
- clicompat: a release that can't be fetched is said once to be not tested
- Test: the search panel is measured once it is in its place
- Test: the compaction-before-a-switch tests run at once (AN-284)
