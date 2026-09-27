# Fail Stats Tags

> This document lists all tags from the `FailStats` class.

## Overview

These tags report the state of the in-game **fail bar** (overload and multipress gauges).

| Tag | Description |
|-----|-------------|
| `OverloadCounter` | Overload gauge, as a percentage (0–100) |
| `MultipressCounter` | Multipress gauge, as a percentage (0–100) |
| `OverloadCounterRaw` | Raw internal overload gauge value from the game |
| `MultipressCounterRaw` | Raw internal multipress gauge value from the game |

> [!NOTE]
> `OverloadCounter` and `MultipressCounter` convert the game's raw gauge value (0 = full, 1 = empty) into a more intuitive 0–100 percentage, and report `100` while the player is effectively unkillable (official levels, in the last ~4% of the level, while grounded). The `Raw` variants skip that conversion and immortality handling, returning the game's internal value as-is.

> [!TIP]
> All four tags return `NaN` if there is no active controller or fail bar (e.g. outside of a level), so guard against that in scripts or expressions if needed.
