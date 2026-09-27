# Status Tags

> This document lists all tags from the `Status` class.

## Overview

These tags report the state of gameplay modifiers and modes.

| Tag | Description |
|-----|-------------|
| `IsAutoEnabled` | `true` if Auto is enabled |
| `IsAutoTile` | `true` if the current tile is an autotile |
| `IsOldAutoEnabled` | `true` if Old Auto is enabled |
| `IsPracticeModeEnabled` | `true` if Practice mode is enabled |
| `IsNoFailEnabled` | `true` if No-fail mode is enabled |
| `IsSpeedTrialEnabled` | `true` if Speed Trial mode is enabled (CLS/official levels only) |
| `Deaths` | Total number of planet explosions on the current map |
| `Attempts` | Attempt count for the current level (CLS/official levels only) |
| `Pitch` | Speed multiplier set in CLS (`1` at normal speed) |
| `EditorPitch` | Pitch set in the Level Editor (`1` at 100%) |

## File Attempts

These require the **File Attempt** setting to be enabled; otherwise they return `-1`.

| Tag | Description |
|-----|-------------|
| `FileAttempts` | Attempt count tracked locally by Overlayer |
| `FileTileAttempts(int)` | Attempt count for a specific tile; defaults to the current start tile if omitted |

```
{FileTileAttempts}
{FileTileAttempts(120)}
```

> [!NOTE]
> `Deaths` works in **Not Playing Text** as well as Playing Text.
