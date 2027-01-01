# v0.7.0-dev97

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev97
- Prompt cache hit rate drop: a push when a session's hit rate falls (AN-384)
- Agent outbox: requeue keeps an urgent message already queued ahead of the resent events (AN-380)
- AN-381: the final hint wording and the USER-GUIDE note
- AN-381: the file menu says where to turn on 「本机」 when it is not set
- AN-382: the card preview styles the user's lines instead of prefixing 「你：」
- Agent outbox: a full queue sheds an event, not a message the server waits for (AN-380)
- Agent outbox: no journal rewrite on every ack while a backlog is pending, and send what the server waits for ahead of resent events (AN-380)
