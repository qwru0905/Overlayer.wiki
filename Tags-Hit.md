# Hit Tags

> This document lists all tags from the `Hit` class.  

> [!NOTE]  
> Tags starting with **O (Official)** are read directly from the game's internal hit data (`scrMistakesManager`) and represent **actual game judgments**.  
> Tags C (Current), S (Strict), N (Normal), and L (Lenient) are **calculated by Overlayer**.

> [!TIP]
> For accurate display of in-game judgments, use **Official (O)** tags rather than C/S/N/L tags.  
> C, S, N, L are calculated by Overlayer and may differ from actual game results.

## Hit Counts

| Judgment | O (Official) | C (Current) | S (Strict) | N (Normal) | L (Lenient) |
|----------|--------------|------------|------------|------------|------------|
| Too Early | `OTE` | `CTE` | `STE` | `NTE` | `LTE` |
| Very Early | `OVE` | `CVE` | `SVE` | `NVE` | `LVE` |
| Early Perfect | `OEP` | `CEP` | `SEP` | `NEP` | `LEP` |
| Perfect Minus | `OPM` | `CPM` | `SPM` | `NPM` | `LPM` |
| X Perfect | `OXP` | `CXP` | `SXP` | `NXP` | `LXP` |
| Perfect Plus | `OPL` | `CPP` | `SPP` | `NPP` | `LPP` |
| Perfect (Minus + X + Plus) | `OPP` | `CP` | `SP` | `NP` | `LP` |
| Late Perfect | `OLP` | `CLP` | `SLP` | `NLP` | `LLP` |
| Very Late | `OVL` | `CVL` | `SVL` | `NVL` | `LVL` |
| Too Late | `OTL` | `CTL` | `STL` | `NTL` | `LTL` |
| Fast Sum | `OFast` | `CFast` | `SFast` | `NFast` | `LFast` |
| Slow Sum | `OSlow` | `CSlow` | `SSlow` | `NSlow` | `LSlow` |
| Early Perfect + Late Perfect | `OELP` | `CELP` | `SELP` | `NELP` | `LELP` |
| Very Early + Very Late | `OV` | `CV` | `SV` | `NV` | `LV` |
| Too Early + Too Late | `OT` | `CT` | `ST` | `NT` | `LT` |

> [!IMPORTANT]
> Since ADOFAI release 150, the game splits the single old "Perfect" judgment into three finer tiers: **Perfect Minus** (early side of the perfect window), **X Perfect** (dead center, a fixed ~16.7ms window at every difficulty), and **Perfect Plus** (late side). `OP` is **Official Perfect including Auto** (`OPP + OA`); `OPP`/`CP`/`SP`/`NP`/`LP` are each the sum of their difficulty's Minus/X/Plus tags and exist for backward compatibility with scripts written before the split.

> ~~OTL is my favorite tag. In Korea, it’s used as an emoticon representing someone in despair.~~

| Judgement | Tag |
|-----------|-----|
| Miss... | `MissCount` |
| Overload... | `Overloads` |
| Miss... + Overload... | `Fail` |
| Multipress!! | `Multipress` |

## Hit Margin Tags

These tags provide the textual representation of each hit margin in Overlayer and can be used to display the current hit margin for each difficulty.

| Tag | Description |
|-----|-------------|
| `LHit(int, string)` | Lenient hit margin as a localized string |
| `NHit(int, string)` | Normal hit margin as a localized string |
| `SHit(int, string)` | Strict hit margin as a localized string |
| `CHit(int, string)` | Current hit margin as a localized string |

| Tag | Description |
|-----|-------------|
| `LHitRaw` | Lenient hit margin as the enum value string |
| `NHitRaw` | Normal hit margin as the enum value string |
| `SHitRaw` | Strict hit margin as the enum value string |
| `CHitRaw` | Current hit margin as the enum value string |

> [!NOTE]
> Unlike `LHit`/`NHit`/`SHit`/`CHit`, the raw variants take **no arguments** — they return the bare `HitMargin` enum value directly, with no localization or trimming applied.

## Difficulty Tags

| Tag | Description |
|-----|-------------|
| `Difficulty(int, string)` | Current difficulty as a localized string |
| `DifficultyRaw(int, string)` | Current difficulty as the enum value string |

> [!NOTE]  
> Non-raw tags use `RDString.Get()` for translation, while raw tags return the enum value directly using `ToString()`.