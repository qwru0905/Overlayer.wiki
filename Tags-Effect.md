# Effect Tags

> This document lists all tags from the `Effect` class.

## Overview

Unlike most tags, the **Effect** tags don't read a single value — they take *another tag's name* as an argument and transform its value over time or across a color range. These are the tags behind the **ColorRange Editor**, **MovingMan Editor**, and **EasedValue Editor** options described in [Main UI](Main-UI).

> [!IMPORTANT]
> All Effect tags work in **Not Playing Text** as well as Playing Text.

## ColorRange

```
{ColorRange(rawFunc, valueMin, valueMax, colorMinHex, colorMaxHex, ease, maxLength, afterTrimStr)}
```

Maps another tag's numeric value to a color gradient, interpolating between `colorMinHex` and `colorMaxHex` as the tag's value moves from `valueMin` to `valueMax`. Intended for use inside a `<color>` rich tag.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rawFunc` | string | — | Name of the tag whose value drives the gradient |
| `valueMin` | double | — | Value of `rawFunc` mapped to `colorMinHex` |
| `valueMax` | double | — | Value of `rawFunc` mapped to `colorMaxHex` |
| `colorMinHex` | string | — | Hex color (3/4/6/8 digits) at `valueMin` |
| `colorMaxHex` | string | — | Hex color (3/4/6/8 digits) at `valueMax` |
| `ease` | Ease | `Linear` | Easing curve used for the interpolation |
| `maxLength` | int | `-1` | Trim length applied to the output hex string |
| `afterTrimStr` | string | `"..($LeftCount)"` | Suffix appended if trimmed |

> [!NOTE]
> The referenced tag (`rawFunc`) must resolve to a numeric value. If it's not found, isn't playable in the current context, or its value can't be converted to a number, `ColorRange` returns an error string instead of a color.

## MovingMan

```
{MovingMan(rawFunc, startSize, endSize, defaultSize, speed, invert, ease)}
```

Animates a size value whenever the referenced tag's value changes — intended for use inside a `<size>` rich tag to make text visibly react to combo/score/etc. changes.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rawFunc` | string | `Combo` | Name of the tag to watch for changes |
| `startSize` | double | `30` | Size at the start of the animation |
| `endSize` | double | `80` | Size at the end of the animation |
| `defaultSize` | double | `30` | Size shown when idle (no recent change) |
| `speed` | double | `800` | Duration of the animation, in milliseconds |
| `invert` | bool | `false` | Plays the animation in reverse (end → start) |
| `ease` | Ease | `OutExpo` | Easing curve used for the animation |

> [!TIP]
> The animation restarts every time the watched tag's value changes, so it works well with tags like `Combo` or `Score` that update in discrete steps during play.

## EasedValue

```
{EasedValue(rawFunc, digits, speed, ease)}
```

Smoothly interpolates towards another tag's numeric value instead of jumping to it instantly — useful for animated counters (e.g. a BPM readout that "catches up" over time).

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rawFunc` | string | `TileBpm` | Name of the tag whose value to follow |
| `digits` | int | `-1` | Decimal places to round the result to |
| `speed` | double | `500` | Time, in milliseconds, to catch up to the target value |
| `ease` | Ease | `Linear` | Easing curve used for the transition |

## Rainbow

```
{Rainbow(speed)}
```

Returns a hex color (`RRGGBB`) that continuously cycles through the color wheel, for use with `<color>`.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `speed` | double | `18` | Higher values cycle through colors more slowly |

> [!NOTE]
> `Rainbow` is driven by the system clock (`Environment.TickCount`), so it animates continuously regardless of gameplay state.
