# Song Tags

> This document lists all tags from the `Song` class.

## Overview

These tags break down the song's current playback position and total length into individual time components.

| Tag | Description |
|-----|-------------|
| `CurDay` / `TotalDay` | Current / total whole days |
| `CurHour` / `TotalHour` | Current / total whole hours |
| `CurMinute` / `TotalMinute` | Current / total whole minutes |
| `CurSecond` / `TotalSecond` | Current / total whole seconds |
| `CurMilliSecond` / `TotalMilliSecond` | Current / total whole milliseconds |

> [!TIP]
> Combine these to build a timestamp display, e.g. `{CurMinute}:{CurSecond}`.
