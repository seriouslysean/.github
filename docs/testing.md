# Testing

How tests in these repos are written. **No low-value tests, for any reason.** A test exists to stop a specific bug we know of: one that was reported, or one you met while building or reviewing the change. If you can't name the bug, add no test.

## What to test

1. A new function, type, option or page is no reason for a test. Show that it works by using it the way its users do, failures included, and say in the pull request what you saw. That demonstration need not become a test.
2. Name the bug first, and see the test fail on it. If an existing test already fails on it, name that one and add none; if one nearly does, extend it. A fix gets one or two such tests where the bug lives, not one per layer. One behavior per test. The pull request lists each new test with the bug it fails on.

## How many

3. A bug that shows for several inputs gets one table-driven test, one row each (`t.Run` over a table, `pytest.mark.parametrize`, `test.each`, Swift Testing `arguments:`). A row needs its own partition, and a bug at a boundary gets the pair on its two sides. A test that fails on the same change as an existing one is a duplicate: don't add it. When you touch a behavior, clean up its existing tests in the same change, not later.
4. Never add a test only to raise a coverage number. Coverage says a line ran, not that its result was checked. If a coverage gate asks for such a test, change the gate, not the tests, and say so in the pull request.

## How a test checks

5. Call the code the way its users do and assert what they see: return value, output, exit code, file written, message sent. Not which internal calls were made. Ask which wrong version would still pass, and fix a weak check where it is. Junk, by name: an expected value the code under test worked out itself, a fake that supplies the answer, a check of how the code works instead of what it does, a second proof of the same thing, an opening in the code that only a test uses.
6. Use real code. Fake only what a test can't run: network, clock, model, external commands and services. A fake may return what the real one would, errors included; it must not supply the behavior the test asserts. Check a fake's calls only when the outcome can't be checked, or the count or order is the behavior (a cache that saves a request).
7. Match exact text only when the text is a contract: another program parses it, or the text is the product (a help page, a prompt, a message a person receives). Otherwise check the level, exit code or field that matters.

## Speed

8. Keep a test in one process, with no network and no sleep. Start a child process or a local server only when that boundary is what's tested: a CLI's exit code and output, a hook's input and output.
9. No sleep unless elapsed time is the behavior. Fake the clock instead (rule 6).
10. A test touches only what it declares: its own temp directory and `HOME`, and fakes for host tools it doesn't test. No fixed path, port or global shared between files, so test files run in parallel.
11. A test file finishes within 60 seconds. A file that starts child processes or a local server (rule 8) has 300. Setup that takes seconds runs once per file (`beforeAll`, `setUpClass`, `sync.Once`), and each test gets its own copy.

## Running them

12. While you work, run only the tests that cover what you changed. Leave the full check to the push, which runs it once; don't start it by hand first. Where no hook runs it at the push, run it once by hand before.
13. Run the quickest check that can prove you wrong first, and stop a run once its answer is certain. When you compare models or settings, write down before the run what will end it early. Stopping because a winner looks clear gives a biased result. How a check itself stops early is in [Commands](repo-standards.md#commands).

## Checking movement by eye

A screenshot, or a film at its real speed, can hide a fault that lasts only a few frames. Looking doesn't replace the test that a fix gets under rule 2.

14. When a change affects how something moves, or how it looks while it moves, look at the single frames of each affected movement. Movement that starts by itself counts too. A change to static text or terminal output needs no sheet.
    - Do one action in the real app, from a fresh start, with the clock and the random numbers fixed where the app lets you.
    - Put the frames side by side on one sheet: first the whole screen, then an enlarged close-up that follows what moves.
    - Take 16 to 24 frames, spread over the whole movement. Take every frame when it lasts a quarter of a second or less, or has fewer than 16.
    - Spread frames can miss a fault that lasts one frame. So also take every frame around the moment when something appears, goes, is swapped, or passes in front of or behind something else.
    - Of a movement that repeats, take one full round and the start of the next.
15. Ask of each frame: is every part joined to its neighbor, whole, and behind and in front of the right things? Is anything there twice, or in one frame only? After a fix, repeat the action and look at the new sheet. If the movement also runs backward, look at that too.
16. Every test build of a game records touches on the device, so that what a person did can be played again. Tell players before it records. The recording stays on the device until its owner shares it. Replay it from the start, with the touches in order and the time between them, and make a sheet for every touch. Never put the recorder in a store build.

## Removing a test

A test that breaks these rules can go when another test still fails on the same regression; name that test in the pull request. Show that the named test fails, with a manual mutation check: break the behavior in the source, see the test fail, and restore the source. Reading the tests is not enough. A test that guards no bug you can name can go too: say in the pull request what you looked for. Loosening an assertion needs the same check. Text the repository's docs promise, or that a caller or an agent acts on, is a contract (rule 7): don't remove or loosen its test. A failing test is a bug report, never a removal candidate.

## Sources

| Rule | Source |
| --- | --- |
| Opening, 1 | Decided 2026-11-25 and 2026-12-23: no low-value tests, only a specific, known bug. OpenClaw [openclaw-testing skill](https://github.com/openclaw/openclaw/blob/b4d0b443d0f/.agents/skills/openclaw-testing/SKILL.md#what-to-keep): "A new function or type guarantee alone needs no runtime test", "A demonstration need not become a permanent test" |
| 2 | Google Testing Blog, [Test Behaviors, Not Methods](https://testing.googleblog.com/2014/04/testing-on-toilet-test-behaviors-not.html) (2014); OpenClaw [test-audit skill](https://github.com/openclaw/openclaw/blob/70bfdc2b58/.agents/skills/test-audit/SKILL.md): "One owner regression covers bug; never replay at every crossed layer"; Fowler, [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html): delete a higher-level test a lower one covers |
| 3 | Go wiki [TableDrivenTests](https://go.dev/wiki/TableDrivenTests); ISTQB [CTFL syllabus v4.0.1](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf), §4.2: one value per equivalence partition, plus boundaries; pytest [parametrize](https://docs.pytest.org/en/stable/how-to/parametrize.html); Vitest [`test.each`](https://vitest.dev/api/#test-each); Swift Testing [parameterized testing](https://developer.apple.com/documentation/testing/parameterizedtesting) |
| 4 | *Software Engineering at Google*, [ch. 11](https://abseil.io/resources/swe-book/html/ch11.html): coverage "only measures that a line was invoked, not what happened as a result" |
| 5 | OpenClaw test-audit skill at [b4d0b443d0f](https://github.com/openclaw/openclaw/blob/b4d0b443d0f/.agents/skills/test-audit/SKILL.md), "Junk patterns"; *Software Engineering at Google* (O'Reilly, 2020), [ch. 12](https://abseil.io/resources/swe-book/html/ch12.html): "Test via Public APIs", "Test State, Not Interactions"; OpenClaw [writing-tests.md](https://github.com/openclaw/openclaw/blob/d70a0b7939/docs/help/testing/writing-tests.md); Google Testing Blog, [Change-Detector Tests Considered Harmful](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html) (2015) |
| 6 | *Software Engineering at Google*, [ch. 13](https://abseil.io/resources/swe-book/html/ch13.html): real implementations first; stubs may simulate errors; interaction testing only when state can't be checked or call count or order matters |
| 7 | Go wiki [TestComments](https://go.dev/wiki/TestComments), "Test Error Semantics" |
| 8, 9 | Google Testing Blog, [Test Sizes](https://testing.googleblog.com/2010/12/test-sizes.html) (2010): small tests have no network or sleep, medium tests may use localhost; *Software Engineering at Google*, ch. 11: small tests run in one process, medium tests may start child processes |
| 10 | Bazel [Test encyclopedia](https://bazel.build/reference/test-encyclopedia): tests are hermetic and "must not assume that any constant path is available for their exclusive use". The temp `HOME` and host-tool fakes are how these repos apply it |
| 11 | Test Sizes: 60 seconds for a small test, 300 for a medium one; Bazel Test encyclopedia: a small target's timeout is 60 seconds. These repos apply the two sizes per file: on the largest suite measured, every file fits, and the only files over 60 seconds (65 to 126) start a daemon or a command per test. Shared setup: one image test file went from 56 to 21 seconds of processor time when its pictures were drawn once (occasional-wotd, 2026-12-23) |
| 12 | Decided 2026-12-23. That day about 270 full checks were started by hand, and each push then ran the same check again |
| 13 | Decided 2026-12-23. Stopping rules: Evan Miller, [How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) |
| 14, 15 | Decided 2026-12-31. The frame counts come from checks of two apps that day. Playwright's [trace viewer](https://playwright.dev/docs/trace-viewer#screenshots) shows an action as a film strip with an enlarged frame, and Chrome's [performance panel](https://developer.chrome.com/docs/devtools/performance/reference#screenshots) can take a picture of every frame |
| 16 | Decided 2026-12-31, for every game |
| Removing | Thoughtworks Technology Radar, [Mutation testing](https://www.thoughtworks.com/radar/techniques/mutation-testing), done by hand. Requiring it for every loosening, and for every removal that leans on another test, is these repos' choice: in 7 of 9 pull requests that trimmed tests under these rules, a reviewer's mutation found a removal or loosening that reading had passed |
