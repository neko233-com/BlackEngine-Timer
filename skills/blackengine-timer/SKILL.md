---
name: blackengine-timer
description: Use for BlackEngine deterministic integer-ms timers, pauses and events.
---

# BlackEngine-Timer

Read `src/Lib.wang` for actual signatures and `src/Resources.wang` for JSON manifest/config validation. Inspect `tests/Timer.test.wang`, `Fixture.test.wang` and `Resources.test.wang` before changes. Use exact Wang 1.0.11 and immutable `WangJson` lock; engine requirement `>=0.5.0`. Keep source/ownership and native/WBC semantics identical. Test affected suites strictly in all three modes, use synthetic bounded fixtures, and report actual supported targets only. See `AGENTS.md` for dependency and publication rules.
