# 노래 태그

> 이 문서는 `Song` 클래스에서 제공하는 모든 태그를 설명합니다.

## 개요

이 태그들은 노래의 현재 재생 위치와 전체 길이를 각 시간 단위별로 나누어 표시합니다.

| 태그 | 설명 |
|-----|-------------|
| `CurDay` / `TotalDay` | 현재 / 전체 일(day) 수 |
| `CurHour` / `TotalHour` | 현재 / 전체 시간(hour) |
| `CurMinute` / `TotalMinute` | 현재 / 전체 분(minute) |
| `CurSecond` / `TotalSecond` | 현재 / 전체 초(second) |
| `CurMilliSecond` / `TotalMilliSecond` | 현재 / 전체 밀리초(millisecond) |

> [!TIP]
> 여러 태그를 조합해서 타임스탬프를 만들 수 있습니다. 예: `{CurMinute}:{CurSecond}`
