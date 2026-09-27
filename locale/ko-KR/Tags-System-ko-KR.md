# 시스템 태그

> 이 문서는 `System` 클래스에서 제공하는 모든 태그를 설명합니다.

## 개요

이 태그들은 CPU, 메모리, GPU 등 시스템 성능과 자원 사용량을 표시합니다. [기본 화면](Main-UI-ko-KR)의 **System Tag Update Rate** 설정에 따라 백그라운드 스레드에서 주기적으로 갱신됩니다.

> [!IMPORTANT]
> 모든 시스템 태그는 **플레이 중이 아닐 때 텍스트**에서도 동작합니다. 대부분은 **Windows 전용**이며, 다른 플랫폼에서는 `0`으로 표시됩니다.

## 메모리 (가비지 컬렉터 / Unity)

| 태그 | 설명 |
|-----|-------------|
| `GCMemUsage` / `GCMemUsageGB` / `GCMemUsageKB` | .NET 가비지 컬렉터가 추적 중인 메모리량 (MB / GB / KB) |
| `GCMemAllocRate` / `GCMemAllocRateGB` / `GCMemAllocRateKB` | 마지막 갱신 이후 GC 메모리 변화량 (MB / GB / KB) |
| `UnityMemUsage` / `UnityMemUsageGB` / `UnityMemUsageKB` | Unity가 할당한 전체 메모리량 (MB / GB / KB) *(Windows 전용)* |

## CPU

| 태그 | 설명 |
|-----|-------------|
| `ProcessorCount` | 논리 CPU 코어 수 |
| `CpuUsage` | ADOFAI 프로세스의 코어당 평균 CPU 사용률 (%) *(Windows 전용)* |
| `TotalCpuUsage` | 시스템 전체의 CPU 사용률 (%) *(Windows 전용)* |

## 시스템 메모리

| 태그 | 설명 |
|-----|-------------|
| `Memory` / `MemoryGBytes` | 시스템의 전체 물리 메모리(RAM) (MB / GB) *(Windows 전용)* |
| `MemoryUsage` / `MemoryUsageGBytes` | ADOFAI 프로세스가 사용 중인 메모리 (MB / GB) *(Windows 전용)* |
| `TotalMemoryUsage` / `TotalMemoryUsageGBytes` | 시스템 전체에서 사용 중인 메모리 (MB / GB) *(Windows 전용)* |

## GPU

| 태그 | 설명 |
|-----|-------------|
| `GpuMemory` / `GpuMemoryGBytes` | 전체 전용 GPU 메모리 (MB / GB) *(Windows 전용)* |
| `GpuMemoryUsage` / `GpuMemoryUsageGBytes` | 사용 중인 전용 GPU 메모리 (MB / GB) *(Windows 전용)* |
| `GpuSharedMemory` / `GpuSharedMemoryGBytes` | 전체 공유 GPU 메모리 (MB / GB) *(Windows 전용)* |
| `GpuSharedMemoryUsage` / `GpuSharedMemoryUsageGBytes` | 사용 중인 공유 GPU 메모리 (MB / GB) *(Windows 전용)* |
| `GpuUsage` | 최근 16개 샘플 평균 GPU 사용률 (%) *(Windows 전용)* |

> [!NOTE]
> GPU/CPU/시스템 메모리 태그는 Windows 전용 API(성능 카운터 및 LibreHardwareMonitor)를 사용하므로, Linux/macOS 빌드에서는 항상 `0`으로 표시됩니다.
