# v0.7.0-dev67

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev67
- clicompat: bump ZCode to 0.119.0+4.2.1
- followLinks: a link rooted without a drive (Windows \dir) starts at the drive's root (AN-175 review)
- nexus-agent's directory: a link behind another link on the way there is protected too (AN-175 review)
- Relay debug log: no credential through HTTP/2's :path, an echo or another writing of it (AN-163 review)
- 配置目录不接受网页写入：按位置判断，含链接
- Deleting a session: the pages are told before its machine is asked to clean up (AN-172)
- 配置目录不接受网页写入
- Status watcher: settledBy reads the report count under the lock
- AN-174: ignore only surely-documentation paths (codexprompt/*.md is built in)
- AN-174: CI skips Markdown-only commits (docs/embed.go is code)
- AN-174: parallel clicompat and race, per-CLI reuse of clicompat passes, lighter CI
- Relay debug log: a daemon without a relay (tests); old files go at the first tick
- Status watcher: clear a settle's due and count a report under the lock
- nexus-agent config debugRelay=true: log the headers of each model request on this machine for a day (AN-163)
- Deleting a session from the web also deletes its request snapshots (AN-172)
- Tests: wait for the condition, not a fixed time (three CI flakes)
- Automatic compaction: Claude Code's billing header no longer has every one refused (AN-173)
