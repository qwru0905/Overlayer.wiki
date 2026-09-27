# Progress Stats Tags

> This document lists all tags from the `ProgressStats` class.

## Overview

| Tag | Description |
|-----|-------------|
| `Progress` | Current progress through the level, as a percentage (0–100) |
| `ActualProgress` | Progress based on the current tile's timing position between the first and last tile, as a percentage (0–100) |
| `BestProgress` | Highest progress reached so far in the current play session, as a percentage (0–100) |

> [!NOTE]
> `Progress` comes directly from the game's own completion percentage. `ActualProgress` is calculated by Overlayer from tile entry times instead, and may read slightly differently on levels with uneven tile spacing.

> [!TIP]
> `BestProgress` only updates while Auto and No-fail are both off and the run started from the first tile, so it reflects genuine attempts rather than practice/auto runs.
