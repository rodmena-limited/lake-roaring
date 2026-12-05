# lake-roaring

**Lake Kernel MOD-03: compressed row-ordinal bitmaps.** `lake-roaring` holds sets of 32-bit or 64-bit row ordinals as Roaring bitmaps and serialises them in the cross-language Portable Roaring format.

Status: specification version 1.0 (5 December 2026). Nothing is implemented yet; this repository is where the module gets built.

## Start here

Read these in order. Together they are everything needed to build this module without the other teams.

| Step | Document | What it gives you |
| --- | --- | --- |
| 1 | [spec/PROJECT.md](spec/PROJECT.md) | What the lake kernel is for and how the 13 modules fit together |
| 2 | [spec/COMMON-CONTRACT.md](spec/COMMON-CONTRACT.md) | Rules every module obeys: system requirements, shared definitions, registries, CI gates. Binding |
| 3 | [spec/MODULE-SPEC.md](spec/MODULE-SPEC.md) | This module's wire layout, Python API, requirements and golden vectors. Binding |
| 4 | Reference model (below) | Executable Python version of the rules, to seed your tests |

## What to build

- One C11 library exposed to CPython 3.13 or later as one extension module. Suggested names: distribution `lake-roaring`, import package `lake_roaring`.
- The public API exactly as listed under "Python API" in the module specification.
- No file, socket or HTTP access, no threads, and no import or link of any other `lake-*` module (REQ-SYS-001, REQ-SYS-012). Shared algorithms are vendored and pinned by the vectors in the Common contract, section 3.
- Identical bytes on x86_64 and aarch64, and identical behaviour on default and free-threaded CPython builds (REQ-SYS-009, REQ-SYS-010).

## Where it fits

Tier 2: compression, deletes, schema change and batched reads. Maintain path, step 1 (Delete).

- `lake-kmerge` reads this module's 64-bit serialised bitmaps directly and applies the validation list in REQ-ROR-005, so the wire layout and that list are a shared contract.
- Bitmaps travel in `lake-frame` frames of payload type ROARING32 (`0x04`) or ROARING64 (`0x05`).

## Definition of done

The module is done when it passes the five CI gates in the Common contract, section 6:

1. **Golden vectors:** output matches the frozen hex fixtures byte for byte on x86_64 and aarch64.
2. **Differential property tests:** at least 10,000 randomised inputs agree with a pure-Python reference model.
3. **Fuzzing under sanitisers:** every decode or deserialise entry point, under ASAN and UBSAN, with no leak, out-of-bounds access or undefined behaviour.
4. **Concurrency stress:** sixteen threads for 10 seconds, on the default and the free-threaded build.
5. **Integration scenarios:** every cross-module scenario that names this module.

Scenarios that name this module (Common contract, section 7):

- **I-4** Delete: bitmap serialised, then merge with deletes.

## Open decisions

These design choices are written into the specification but still await the owner's confirmation. Build to the specification as written, and do not freeze fixtures that depend on one of them until it is closed.

| ID | Choice in the specification | Alternative under consideration |
| --- | --- | --- |
| D2 | `lake-kmerge` parses Roaring bytes itself; no module links another. | Allow `lake-kmerge` to link the public C API of `lake-roaring`. |
| D9 | Concurrent calls on one object block on a per-object lock (REQ-SYS-009). | Raise `RuntimeError` on concurrent use instead. |

## Reference model

A pure-Python model of this module's rules is included. It is a starting point for the gate 2 reference model, not a finished one: it favours clarity over speed and does not cover every API. Where the model and the specification disagree, the specification wins; report the difference.

| File | What it does |
| --- | --- |
| [spec/roaring_ref.py](spec/roaring_ref.py) | Canonical serialiser and strict parser for the 32-bit and 64-bit layouts, cross-checked against CRoaring through `pyroaring`. Prints the golden vectors. |

```sh
pip install pyroaring
python3 spec/roaring_ref.py
```

## Working rules

- **What is binding.** Wire layouts, requirement text, status names and golden vectors are normative. Sections titled Notes or Guidance are advice.
- **Cite requirement IDs.** Tests, commits and reviews refer to them, for example `REQ-ROR-001`.
- **Gaps and contradictions.** Open an issue in this repository with the requirement ID in the title. Do not patch the documents under `spec` locally; they are replaced as a whole when a new version is issued.
- **Shared definitions.** Payload types, stream kinds, logical types, hash bytes and predicate semantics change only in the Common contract, for every team at once.

## Suggested layout

This layout is a suggestion, not a requirement.

```
src/             C11 sources and headers
lake_roaring/    CPython extension glue and the importable package
tests/golden/    frozen hex fixtures from the specification
tests/property/  differential tests against the reference model
fuzz/            one harness per decode or deserialise entry point
spec/            the hand-over documents and reference model
```

## Sibling repositories

| Module | Repository |
| --- | --- |
| MOD-01 | [lake-frame](https://github.com/rodmena-limited/lake-frame) |
| MOD-02 | [lake-zonemap](https://github.com/rodmena-limited/lake-zonemap) |
| MOD-03 | [lake-roaring](https://github.com/rodmena-limited/lake-roaring) (this repository) |
| MOD-04 | [lake-codec](https://github.com/rodmena-limited/lake-codec) |
| MOD-05 | [lake-sketch](https://github.com/rodmena-limited/lake-sketch) |
| MOD-06 | [lake-fst](https://github.com/rodmena-limited/lake-fst) |
| MOD-07 | [lake-kmerge](https://github.com/rodmena-limited/lake-kmerge) |
| MOD-08 | [lake-schema](https://github.com/rodmena-limited/lake-schema) |
| MOD-09 | [lake-compact](https://github.com/rodmena-limited/lake-compact) |
| MOD-10 | [lake-s3coalesce](https://github.com/rodmena-limited/lake-s3coalesce) |
| MOD-11 | [lake-s3writer](https://github.com/rodmena-limited/lake-s3writer) |
| `datashard` | [DataShard](https://github.com/rodmena-limited/DataShard) |
