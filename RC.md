# v0.6.0-rc49

这是预发布版本（release candidate），这里只有发布用的文件；源码随正式版公开。

A release candidate: this branch holds only what is published; the source comes with the release.

- Test the vault on Windows: nexus-agent secret through the session pipe
- Vault: secrets a session uses without seeing them
- SSH agent: never ask itself; Git Bash socket only with Git's ssh
- SSH agent on Windows: a named pipe and a Git Bash socket
- SSH keys kept by the server, signed for sessions on approval
- Revoking removes the service only when asked by the service itself
