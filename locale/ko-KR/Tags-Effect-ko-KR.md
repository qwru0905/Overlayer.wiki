# 이펙트 태그

> 이 문서는 `Effect` 클래스에서 제공하는 모든 태그를 설명합니다.

## 개요

대부분의 태그와 달리 **이펙트** 태그는 단일 값을 읽어오는 대신, *다른 태그의 이름*을 인자로 받아서 그 값을 시간에 따라 또는 색상 범위에 걸쳐 변환합니다. [기본 화면](Main-UI-ko-KR)에서 설명한 **ColorRange 에디터**, **MovingMan 에디터**, **EasedValue 에디터** 옵션이 바로 이 태그들을 다룹니다.

> [!IMPORTANT]
> 모든 이펙트 태그는 **플레이 중이 아닐 때 텍스트**에서도 동작합니다.

## ColorRange

```
{ColorRange(rawFunc, valueMin, valueMax, colorMinHex, colorMaxHex, ease, maxLength, afterTrimStr)}
```

다른 태그의 숫자 값을 색상 그라데이션에 매핑합니다. 해당 태그의 값이 `valueMin`에서 `valueMax`로 움직이는 동안 `colorMinHex`와 `colorMaxHex` 사이를 보간합니다. `<color>` 리치 태그 안에서 사용하도록 만들어졌습니다.

| 파라미터 | 타입 | 기본값 | 설명 |
|-----------|------|---------|-------------|
| `rawFunc` | string | — | 그라데이션을 결정할 태그의 이름 |
| `valueMin` | double | — | `colorMinHex`에 대응되는 `rawFunc`의 값 |
| `valueMax` | double | — | `colorMaxHex`에 대응되는 `rawFunc`의 값 |
| `colorMinHex` | string | — | `valueMin`일 때의 색상 (3/4/6/8자리 헥스) |
| `colorMaxHex` | string | — | `valueMax`일 때의 색상 (3/4/6/8자리 헥스) |
| `ease` | Ease | `Linear` | 보간에 사용할 이징 곡선 |
| `maxLength` | int | `-1` | 출력 헥스 문자열의 최대 길이 |
| `afterTrimStr` | string | `"..($LeftCount)"` | 잘렸을 때 뒤에 붙는 문자열 |

> [!NOTE]
> 참조한 태그(`rawFunc`)는 숫자 값으로 변환 가능해야 합니다. 태그를 찾을 수 없거나, 현재 상황(플레이 중 여부)에서 사용할 수 없거나, 값을 숫자로 변환할 수 없으면 `ColorRange`는 색상 대신 오류 문자열을 반환합니다.

## MovingMan

```
{MovingMan(rawFunc, startSize, endSize, defaultSize, speed, invert, ease)}
```

참조한 태그의 값이 바뀔 때마다 크기 값을 애니메이션으로 변화시킵니다 — `<size>` 리치 태그 안에서 사용해서 콤보/점수 등이 바뀔 때 텍스트가 눈에 띄게 반응하도록 만들 수 있습니다.

| 파라미터 | 타입 | 기본값 | 설명 |
|-----------|------|---------|-------------|
| `rawFunc` | string | `Combo` | 변화를 감지할 태그의 이름 |
| `startSize` | double | `30` | 애니메이션 시작 시점의 크기 |
| `endSize` | double | `80` | 애니메이션 종료 시점의 크기 |
| `defaultSize` | double | `30` | 변화가 없을 때(대기 상태) 표시되는 크기 |
| `speed` | double | `800` | 애니메이션 지속 시간(밀리초) |
| `invert` | bool | `false` | 애니메이션을 반대로(종료 → 시작) 재생 |
| `ease` | Ease | `OutExpo` | 애니메이션에 사용할 이징 곡선 |

> [!TIP]
> 감시 중인 태그의 값이 바뀔 때마다 애니메이션이 다시 시작되므로, `Combo`나 `Score`처럼 불연속적으로 값이 바뀌는 태그와 잘 어울립니다.

## EasedValue

```
{EasedValue(rawFunc, digits, speed, ease)}
```

다른 태그의 숫자 값으로 즉시 이동하는 대신 부드럽게 보간하며 따라갑니다 — 시간이 지나며 "따라잡는" 애니메이션 카운터(예: BPM 표시)를 만들 때 유용합니다.

| 파라미터 | 타입 | 기본값 | 설명 |
|-----------|------|---------|-------------|
| `rawFunc` | string | `TileBpm` | 값을 따라갈 태그의 이름 |
| `digits` | int | `-1` | 결과를 반올림할 소수 자릿수 |
| `speed` | double | `500` | 목표 값을 따라잡는 데 걸리는 시간(밀리초) |
| `ease` | Ease | `Linear` | 전환에 사용할 이징 곡선 |

## Rainbow

```
{Rainbow(speed)}
```

`<color>`와 함께 사용할 수 있도록, 색상환을 계속 순환하는 헥스 색상(`RRGGBB`)을 반환합니다.

| 파라미터 | 타입 | 기본값 | 설명 |
|-----------|------|---------|-------------|
| `speed` | double | `18` | 값이 클수록 색상 전환 속도가 느려집니다 |

> [!NOTE]
> `Rainbow`는 시스템 시계(`Environment.TickCount`)를 기준으로 동작하므로, 게임 플레이 상태와 무관하게 계속 애니메이션됩니다.
