# Checkpoint Stats Tags

> This document lists all tags from the `CheckPointStats` class.

## Overview

These tags report information about checkpoints in the current level.

| Tag | Description |
|-----|-------------|
| `CheckPointUsed` | Number of checkpoints used so far |
| `CurCheckPoint` | Index of the checkpoint the player is currently between |
| `TotalCheckPoints` | Total number of checkpoints placed in the level |

> [!NOTE]
> `CurCheckPoint` and `TotalCheckPoints` are recalculated whenever the level (or its checkpoint layout) changes, so they stay accurate across restarts and level edits.
