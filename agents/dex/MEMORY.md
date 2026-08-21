# Dex — Stable Memory

Only cross-project lessons worth reusing are retained here.

- Python/pytest: monkeypatching a module attribute may not affect a default argument/function object bound at import time; inspect bound defaults such as `__kwdefaults__` when isolation appears to leak.
- pandas: label-based slicing such as `s[a:i+1]` on a `RangeIndex` can include the look-ahead label; use positional `.iloc` deliberately in backtest loops to avoid accidental future data.

Legacy monorepo paths, Rin delivery quirks, old provider guards, and project-specific implementation notes were intentionally not imported.
