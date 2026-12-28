# v0.7.0-dev82

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev82
- Debug log: more model providers' keys are no request id (AN-311, 鲁班's review)
- Install scripts: names before a full-width character are in braces (AN-312)
- Windows: a session's SSH agent takes several clients at once and keeps track of its pipe instances; a listener made of a copy is tried again (AN-303)
- Debug log: a key's beginning right after a letter or a _, and a JWT, are no request id (AN-311, 张衡's review)
- Debug log: an upstream's request id is kept; the admin's User-Agent changes are recorded (AN-311)
- Claude Code's "Not logged in" on an API account is said as a refused key (AN-308)
- DSH's compaction: a question given up is taken away again if written again, and one that began and was never heard of is not called undone (AN-304, 张衡's review)
- DSH's compaction: a question asked meanwhile is the one answered, the one before neither overwrites its answer nor takes it away (AN-304)
- DSH's compaction: an answer or a question that can't take its file's place is tried again for a moment, and one that can't be written is told at once (AN-304)
