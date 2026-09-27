# System Tags

> This document lists all tags from the `System` class.

## Overview

These tags report system performance and resource usage — CPU, memory, and GPU. They update on a background thread at the rate configured by **System Tag Update Rate** in [Main UI](Main-UI).

> [!IMPORTANT]
> All System tags work in **Not Playing Text** as well as Playing Text. Most of them are also **Windows-only**; on other platforms they read as `0`.

## Memory (Garbage Collector / Unity)

| Tag | Description |
|-----|-------------|
| `GCMemUsage` / `GCMemUsageGB` / `GCMemUsageKB` | Memory currently tracked by the .NET Garbage Collector, in MB / GB / KB |
| `GCMemAllocRate` / `GCMemAllocRateGB` / `GCMemAllocRateKB` | Change in GC memory since the last update, in MB / GB / KB |
| `UnityMemUsage` / `UnityMemUsageGB` / `UnityMemUsageKB` | Total memory allocated by Unity, in MB / GB / KB *(Windows only)* |

## CPU

| Tag | Description |
|-----|-------------|
| `ProcessorCount` | Number of logical CPU cores |
| `CpuUsage` | Average CPU usage per core for the ADOFAI process, as a percentage *(Windows only)* |
| `TotalCpuUsage` | Total CPU usage across the whole system, as a percentage *(Windows only)* |

## System memory

| Tag | Description |
|-----|-------------|
| `Memory` / `MemoryGBytes` | Total physical RAM on the system, in MB / GB *(Windows only)* |
| `MemoryUsage` / `MemoryUsageGBytes` | Memory used by the ADOFAI process, in MB / GB *(Windows only)* |
| `TotalMemoryUsage` / `TotalMemoryUsageGBytes` | Memory used across the whole system, in MB / GB *(Windows only)* |

## GPU

| Tag | Description |
|-----|-------------|
| `GpuMemory` / `GpuMemoryGBytes` | Total dedicated GPU memory, in MB / GB *(Windows only)* |
| `GpuMemoryUsage` / `GpuMemoryUsageGBytes` | Dedicated GPU memory in use, in MB / GB *(Windows only)* |
| `GpuSharedMemory` / `GpuSharedMemoryGBytes` | Total shared GPU memory, in MB / GB *(Windows only)* |
| `GpuSharedMemoryUsage` / `GpuSharedMemoryUsageGBytes` | Shared GPU memory in use, in MB / GB *(Windows only)* |
| `GpuUsage` | GPU load, as a percentage, averaged over the last 16 samples *(Windows only)* |

> [!NOTE]
> The GPU/CPU/system-memory tags rely on Windows-specific APIs (performance counters and LibreHardwareMonitor) and always read `0` on Linux/macOS builds.
