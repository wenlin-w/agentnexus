# v0.7.0-dev46

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev46
- Fold: a nested sub-agent thinking does not let a top-level thinking join a tools-only fold (AN-094)
- Fold consecutive tools too; a thinking still starts a new fold after tools (AN-094)
- Card sort 最近更新: needs-you sessions always first, running sorted by busySince (AN-093)
- Rewind before a Claude compaction: trim the transcript instead of --resume-session-at
