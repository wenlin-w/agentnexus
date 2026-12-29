# v0.7.0-dev86

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev86
- Tests: the long command lines have more time under the race detector
- clicompat: bump Antigravity to 1.6.5, ZCode to 0.120.2+4.2.3
- User guide: what the built-in prompt lets through when the user's last message asks for it
- Automatic approval's lists: over SSH, git in a Mac's home or temporary directory is judged (AN-325)
- Automatic approval's lists: what is moved in from /tmp is judged, as a copied directory is (AN-325)
- Automatic approval's rules: a tool's input that names two places is judged (AN-325)
- Automatic approval's lists: searches, comparisons, git elsewhere, compose (AN-325)
- Automatic approval's lists: aliases, cd, homes, versions, the vault with git (AN-325)
- ZCode: a workflow's agents' replies don't decide whether the turn failed (AN-329)
- Machine page: a failed upgrade without a program or a version before it: no word of a restart either (AN-324)
- ZCode and Antigravity: a turn that failed upstream is reported as failed (AN-329)
- Automatic approval's rules know reads and writes by a list of what is allowed (AN-325)
- Automatic approval: no message with a request that may come from background work not seen (AN-327)
- Machine page: a failed nexus-agent upgrade says that it is tried again, and when to restart the machine (AN-324)
- Automatic approval: a message typed into another's turn goes with it (AN-327)
- Automatic approval: the user's message only for requests of the turn it began (AN-327)
- Tests: a long command line of the asking program is read whole (AN-328)
- Automatic approval's rules go by reads and writes, in one session (AN-325)
- Automatic approval is shown whole commands, and long requests (AN-328)
- The audit log says why an SSH or vault request was left to the user (AN-323)
- Automatic approval: the user's last message, only of the work they began (AN-327)
- Automatic approval: only the user's last message goes with the request (AN-327)
- Automatic approval: the model is shown what a request is for (AN-327)
- Windows self-update: a new binary that can't be deleted is no longer in the way of every later install (AN-324)
- Claude Code: a refusal's own status first, and Anthropic's host with a dot (AN-315)
- Claude Code: a refused Claude subscription is said as what it is (AN-315)
- clicompat: each CLI has a time limit of its own for its download (AN-322)
