# Scores Tags

> This document lists all tags from the `Scores` class.

## Overview

These tags track a simple points score, awarded per judgment as the level is played: 300 points for a Perfect, 150 for an Early/Late Perfect, and 91 for a Very Early/Very Late.

| Tag | Description |
|-----|-------------|
| `Score` | Score for the current difficulty |
| `LScore` | Score under **Lenient** difficulty judgment |
| `NScore` | Score under **Normal** difficulty judgment |
| `SScore` | Score under **Strict** difficulty judgment |
| `XScore` | 2 points per X Perfect, 1 point per Perfect Minus/Perfect Plus, 0 otherwise |
| `MaxXScore` | Maximum possible `XScore` for the level: `(Total Tile - Autoplay - Midspin) × 2` |

> [!NOTE]
> This scoring system is internal to Overlayer — it is not the score shown by the base game.

> [!NOTE]
> `XScore`/`MaxXScore` reward hitting closer to dead center after the [Hit](Tags-Hit) class's Perfect Minus/X Perfect/Perfect Plus split (ADOFAI release 150+): a pure X Perfect is worth twice as much as landing on either side of it.
