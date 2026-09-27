# Hex Tags

> This document lists all tags from the `Hex` class.

## Overview

These tags return the **RGBA hex color** configured for each hit-margin/fail category — the same colors used to tint the game's error meter. They're meant to be used inside a `<color>` rich tag alongside a matching [Hit](Tags-Hit) or [FailStats](Tags-FailStats) tag.

| Tag | Description | Default |
|-----|-------------|---------|
| `TEHex` | Too Early color | `FF0000FF` |
| `VEHex` | Very Early color | `FF6F4EFF` |
| `EPHex` | Early Perfect color | `A0FF4EFF` |
| `PHex` | Perfect color | `60FF4EFF` |
| `LPHex` | Late Perfect color | `A0FF4EFF` |
| `VLHex` | Very Late color | `FF6F4EFF` |
| `TLHex` | Too Late color | `FF0000FF` |
| `MPHex` | Multipress color | `00FFEDFF` |
| `FMHex` | Miss color | `D958FFFF` |
| `FOHex` | Overload color | `D958FFFF` |

Example:

```
<color=#{PHex}>{CHit}</color>
```

> [!NOTE]
> All Hex tags work in **Not Playing Text** as well as Playing Text. Their values are the colors currently applied to the game's own hit-margin display, so they follow whatever color scheme/mod is active.
