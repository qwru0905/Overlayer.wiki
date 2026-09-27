# BPM Tags

> This document lists all tags from the Bpm class.

## Overview

The **BPM** tags provide information about the current tempo and keypress rate:

| Tag | Description |
| --------------------- | -------------------------------------------------------------------------------- |
| `TileBpm` | BPM of the current tile including playback speed and pitch |
| `CurBpm` | Actual BPM calculated from the timing between the current tile and the next tile |
| `RecKPS` | Recommended key presses per second based on the current BPM |
| `TileBpmWithoutPitch` | BPM of the current tile excluding pitch modifiers |
| `CurBpmWithoutPitch` | Actual BPM calculated from tile timing without pitch modifiers |
| `RecKPSWithoutPitch` | Recommended key presses per second based on BPM without pitch modifiers |
| `MaxTileBpm` | The highest BPM in the level |
| `Beat` | Number of beats in the current tile (`TileBpm / CurBpm`) |