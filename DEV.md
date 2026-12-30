# v0.7.0-dev89

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev89
- clicompat: bump DSH to 0.4.0-rc.2
- A machine that can't be read as it connects is told to come back later (AN-349)
- Claude Code's [1m] mark stays with a name chosen from its list (AN-348)
- Page: a failed turn's error that is right above its end isn't shown twice (AN-330)
- A session's models are chosen by the names its account knows (AN-348)
- Relay stream tests: one way of closing the listener (AN-330's)
- Relay tests: close the listeners and connections they open (the run was near 1024 files)
- Test of held messages at start leaves nothing that looks again (AN-347, 墨子's review)
- Test of held messages at start changes no variable others read (AN-347, 墨子's review)
- Messages held go to a process yet to start whatever they were held for; what a machine may not have got is read again behind its settings (AN-347, 张衡's review)
- A message held as it can't be read whether it is to be goes once it can, also to a process yet to start (AN-347, 墨子's review)
- Which messages a machine may not have got is read again where it couldn't be as it connects (AN-347, 毕昇's probe)
- Tests of the relay's streams close its listener (AN-330)
- An answer lost with a connection waits for its session to be readable, too (AN-347, 毕昇)
- A message whose session can't be read just now is held until it can (AN-347)
- Test a machine back with settings and messages to give, and a stop over as its session can't be read
- OpenCode, ZCode: a reply is passed on by whole lines, and its last event is ended (AN-330, 鲁班's review)
- Files: a new directory isn't looked for behind a link that can't be read (AN-270, 墨子's review)
- Test of paths as written: .. doesn't leave a share on Windows (AN-345)
- Files: a link to the upper part of a share an allowed directory is on is followed; sessions' directories are looked at within a limit (AN-270, 张衡's review)
- Dialog titles: what is said beside a long one goes under it, not into a column (AN-346)
- Files: a directory that doesn't answer lets no session's directory be deleted (AN-345, 张衡's review)
- Files: a link that leads outside the allowed directories is shown as a link, followed when the user opens it (AN-270)
- OpenCode: the relay's word on a reply that broke off is shown as it is (AN-330)
- A reply that broke off in good order is told: OpenCode, ZCode, Antigravity (AN-330)
- Files: a path outside the allowed directories as written is refused before it is looked at (AN-345)
- A session that can't be read just now isn't taken for a deleted one (AN-344)
- Relay: a check of a stream that panics harms neither the reply nor nexus-agent (AN-330, 张衡's review)
- A message goes out as sent also when that can't be noted (AN-341, 张衡's review)
- Test choices in a row with a machine that says it is at rest (AN-342)
- Settings given again as a machine is back: no restart in a turn (AN-342)
- Relay: whether a stream passed on came whole is told as for a translated one (AN-330)
- A lost message whose session can't be started isn't sent again later by itself (AN-341)
