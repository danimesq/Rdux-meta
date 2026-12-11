# Redox engineering roadmap: pre-Dux and foundational guarantees

## Purpose

This document records the planned engineering work on the Redox-derived codebase that will precede and support the Rdux project. The goal is not merely to rename or rebrand a fork: it is to establish a thoroughly audited, broadly useful, reproducible, and increasingly self-hosting operating-system foundation.

The work is intended to improve Redox and its ecosystem where practical, while ensuring that Rdux can maintain necessary improvements independently if upstream does not accept them.

This is a roadmap and set of acceptance goals, not a claim that the work has already been implemented or that the guarantees have already been achieved.

## Sequencing prerequisite: ARM support

The planned **pre-Dux** terminology branch comes only after both of these milestones:

1. ARMv7 support is ready.
2. ARM64/AArch64 support is complete.

These are explicit sequencing prerequisites, not work that the terminology branch should silently assume. Their completion should be supported by documented build, boot, and hardware or emulator test evidence appropriate to each target.

## Workstreams

### 1. Security and codebase audit

Perform a systematic audit of the Redox-derived codebase and relevant repositories, including:

- kernel, bootloader, drivers, hardware abstractions, and userspace components;
- unsafe Rust, FFI boundaries, memory management, concurrency, and syscall handling;
- privilege boundaries, isolation, permissions, and service communication;
- dependency provenance, versions, licenses, and supply-chain risks;
- build scripts, CI workflows, installation/update paths, and generated artifacts;
- configuration defaults, error handling, logging, and failure recovery.

Findings should be recorded with affected repository and revision, file/location, context, severity, impact, proposed remediation, and verification evidence. Distinguish confirmed vulnerabilities from suspected issues, hardening opportunities, and design questions. Do not describe an audit as complete merely because automated scanners report no findings.

### 2. Hardware and driver support

Expand practical hardware support, prioritizing devices and configurations that can be tested and maintained.

Initial areas include:

- **Touchscreens:** controller support, input events, multitouch where available, calibration, and integration with the input stack.
- **Wi-Fi:** device discovery, firmware and driver integration, scanning, association, authentication, connection management, and recovery.
- **4G cellular modems:** device enumeration, modem control, SIM status, network registration, connection setup, data sessions, and recovery after disconnects.

Also evaluate the supporting requirements these devices may expose, such as USB host/device support, firmware loading, networking interfaces, power management, battery reporting, and suspend/resume behavior.

A driver is not considered supported merely because it compiles. Record tested hardware models and revisions, required firmware, supported capabilities, known limitations, and reproducible test procedures. Prefer a hardware compatibility matrix and physical-device testing, supplemented by emulation where appropriate.

### 3. Reproducible builds everywhere

The target is reproducibility across the complete distributable system, not just the kernel or one convenient CI artifact.

The scope should include, wherever applicable:

- kernel and bootloader;
- drivers, libraries, and userspace programs;
- compiler toolchains and build utilities;
- packages and package metadata;
- filesystem images, installation media, and complete disk images;
- release archives, update artifacts, and generated release metadata.

Establish a documented build environment and pin all relevant inputs: source revisions, dependencies, toolchain versions, external utilities, configuration, and build parameters. Normalize timestamps and other nondeterministic metadata where possible, control build paths, and identify sources of nondeterminism rather than masking unexplained differences.

**Acceptance goal:** independent clean builds, performed in separately provisioned environments from the same declared inputs, produce byte-for-byte identical outputs for every artifact designated reproducible.

Publish machine-readable manifests and cryptographic hashes for inputs and outputs. Where an artifact cannot yet be reproduced, explicitly identify it, explain why, and track the remaining work. Do not label the entire system reproducible while exceptions remain undocumented.

Reproducible builds establish that a result can be independently recreated from declared inputs. They do not, by themselves, prove that the source is benign, that the declared source was the source actually used for a particular installation, or that a running machine booted the verified artifact. Those require additional provenance, signing, and, where relevant, measured-boot mechanisms.

### 4. Full native system self-hosting

The long-term goal is for a Redox machine to rebuild the complete declared Rdux system from within the operating system itself: native toolchain, kernel, bootloader, drivers, libraries, userspace, mandatory packages, filesystem, and bootable release images.

This is deliberately broader than compiling applications on Redox, cross-compiling Redox on Linux, or using a Redox guest only to test binaries produced elsewhere. The build orchestrator, compiler toolchain, package recipes, filesystem/image tools, and release packaging must execute on Redox. The final image must be generated and validated without delegating build or image-assembly work to Linux, containers, WSL, or host-side helper processes.

The detailed workstreams, phased execution plan, architecture strategy, acceptance gates, and upstream references are maintained in [full-self-hosting-roadmap.md](full-self-hosting-roadmap.md). That document is the authoritative planning reference for this workstream.

The roadmap separates several guarantees that must never be conflated:

1. Native application compilation and self-hosted development.
2. Native package and complete system compilation.
3. Native filesystem, installer, and bootable-image generation.
4. Compiler/toolchain bootstrap through documented stages.
5. Independent reproducibility, provenance, and release verification.

A compiler bootstrap necessarily begins from a declared seed toolchain (Stage 0). The goal is to minimize, verify, and document that seed and rebuild successive stages, not to pretend a compiler can bootstrap from literally no executable seed. Host independence and bootstrap independence must be reported separately.

The work includes native build orchestration and Cookbook dependency closure; Rust, LLVM/Clang, GCC, binutils, assemblers, linkers, and associated runtimes; relibc/POSIX behavior and ELF loading; kernel memory management, controlled OOM behavior, scheduling, IPC, storage, and filesystem stability under compiler workloads; RedoxFS and native image-generation tools; and safe recovery from failed builds or installations.

The upstream self-hosted development documentation currently describes an incomplete workflow and records limitations that Rdux must measure and address. The upstream native-build matrix also lists Redox as experimental. The documented `FSTOOLS_NO_MOUNT=1` option means FUSE must not be treated as an unavoidable blocker without first testing the existing no-mount path and identifying which image-generation steps still depend on foreign-host execution.

**Acceptance goal:** from a clean, documented Redox installation and a disclosed Stage 0 seed, build the complete mandatory release profile inside Redox, create a bootable image natively, validate and boot that image, and publish logs, input manifests, toolchain-stage records, hashes, known exceptions, and recovery instructions. A separate Redox environment must be able to repeat the procedure.

Do not claim full self-hosting based only on a successful application compile, cross-build, CI run, or a green test suite. State the architecture, release profile, build revision, bootstrap seed, and evidence for every self-hosting claim.
## The pre-Dux branch

After ARMv7 support is ready and ARM64/AArch64 support is complete, create the **pre-Dux** branch for the terminology-removal work.

Its explicit initial objective is to remove the terms `master` and `slave` from applicable project terminology, including code, identifiers, comments, documentation, tests, scripts, configuration, and tooling.

This must be a contextual migration, not a blind global replacement. Each occurrence must be evaluated according to its actual meaning and protocol context. Replacements should be descriptive and technically accurate, preserve wire-level and hardware behavior, and include compatibility or migration handling where necessary.

The broader terminology audit must also search for other outdated, harmful, ambiguous, or technically inaccurate language, not just `master` and `slave`. Explicit search targets include `blacklist`/`whitelist` and related variants or compound identifiers; prefer precise alternatives such as `denylist`/`allowlist` where they accurately describe the intended meaning. Also review terms such as `grandfathered`, `sanity check`, and other context-sensitive wording. This is not a blind replacement list: inspect every match, preserve established technical meanings, and document the rationale for each replacement. Search case variants, plurals, prefixes/suffixes, identifiers, comments, documentation, tests, scripts, generated files, vendored code, and repository metadata. The existing terminology proposal in [ethical-and-technically-precise-terminology.md](ethical-and-technically-precise-terminology.md) provides initial guidance, including the IDE/PATA naming proposal.

The pre-Dux branch should keep changes reviewable and separable from unrelated driver, architecture, reproducibility, and self-hosting work. Where appropriate, submit focused improvements upstream; maintain technically justified changes in the fork if upstream declines them.

## Evidence and completion criteria

Every workstream should have explicit, reviewable evidence:

- **Architecture support:** build and boot results, test coverage, and documented target hardware or emulator configurations.
- **Audit:** a tracked findings report with remediation and verification status.
- **Drivers:** hardware compatibility records, functional tests, firmware requirements, and known limitations.
- **Reproducibility:** independent build logs, input manifests, and matching artifact hashes, with exceptions disclosed.
- **Self-hosting:** documented bootstrap stages and successful builds performed inside Redox, including the provenance of stage0 tools.
- **Terminology:** contextual search results, reviewed replacements, compatibility notes, and tests showing that behavior was preserved.

A green CI run is useful evidence, but it is not by itself proof of hardware support, complete security, reproducible builds, or full self-hosting.

## Guiding principles

1. **Prove, do not merely claim.** Every guarantee needs a testable acceptance criterion and published evidence.
2. **Preserve semantics.** Ethical terminology changes must not alter hardware or protocol behavior accidentally.
3. **Test real hardware.** Emulation is valuable but cannot replace physical-device validation.
4. **Make the entire chain visible.** Sources, dependencies, tools, build environments, and generated artifacts belong in the provenance story.
5. **Keep improvements upstreamable.** Prefer focused, well-documented changes, while preserving the fork's ability to maintain them independently.
6. **Disclose unfinished work.** A partially reproducible or partially self-hosting system should say exactly what remains external or unverified.

The intended result is a Redox-derived foundation that is auditable, useful on more hardware, reproducible across its complete release surface, and capable of building itself through a transparent bootstrap chain. The pre-Dux branch is one deliberate milestone within that larger engineering effort.
