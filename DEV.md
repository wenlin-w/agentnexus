# v0.7.0-dev77

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev77
- Test: wait for every flag the agent is to be told of, not a second (CI 693)
- app.js: the trust notice's text is confirmed
- Received git directories: ".." only at the start of a gitdir path
- Received git directories: a commondir only as git writes it
- Received git directories: commondir and gitdir read as git reads them
- Received git directories: plain folders stay; .git looked at by its path
- Received git directories: a cherry-pick under way kept aside too; folded names
- Git settings: the reviews' cases, and tests on every system
- Changes page: say that submodules are looked at by their commit; guide
- Ask to take a session only from someone trusted, before it is taken
- A directory from another user keeps only basic git settings
- Changes page: git runs with the repository's own program settings off
- Test where files are unpacked with a junction on the way (AN-257)
- Check where a session's files are unpacked, the new folders too (AN-257)
- USER-GUIDE: dev77's deletion guard, deleting and restoring with a gone directory
- Look at a folder's way from the top down, more errors of a cut-off share (AN-252)
- Delete nothing when a folder can't be identified, know ~/ (AN-252)
- A drive that is away doesn't stop every folder's deletion (AN-252)
- Delete nothing when a folder that must stay can't be looked at (AN-252)
- Keep the folders that must stay when a junction leads to them (AN-251)
- ResolveGone: say what else uses it now
- Refuse a gone directory below a junction (AN-247)
- Take over a CLI whose working directory was deleted under it (AN-249)
- Archive an old CLI's record when the working directory is gone (AN-248)
- No record of a gone directory: say it can be deleted from the page only (AN-247)
- Test deleting a gone directory's record of which only the folder is left (AN-247)
- Delete a session's local record when its working directory is gone (AN-247)
- Mark a session started for a message before its process is started
- A session started for a message takes no other before its turn began
- dev77 merge: a DSH process without the mode set keeps saying so across a takeover called off and the next one (AN-238 with AN-241/AN-242)
- AN-238: every session the hello names is held; only the flags told before the agent is registered are capped (鲁班's review)
- AN-238: a new process's start clears permissionUnset at once, not its first session.info (鲁班's review)
- OpenCode's subagent launched again never shows in its earlier run's card (AN-245)
- AN-243 review: once renamed, only a new agent.log is opened again — the file in use (agent.log.1) is neither removed nor renamed; the rename replaces the old .1 itself (毕昇's review)
- agent: agent.log (Windows) is opened letting it be renamed, and a move that fails is tried again a minute later, not at every line (AN-243)
- AN-241 review: the earlier journal unreadable, none of this release's is made yet; a turn's beginning and Kimi's tail's end are not frozen half said (鲁班's review)
- AN-241 review: the move aside failing by rename or write is tested; comments on what a failed rewrite and a retired Stop do
- acp: Adopt sets Kimi's compaction tail timer under s.mu, and watches the turn taken over by its number (AN-242, 鲁班's review)
- AN-241 review: no freeze while a turn's end is being said; undelivered events kept when the move aside fails
- agent: the outbox journal is outbox2.jsonl; the earlier one's pending events are taken over once (AN-241)
- agent: what a session frozen for a takeover says waits; once handed over, nothing more is said or journaled, nor any CLI stopped (AN-241)
- acp: a takeover hands over ZCode's message id, the CLI's own turn's id, whether ZCode says its turns, and Kimi's compaction tail (AN-242)
