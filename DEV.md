# v0.7.0-dev74

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev74
- clicompat: bump DSH to 0.3.0-rc.5
- Tests: a move that fails part way fails as root too; read-only cases skip where nothing is read-only
- Compatibility test: ZCode's memory statistics are looked through (AN-216)
- Compatibility test: Codex's automatic compaction isn't asked for Kimi's state directory (AN-216)
- acpconfig: OpenCode's plugins folder no longer goes to another user; the test follows (AN-219)
- Test: OpenCode's plugins folder goes to no other user (AN-219)
- Tests: OpenCode's plugins folder doesn't go to another user (AN-219)
- ZCode's kept outputs of commands go to another user; a long output is tested (AN-216, review)
- acpstate: ZCode's list of installed plugins goes without their packages; tried with the real ZCode (AN-219, review)
- Handed to another user, folders named like logs, caches or plugins stay, but in a skills folder; one's own moves leave the CLIs' logs found in their code (AN-219, review)
- known.txt: nexus-agent's own mark that the git hint was given (AN-213, AN-216)
- The hint asks for the helper store to the letter, as its command does (AN-213)
- A git helper that is only a space no longer ends nexus-agent; the hint can't at all (AN-213, review)
- The command for git's saved passwords is shown as a block with a copy button (AN-213)
- A session whose git can't find the user's saved passwords says how to settle it (AN-213)
- What the CLIs keep is looked through before sessions run a release (AN-216)
- A session's own folders named logs, debug, plugins… go with it; only the CLIs' own logs and caches stay (AN-219)
- Clearing OpenCode's logins: every column of an unknown table, and little memory (AN-216, review)
- Handed to another user: ZCode's key for its logins stays too (AN-214, review)
- A session handed to another user: OpenCode's database goes without its logins (AN-216)
- Giving a session to another user: the reminder names keys in files and in the conversation (AN-216)
- A move within one machine that renames the directory points Codex's record at the new one (AN-218)
- SSH: deleting a rule forgets its confirmation in one transaction; a start forgets the confirmations of accounts cut off meanwhile (AN-217, review)
- A session whose state holds read-only folders moves every way, and its folders keep their modes (AN-220)
- A session that can't have the user's .git-credentials says so in the log (AN-213)
- Relocate succeeds once the new copy is in place; 彻底删除 takes what a move left beside; a half-done relocation is put back before a CLI starts (AN-215, 鲁班's review)
- Handed to another user: shared settings go, what stays is seen (AN-214, review)
- AN-215 tests: on macOS and Windows too; a record another process holds open while it is swapped in
- SSH: a host the user confirmed stays known to auto-approve after its rule expires; SSH and vault cards say why auto-approve left them to the user (AN-217)
- Relocate puts back a state directory left only in its .old, and never removes an .old (AN-215)
- Tests: a restart flag test waits for its goroutine (a race with the next test)
- An unpack within one machine that finds something not a file where a record goes fails and leaves it (AN-215)
- e2e: a failed move within one machine keeps Claude Code's checkpoints and todos; the session goes on, then moves (AN-215)
- A move within one machine that fails while unpacking keeps the session's records (AN-215)
- Handed to another user: only the CLI's own files go (AN-214, review)
- A session handed to another user goes without its logins (AN-214)
- ZCode: its hint still ends the turn before's words; a messageId not a string loses nothing (AN-212, review)
- ZCode: a held prompt's next turn's words are a message of their own; its 正在思考… hint isn't shown (AN-212)
- Tests: leave no agentnexus-test-* directories, git identity on Windows
- clicompat: carry moves an older script's records too; groups' results not understood fail that CLI, not the run (AN-174, review)
- Remove a Python cache file committed by mistake (AN-174)
- clicompat: rewind/copy/give/move one ACP CLI per process, serial and parallel; each job's memory peak printed (AN-174)
- clicompat records: the last 20 of each CLI and of the cross-CLI steps, written under a lock; an older script finds none (AN-174)
- clicompat: the full run in parallel by default; CLICOMPAT_SERIAL=1 for the old serial one (AN-174)
- clicompat: ZCode's test in three groups side by side in the parallel run; each part by its subtest's name, all of them checked to have run (AN-174)
- clicompat: the stub takes a moment over ZCode's compaction, as a model does: no 30 s grace each time (AN-174)
