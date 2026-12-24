# v0.7.0-dev63

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev63
- AN-160: web pictures in replies come only from the admin's trusted sites
- clicompat: bump Claude Code to 2.1.358, Antigravity CLI to 1.6.4 and Kimi to 2.11.0
- Main page policy: leave the sandbox of /preview/ in place (AN-160, AN-153)
- AN-153 review: ES modules load, and no other file slips in while reading
- AN-153 review: a link without the login gives no page, and holds
- AN-159 review: what a stop ends stays ended
- Say which messages a stop left undone (AN-159)
- Archived session test: the stopped process's exit is reported (AN-159)
- AN-157 review: a held message is over when its turn ends or it fails
- AN-160: web pictures in replies show only when their address looks safe
- AN-158 review: a picture made again shows anew, SVGs can't run as this site
- AN-157 review: keep held messages over a restart, spare CLI schedules
- Open an HTML file of a reply as a page in a new tab, by a personal link (AN-153)
- WIP AN-159 (paused for the AN-157 review fixes)
- AN-157 review: failing tests for held messages, scheduled jobs and archiving
- AN-158: pictures in replies show the picture
- Stop idle sessions' old processes after an upgrade (AN-157)
- Session head: buttons in the order 搜索、设置、更多、关闭 (AN-155)
- AN-154: markdown links to files render as path links
