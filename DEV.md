# v0.7.0-dev88

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev88
- Settings to give again: ask the machine before a session is taken to have ended (AN-338)
- Test a message where its session can't be started: its status, a stop, sending again
- A status is taken back also when the connection's context is over (AN-339, 墨子's review)
- Test hook of a connection's sends: set while others send (AN-339)
- A session's status is set before what it is for is sent (AN-339)
- The letter-case test of the delete guard runs by itself
- Test the files panel's guard on a volume that ignores letter case
- A restart at once waits for the account, its messages held (AN-338)
- Settings wait while an account can't be read (AN-338)
- A session stopped as its machine is back isn't taken to have ended by an old exit (AN-337)
- Start no session's CLI without its account (AN-338)
