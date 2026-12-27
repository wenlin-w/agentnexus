# v0.7.0-dev76

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev76
- dev76 texts: the restart hint, DSH's permission in the guide, CLI versions
- Messages held for a restart are handed over in a turn of their own
- clicompat: the stop step's result is looked at again
- AN-238: the hello names the processes without the mode set, taken before the agent is registered (张衡's review)
- AN-238: the fake DSH of TestLocalACPStart says the mode set, as the plugin does
- clicompat: DSH's refused subagent, its own step (dshsubfail-dsh)
- AN-238: a subagent whose sandbox can't be set isn't created; a mode a taken-over process doesn't run is waited for (鲁班's review)
- A subagent launched as the reader of the one before stops is shown (AN-245)
- clicompat: AN-238's steps, each CLI's own
- AN-238: real-CLI tests of a permission mode changed
- AN-238: a DSH session runs with the permission mode set, resumed too
- A permission mode set before the upgrade waits for its restart too (AN-244)
- acp: a turn of the CLI's own taken over is watched for quiet when the log can't be read (AN-242)
- clicompat: a skipped step says why (go test -v has it before the SKIP line)
- clicompat: a step whose test was skipped says so, a failure always says why; --auto runs the cross-CLI steps alone
- clicompat: a setting then a message, asked after skip-all is left, and Codex's writable directories, each CLI's own step
- Tests with the real CLIs, a setting then a message: the stub answers the latest message, not one of the history
- ACP: a turn of the CLI's own taken over isn't over at the first look
- Codex: the sandbox's writable directories are those in effect, given with the thread (AN-239, 鲁班's review)
- Codex on Windows: config.toml's directories right without the Python one too; TMPDIR (AN-239, 墨子's review)
- Codex on Windows: commands run in the sandbox whatever the case of AgentNexus's folder (AN-239)
- AN-229: the DSH skip names AN-238
- AN-229: held messages after 鲁班's second review
- Windows chain test: the busy case reads the log once every run has gone (AN-234, 鲁班's review)
- Windows waiter: a comment says what happens to a handle turned down now (AN-234, 鲁班's review)
- Windows chain test: busy runs, run by hand (no job around them), end with the last one, with its code, none left (AN-234, 张衡's review)
- Tests: TestKimiTaskNeverStarted has its log from the start (AN-231)
- AN-229: held messages after 张衡's review
- AN-229: held messages after 鲁班's review
- Windows waiter: an intermediate ends with its successor; an asker that gave up leaves nothing reading the answers (AN-234, 张衡's review)
- AN-229: the real-CLI tightening test covers Antigravity leaving skip-all
- Windows takeover: a state not taken keeps the CLI's job till the CLI ends; the waiter waits only for what it takes; the chain test covers handles of a run that is gone (AN-234, 鲁班's review)
- AN-229: a held message leaves the session's status as it is
- Workspace root: cleaned only when it has a volume (C:/…); an MSYS2 or Cygwin git's /c/… stays as git -C takes it (AN-237, 张衡's review)
- e2e vault test: the creds file's path quoted in the sh command (a Windows path's \ stayed out) (AN-231)
- Windows: the relay's kept requests are ordered by a counter, not the clock; the git panel's root in the machine's own spelling (AN-237)
- Tests on Windows: only the checks of links are left out, only a file in use is let go, and the vault test runs with Git's sh (AN-231)
- Windows takeover: a run that hands its successor to the waiter exits only once its state is written (AN-234)
- e2e on Windows: list_machines' path as JSON has it; the vault test needs a sh (AN-231)
- AN-229: Antigravity leaving skip-all restarts, its messages held
- AN-229: hold a message until the restart that applies a changed setting
- Windows waiter: this program under another name counts too; a handle that can't be made isn't tried for 30 s (AN-234)
- Tests: on Windows, no symlink privilege, no mode bits and open files are not failures (AN-231)
- Translation: nothing of it runs on after its answer ended (AN-236)
- clicompat: the tests' temporary files in memory by default: 6 to 8 minutes instead of 24
- Windows test: a chain of takeovers under a supervisor like the service (AN-234)
- Windows: one waiter instead of a nexus-agent per takeover (AN-234)
