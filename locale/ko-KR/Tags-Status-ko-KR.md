# 상태 태그

> 이 문서는 `Status` 클래스에서 제공하는 모든 태그를 설명합니다.

## 개요

이 태그들은 게임 플레이 모디파이어와 모드의 상태를 표시합니다.

| 태그 | 설명 |
|-----|-------------|
| `IsAutoEnabled` | Auto가 켜져 있으면 `true` |
| `IsAutoTile` | 현재 타일이 오토타일이면 `true` |
| `IsOldAutoEnabled` | Old Auto가 켜져 있으면 `true` |
| `IsPracticeModeEnabled` | 연습 모드가 켜져 있으면 `true` |
| `IsNoFailEnabled` | No-fail 모드가 켜져 있으면 `true` |
| `IsSpeedTrialEnabled` | Speed Trial 모드가 켜져 있으면 `true` (CLS/공식 레벨 전용) |
| `Deaths` | 현재 맵에서 발생한 행성 폭발(사망) 총횟수 |
| `Attempts` | 현재 레벨의 시도 횟수 (CLS/공식 레벨 전용) |
| `Pitch` | CLS에서 설정된 배속 (기본 속도일 때 `1`) |
| `EditorPitch` | 레벨 에디터에서 설정된 피치 (100%일 때 `1`) |

## File Attempts

아래 태그들은 **File Attempt** 설정이 켜져 있어야 하며, 꺼져 있으면 `-1`을 반환합니다.

| 태그 | 설명 |
|-----|-------------|
| `FileAttempts` | Overlayer가 자체적으로 추적하는 시도 횟수 |
| `FileTileAttempts(int)` | 특정 타일의 시도 횟수. 생략하면 현재 시작 타일 기준으로 계산됩니다 |

```
{FileTileAttempts}
{FileTileAttempts(120)}
```

> [!NOTE]
> `Deaths`는 **플레이 중이 아닐 때 텍스트**에서도 동작합니다.
