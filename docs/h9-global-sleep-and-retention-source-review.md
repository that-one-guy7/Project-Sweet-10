# H9/T8010 global sleep and retention migration review

## Scope and evidence boundary

This note reviews the public XNU sleep/idle source path for the historical
T8010/H9 profile and compares it with the pinned XNU 8796.141.3 candidate.
It separates the global deep-sleep coordination mechanism from newer
cluster and architectural-retention feature guards.

This is a read-only source and metadata review. It does not prescribe
register programming, boot changes, device operations, or firmware changes.
It does not establish that the exact iOS 16.7.16 / 20H392 product build uses
the public 8796.141.3 source or any particular H13 configuration.

Pinned public source identities:

- XNU 7195.121.3 commit:
  `2a647cb3489890a0948eb7ee3a118307d39bb574`
- XNU 8796.141.3 commit:
  `1b191cb58250d0705d8a51287127505aa4bc0789`

The repository source locks identify 7195 as the historical H9 reference and
8796 as a candidate source-review baseline, not as exact Apple source for the
20H392 KernelCache.

## 1. Target-side facts are limited

The hash-verified iPhone9,1 / D10AP / 19H422 flattened DeviceTree summary
records:

- `/cpus/cpu0`: `state = running`, compatible with
  `apple,hurricane-zephyr`.
- `/cpus/cpu1`: `state = waiting`, with the same compatible.
- The six listed CPU clock properties on cpu0
  (`timebase-frequency`, `bus-frequency`, `memory-frequency`,
  `peripheral-frequency`, `fixed-frequency`, and `clock-frequency`)
  are eight-byte zero values.

Raw DeviceTree SHA-256:
`39331154d60f05923da0b2c5dc9ac6395da6a8276f0952e997dbdcfa81c2420e`.

These are properties of the extracted 19H422 static component, not a
runtime tree. The two entries do not prove the final online CPU count, and
the zero clock properties do not supply usable timebase or bus frequencies.

The historical XNU 7195 T8010 board block includes H9.h and sets
`MAX_CPUS = 3` and `MAX_CPU_CLUSTERS = 1`. Those are compile-time
capacity/configuration values, not a claim that three CPUs appear in the
19H422 DeviceTree or become online.

## 2. H9 and H13 select different sleep-related feature sets

The pinned H9.h declares:

- `__ARM_GLOBAL_SLEEP_BIT__ = 1`
- `__ARM_16K_PG__ = 1`
- `__ARM_KERNEL_PROTECT__ = 1`
- `__ARM_PAN_AVAILABLE__ = 1`

H9.h does **not** declare `HAS_CLUSTER`,
`HAS_RETENTION_STATE`, `HAS_CONTINUOUS_HWCLOCK`, or
`HAS_ACNTVCT`. The T8010 board block includes H9.h and sets the
single-cluster maximum noted above.

The newer H13.h in XNU 8796 explicitly declares
`HAS_CLUSTER`, `HAS_RETENTION_STATE`,
`HAS_CONTINUOUS_HWCLOCK`, and `HAS_ACNTVCT`, as well as the
same global sleep-bit macro. H13 is a comparison profile only; it is not
evidence for T8010, and it must not be treated as the exact T8015/20H392
product configuration.

Source references and blob identities:

| Source | Blob SHA-1 | Relevant lines |
|---|---|---:|
| 7195 H9.h | `53143c7b6d8efbea630bf2afc32e96fd5ed161fb` | 32–48 |
| 7195 board_config.h | `0990f9885ea9adb9ca453e3a57241f0d0155fa78` | 71–82 |
| 8796 H13.h | `22e8c4068d815da283e2bbd59c23bb5ee29b1066` | 34–43, 70–86 |

## 3. The global sleep-bit coordination mechanism persists

Both reviewed XNU snapshots define `arm64_stall_sleep` when
`__ARM_GLOBAL_SLEEP_BIT__` is selected.

The sleep coordinator clears this flag and performs a DMB before allowing
other CPUs to continue toward sleep. Other CPUs wait on the flag with WFE.
The source comment explains the reason: the deep-sleep control is a global
register rather than a per-CPU register. If a CPU enters ordinary idle WFI
while the global deep-sleep state is enabled, the source warns of a hang or
memory corruption on wake.

The relevant source structure is present in both tags:

- XNU 7195 `cpu.c`: boot-CPU release at lines 967–971; secondary-CPU
  wait and rationale at lines 1000–1015.
- XNU 8796 `cpu.c`: boot-CPU release at lines 1047–1051; secondary-CPU
  wait and rationale at lines 1092–1107.

This is a meaningful continuity finding: the global coordination protocol
was not removed from the reviewed newer source. It remains a source-level
requirement whenever that feature macro is selected. It does not prove that
the private target power controller, reset path, or wake sequence matches.

## 4. ACC_OVRD and retention guards must remain separate

In both reviewed `machine_routines_asm.s` snapshots, the
`arm64_prepare_for_sleep` deep-sleep branch is guarded by
`__ARM_GLOBAL_SLEEP_BIT__`. It updates the ACC override state for deep
sleep, including the source-defined L2-flush, SRM, link, and CPM power-down
policy bits.

The newer source retains that common sequence, but two additional controls
are independently guarded by `HAS_RETENTION_STATE`:

- `ACC_OVRD_disPioOnWfiCpu`
- `CPU_OVRD_disWfiRetn`

Those additions appear in the reviewed H13 header, but not in the H9 header.
They must not be inferred from the existence of the global sleep bit.

The `HAS_CLUSTER` branch in this assembly function is also separate: it
masks IRQ/FIQ for the non-deep-sleep path and is skipped when the function
is entered for deep sleep. H13 declares `HAS_CLUSTER`; H9 does not, and
its historical board block specifies one cluster.

Relevant source locations:

- XNU 7195 `machine_routines_asm.s`: lines 777–787
  (`HAS_CLUSTER` idle branch), 789–805 (global deep-sleep sequence and
  retention guard), and 831–838 (CPU override and retention guard).
- XNU 8796 `machine_routines_asm.s`: lines 868–880
  (`HAS_CLUSTER` idle branch), 882–898 (global deep-sleep sequence and
  retention guard), and 924–931 (CPU override and retention guard).

The XNU 8796 `APPLEVIRTUALPLATFORM` branch has a separate PSCI/HVC
path. It is not evidence for the physical iPhone9,1 path.

## 5. The generic CPU-down routine also changed

The compared `cpu_sleep()` bodies are not identical:

- XNU 7195 switches to the kernel translation table in this function,
  clears the per-CPU user-debug pointer, performs the KPC/monotonic
  down calls, cleans caches, asks the platform expert to take the CPU down,
  then enters `arm64_prepare_for_sleep`.
- XNU 8796 does not contain that same explicit
  `pmap_switch_user_ttb(kernel_pmap)` call at this location. It conditionally
  calls `arm_debug_set(NULL)`, adds a KPERF per-CPU timer stop, and has an
  APPLEVIRTUALPLATFORM-specific argument form for
  `arm64_prepare_for_sleep`.

Pinned source references:

- [7195 cpu.c, cpu_sleep](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/cpu.c#L297-L335)
- [8796 cpu.c, cpu_sleep](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/cpu.c#L306-L354)
- [7195 cpu.c, global sleep coordination](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/cpu.c#L967-L1029)
- [8796 cpu.c, global sleep coordination](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/cpu.c#L1047-L1125)
- [7195 machine_routines_asm.s](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/machine_routines_asm.s#L777-L838)
- [8796 machine_routines_asm.s](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/machine_routines_asm.s#L868-L931)

The changed CPU-down bookkeeping is a manual migration item. This source
comparison does not establish whether the explicit translation-table switch
was moved to another caller, whether a target-specific implementation
replaces it, or which optional KPC/KPERF paths are enabled in a product build.

## 6. Migration classification

| Contract | Source-level finding | Classification |
|---|---|---|
| Global sleep coordination | H9 and 8796 both retain the global stall/release protocol when the global sleep bit is selected. | Shared mechanism; target power/wake semantics still unverified |
| ACC deep-sleep policy | Common ACC override sequence remains under the global sleep-bit guard. | Candidate source continuity; exact target register semantics unverified |
| Architectural retention | H13 selects additional retention-state controls; H9 does not declare that feature. | High risk; do not inherit H13 flags |
| Cluster-specific idle masking | H13 selects the cluster branch; historical H9 uses a one-cluster board block and does not declare HAS_CLUSTER. | High risk; keep distinct from deep-sleep path |
| CPU-down bookkeeping | The generic `cpu_sleep()` body changed between tags. | Manual source/implementation review required |
| Clock/timebase | The 19H422 CPU0 frequency fields listed above are zero. | Unresolved; do not substitute XNU 8796 fallback values |

## Decision and remaining evidence gaps

The best-supported conclusion is narrow: the global sleep-bit coordination
concept and common ACC deep-sleep sequence persist from the historical H9
source into the public XNU 8796 candidate, while cluster and architectural
retention behavior are separately selected by newer feature macros. The
generic CPU-down bookkeeping also changed and needs a separate review.

Still unknown:

- The exact private Apple source and product build flags for 20H392.
- The exact 19H422 private PMGR/power-controller implementation and its
  relationship to the generic XNU CPU-down callbacks.
- Target-specific wake/reset-vector, cache-coherency, and power-domain
  behavior.
- Whether the extracted 19H422 DeviceTree values are preserved in the final
  runtime tree.
- Runtime sleep, wake, retention, CPU online state, and timebase behavior.

No build, device operation, firmware change, or runtime test is claimed.
The physical iPhone 7 remains on iOS 12.1.4.
