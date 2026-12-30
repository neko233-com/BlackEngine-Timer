# BlackEngine-Timer

**English** | [中文](README-CN.md)

Deterministic integer-millisecond timer runtime for BlackEngine: one-shot and repeating timers, owner-scoped pause, global pause, time scale (0..1000%), pause/deactivate validation, firing events with elapsed timestamp, JSON config.

Part of the `BlackEngine-*` engine library family. Depends on `wang-json` (`WangJson`) for JSON parsing and resource validation.

## Features

- Timer entries with `Owner`, `Kind` (`once`/`repeat`), `IntervalMs`, `RemainingMs`, `FiredCount`, `Paused`, `Alive`
- `Once(owner, delayMs)`, `Repeat(owner, intervalMs, initialDelayMs)`, `Cancel`, `IsActive`, `Remaining`, `ActiveCount`, `Find`
- `Pause`, `Resume`, `SetOwnerPaused(owner, paused)`, `PauseAll`, `IsPausedAll`
- `SetTimeScale(percent)` in 0..1000; `Update(dtMs)` advances scaled time, fires due timers (repeating timers can fire multiple times in one update) and returns the number of firings
- `DrainEvents` returns `TimerEvent { TimerId, Owner, Kind, Count, AtMs }`; `ElapsedMs` tracks total scaled time
- `LoadConfig` reads `timeScalePercent` and `timers[]` (`kind`, `owner`, `delayMs`/`intervalMs`/`initialDelayMs`); validation errors via `LastError` (`invalid_json`, `not_object`, `missing_timers`, `bad_timer_kind`, `bad_delay`, `bad_interval`, `bad_scale`)

## Directory Layout

```
BlackEngine-Timer/
├── wang.toml
├── LICENSE
├── README.md
├── README-CN.md
├── src/
│   ├── Lib.wang          # runtime API (entry)
│   ├── Resources.wang    # manifest/config validators (WangJson)
│   └── resources/        # default resources shipped with the library
│       ├── manifest.json
│       └── default-timers.json
└── tests/
    ├── Timer.test.wang
    ├── Resources.test.wang
    ├── Fixture.test.wang
    └── resources/        # test-only fixtures (never shipped as defaults)
        └── sample-timers.json
```

## API Overview

- `New`, `Find`, `Once`, `Repeat`, `Cancel`, `IsActive`, `Remaining`, `ActiveCount`
- `Pause`, `Resume`, `SetOwnerPaused`, `PauseAll`, `IsPausedAll`, `SetTimeScale`
- `Update`, `DrainEvents`, `LoadConfig(box, json)

## Resources and Testing

- Default resources: `src/resources/manifest.json`, `src/resources/default-timers.json`; test fixture `tests/resources/sample-timers.json`
- Tests: `Timer.test.wang` (3), `Resources.test.wang` (1), `Fixture.test.wang` (1)
- See the scoped Wang 1.0.11 verification below.
- Run from the library root:

```bash
wang test tests/Timer.test.wang
wang test --native tests/Timer.test.wang
```

## License

See `LICENSE`.

## Wang / BlackEngine compatibility

Requires Wang **1.0.11** and declares BlackEngine **>=0.5.0**. Use `wang-toolchain.toml`, `blackengine-module.toml` and the immutable v3 `wang.lock`. Install the exact `WangJson` commit `773cb30ac82968053c8108b3193bffce6f522b84`; do not refresh the lock implicitly.

Actual Mac ARM64 official Wang v1.0.11 (`CWANG=0`): strict ownership check clean; source VM, WBC, native each **6/6** across `Timer.test.wang`, `Fixture.test.wang`, `Resources.test.wang`. This is focused library verification, not future engine versions or other target qualification.
