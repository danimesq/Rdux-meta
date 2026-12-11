# Full self-hosting roadmap for Rdux

## Status and intent

**Status:** planning document. The milestones below are goals and acceptance criteria, not claims that Rdux or upstream Redox already satisfies them.

**Baseline reviewed:** 2026-12-10. Upstream documentation and build-system behavior change over time; re-check the linked sources before turning an assumption into an implementation task.

Rdux's long-term goal is to make the complete operating-system build reproducible from inside a running Redox-derived system. A Redox machine should be able to obtain or receive the declared source inputs, compile the toolchain and system components natively, assemble a complete bootable installation image, verify the resulting artifacts, and boot the system it just built.

This is broader than compiling ordinary applications on Redox. It is also broader than cross-compiling Redox on Linux, or using a Redox guest VM only to test binaries produced by a Linux-hosted build.

The target is **full native system self-hosting**: the build tools execute on Redox, the build graph produces the complete declared release, and the process does not delegate compilation or image assembly to a foreign host operating system.

This roadmap complements [the wider Redox engineering roadmap](redox-engineering-roadmap.md). It does not replace the separate work on architecture support, security, drivers, terminology, or reproducible builds.

## 1. Define the guarantees precisely

The project must report these capabilities separately. Passing one must never be presented as proof of another.

### 1.1 Application-native compilation

A compiler and its supporting tools run on Redox and produce Redox applications. This is useful developer functionality, but it does not prove that Redox can rebuild its own toolchain or system.

### 1.2 Self-hosted development

A Redox installation contains a usable development environment and can build, install, and test selected packages from within the operating system. It may still rely on a toolchain or image that was prepared externally.

### 1.3 Native package and system compilation

The build orchestrator and package recipes execute on Redox and compile the packages required by a declared system profile. Build execution must not silently delegate to a Linux host, a container, or a prebuilt host-side helper.

### 1.4 Native image and release generation

The Redox environment can turn its build outputs into a complete bootable disk image or installation medium, including filesystem creation/population, partition metadata where applicable, bootloader installation, and release packaging.

### 1.5 Toolchain bootstrap

The system can rebuild its compiler toolchain through documented bootstrap stages. The provenance and trust assumptions of the initial stage must remain visible.

A self-hosting compiler necessarily starts from some seed compiler or equivalent trusted bootstrap artifact. Therefore, "from scratch" must not be misrepresented as "from no executable seed whatsoever." The engineering goal is a small, auditable, documented bootstrap seed and a repeatable path from that seed to the current toolchain.

### 1.6 Reproducible and independently verifiable output

Independent builds from the same declared inputs should produce matching artifacts wherever deterministic output is designated as a release requirement. This is a separate guarantee from self-hosting: a build can run entirely on Redox and still be non-reproducible, or be reproducible while running on Linux.

### 1.7 Two independent dimensions

Track at least these two dimensions in every status report:

| Dimension | Question | Evidence |
| --- | --- | --- |
| Host independence | Did all compilation, packaging, and image-generation steps execute on Redox? | Build logs, process/tool inventory, isolated Redox build environment, and absence of host-side build delegation |
| Bootstrap independence | What prebuilt seed binaries and external inputs were trusted, and can the chain rebuild them? | Stage manifests, source revisions, hashes, provenance, and successful bootstrap-stage rebuilds |

A successful Redox-native build may still use prebuilt stage0 tools. That is a legitimate intermediate milestone when disclosed, not full bootstrap closure.

## 2. Current upstream baseline and important distinctions

The current upstream Redox Book describes self-hosted development as incomplete and explains a workflow in which an existing build system prepares a Redox image containing the Cookbook recipe. The resulting Redox environment can then bootstrap its build system and build or install recipes from inside Redox.

The same documentation currently lists Redox OS as experimental in the native-build support matrix. It also records a limitation in the native GCC configuration: the GCC built to run on Redox is configured as a hosted compiler rather than the cross-compiler used by the external build environment. The documented workaround is to use Clang as the default compiler. These are important concrete gaps to track, not reasons to dismiss the existing work.

The upstream build documentation also describes FUSE in its image-building flow. However, the configuration reference documents `FSTOOLS_NO_MOUNT=1`, which tells the installer not to use FUSE to create images. Rdux must test and extend the available no-FUSE path before claiming that FUSE is an unavoidable architectural blocker. The actual requirement is to eliminate dependencies on **foreign-host execution** from the complete native image pipeline, not to ban a particular library by name.

Upstream already has meaningful self-hosted development infrastructure. Rdux should build on it, measure what works, document gaps, and contribute focused fixes upstream where practical. Do not describe the current upstream implementation as either "nothing" or "complete self-hosting."

## 3. Workstreams

### 3.1 Native developer environment and build orchestration

Make the Redox installation a reliable development workstation for the full system build.

Required capabilities include:

- A native shell and core utilities sufficient to run the build scripts without relying on Linux-specific behavior.
- Git or an equivalent supported source-fetching workflow, archive tools, patch tools, text utilities, and network/TLS support.
- GNU Make or the chosen build orchestrator, plus the required build-system scripting runtimes.
- Cargo and Rust development utilities needed by the actual recipe graph.
- C/C++ build utilities such as CMake, Ninja, Meson, Autoconf, Automake, pkg-config, and their transitive requirements where used.
- Native process execution, environment handling, job control, signals, pipes, temporary files, file locking, permissions, symlinks, and filesystem semantics required by build scripts.
- A clean and documented way to configure build directories, caches, source mirrors, parallelism, and logs.
- Recovery from interrupted builds and safe cleanup that does not destroy the currently bootable system or irreplaceable source changes.

Audit every Cookbook command and recipe for hidden assumptions about Linux paths, shell behavior, package managers, host utilities, container runtimes, or host-mounted directories. Port, replace, or explicitly isolate those assumptions.

The build graph must distinguish tools that execute on the **build machine** from binaries being produced for the **target system**. In a native Redox build these roles may refer to the same architecture, but they are still different dependency roles. Avoid confusing build-time executables with target artifacts.

**Acceptance criteria:**

- A fresh Redox installation can bootstrap the documented development environment using only declared Redox packages and documented source inputs.
- The build orchestrator can inspect dependencies, resume safely, log failures, and rebuild selected recipes without relying on Linux-host utilities.
- The environment can build a representative mix of Rust and C/C++ packages and run their tests natively.
- Build logs identify every external input and every executable tool used.

### 3.2 Compiler and toolchain self-hosting

Treat compiler support as a chain of interdependent components, not simply the presence of a `rustc` executable.

Inventory and support the toolchain components actually required by the release build:

- Rust compiler, Cargo, standard library, target specification, compiler runtime, and associated build tools.
- LLVM components used by Rust or directly by the project, including Clang, linker tools, archivers, and required utilities.
- GCC and its runtime/libraries where the project needs them, including a clear distinction between a compiler hosted on Redox and a compiler that cross-compiles to other targets.
- Binutils or equivalent object inspection, assembly, linking, and archive tools.
- NASM or other assemblers required by boot or low-level components.
- Linkers, link scripts, ELF tools, debuggers, symbol tools, and binary utilities needed by the build and verification pipeline.
- C/C++ headers, compiler runtimes, sysroots, and standard libraries for supported target combinations.

For every compiler, record:

1. Where the compiler executable runs.
2. Which host ABI and runtime it requires.
3. Which target triples and object formats it can produce.
4. Which linker and sysroot it uses.
5. Whether it can compile itself or the next stage.
6. Which patches or downstream configuration changes Rdux carries.
7. Which upstream changes have been proposed, accepted, rejected, or are still pending.

Do not assume that upstreaming every patch is a prerequisite for self-hosting. Upstream support reduces maintenance cost and should be pursued when practical, but Rdux must be able to maintain necessary downstream patches when upstream does not accept them. Keep every downstream patch narrowly scoped, documented, and periodically reconciled with upstream.

The compiler bootstrap must be staged and testable:

- **Stage 0:** a declared seed toolchain with pinned provenance and cryptographic hashes.
- **Stage 1:** toolchain components rebuilt natively using Stage 0.
- **Stage 2:** the Stage 1 toolchain rebuilds the toolchain again.
- **Stage N:** additional stages only where needed to establish the required trust and reproducibility properties.

Record exactly which stage built each compiler and runtime artifact. Do not call a compiler "self-hosted from source" without disclosing the seed used to start the chain.

**Acceptance criteria:**

- The supported release toolchain runs natively on Redox.
- The selected Rust and C/C++ compiler paths build representative real components of the operating system.
- The documented compiler bootstrap stages complete on Redox without invoking a foreign-host compiler.
- Rebuilding a later stage succeeds using the previous stage, and the provenance of the initial seed is preserved.
- Cross-compilation support, where required, is tested separately from native compilation.

### 3.3 relibc, POSIX behavior, process model, and executable loading

Large compiler and build-system workloads exercise much more than basic system calls. The goal is not to claim universal POSIX compatibility; it is to implement and test the precise semantics required by the supported toolchain and build graph.

Audit and improve, where required:

- `fork`, `exec`, `wait`, process groups, sessions, and process lifecycle behavior.
- Signals, signal masks, interruption, child-process handling, and terminal/job-control behavior.
- Pipes, sockets, shared memory, file descriptors, descriptor inheritance, and synchronization.
- Threads, pthread interfaces, TLS, atomics, futex-like primitives where applicable, and runtime support.
- `mmap`, memory protection, file-backed mappings, allocation behavior, and page-fault handling.
- ELF loading, dynamic linking, relocations, symbol lookup, shared libraries, and compiler/runtime ABI compatibility.
- Filesystem operations, directory traversal, metadata, file locking, atomic rename, timestamps, permissions, symlinks, and large source trees.
- Error codes, edge cases, partial I/O, interrupted operations, and behavior relied upon by common build tools.

Use relibc and the relevant kernel, runtime, and loader components as one compatibility surface. A libc wrapper cannot compensate for a kernel semantic that is missing or incorrect.

Maintain a test matrix based on actual toolchain failures and real build workloads. Add focused regression tests before or alongside fixes. Include stress tests for large numbers of files, child processes, threads, file descriptors, and concurrent build jobs.

**Acceptance criteria:**

- The selected toolchain and build utilities pass their relevant tests on Redox.
- Common configure/build/test workflows complete without unexplained host-specific workarounds.
- Regression tests cover previously failing syscall, libc, loader, and process semantics.
- Unsupported or partially supported behavior is documented accurately.

### 3.4 Kernel stability and resource management under compiler workloads

A compiler bootstrap can create sustained memory pressure, large temporary files, thousands of filesystem operations, and high process/thread counts. The system must fail predictably and recover safely when resources are exhausted.

Audit:

- Physical and virtual memory allocation, address-space management, page tables, page faults, and memory protection.
- Allocation failure paths in the kernel, drivers, userspace services, and runtime libraries.
- Out-of-memory policy, including which process or operation is affected and how the system preserves essential services.
- Scheduler fairness, process/thread lifecycle, synchronization, and deadlock behavior.
- File descriptor and process limits, resource cleanup, temporary-file cleanup, and recovery after interrupted builds.
- Storage pressure, disk-full handling, metadata exhaustion, and safe write/rename behavior.
- Kernel and userspace service behavior under high IPC volume and parallel builds.

Do not define OOM handling as "never panic" without specifying the invariant. The required behavior is controlled failure: a failed allocation or killed build must not corrupt filesystem state, leave unrecoverable locks, silently publish partial packages, or take down unrelated essential services.

Build workloads should be used as stress tests, not just synthetic microbenchmarks. Test serial and parallel compilation, large translation units, link-time memory peaks, repeated incremental builds, and intentionally constrained memory/storage configurations.

Performance work in the microkernel architecture should be measurement-driven. Profile IPC, filesystem service traffic, scheduler latency, TLB/address-space costs, storage throughput, and metadata-heavy workloads. Optimize bottlenecks such as buffering or I/O batching only with regression tests that preserve isolation and correctness.

**Acceptance criteria:**

- Long builds complete reliably on the documented minimum supported build configuration.
- Resource exhaustion produces controlled, diagnosable failures and does not corrupt the build tree or bootable installation.
- Repeated and parallel build stress tests show no unresolved deadlocks, hangs, or kernel panics.
- Performance claims include workload, hardware/VM configuration, and before/after measurements.

### 3.5 Native filesystem, package, and bootable-image generation

A complete self-hosted build must produce a bootable artifact without a Linux process mounting or populating the image on its behalf.

Audit the full image pipeline:

1. Collect completed packages and their metadata from the Cookbook output.
2. Resolve the exact package set for the selected release profile.
3. Create the target filesystem image and its metadata.
4. Populate the filesystem deterministically with the selected package contents.
5. Create or update partition tables and disk layout where the artifact requires them.
6. Install and configure the appropriate Redox bootloader and boot files.
7. Generate disk images and installation/live media in supported formats.
8. Write manifests, hashes, signatures, and release metadata.
9. Validate the final artifact and boot it in a controlled test environment.

The native toolchain must support the required RedoxFS operations, including creation, population, inspection, cloning, resizing, and integrity checks as needed. It must not assume that a filesystem can only be assembled by mounting it through a Linux FUSE process.

Evaluate existing tools and configuration paths first. The upstream build configuration documents a no-mount mode through `FSTOOLS_NO_MOUNT=1`; verify what that mode already supports, what still runs on the host, and whether the same implementation can run natively on Redox. Extend or replace individual components only where an evidenced gap remains.

The image pipeline must also handle:

- Partition table formats and alignment requirements used by supported boot modes.
- BIOS/UEFI boot files and bootloader installation for supported targets.
- RedoxFS formatting, population, metadata, and optional encryption handling.
- ISO/live-media generation and disk-image packaging.
- Image sizing, sparse-file behavior, offsets, checksums, and safe overwrite rules.
- Reproducible ordering and metadata normalization.
- Validation that the generated image is structurally correct and actually boots.

A host-side QEMU process may be used to launch a Redox guest for testing, provided that the guest itself performs the build and image-generation work. The emulator is a test harness, not a substitute build host. For strict proof, the Redox builder must not access host-mounted source or output directories or call host-side scripts/tools to complete the build.

**Acceptance criteria:**

- A Redox-native command creates the complete declared bootable disk image and/or installation medium.
- The image-generation path does not require Linux FUSE, Podman/Docker, WSL, or host-side filesystem population.
- The generated image passes filesystem and partition validation and boots successfully.
- The build manifest accounts for all packages, boot files, and generated artifacts.

### 3.6 Cookbook and complete dependency closure

The Cookbook must become capable of building the complete declared release profile from sources available to the Redox builder.

For each recipe and build dependency, record:

- Source repository or archive, immutable revision, and checksum.
- License and provenance.
- Build-time dependencies versus runtime dependencies.
- Whether the recipe is built from source or supplied as a prebuilt package.
- Build and test commands, environment requirements, and generated outputs.
- Host-tool assumptions and architecture-specific conditions.
- Whether the recipe is part of the mandatory release profile or optional.

A package that is silently copied from a prebuilt Linux-hosted artifact is not source-built by the native system. Such packages may be permitted during early bootstrap, but they must be marked as external binary inputs and removed from the final source-build acceptance profile or explicitly retained as a disclosed exception.

Create a machine-readable build manifest for every run. Make dependency graphs inspectable and detect accidental host tools, undeclared network fetches, non-hermetic build inputs, and reuse of stale artifacts.

Support both clean builds and incremental builds. A clean build is the authoritative release gate; incremental builds are developer convenience and must not conceal stale outputs or missing dependencies.

The network may be used by Redox to fetch declared source inputs. Network access does not make the build non-native. However, source revisions and checksums must be pinned, and a source-cache or offline mode should be available for independent rebuilds.

**Acceptance criteria:**

- Every mandatory package in the release profile has an audited recipe and declared dependency closure.
- The full profile builds from source on Redox, except for explicitly declared Stage 0 bootstrap inputs.
- No mandatory package is silently obtained from a host-generated binary cache.
- The build manifest can identify exactly which sources and tools produced each package.

### 3.7 Recovery, maintenance, and safe iteration

A self-hosting machine must not become impossible to repair when it rebuilds a broken system component.

Design a recovery strategy that does not require the build environment to overwrite its only bootable copy:

- Preserve a known-good bootable image or recovery partition where practical.
- Support building to a separate output disk, partition, or image file.
- Verify the new image before making it the default boot target.
- Keep source trees and build logs recoverable after a failed installation.
- Document a rollback path and test it regularly.
- Provide a way to boot external recovery media or another known-good system.
- Make updates and boot-entry changes transactional where feasible.

The upstream self-hosted development documentation warns about the lack of a recovery point and recommends preserving a clean image. Rdux should treat robust recovery as a first-class requirement rather than relying on manual rescue as the normal workflow.

**Acceptance criteria:**

- A deliberately broken build or installation can be recovered without losing the source tree or the last known-good system.
- A candidate image is not promoted to the default boot target before validation.
- Recovery procedures are tested and documented for every supported installation mode.

## 4. Phased execution plan

The following sequence is a dependency-aware roadmap. A phase may overlap with independent work, but its exit criteria must be demonstrated before later phases are declared complete.

### Phase 0 — Baseline inventory and host-dependency audit

- Reproduce the existing upstream self-hosted workflow from a clean installation.
- Record what is built externally, what runs inside Redox, and what is merely installed as a prebuilt binary.
- Inventory every tool, script, recipe, compiler stage, image utility, and host-side invocation.
- Build a dependency graph for the selected release profile.
- Classify every gap as compiler/toolchain, kernel, relibc/runtime, filesystem, build orchestration, image generation, recovery, or verification.
- Publish a compatibility matrix and a list of unresolved blockers.

**Exit:** a reproducible baseline report with exact commands, revisions, logs, external dependencies, and known failure points.

### Phase 1 — Stable Redox development workstation

- Make the shell, source-control tools, build utilities, and development packages usable in a fresh Redox installation.
- Improve crash recovery, storage management, logs, and build interruption handling.
- Port or fix the native bootstrap workflow.
- Establish repeatable Rust and C/C++ application compilation on Redox.

**Exit:** a Redox installation can build and test representative applications and selected OS packages without Linux-hosted compilation.

### Phase 2 — Native compiler and runtime foundation

- Fix the compiler, linker, loader, relibc, and kernel gaps exposed by real build workloads.
- Build the supported native toolchain and required runtimes.
- Establish Stage 0/Stage 1/Stage 2 compiler bootstrap reports.
- Test compiler self-build and cross-target functionality separately.

**Exit:** the declared compiler toolchain can be rebuilt natively through the documented bootstrap stages.

### Phase 3 — Complete native package build

- Audit and complete Cookbook recipes for the mandatory release profile.
- Remove hidden host-tool assumptions and unexplained prebuilt package dependencies.
- Make clean and incremental native builds robust.
- Add package-level tests and provenance manifests.

**Exit:** every mandatory package for the declared release profile is built from source inside Redox, apart from disclosed Stage 0 seed inputs.

### Phase 4 — Native image and installer pipeline

- Complete no-FUSE/native filesystem population and RedoxFS tooling.
- Implement or port partitioning, bootloader installation, ISO/disk-image creation, and validation tools.
- Make image generation deterministic where possible.
- Build candidate images separately from the active system.

**Exit:** Redox creates and validates its complete bootable installation artifacts without a foreign build host.

### Phase 5 — Full system self-rebuild and reboot

- Start from a clean, documented Redox development installation.
- Fetch or provide the declared source inputs.
- Build the complete release profile using the native compiler/toolchain.
- Generate the bootable image from within Redox.
- Verify the image and boot it in a separate test environment.
- Preserve logs, manifests, hashes, and the exact bootstrap seed.

**Exit:** the machine has demonstrably built the complete declared Redox release from inside Redox and successfully booted the result.

### Phase 6 — Bootstrap minimization and independent verification

- Reduce the Stage 0 seed to the smallest practical, documented set.
- Rebuild successive compiler and build-tool stages.
- Reproduce the build in a second independently provisioned Redox environment.
- Compare artifact hashes and explain any remaining nondeterminism.
- Verify source provenance, licenses, signatures, and build manifests.
- Publish all unavoidable exceptions and trust assumptions.

**Exit:** an independent reviewer can reproduce the documented native bootstrap and verify the resulting release artifacts from the declared inputs and seed.

## 5. Architecture strategy

Use the most mature and testable architecture as the initial reference builder. Do not confuse an architecture being supported as a **cross-compilation target** with that architecture being able to **self-host its own build**.

For each supported architecture, track separately:

- Can Redox boot and run reliably on this architecture?
- Can its native compiler toolchain run on this architecture?
- Can it compile applications for itself?
- Can it cross-compile for other architectures?
- Can it build the complete OS and its own bootable image natively?
- Can it reproduce and verify that image?

The existing Rdux architecture roadmap, including ARMv7 and ARM64/AArch64 work, remains an independent prerequisite and workstream. Once the reference self-hosting pipeline is reliable, extend the same acceptance tests to additional architectures according to hardware availability and upstream maturity.

A successful x86_64 self-hosted build must not be advertised as proof of ARMv7, AArch64, or RISC-V self-hosting.

## 6. Release acceptance gate: what "fully self-hosted" means

Rdux may claim **full native system self-hosting for a named architecture and release profile** only when all of the following are true:

- The build starts from a documented Redox installation and declared Stage 0 inputs.
- The build orchestrator, compilers, linkers, package tools, and image-generation utilities execute on Redox.
- The kernel, bootloader, required runtime components, userspace, mandatory packages, and bootable image are built from the declared source revisions.
- No Linux host, container, WSL environment, or foreign-host helper performs compilation, packaging, filesystem population, or image generation.
- No undeclared prebuilt host binary is used. Any Stage 0 seed is listed with provenance, hashes, and purpose.
- All build-time and runtime dependencies for the declared profile are accounted for.
- The generated artifact passes filesystem, partition, bootloader, and boot tests.
- The build can be repeated from a clean environment, and its output differences are either absent or explicitly explained.
- Logs, source manifests, toolchain-stage records, artifact hashes, known exceptions, and recovery instructions are published.
- A separate Redox environment can independently repeat the procedure.

Testing inside a Redox guest running under QEMU is valid evidence that compilation and image generation execute on Redox, as long as the guest is genuinely doing the work and does not delegate to host tools or shared host build directories. For a stronger deployment claim, also test on supported physical hardware.

Use precise status labels:

- **Not started:** no implementation evidence.
- **In progress:** work exists, but exit criteria are not met.
- **Partial:** some targets or components pass, with documented exceptions.
- **Verified:** all phase-specific exit criteria pass for the stated architecture and profile.
- **Regressed:** a previously verified criterion no longer passes.

Never use "100% self-hosted" without stating the architecture, profile, build revision, Stage 0 seed, and verification evidence.

## 7. Relationship to reproducible builds and supply-chain security

Self-hosting, reproducibility, source provenance, and runtime integrity are related but distinct.

- **Self-hosting** establishes where the build tools execute.
- **Reproducible builds** establish whether independent builds from declared inputs produce identical outputs.
- **Source provenance** establishes which source revisions and dependencies were used.
- **Artifact signing** establishes who attested to a particular artifact and whether it was modified after signing.
- **Measured or verified boot** can provide evidence about what was actually loaded during startup.

Reproducibility does not prove that the source is benign. A malicious or deliberately vulnerable source tree can reproduce perfectly. Nor does a reproducible build alone prove that a particular machine booted the verified artifact.

Rdux should connect self-hosting to the existing complete-system reproducible-build roadmap: use locked sources, input manifests, deterministic package and image generation, independent rebuilds, cryptographic hashes, and signed release metadata. Preserve the ability to inspect and audit the seed toolchain and every bootstrap transition.

## 8. Reporting and contribution rules

Every self-hosting task or pull request should state:

- The phase and workstream it advances.
- The exact upstream and Rdux revisions involved.
- Whether the change affects host tools, target binaries, or both.
- The architecture and release profile tested.
- The tools and bootstrap stage used to build it.
- Any host dependency removed, added, or still required.
- Tests executed and their results.
- Performance measurements when performance is part of the claim.
- Known limitations, compatibility impact, and rollback/recovery plan.

Prefer small, reviewable contributions. Keep compiler, libc, kernel, Cookbook, filesystem, and image-builder changes separable where possible. Submit generally useful fixes upstream when practical, but do not make the Rdux roadmap dependent on upstream accepting every change.

A documentation update, a CI cross-build, a successful application compile, or a green test suite is not by itself proof of full system self-hosting. Each claim must match the evidence and the exact acceptance gate above.

## 9. Upstream references

These links describe the upstream baseline and relevant implementation surfaces. They are references to be rechecked, not endorsements that every listed feature is complete.

- [Redox Book: Self-hosted Development](https://github.com/redox-os/book/blob/master/src/self-hosted.md) — current self-hosted development workflow, incomplete-status note, and known caveats.
- [Redox Book: Native Build](https://github.com/redox-os/book/blob/master/src/building-redox.md) — native build support matrix and external build prerequisites.
- [Redox Book: Advanced Build](https://github.com/redox-os/book/blob/master/src/advanced-build.md) — toolchain and host build details.
- [Redox Book: Build System Reference](https://github.com/redox-os/book/blob/master/src/build-system-reference.md) — Cookbook, recipes, build outputs, and build commands.
- [Redox Book: Configuration Settings](https://github.com/redox-os/book/blob/master/src/configuration-settings.md) — including `FSTOOLS_NO_MOUNT` and image-generation settings.
- [Redox build system](https://github.com/redox-os/redox) — main build orchestration repository.
- [relibc](https://github.com/redox-os/relibc) — C library and POSIX compatibility surface.
- [RedoxFS](https://github.com/redox-os/redoxfs) — filesystem and host-side tooling implementation.

---

**Long-term outcome:** a Redox machine can rebuild the complete declared Rdux system, produce its own bootable installation media, verify the result, and boot it again, with a transparent bootstrap chain and no hidden Linux build host.
