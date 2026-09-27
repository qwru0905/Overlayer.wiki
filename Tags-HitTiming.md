# Hit Timing Tags

> This document lists all tags from the `HitTiming` class.

## Overview

These tags report keystroke timing error, in milliseconds, measured from the center of the tile.

| Tag | Description |
|-----|-------------|
| `Timing` | Timing error of the most recent keystroke, in ms |
| `TimingAvg` | Average timing error across the current play, in ms |

> [!NOTE]
> The sign indicates direction (early vs. late), and the magnitude is the offset from the tile's center in milliseconds, derived from the angle difference between the keystroke and the tile's exit angle.
