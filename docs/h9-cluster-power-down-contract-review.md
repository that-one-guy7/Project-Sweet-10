# H9/T8010 CPU and cluster power-down contract review

## Scope and evidence boundary

This note compares the public XNU 7195.121.3 H9-era platform CPU power-down path
with the public XNU 8796.141.3 candidate. It focuses on the distinction between
turning off an individual CPU core and disabling power to an entire CPU cluster.

This is source-level research only. It does not establish the exact Apple source
or product build flags used by iOS 16.7.16 / 20H392, the runtime topology of
iPhone9,1, or the behavior of its private power-management implementation. No
device, firmware, partition, or boot state was accessed or changed.

Pinned source identities:

| Source | Commit | Relevant file | Git blob |
|---|---|---|---|
| XNU 7195.121.3 | `2a647cb3489890a0948eb7ee3a118307d39bb574` | `iokit/Kernel/arm/AppleARMSMP.cpp` | `9121b6bf65e347fe02904f2f295a69d64d07ce66` |
| XNU 8796.141.3 | `1b191cb58250d0705d8a51287127505aa4bc0789` | `iokit/Kernel/arm/AppleARMSMP.cpp` | `961e0d69d747a814f97cba6c63f077d2ad51e420` |
| XNU 7195.121.3 | same as above | `iokit/IOKit/IOPMGR.h` | `2a5457662609225e28c5650a67ddc701db92afb1` |
| XNU 8796.141.3 | same as above | `iokit/IOKit/IOPMGR.h` | `f08035d5771c1726159996fca62ed6a20eb4e0b9` |
| XNU 8796.141.3 | same as above | `pexpert/pexpert/pexpert.h` | `769a733a53f28002eb348b54f597f48393fe1607` |

## 1. XNU 7195: CPU-core disable, no cluster-power transition in PE_cpu_down

In XNU 7195.121.3, `PE_cpu_down()`:

1. Converts the target to a logical CPU ID.
2. Asserts that the target is not the boot CPU.
3. Calls `gPMGR->disableCPUCore(cpu_id)`.
4. Returns `false`.

The reviewed function does not broadcast `CPU_DOWN` itself and does not
request a cluster-level power transition. Its source comment describes it as
taking one secondary CPU core offline at runtime.

The separate `PE_cpu_machine_quiesce()` path is for system sleep/quiesce:
it disables a non-boot CPU core, broadcasts `CPU_DOWN`, and enters
`ml_arm_sleep()`. Do not conflate that path with the runtime `PE_cpu_down()`
routine.

Source: [XNU 7195 AppleARMSMP.cpp, PE_cpu_machine_quiesce and PE_cpu_down](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/iokit/Kernel/arm/AppleARMSMP.cpp#L309-L332).

## 2. XNU 8796: a separate cluster-power policy is added

The XNU 8796.141.3 implementation adds cluster-aware state and behavior:

- `cluster_power_supported` is a global Boolean initialized to `false`.
- `cpu_power_state_mask` tracks per-CPU power-state bits.
- `all_clusters_mask` and `online_clusters_mask` track cluster masks.
- `is_cluster_powering_down(cpu_id)` checks the target CPU's cluster and
  returns false if another CPU in that same cluster is still marked powered.
- `PE_cpu_down()` disables the individual core, broadcasts `CPU_DOWN`, and
  returns `cluster_power_supported && is_cluster_powering_down(cpu_id)`.

The returned Boolean is consumed by the generic XNU 8796 `cpu_sleep()`
path. That path passes it to `arm64_prepare_for_sleep()` after the reset
handler is cleared and cache-maintenance/barrier operations are performed.
This is the source-level connection between the platform's cluster-power
decision and the generic deep-sleep preparation path.

Sources:
- [XNU 8796 AppleARMSMP.cpp, cluster test and PE_cpu_down](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/iokit/Kernel/arm/AppleARMSMP.cpp#L361-L385)
- [XNU 8796 cpu.c, cpu_sleep](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/cpu.c#L306-L354)

### Cluster enable/disable callbacks

The same XNU 8796 file defines two additional platform hooks:

- `PE_cpu_power_disable(cpu_id)` clears the CPU's power-state bit. If
  cluster power is supported and no other CPU in that cluster remains
  powered, it broadcasts `CLUSTER_EXIT_REQUESTED`, clears the cluster's
  online bit, and calls `gPMGR->disableCPUCluster(cluster_id)`.
- `PE_cpu_power_enable(cpu_id)` sets the CPU's power-state bit. If cluster
  power is supported and the cluster is not marked online, it calls
  `gPMGR->enableCPUCluster(cluster_id)`, marks the cluster online, and
  broadcasts `CLUSTER_ACTIVE`.

These are distinct functions from `PE_cpu_down()`. Their definitions do
not prove when or whether a product invokes them; their call-site/lifecycle
binding remains a separate source-audit question.

The 8796 `IOCPUInitialize()` code builds `all_clusters_mask` from the
parsed topology and copies it to `online_clusters_mask`. Its source comment
says that iBoot powers up every cluster “at least for now.” This records an
assumption in that public source snapshot; it is not a measurement of the
iPhone 7 firmware or its final runtime topology.

Source: [XNU 8796 AppleARMSMP.cpp, initialization and cluster callbacks](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/iokit/Kernel/arm/AppleARMSMP.cpp#L170-L194).

## 3. The cluster-power feature gate is not a product configuration result

In XNU 8796.141.3, the initial assignment that enables cluster power by
default is inside `#if XNU_CLUSTER_POWER_DOWN`. Within that block, test
conditions can turn the default back off. The subsequent parse of the
`cluster_power` boot argument is outside the preprocessor guard and can
override the initialized Boolean.

The source-level gate therefore has multiple layers:

1. The build may or may not define `XNU_CLUSTER_POWER_DOWN`.
2. Test-related conditions inside that block can disable the default.
3. The later `cluster_power` argument parse can override the value.
4. The runtime topology and per-CPU state masks determine whether a particular
   cluster is considered eligible for power-down.

I checked the following public XNU 8796.141.3 configuration inputs for an
explicit `XNU_CLUSTER_POWER_DOWN` definition:

- `pexpert/pexpert/arm64/H13.h`
- `pexpert/pexpert/arm64/board_config.h`
- `pexpert/pexpert/arm64/apple_arm64_common.h`
- `config/MASTER`
- `config/MASTER.arm64`
- `config/MASTER.arm64.iPhoneOS`
- `makedefs/MakeInc.def`

No definition was found in those inspected files. This is deliberately a
bounded result, not a claim that no private build flag, generated header, or
external product input can define it. The exact 20H392 product setting remains
unknown.

## 4. IOPMGR already exposes cluster methods in both source generations

The public `IOPMGR` interface in both XNU 7195.121.3 and 8796.141.3
declares these methods as pure virtual:

- `enableCPUCluster(cluster_id)`
- `disableCPUCluster(cluster_id)`

The comments distinguish them from per-core operations:

- `disableCPUCore()` prepares a secondary core for power-down and disables
  external IRQ delivery; its comment explicitly says it does not itself cut
  power to the core.
- `enableCPUCluster()` restores power to a cluster when cluster-wide voltage
  rails are disabled.
- `disableCPUCluster()` disables cluster voltage rails and is documented as
  being called only after all CPUs in the cluster are already disabled.

This means the cluster methods are not a new IOPMGR interface addition in
XNU 8796: they are already present in the 7195 interface. What changes in the
reviewed AppleARMSMP implementation is that XNU 8796 adds explicit use of
those cluster callbacks in its power-state path.

Because the methods are pure virtual, a concrete IOPMGR implementation
hierarchy must provide them somewhere. The public interface does not identify
which private 19H422 class supplies the implementations.

Sources:
- [XNU 7195 IOPMGR.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/iokit/IOKit/IOPMGR.h#L48-L101)
- [XNU 8796 IOPMGR.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/iokit/IOKit/IOPMGR.h#L46-L99)
- [XNU 8796 pexpert.h declarations](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/pexpert/pexpert/pexpert.h#L410-L412)

## 5. What the target-native PMGR evidence does and does not show

The existing 19H422 target audit identifies the target-native
`com.apple.driver.AppleT8010PMGR` prelink record, its
`pmgr1,t8010` personality, and a required bundle-library relationship to
`com.apple.driver.ApplePMGR`. Its inspected prelink `__TEXT` header
string inventory includes CPU performance-state, voltage/clock, wakeup,
ACC-register, and AOP-register interfaces.

That recorded string inventory does not list literal method names
`enableCPUCluster` or `disableCPUCluster`. This is only a printable-string
non-match. The header's symbol tables are stripped, and a missing method-name
string does not prove the method is absent or unimplemented.

Artifact boundary:

- Target KernelCache SHA-256:
  `7b40304d4da951afb6c842477fdfe7ad141a304d32c25ade73d35eb14b238aee`
- Recorded 4,603-byte AppleT8010PMGR prelink `__TEXT` header SHA-256:
  `c903d96cb70e04cd7f8d48a096800af2853504e480e23e9bd87a1faef3303221`

This note relies on the recorded metadata and header-string inventory only.
It does not rely on the disputed executable-segment dump hash recorded in
the separate PMGR artifact-reconciliation work. No disassembly from that
unreconciled executable dump is used to infer cluster-method behavior.

See [the target AppleT8010PMGR static audit](iphone91-19h422-applet8010pmgr-binary-audit.md)
for the complete artifact and metadata record.

## 6. H9/T8010 migration classification

The historical XNU 7195 T8010 board block sets
`MAX_CPU_CLUSTERS=1`; H9 does not declare `HAS_CLUSTER`. The reviewed
XNU 8796 H13 profile does declare `HAS_CLUSTER` and describes a newer
multi-cluster CPU generation.

Do not equate the `HAS_CLUSTER` feature macro with the separate
`XNU_CLUSTER_POWER_DOWN` build gate. The reviewed 8796
`is_cluster_powering_down()` code uses the topology's cluster IDs, but
the exact product selection and runtime topology remain unknown. A
single-cluster H9 profile does not by itself prove that cluster power
callbacks are unnecessary, safe, or selected.

| Question | Finding | Status |
|---|---|---|
| Did the XNU 7195 runtime `PE_cpu_down()` request cluster power-off? | No; the reviewed function disables the core and returns false. | Positive source comparison |
| Does XNU 8796 add a cluster-power decision to `PE_cpu_down()`? | Yes; it broadcasts `CPU_DOWN` and returns the feature-gated last-CPU-in-cluster result. | Positive source evidence |
| Are cluster callbacks new to the 8796 IOPMGR interface? | No; both reviewed headers already declare them as pure virtual. | Positive source evidence |
| Is `XNU_CLUSTER_POWER_DOWN` selected by the exact 20H392 build? | Unknown; no definition was found in the inspected public configuration inputs. | Unresolved product build input |
| Does the 19H422 AppleT8010PMGR implement the required cluster callbacks? | Not established by metadata or the available string inventory. | Critical private implementation gap |
| Does the target's runtime topology/power state match the 8796 assumptions? | Not established by the extracted static DeviceTree. | Runtime behavior unknown |

## Decision and remaining evidence gaps

This review adds a concrete manual migration item to the sleep/power audit:
the platform-level CPU-down contract changed between XNU 7195 and 8796, and
the newer source can connect per-core shutdown to cluster-level power
management. The generic IOPMGR interface already contains cluster callbacks
in both source generations, but the exact target implementation and 20H392
build selection are still unknown.

Still needed for a stronger conclusion:

- The exact 20H392 Apple XNU source revision and product build inputs.
- The selected value/source of `XNU_CLUSTER_POWER_DOWN` for the donor build.
- A reliable target-native implementation mapping for the IOPMGR cluster
  callbacks, without treating missing strings as proof of missing methods.
- The actual call-site/lifecycle binding for `PE_cpu_power_enable()` and
  `PE_cpu_power_disable()`.
- The final runtime topology, power-state mask, and wake behavior.

This does not establish a target kernel build, CPU power transition, runtime
compatibility, or device boot. M2 and M4 remain open; SpringBoard has not
been reached. The physical iPhone 7 remains on iOS 12.1.4.
