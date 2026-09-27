# 콤보 상태 태그

> 이 문서는 ComboStats 클래스에서 제공하는 모든 태그를 설명합니다.

## Combo

대부분의 리듬 게임에서 **콤보(Combo)** 는 노트를 놓치지 않고 얼마나 오래 유지했는지를 의미합니다.  
하지만 **Overlayer에서의 기본 콤보**는 **정확 판정이 연속으로 이어진 횟수**를 의미합니다.

| 태그 | 설명 |
|-----|-------------|
| `Combo` | 현재 콤보 수 |
| `MaxCombo` | 지금까지 달성한 최고 콤보 |

> [!TIP]
> `MaxCombo`는 해당 플레이 동안 달성한 **최고 콤보**를 의미하며, 레벨의 이론적인 최대 콤보를 의미하지는 않습니다.

## MarginCombo

이 태그들은 **특정 판정에 대한 현재 콤보**를 반환합니다.

| 태그 | 설명 |
|-----|-------------|
| `LMarginCombo(HitMargin)` | **느슨** 난이도에서 지정한 판정의 현재 콤보 |
| `NMarginCombo(HitMargin)` | **보통** 난이도에서 지정한 판정의 현재 콤보 |
| `SMarginCombo(HitMargin)` | **엄격** 난이도에서 지정한 판정의 현재 콤보 |
| `MarginCombo(HitMargin)` | **현재 난이도**에서 지정한 판정의 현재 콤보 |

```
{MarginCombo:XPerfect}
```

> [!NOTE]
> margin 파라미터는 `XPerfect`, `EarlyPerfect`, `LatePerfect` 등의 **유효한 `HitMargin` 이름**이어야 합니다. ADOFAI release 150부터 기존의 단일 `Perfect` 이름은 더 이상 존재하지 않으며, `PerfectMinus`/`XPerfect`/`PerfectPlus`로 분할되었습니다 ([히트](Tags-Hit-ko-KR) 참고).

## MarginCombos

이 태그들은 **여러 판정을 포함하는 콤보**를 계산합니다.

| 태그 | 설명 |
|-----|-------------|
| `LMarginCombos(string)` | **느슨** 난이도에서 여러 판정의 현재 콤보 |
| `NMarginCombos(string)` | **보통** 난이도에서 여러 판정의 현재 콤보 |
| `SMarginCombos(string)` | **엄격** 난이도에서 여러 판정의 현재 콤보 |
| `MarginCombos(string)` | **현재 난이도**에서 여러 판정의 현재 콤보 |

여러 판정은 `|` 로 구분합니다.

```
{MarginCombos:PerfectMinus|XPerfect|PerfectPlus|LatePerfect}
```

> [!TIP]
> 이 기능을 사용하면 **퍼펙트 콤보**, **노미스 콤보** 등 다양한 판정 조합을 추적할 수 있습니다.

## MarginMaxCombo

이 태그들은 **특정 판정으로 이루어진 최대 콤보**를 반환합니다.

| 태그 | 설명 |
|-----|-------------|
| `LMarginMaxCombo(HitMargin)` | **느슨** 난이도에서 지정한 판정의 최대 콤보 |
| `NMarginMaxCombo(HitMargin)` | **보통** 난이도에서 지정한 판정의 최대 콤보 |
| `SMarginMaxCombo(HitMargin)` | **엄격** 난이도에서 지정한 판정의 최대 콤보 |
| `MarginMaxCombo(HitMargin)` | **현재 난이도**에서 지정한 판정의 최대 콤보 |

```
{MarginMaxCombo:XPerfect}
```

> [!NOTE]
> 이 값은 **해당 판정만으로 이어진 가장 긴 연속 콤보**를 의미합니다.

## MarginMaxCombos

이 태그들은 **여러 판정 조합에 대한 최대 콤보**를 반환합니다.

| 태그 | 설명 |
|-----|-------------|
| `LMarginMaxCombos(string)` | **느슨** 난이도에서 여러 판정의 최대 콤보 |
| `NMarginMaxCombos(string)` | **보통** 난이도에서 여러 판정의 최대 콤보 |
| `SMarginMaxCombos(string)` | **엄격** 난이도에서 여러 판정의 최대 콤보 |
| `MarginMaxCombos(string)` | **현재 난이도**에서 여러 판정의 최대 콤보 |

```
{MarginMaxCombos:PerfectMinus|XPerfect|PerfectPlus|LatePerfect}
```

> [!TIP]
> 특정 실수를 제외한 **최장 연속 기록**을 측정할 때 유용합니다.

## SpecialPlayMark

| 태그 | 설명 |
|-----|-------------|
| `SpecialPlayMark(int, string)` | 플레이 결과를 나타내는 간단한 표시를 반환합니다 |

### 반환 값

| 표시 | 의미 |
|-----|--------|
| `PP` | 모든 판정을 **정확**으로 처리 |
| `FC+` | **미스 없이** 클리어했지만 모든 판정이 Perfect는 아님 |
| `FC` | **Miss와 Overload 없이** 클리어 |
| `XX` | 위 조건에 해당하지 않음 |

```
{SpecialPlayMark}
```

* 선택적 파라미터

```
{SpecialPlayMark:maxLength,afterTrimStr}
```