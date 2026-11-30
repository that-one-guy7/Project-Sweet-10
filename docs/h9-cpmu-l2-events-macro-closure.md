# H9 CPMU L2-event macro: public-source consumer closure

## Scope

This note resolves one narrow item in the H9/T8010 migration inventory:
whether `HAS_CPMU_L2C_EVENTS` has a consumer in the public XNU source trees
that were scanned by Project Sweet-10.

This is a read-only source and CI-artifact review. It does not establish
T8010 PMU hardware behavior, an Apple product build setting, or use by
private/out-of-tree kernel extensions.

## Exact source identities

The repository's source locks identify these immutable public XNU commits:

| Source snapshot | Tag | Commit |
|---|---|---|
| Historical H9 reference | `xnu-7195.121.3` | `2a647cb3489890a0948eb7ee3a118307d39bb574` |
| Newer comparison candidate | `xnu-8796.141.3` | `1b191cb58250d0705d8a51287127505aa4bc0789` |

The relevant Git blob identities were read directly from Apple's repository:

| File | Blob SHA-1 | Relevant evidence |
|---|---|---|
| 7195 `H9.h` | `53143c7b6d8efbea630bf2afc32e96fd5ed161fb` | Line 36 defines `HAS_CPMU_L2C_EVENTS 1` |
| 7195 `H7.h` | `e1eafd91cfd0b8fbee65114ee0b460e4bbf4d9ba` | Line 37 defines the same macro |
| 7195 `H8.h` | `6a612a13a6975b0588b2f89455541de595d8e0ad` | Line 36 defines the same macro |
| 8796 `H13.h` | `22e8c4068d815da283e2bbd59c23bb5ee29b1066` | No definition found |

The comment beside the historical definition describes L2-cache events in
the core PMU. That comment is a source declaration, not evidence that the
kernel source actually consumes the macro or that the target hardware exposes
a particular event set.

## Guard-aware full-tree scan

The schema-v2 scanner is `tools/audit_h9_source_closure.py`. Its exact
workflow run was:

- PR #140 head: `58cef47aff5e3f6957e33c798ad9eb1454822c74`
- Workflow run: [44944287036](https://github.com/that-one-guy7/Project-Sweet-10/actions/runs/44944287036)
- Result: completed successfully; the job's source checkout, synthetic-test,
  scan, and artifact-upload steps all reported success.
- Artifact: `h9-source-closure-135c06770a79924dc92cdb1086e553eaed09f274`
  (artifact ID `14722877752`)
- Artifact ZIP SHA-256:
  `e8fc7d09346c12fd302222b12e188230a5d77bc9ced74655e84f1a7dc7a532bb`

The downloaded ZIP's SHA-256 was independently recomputed and matched the
GitHub artifact digest. The schema-v2 JSON reports:

| Scan | Candidate files | `HAS_CPMU_L2C_EVENTS` matches |
|---|---:|---|
| XNU 7195.121.3 | 3,508 | 2 occurrences in 2 files |
| XNU 8796.141.3 | 3,961 | 0 occurrences |

The two historical matches are exactly:

- `pexpert/pexpert/arm64/H7.h:37` — a preprocessor definition.
- `pexpert/pexpert/arm64/H8.h:36` — a preprocessor definition.

They are not code consumers. The scanner deliberately excludes the entry
`H9.h` itself from the historical reference search, so the H9 definition at
line 36 is not counted as a separate occurrence. The schema-v2 records also
show each H7/H8 definition under its respective header-guard `#ifndef`.

Therefore, within the scanner's candidate source/build-file scope, no
non-definition XNU consumer was found in either public source snapshot.
The newer H13 header also does not define the macro.

## Classification

**Public XNU result: declaration-only; no in-tree code consumer identified.**

This narrows the migration assessment: the macro is not currently supported
by evidence of an XNU 7195 or 8796 implementation branch that consumes it.
It should not be treated as a confirmed kernel-code migration blocker merely
because H9 declares it.

The underlying hardware and external integration questions remain open:

- whether a proprietary or out-of-tree PMU component consumes the declaration;
- whether product-specific/generated build inputs use it outside the scanned
  file set;
- which L2 PMU events are actually implemented and exposed by T8010; and
- whether the 20H392 build has any corresponding PMU configuration.

The scanner is lexical, not a C preprocessor or complete dependency analyzer.
It does not evaluate conditional expressions, expand macros, reconstruct
private/generated Apple inputs, inspect binary code, or discover external
KEXT consumers. A zero match is bounded source evidence, not proof that the
hardware feature is absent or unused everywhere.

## Project impact

Keep the actual T8010 L2-PMU capability **unresolved**. Do not infer event
support from the macro comment, and do not remove or change a feature flag
based on this scan alone. The result only refines the public-source consumer
classification.

M2 remains open: exact 20H392 Apple XNU provenance, product-specific build
inputs, and a reproducible target-relevant baseline are still unresolved.
No build, ABI, runtime, device, or SpringBoard compatibility is claimed.
The physical iPhone 7 remains on iOS 12.1.4.
