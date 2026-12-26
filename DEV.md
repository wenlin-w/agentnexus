# v0.7.0-dev73

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev73
- gofmt: align two comments in the lost-history clicompat test
- Tests: wait for the relay's background saves before removing their directory
- OpenCode: settings put into a session's outer directory stay read (AN-211)
- OpenCode: its own npm install doesn't block a new session (AN-211)
- DSH: a fork's copy ends at its own marker (AN-191)
- DSH: what a subagent says, thinks and runs is shown in its launch's card (AN-191)
- agy: say what an ask not told whose costs once a launch's id was used again (AN-191)
- agy: an ask not told whose, and a call that outlasts its turn (AN-191)
- OpenCode's subagents: one resumed twice between two reads, run after run in its cards; one sent to the background from the foreground read on (AN-191)
- OpenCode's subagents: a resumed one's earlier run read to its end first; a refused launch doesn't hide the next of its id; background ones until OpenCode says they ended (AN-191)
- agy: no launch's card is lost while the reader runs (AN-191)
- agy: what a subagent says, thinks and runs is shown in its launch's card (AN-191)
- OpenCode's subagents, from its database, in their launches' cards (AN-191, batch 2)
- endTools: what a card was told is read when the calls are forgotten, not before showing the unshown (AN-191)
- ZCode: the result claim of a card shown by the subagent's own id goes with the card, not across turns (AN-191)
- ZCode: the passed-on id of a card shown by the subagent's own id stays claimed, also after the turn's end forgot both (AN-191)
- ZCode: a card shown by the subagent's own id ends once, from its records or by ZCode; its other id still finds it (AN-191)
- AN-208: a store's small-file tries are its own, not a global a test sets
- AN-191 review (Luban, round 3): a resumed Kimi subagent's call asked about first is one card; card ids never given twice; a launch ended by a stop isn't waited for forever
- AN-208: a fetch called off doesn't replace the copy the next one put in place (墨子's review)
- AN-208: Codex's first source is tried once, the second is the retry; the retry notice's wording
- AN-208: a small file's try that never ends fails the test, not hangs it
- AN-208: CLI downloads hold up on a bad network
- Lost history: earlier reasoning left out of a new turn is no loss (AN-205, review)
- gofmt (AN-205)
- Relay: notice an upstream that lost a continuation's history (AN-205)
- AN-191 review (Luban), ZCode: the main agent's call never taken for a subagent's; claims across a takeover and a stop; paging moves on; waits from the launch's end; Kimi's runs
- AN-191: taken over from an older agent, a subagent's run is read on from its record's end (no boundary of the takeover's moment: a line of that millisecond was lost)
- AN-191 review (Luban): a subagent's call by its subagent; nothing of another run or process; the reader's place whole across a takeover; safe paths
- ZCode's subagents, from its database, in their launches' cards; the readers' common part apart (AN-191, step 2)
- AN-191 test: Kimi's records in a directory with spaces and CJK, read as written, removable while the reader works
- AN-191 ui-test: the shot opens the fold and the card, of the log alone
- AN-191 ui-test: SHOTS takes the card
- AN-191 tests: taken over with the reader's place; the page shows a subagent's words and the line saying the rest isn't, in its card
- Kimi's subagents: what each says, thinks and does, from Kimi's records, in its launch's card (AN-191, step 1)
- acpstate.Tail: ReadMax, about max bytes a time, and Pos/SetPos (AN-191, step 0)
