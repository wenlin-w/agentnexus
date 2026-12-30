# v0.7.0-dev90

这是开发版（development build），这里只有发布用的文件；源码随候选版和稳定版公开。

A development build: this branch holds only what is published; the source comes with the release candidates and releases.

- v0.7.0-dev90
- Test: a background task's first line is waited for
- Test: a takeover's files, whatever the test itself was started with
- Tests: what AN-349, AN-351, AN-353 and AN-355 do together
- No session is taken for the broken one while none can be written (AN-349, 鲁班's review)
- One broken session holds up its machine's others for less (AN-349)
- An event is tried again until its time is over, not half of it (AN-349)
- What an event sets is set once (AN-349, 鲁班's review)
- fallbackModel stays the user's (AN-348)
- Test: OIDC settings aren't saved without their secret (AN-354)
- Broken OIDC settings aren't taken for none (AN-354, 墨子's review)
- Room below the first limit is counted, not guessed from one descriptor (AN-353)
- Nor is a password taken where it can't be read whether one may be (AN-354, 墨子's review)
- Files handed over in a takeover aren't passed on to later processes (AN-355)
- Nothing of an event is begun where its session can't be written (AN-349, 鲁班's review)
- Choosing the same model or account leaves how the API is chosen as it is (AN-351, 墨子's review)
- A setting that isn't stored is answered 500, the reason in the log (AN-351, 张衡's review)
- Nor does the model a machine's settings start with, on an account (AN-348, 墨子's review)
- What an event sets is kept, too, and one is tried once more before it is given up (AN-349, 墨子's review)
- Tests: what one leaves running doesn't race with the next (AN-351)
- Settings that belong together are stored all or none (AN-351, 墨子's review)
- A machine's own names for models don't count on an account (AN-348)
- What can't be checked just now isn't refused (AN-354)
- An exec that fails leaves nexus-agent its limit on open files (AN-353)
- A machine whose owner can't be read as it connects comes back later, too (AN-349, 墨子's review)
- Messages wait for settings a machine may not have got; a setting changed as a process starts isn't lost (AN-351)
- More that waits is kept while its session can't be read (AN-349)
- An event is acknowledged once it is taken in (AN-349)
- A machine that can't be read as it connects is told to come back later (AN-349)
