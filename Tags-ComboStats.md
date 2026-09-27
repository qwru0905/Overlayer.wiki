# Combo Stats Tags

> This document lists all tags from the ComboStats class.

## Combo

In most rhythm games, a **combo** represents how long a player has continued without missing a note.  
However, in Overlayer, the default **combo** specifically represents a **streak of accurate judgments**.

| Tag | Description |
|-----|-------------|
| `Combo` | Current combo count |
| `MaxCombo` | Highest combo achieved so far |

> [!TIP]
> `MaxCombo` represents the highest combo reached during the current play session, not the theoretical maximum of the level.

## MarginCombo

These tags return the **current combo for a specific hit margin**.

| Tag | Description |
|-----|-------------|
| `LMarginCombo(HitMargin)` | Current combo for the specified hit margin on **Lenient** difficulty |
| `NMarginCombo(HitMargin)` | Current combo for the specified hit margin on **Normal** difficulty |
| `SMarginCombo(HitMargin)` | Current combo for the specified hit margin on **Strict** difficulty |
| `MarginCombo(HitMargin)` | Current combo for the specified hit margin on the **current difficulty** |

```
{MarginCombo:XPerfect}
```

> [!NOTE]
> The margin parameter must be a valid `HitMargin` name such as `XPerfect`, `EarlyPerfect`, `LatePerfect`, etc. Since ADOFAI release 150, the old single `Perfect` margin no longer exists as a name — it's split into `PerfectMinus`, `XPerfect`, and `PerfectPlus` (see [Hit](Tags-Hit)).

## MarginCombos

These tags count combos that include **multiple allowed hit margins**.

| Tag | Description |
|-----|-------------|
| `LMarginCombos(string)` | Current combo for multiple margins on **Lenient** difficulty |
| `NMarginCombos(string)` | Current combo for multiple margins on **Normal** difficulty |
| `SMarginCombos(string)` | Current combo for multiple margins on **Strict** difficulty |
| `MarginCombos(string)` | Current combo for multiple margins on the **current difficulty** |

Margins are separated using `|`.

```
{MarginCombos:PerfectMinus|XPerfect|PerfectPlus|LatePerfect}
```

> [!TIP]
> This is useful for tracking **Perfect-only combos**, **no-miss combos**, or other custom hit categories.

## MarginMaxCombo

These tags return the **maximum combo achieved for a single hit margin**.

| Tag | Description |
|-----|-------------|
| `LMarginMaxCombo(HitMargin)` | Maximum combo for the specified margin on **Lenient** difficulty |
| `NMarginMaxCombo(HitMargin)` | Maximum combo for the specified margin on **Normal** difficulty |
| `SMarginMaxCombo(HitMargin)` | Maximum combo for the specified margin on **Strict** difficulty |
| `MarginMaxCombo(HitMargin)` | Maximum combo for the specified margin on the **current difficulty** |

```
{MarginMaxCombo:XPerfect}
```

> [!NOTE]
> This tracks the **longest continuous combo consisting only of the specified margin**.

## MarginMaxCombos

These tags return the **maximum combo achieved for multiple margins**.

| Tag | Description |
|-----|-------------|
| `LMarginMaxCombos(string)` | Maximum combo for multiple margins on **Lenient** difficulty |
| `NMarginMaxCombos(string)` | Maximum combo for multiple margins on **Normal** difficulty |
| `SMarginMaxCombos(string)` | Maximum combo for multiple margins on **Strict** difficulty |
| `MarginMaxCombos(string)` | Maximum combo for multiple margins on the **current difficulty** |

```
{MarginMaxCombos:PerfectMinus|XPerfect|PerfectPlus|LatePerfect}
```

> [!TIP]
> This can be used to measure **longest streaks without certain mistakes**.

## SpecialPlayMark

| Tag | Description |
|-----|-------------|
| `SpecialPlayMark(int, string)` | Displays a short mark indicating a notable play result |

### Returned values
| Mark | Meaning |
|-----|--------|
| `PP` | All tiles hit with **Perfect** |
| `FC+` | Full combo with **no misses**, but not all Perfect |
| `FC` | Full combo with **no misses or overloads** |
| `XX` | None of the above |

```
{SpecialPlayMark}
```

* Optional parameters
```
{SpecialPlayMark:maxLength,afterTrimStr}
```