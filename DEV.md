# v0.7.0-dev34

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev34
- Phone: keep the 中断 button visible (disabled while idle) like desktop (AN-046)
- Overlay grip drags by delta; cache expiry updates the description; Esc closes a menu (R2, Y1, Y2)
- CLI versions: DSH 0.3.0-rc.3 (clicompat-bump)
- Composer: Esc with the / popup open closes only the popup (AN-044)
- UI tests: composer history non-empty draft + slash popup arrow priority (headless Chrome)
- Card usage line and session costTotal in the session JSON (AN-041)
- Card view: 16:9 cards sized by the sheet, density pref, sidebar collapse, sheet-relative overlay, unread on cards (AN-040)
- AN-037: split clicompat per CLI, with a results dir and an explicit bump step
- AN-038: a passing npm CLI carries its package-lock from the warm cache
- Composer: 44x44 phone touch targets for chips and attachment/mic/send (AN-039)
- API accounts: a local ACP CLI falls back to the user's Claude default
- Kimi: log which shell a session will use, and who found it
