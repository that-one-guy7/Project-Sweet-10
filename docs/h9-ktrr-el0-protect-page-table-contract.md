# H9 KTRR and EL0 kernel-protect page-table contract review

## Scope

This is a source-level comparison of the historical T8010/H9 configuration in public XNU 7195.121.3 against the public XNU 8796.141.3 candidate. It separates four mechanisms that are easy to conflate:

1. hardware kernel-integrity selection (KTRR versus CTRR);
2. the `__ARM_KERNEL_PROTECT__` EL0/EL1 mapping and translation policy;
3. the secure-pmap `XNU_MONITOR` build selection; and
4. the board-level `PMAP_CS` / `PMAP_CS_ENABLE` values.

It also records a concrete page-table-descriptor difference between the reviewed source snapshots. This is not an implementation recipe and does not establish which paths Apple selected in the 20H392 product build.

## Pinned source identities

The tag refs were dereferenced through Apple's public XNU Git repository:

| Snapshot | Annotated tag object | Commit |
|---|---|---|
| `xnu-7195.121.3` | `f3fc7232a1920ad0937107ef105912edf37d0d8d` | `2a647cb3489890a0948eb7ee3a118307d39bb574` |
| `xnu-8796.141.3` | `f625db25f47631424dc62ac1c3414b6e530f7e8a` | `1b191cb58250d0705d8a51287127505aa4bc0789` |

Both annotated tag objects report unsigned tag signatures. The following file blob IDs were read from the corresponding tag trees:

| Source file | XNU 7195.121.3 blob | XNU 8796.141.3 blob |
|---|---|---|
| `pexpert/pexpert/arm64/H9.h` / `H13.h` | `53143c7b6d8efbea630bf2afc32e96fd5ed161fb` | `22e8c4068d815da283e2bbd59c23bb5ee29b1066` |
| `pexpert/pexpert/arm64/apple_arm64_common.h` | `0dc69b246e6258eb784093c61c0d7221016d0768` | `db2bb2978d5966fc3f63f21829ac51c7141a8d36` |
| `pexpert/pexpert/arm64/board_config.h` | `0990f9885ea9adb9ca453e3a57241f0d0155fa78` | `945453413cd8f055449a654639fbea6a083e74cc` |
| `osfmk/arm64/arm_vm_init.c` | `728ee8c27bf31f60189373796dc9c9f16508114c` | `d89b0f19cff72967d8f83d22c75ebd916c14f00a` |
| `osfmk/arm64/proc_reg.h` | `545142ba414bc24566d703351de6c1d61210a251` | `133b07fd6155e84414048a2fbee39bb3ac1a2fbe` |
| `osfmk/arm64/start.s` | `f783e7538c03f65d7030cc2a6a5585073b66484d` | `e5336e5a1cce791baefa1e96c8dc5ae71c79a605` |
| `osfmk/arm64/machine_routines_asm.s` | `89ab400089001b547795fe05f3b9ec197f365aef` | `2449334f5c970c7678b70a3dbfdecb3f6c4fe94b` |

## The configuration mechanisms are distinct

### H9 / T8010 in XNU 7195

The historical H9 header defines:

- `HAS_KTRR=1`;
- `__ARM_KERNEL_PROTECT__=1`;
- `NO_MONITOR=1`, with the header comment “No EL3 for this CPU -- ever”.

The T8010 board block includes H9.h and sets `MAX_CPUS=3` and `MAX_CPU_CLUSTERS=1`. It sets `PMAP_CS=1` and `PMAP_CS_ENABLE=0` only inside `#if DEVELOPMENT || DEBUG`. The audited T8010 block does not itself define `XNU_MONITOR`.

### H13 / T8101 contrast in XNU 8796

The H13 header defines `HAS_CTRR=1`; it does not define `__ARM_KERNEL_PROTECT__` in the reviewed header. The T8101 board block includes H13.h and sets `MAX_CPUS=8`, `MAX_CPU_CLUSTERS=2`, `PMAP_CS=1`, `PMAP_CS_ENABLE=1`, and `XNU_MONITOR=1` (“Secure pmap runtime”).

H13/T8101 is a contrast profile only. It is not an identified T8015 product configuration, and it is not a replacement for H9/T8010.

### Do not collapse the names

The shared `apple_arm64_common.h` maps `HAS_CTRR` to `KERNEL_INTEGRITY_CTRR` first, and otherwise maps `HAS_KTRR` to `KERNEL_INTEGRITY_KTRR`. These are separate integrity modes.

The other settings are not aliases:

- `__ARM_KERNEL_PROTECT__` gates a particular EL0/EL1 kernel-mapping and translation policy.
- `XNU_MONITOR` selects the secure-pmap runtime path in the board configuration.
- `NO_MONITOR` is the CPU-profile comment about the absence of an EL3 monitor; it is not the same macro as `XNU_MONITOR`.
- `PMAP_CS` and `PMAP_CS_ENABLE` are separate board-level values. The H9 T8010 block's debug/development values differ from the T8101 block's values.

The source declarations do not establish the effective preprocessor result for the private 20H392 product build.

## KTRR and CTRR share some integrity plumbing, but not all mechanisms

### Shared integrity-mode paths

In both reviewed source snapshots:

- `alloc_ptpage()` disables static page-table allocation unless either `KERNEL_INTEGRITY_KTRR` or `KERNEL_INTEGRITY_CTRR` is defined. When static allocation is enabled, it draws from the `ropagetable` region in `DATA_CONST`, which is protected read-only/non-executable during VM protection finalization.
- `arm_replace_identity_map()` is compiled for either integrity mode. Its comment explains the need to avoid executable block mappings crossing the KTRR boundary.
- `vm_prot_finalize()` has a KTRR-or-CTRR block that tightens permissions on `__LAST,__pinst`, `__LASTDATA_CONST`, and `__KLD,__text`, then tightens `DATA_CONST` after the other regions. The source comment explains that static page tables live in `DATA_CONST` on KTRR-enabled systems and become immutable.

These shared conditional paths do not make KTRR and CTRR interchangeable.

### KTRR-specific privileged-register wrappers

The reviewed `start.s` defines KTRR-only wrappers for writes to VBAR_EL1, TCR_EL1, TTBR1_EL1, and SCTLR_EL1. Under `KERNEL_INTEGRITY_KTRR`, the wrappers route through `pinst_set_*` helpers; the `#else` branches issue the corresponding direct `msr` instruction.

The reviewed `machine_routines_asm.s` similarly routes `set_mmu_ttb_alternate`, `set_vbar_el1`, and `set_tcr` through KTRR-specific `pinst_*` helpers only when `KERNEL_INTEGRITY_KTRR` is defined. The other branch writes the register directly.

Thus a CTRR-selected configuration follows a different source branch from a KTRR-selected configuration for these operations. This is a source-level distinction only; it does not establish the private implementation or exact register policy of the 20H392 donor.

## `__ARM_KERNEL_PROTECT__` has separate page-table effects

The `__ARM_KERNEL_PROTECT__` code in `arm_vm_init.c` is not the KTRR/CTRR selector:

- It enables the helper routines that prepare separate EL0 and EL1 kernel mappings for the exception vectors.
- The mappings are populated at the alternate exception-vector address, followed by barriers and a VBAR_EL1 switch.
- The page-granular mapping code adds the non-global (`NG`) attribute to PTEs and block entries when this macro is enabled.
- `machine_routines_asm.s:set_mmu_ttb` makes EL1-mode ASIDs odd under this macro.
- In XNU 8796, the kernel/user TBI routines are guarded by `!__ARM_KERNEL_PROTECT__`; enabling this macro therefore also changes which TBI setup branches are available.

H9 explicitly declares this macro. The reviewed H13 header does not. That difference is separate from H9's KTRR versus H13's CTRR selection and from the T8101 board block's `XNU_MONITOR` selection.

## Concrete 7195-to-8796 page-table descriptor change

The source comparison found a specific change in the page-table construction path.

In XNU 7195.121.3:

- `arm_vm_map()` creates a new L1 table descriptor using `ARM_TTE_VALID | ARM_TTE_TYPE_TABLE`, without an explicit `ARM_TTE_TABLE_AP_USER_NA` attribute.
- The reviewed `init_ptpages()` call sites pass `0` or `ARM_DYNAMIC_TABLE_XN` as their table attributes.

In XNU 8796.141.3:

- `proc_reg.h` defines `ARM_TTE_TABLE_AP_USER_NA=1`, with the table-AP field shift and `ARM_TTE_TABLE_AP(x)` helper.
- `arm_vm_map()` adds `ARM_TTE_TABLE_AP(ARM_TTE_TABLE_AP_USER_NA)` to newly created L1 table descriptors.
- Multiple kernel `init_ptpages()` call sites pass this same user-no-access table-AP attribute, including the kernel and physmap ranges.

This establishes that the reviewed newer source explicitly applies a table-level user-access restriction in places where the reviewed 7195 source did not supply that named attribute. It does not, by itself, prove the final hardware permission state of a built kernel or identify the exact reason for the change.

## Page-table update ordering also changed

The 7195 page-granular protection helper handles the recursive page-table mapping with a `recursive_pte` / `recursive_ptmp` special case and an optional deferred following PTE.

The 8796 source introduces `update_or_defer_tte()`. Its comment explicitly describes deferring the recursive TTE and, when needed, the following TTE so that marking `DATA_CONST` read-only cannot make a page-table region read-only before the remaining mapping updates complete. The caller stores deferred entries at the end, using release atomic stores; debug/development builds also flush the TLB to expose premature permission revocation.

This is a concrete source-level evolution in protection-finalization ordering. It is not evidence that the 7195 path is defective or that the 8796 implementation can be selected unchanged for T8010.

## Migration classification

| Area | Evidence-backed result | Remaining question |
|---|---|---|
| Hardware integrity | H9 selects KTRR in the historical header; H13 selects CTRR in the contrast header. Shared integrity-mode plumbing exists, but privileged-register wrappers differ. | What exact integrity mode and helper implementation are selected by the target-specific product build? |
| EL0/EL1 kernel protection | H9 declares `__ARM_KERNEL_PROTECT__`; the reviewed H13 header does not. The macro gates alternate exception mappings, NG attributes, odd EL1 ASIDs, and TBI policy. | What target-specific mapping, exception-vector, and ASID policy is required by the 20H392-era source? |
| Page-table access attributes | 8796 explicitly applies `ARM_TTE_TABLE_AP_USER_NA` to kernel table descriptors and initialization ranges; the reviewed 7195 call sites do not. | Which exact table attributes and table-walk permissions are required for T8010? |
| Protection finalization | Both integrity modes share several RNX/finalization paths; 8796 uses a generalized two-entry deferred-TTE mechanism with release stores. | Which source-level and product-build changes are required to preserve safe finalization on T8010? |
| Secure pmap / code-signing flags | H9's debug/development T8010 block has `PMAP_CS_ENABLE=0`; T8101 sets it to 1 and selects `XNU_MONITOR=1`. | What are the effective release settings and corresponding target-side services? |

## Evidence boundary and project impact

- The target-native 19H422 KernelCache reports XNU 8020.241.44~1 / `RELEASE_ARM64_T8010`; it is not the 20H392 donor kernel.
- The 20H392 donor KernelCache reports XNU 8796.142.1.703.8~1 / `RELEASE_ARM64_T8015`.
- Public `xnu-8796.141.3` is a source-review candidate, not proven to be the exact source used for 20H392. Its public ARM64 machine list omits both T8010 and T8015.
- H13/T8101 is not the donor's identified T8015 board profile.
- No product-resolved configuration, exact Apple source export, reproducible T8010 build, runtime page-table state, ABI compatibility, hardware operation, or SpringBoard boot is established.

This review refines the H9/T8010 manual migration classification. It does not close M2 or establish a supported T8010 configuration. The physical iPhone 7 remains on iOS 12.1.4; no device or firmware state was accessed or changed.

## Pinned source references

- [XNU 7195.121.3 H9.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/pexpert/pexpert/arm64/H9.h)
- [XNU 7195.121.3 board_config.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/pexpert/pexpert/arm64/board_config.h)
- [XNU 7195.121.3 apple_arm64_common.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/pexpert/pexpert/arm64/apple_arm64_common.h)
- [XNU 7195.121.3 arm_vm_init.c](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/arm_vm_init.c)
- [XNU 7195.121.3 proc_reg.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/proc_reg.h)
- [XNU 7195.121.3 start.s](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/start.s)
- [XNU 7195.121.3 machine_routines_asm.s](https://github.com/apple-oss-distributions/xnu/blob/xnu-7195.121.3/osfmk/arm64/machine_routines_asm.s)
- [XNU 8796.141.3 H13.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/pexpert/pexpert/arm64/H13.h)
- [XNU 8796.141.3 board_config.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/pexpert/pexpert/arm64/board_config.h)
- [XNU 8796.141.3 apple_arm64_common.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/pexpert/pexpert/arm64/apple_arm64_common.h)
- [XNU 8796.141.3 arm_vm_init.c](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/arm_vm_init.c)
- [XNU 8796.141.3 proc_reg.h](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/proc_reg.h)
- [XNU 8796.141.3 start.s](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/start.s)
- [XNU 8796.141.3 machine_routines_asm.s](https://github.com/apple-oss-distributions/xnu/blob/xnu-8796.141.3/osfmk/arm64/machine_routines_asm.s)
