# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SQL Server-based distributed caching library for .NET Framework 4.8. Two projects in `SqlServerCache.sln`:
- **SqlServerCache** — Core class library implementing `IDistributedCache`
- **CacheSample** — Console application with usage examples and benchmarks

No NuGet packages — uses only standard .NET Framework libraries.

## Build Commands

```bash
# Build entire solution
dotnet build SqlServerCache.sln

# Build only the library
dotnet build SqlServerCache/SqlServerCache.csproj

# Build in Release mode
dotnet build SqlServerCache.sln -c Release
```

There are no unit tests or linting tools configured in this project.

## Running the Demo App

The CacheSample console app requires a SQL Server instance. Connection string is in `CacheSample/App.config`.

```bash
# Run with interactive menu
dotnet run --project CacheSample/CacheSample.csproj

# Run specific test directly
dotnet run --project CacheSample/CacheSample.csproj -- concurrency
dotnet run --project CacheSample/CacheSample.csproj -- performance
```

## Architecture

### Core Library (SqlServerCache/)

**Entry point:** `SqlServerDistributedCache` implements `IDistributedCache` — the main public API. It handles all cache operations (get, set, remove, bulk ops, statistics) against a SQL Server table.

**Key design decisions:**
- Generic methods constrained to `where T : class` (reference types only). Primitives must be wrapped (see `IntegerBox` in ConcurrencyExample).
- Serialization is pluggable via `ICacheSerializer`. Default is `BinaryFormatterSerializer` — cached objects must have `[Serializable]`.
- Distributed locking uses SQL Server `sp_getapplock` via `ConcurrencyHelper` for cross-instance safety.
- SQL is generated dynamically by `Utils/SqlScripts.cs` based on `CacheOptions` (table name, schema).
- Automatic background cleanup of expired items via `System.Threading.Timer` (configurable interval, default 5 min).
- Statistics (hits/misses) tracked with `Interlocked.Increment` for thread safety.

**Expiration model:** Supports sliding expiration, absolute expiration, or both combined. When both are set, sliding expiration won't extend beyond the absolute expiration.

### Demo App (CacheSample/)

Three example classes in `Examples/`:
- `BasicExample` — CRUD operations and cache-aside pattern
- `ConcurrencyExample` — Multi-threaded concurrent access testing
- `PerformanceTest` — Benchmarks across different data sizes (1KB, 10KB, 100KB)

`Program.cs` auto-creates the database and cache table on first run.
