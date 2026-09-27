# 히트 태그

> 이 문서는 `Hit` 클래스의 모든 태그를 나열합니다.

> [!NOTE]
> **O (Official)**로 시작하는 태그는 게임 내부 판정 데이터(`scrMistakesManager`)에서 직접 읽어오며, **실제 게임 판정**을 나타냅니다.
> **C (Current), S (Strict), N (Normal), L (Lenient)** 태그는 **Overlayer에서 계산**됩니다.

> [!TIP]
> 정확한 게임 판정을 표시하려면 **공식 (O)** 태그 사용을 권장합니다.
> C, S, N, L 태그는 Overlayer에서 계산되므로 실제 게임 결과와 다를 수 있습니다.

## 판정 계수기

| 판정 | O (공식) | C (현재) | S (엄격) | N (보통) | L (느슨) |
|------|----------|----------|----------|----------|----------|
| 너무 빠름!! | `OTE` | `CTE` | `STE` | `NTE` | `LTE` |
| 빠름! | `OVE` | `CVE` | `SVE` | `NVE` | `LVE` |
| 빠름 | `OEP` | `CEP` | `SEP` | `NEP` | `LEP` |
| 정확 마이너스 | `OPM` | `CPM` | `SPM` | `NPM` | `LPM` |
| X 정확 | `OXP` | `CXP` | `SXP` | `NXP` | `LXP` |
| 정확 플러스 | `OPL` | `CPP` | `SPP` | `NPP` | `LPP` |
| 정확 (마이너스+X+플러스 합계) | `OPP` | `CP` | `SP` | `NP` | `LP` |
| 느림 | `OLP` | `CLP` | `SLP` | `NLP` | `LLP` |
| 느림! | `OVL` | `CVL` | `SVL` | `NVL` | `LVL` |
| 느림!! | `OTL` | `CTL` | `STL` | `NTL` | `LTL` |
| 빠름 합계 | `OFast` | `CFast` | `SFast` | `NFast` | `LFast` |
| 느림 합계 | `OSlow` | `CSlow` | `SSlow` | `NSlow` | `LSlow` |
| 빠름 + 느림 | `OELP` | `CELP` | `SELP` | `NELP` | `LELP` |
| 빠름! + 느림! | `OV` | `CV` | `SV` | `NV` | `LV` |
| 너무 빠름!! + 너무 느림!! | `OT` | `CT` | `ST` | `NT` | `LT` |

> [!IMPORTANT]
> ADOFAI release 150부터 게임이 기존의 단일 "정확(Perfect)" 판정을 세 단계로 세분화했습니다: **정확 마이너스**(정확 구간의 이른 쪽), **X 정확**(정중앙, 모든 난이도에서 고정된 약 16.7ms 구간), **정확 플러스**(정확 구간의 늦은 쪽). `OP`는 **Auto를 포함한 공식 정확** 판정(`OPP + OA`)이며, `OPP`/`CP`/`SP`/`NP`/`LP`는 각각 해당 난이도의 마이너스/X/플러스 태그를 합산한 값으로, 분할 이전에 작성된 스크립트와의 호환을 위해 남아 있습니다.

> ~~OTL은 제가 가장 좋아하는 태그입니다. 좌절하는 이모티콘이 떠오르니까...~~

| 판정 | 태그 |
|------|------|
| 놓침... | `MissCount` |
| 과부하... | `Overloads` |
| 놓침... + 과부하... | `Fail` |
| 다중입력!! | `Multipress` |

## 판정 태그

이 태그들은 Overlayer에서 각 판정을 텍스트로 표시하며, 텍스트 스크립트에서 난이도별 현재 판정을 표시할 수 있습니다.

| 태그 | 설명 |
| ------------------- | ------------------- |
| `LHit(int, string)` | 현지화된 느슨 판정 문자열 |
| `NHit(int, string)` | 현지화된 보통 판정 문자열 |
| `SHit(int, string)` | 현지화된 엄격 판정 문자열 |
| `CHit(int, string)` | 현지화된 현재 판정 문자열 |

| 태그 | 설명 |
| ---------------------- | --------------------- |
| `LHitRaw` | enum 값 느슨 판정 문자열 |
| `NHitRaw` | enum 값 보통 판정 문자열 |
| `SHitRaw` | enum 값 엄격 판정 문자열 |
| `CHitRaw` | enum 값 현재 판정 문자열 |

> [!NOTE]
> `LHit`/`NHit`/`SHit`/`CHit`와 달리 Raw 태그는 **인자를 받지 않습니다**. 현지화나 문자열 자르기 없이 `HitMargin` enum 값을 그대로 반환합니다.

## 난이도 태그

| 태그 | 설명 |
| ---------------------------- | ------------------- |
| `Difficulty(int, string)` | 현지화된 현재 난이도 문자열 |
| `DifficultyRaw(int, string)` | enum 값 현재 난이도 문자열 |

> [!NOTE]
> Non-Raw 태그는 `RDString.Get()`으로 번역 문자열을 반환하며, Raw 태그는 `ToString()`을 사용하여 enum 값을 직접 반환합니다.
