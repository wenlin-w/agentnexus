# v0.7.0-dev33

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev33
- AN-038: a passing npm CLI carries its package-lock from the warm cache
- Overlay mode follows the account's prefs (overlayMode)
- Card view: 44px phone touch targets, and a skip link to the sessions (dev33 a11y follow-ups)
- AN-033 card: a failed turn is flagged until a turn goes through
- AN-033: a stop clears the last-turn error too, and one transaction
- Prefs: the overlay's centre/full mode joins the account preferences
- Sessions: count the messages typed into a busy session
- Card view: a second marker for messages typed into a busy session
- AN-033: a session remembers the turn that failed upstream
- Composer: Up/Down recall what was sent in this session
