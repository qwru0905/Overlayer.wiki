# Time Tags

> This document lists all tags from the `Time` class.

## Overview

These tags report the **real-world date and time** on the player's computer — unrelated to song or level progress. See also [Song](Tags-Song) for song-position timestamps.

| Tag | Description |
|-----|-------------|
| `Year` | Current year |
| `Month` | Current month |
| `Day` | Current day of the month |
| `Hour` | Current hour |
| `Minute` | Current minute |
| `Second` | Current second |
| `MilliSecond` | Current millisecond |
| `Ticks` | Current `DateTime` ticks (100ns units) |
| `Days` / `Hours` / `Minutes` / `Seconds` / `MilliSeconds` | The same instant expressed as a single cumulative value in each unit |

> [!NOTE]
> All Time tags work in **Not Playing Text** as well as Playing Text, since they read the system clock rather than gameplay state.
