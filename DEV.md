# v0.7.0-dev58

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev58
- clicompat: bump zcode to 0.118.4+4.2.1
- Translated WebSocket: an error frame before any output falls back to HTTP (AN-145)
- Translated relay: an upstream error with no code is a 502, not a 200 (AN-144)
- ui-test README: add the panels-per-card.js entry (AN-140)
- srv-save ui-test: 主服务's 保存 now also PUTs /v1/settings/relay
- AN-140: files panel and terminal follow the card; address box when files-anywhere
- AN-139 review: the progress dialog stops and notifies when closed from outside
- AN-138 review: serialize relay settings push with agent registration; fix countTokens note in RELAY.md
- Card preview: the tail of the log, cut to 15 lines (AN-142)
- Appearance: a sidebar setting (always shown / auto-hide) (AN-141)
- Generic progress dialog for long operations; rewind reports its steps (AN-139)
- Snapshot limit: 128 MiB default, admin setting; rebuild thread continue at any size (AN-138)
- AN-137 review: stop the WebSocket reader at a nonsense frame length
- Relay WebSocket tap: stream messages over 32 MiB instead of breaking (AN-137)
