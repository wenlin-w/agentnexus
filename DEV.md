# v0.7.0-dev71

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev71
- ui-test head-null: the screenshot is of the session head itself
- No "null" shown in an MCP confirmation without a caller, 模型别名 without built-in names, 错误规则 without actions (AN-210)
- ui-test: run head-null with the others (AN-210)
- ui-test: no stray null/undefined on the head and pages (head-null); sidebar-mode chooses every item of 排序和分组 (AN-210)
- The session's title bar no longer shows "null" beside its status when no restart flag is up (AN-210)
- The auto-hidden sidebar stays open while a menu of it is used (AN-201)
