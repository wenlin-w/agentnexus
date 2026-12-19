# v0.7.0-dev51

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev51
- AN-112 fixes: raise the translated WS read limit, remember WS-served replies for thread continue
- Translated Responses requests use the upstream's Responses WebSocket when it takes one (AN-112)
- AN-111: rebuild Claude Code's 「thread continue」 requests for translated accounts
- Usage: read Moonshot/Kimi's top-level cached_tokens too (AN-113)
- Admin: configure model domains and report usage
- Relay: retry a translated request when the gateway can't read the body (AN-109)
- Sidebar search: a button opening the shared floating search panel (AN-108)
- Default sort: four tiers — needs you, idle, running, offline (AN-107)
- AN-103: 自动审批 can remember an allow for a while
- Card view: fold child sessions at the bottom, 关注子会话卡片 checkbox (AN-106)
- Card view: 需要你处理 cards stay on top in every sort and group (AN-105)
- Admin user view: 运行中 includes background-only sessions (AN-104)
- Hide the duplicate API error of a failed Claude turn (AN-102)
