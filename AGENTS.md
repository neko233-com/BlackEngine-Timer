# BlackEngine-Timer

- Public MIT engine library; use normal main checkpoints only, never publish private inputs.
- Wang 1.0.11 is required; keep `wang-toolchain.toml` and `blackengine-module.toml` exact. Engine requirement is `>=0.5.0`; future versions are not prequalified.
- Keep `WangJson` dependency exact in `wang.lock` v3, current immutable commit `773cb30ac82968053c8108b3193bffce6f522b84`. Explicit reviewed dependency updates only.
- Preserve PascalCase public APIs and import names, `@Test`, strict ownership. No raw pointer or `CWANG=1` compatibility fallback.
- Focus changes on deterministic integer-ms timers, pauses and events. Keep fixtures synthetic. Run `wang check . --ownership` and each affected `wang test tests/<name>.test.wang --strict` in source, `--wbc`, and `--native` modes with `CWANG=0`. Record target-specific actual results, never hide unsupported cases.
