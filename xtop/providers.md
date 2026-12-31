# Data providers

The kernel samples the system through `SinfProvider` and composes extra
providers from plugins through `CompositeProvider`.

## SinfProvider

`src/core/providers/sinf/provider/` populates the shared model from
`xtop-addon-api::model`, with `provider/details/` mapping sinf's extended
types. The tree also holds
`provider/system_info.rs` for the initial system identity and
`provider/snapshot/{gpu,disk_io}.rs` for those snapshot mappings. Every
provider file stays at or under 100 lines.

`SinfProvider::try_new()` returns an error when sinf cannot initialize; the
composition root and the CLI propagate it. `new()` is tests-only.

- CPU usage, frequency and per-core identity from sinf; governor, min/max
  frequency, per-core temperature and package power from
  `System::cpu_details()`.
- Memory and swap totals/usage plus buffers, cache, shared, slab, PSI
  pressure, zram and NUMA from `System::memory_details()`.
- Disks, mount points and mount options from sinf; kind, inodes, SMART
  health and partitions in `SystemDetails::disks`.
- Disk I/O cumulative counters and derived rates.
- Network interfaces with cumulative byte counters, rates, packet/error/
  drop/multicast/collision counters, MTU and link speed; wireless SSID/
  signal, MAC, operational state, carrier, duplex and carrier changes in
  `SystemDetails::networks`; routes, DNS and open sockets from `Networks`.
  `sinf` is `0.1.3` (latest).
- Process table, thread counts (`Process::tasks`) and the extended
  per-process details (I/O, priority/nice, affinity, security context,
  cgroups, TCP usage, thread kind, open files, namespaces) for the kept
  processes.
- Load average and uptime.
- GPU identity/usage/memory from `sinf::gpu::Gpus`.
- System identity captured once at construction; user names from
  `sinf::user::Users`.
- Fallbacks under `src/core/providers/sinf/platform/` are limited to
  batteries (Linux/macOS/Windows), GPU (shared nvidia-smi probe plus Linux
  sysfs), macOS mount options, the Windows SID→RID process-user mapping
  and the unix process-user id string. Desktop and shell environment
  probing lives in `platform/shared/env.rs`.
- `platform/capabilities/` (`windows.rs` / `other.rs`, same surface)
  discriminates Windows placeholders and expensive probes without touching
  unix behavior: open-file lists are skipped on Windows (sinf walks the
  whole system handle table per process), thread counts come from
  `Process::thread_count()` instead of a per-PID thread scan, the quick
  `status cpu` warm-up is waited in full after Windows' slow PDH
  initialization, process `state` stays empty, a zero start time yields
  `run_time` 0, unavailable load average / GPU usage / GPU temperature
  become NaN (`n/a`/`null`) instead of zeros, and Windows refreshes sinf
  GPUs every tick by default (no name-only fast path there). Windows also
  relaxes expensive sinf cadences: CPU details every 5 s, components every
  30 s, snapshot routes/DNS cached 15 s (`details::NetworkMetaCache`), and
  the unix-only top-task refresh is skipped; other platforms keep the
  historical cadences.

Rate computation records byte counters as baselines and compares them over
elapsed time on the next refresh. GPU enumeration defaults to sinf's fast
name-only path (`Gpus::new_with_refreshed_names`) to avoid Vulkan/NVML at
startup; `XTOP_GPU_DETAILS=1` opts into full GPU usage/memory collection.
Component temperatures refresh every 5 s; CPU details refresh each tick.
One-shot `hardware`/`connections` commands call sinf directly instead of
building the full provider.

## Caches and detail budgets

Slow probes are cached instead of resampled every snapshot:

- batteries refresh every 15 s;
- the macOS mount-options fallback refreshes every 30 s and only runs when
  sinf supplies no options;
- the native GPU fallback refreshes every 30 s and only runs when sinf
  lists no GPUs.

Disk details refresh on a 30 s cadence. Per-tick process details are
bounded: scalar details for the top 50 processes, TCP accounting for the
top 3 and open-file lists for the top 10 (at most 32 paths each). Detail
rows are only emitted for processes actually collected within that budget.
Per-CPU details match `cpu_details` by `cpu_index`.

## Process cap

The provider sorts processes by CPU descending and truncates to a bound:

- default 200;
- override with `XTOP_MAX_PROCESSES`.

The plugin contract independently sorts and truncates in
`top_processes(n)`.

## System identity

Captured once:

- hostname;
- OS version;
- kernel version;
- desktop environment from `XDG_CURRENT_DESKTOP` or `DESKTOP_SESSION`
  (probed in `platform/shared/env.rs`);
- shell from `SHELL` or `ComSpec`;
- CPU model from the sinf brand string of the first logical core.

Sampled every refresh:

- package power in watts from Intel RAPL energy-counter deltas, with
  wrap-around-safe deltas and a first-sample baseline of `None`.

The value is never fabricated. An unreadable source yields `None` and resets
the baseline.

## CompositeProvider

Wraps a primary provider and a list of extras.

| Method | Rule |
|---|---|
| `refresh_all` | refresh primary and every extra |
| `snapshot` | primary, with empty `disk_io`/`batteries`/`gpus`/`sys_info` overlaid from extras |
| `disk_io` | primary if non-empty, else first non-empty extra |
| `batteries` | primary if non-empty, else first non-empty extra |
| `gpu_info` | primary if non-empty, else first non-empty extra |
| `system_info` | primary if hostname is non-empty, else first non-empty extra |
| `kill_process` | primary first, then extras |
| `add_extras` | replace the extras list |

`SystemDataProvider` defaults return empty vectors or `SystemInfo::default()`
so a plugin only overrides what it actually provides.

## Platform coverage

| Signal | Linux | macOS | Windows | Fallback |
|---|---|---|---|---|
| CPU usage / frequency | sinf | sinf | sinf | empty |
| Per-core temperature | coretemp when mapping is unambiguous | none per core | none per core | none |
| Aggregate temperature | sinf components | sinf components | thermal zones via sinf | none |
| Memory / swap | sinf | sinf | sinf | empty |
| Load average | sinf | sinf | n/a (sinf `Unsupported`) | empty |
| Disks | sinf | sinf | sinf | empty |
| Mount options | sinf | `mount` fallback | sinf | empty |
| Network interfaces and IPs | sinf | sinf | sinf | empty |
| Thread counts | sinf `Process::tasks` | sinf `Process::tasks` | sinf `Process::thread_count` | empty |
| Process state / open-file lists | real | real | empty / skipped | none |
| User names | sinf `Users` | sinf `Users` | sinf `Users`, SID→RID fallback | numeric uid |
| Batteries | `/sys/class/power_supply` | `pmset` | `GetSystemPowerStatus` (aggregate) | empty |
| GPU | sinf `Gpus`; nvidia-smi plus `/sys/class/drm` fallback | sinf `Gpus`; nvidia-smi fallback | sinf `Gpus` (DXGI usage/memory, refreshed each tick; no temperature); nvidia-smi fallback | empty |
| Package power | Intel RAPL | none | none | none |

## Honest data rules

- Missing sensor, battery or GPU data produces an empty state, never a
  synthetic value.
- Process fields the OS does not expose (user, command line, executable
  path — e.g. protected Windows processes or other users' processes without
  privileges) stay `None`: the TUI renders `?`, the headless table `-`, and
  JSON `null`/empty. Windows process state stays empty because sinf cannot
  read it.
- `SystemDetails.memory` is `None` unless sinf reports meaningful extended
  memory; process details never include zero-filled rows for processes
  outside the detail budget.
- GPU utilization for AMD/Intel on macOS and Windows is not available
  through a public API and is not fabricated.
- Per-core temperatures are only exposed where the sensor mapping is
  unambiguous.
- The first package-power sample after boot is `None` by design.

## Adding a platform probe

1. Add the module under `src/core/providers/sinf/platform/<os>/`.
2. Keep `cfg(unix)`, `cfg(windows)`, `cfg(target_*)`, `std::os::*`,
   `libc::` and `windows_sys::` inside `platform/` trees; the audit fails
   otherwise.
3. Return empty values on unsupported paths.
4. Wire the probe into the shared provider.
5. Add tests for parsing and fallback behavior.
6. Update `context/xtop/providers.md` and `api/data-model.md` if the data
   contract changes.
