# RedoxFS 0.9+ and multi-architecture rollout plan

**Status:** planning only. This document records sequencing and acceptance gates; it does not claim that ARMv7, RedoxFS 0.9+ on ARMv7, RISC-V, or AArch64 is complete.

**Planning baseline:** 2026-12-12.

## Objective

Complete ARMv7 first, validate and integrate the existing RedoxFS 0.9.1 ARMv7 build, and only then bring RISC-V and AArch64 to the same complete, consistently integrated state.

The intended end state is one maintained RedoxFS 0.9.1 line integrated by the bootloader and userspace across ARMv7, RISC-V, and AArch64, with kernel interfaces that match the filesystem's storage requirements. The existing codebase already compiles for ARMv7, so ARMv7 does not require a filesystem port or an architecture-only crate-version bump.

## Sequencing gates

### Gate 1: finish the current ARMv7 boot path

Reach the real ARMv7 kernel entry (`startup::kmain`) using the current bootloader dependency on RedoxFS 0.8.

- Keep the current dependency and lockfile stable while diagnosing the QEMU boot.
- Keep the ARMv7 VirtIO transport and its RedoxFS 0.8 disk adapter in the bootloader integration layer.
- Do not make a RedoxFS repository change merely to reach `kmain`.
- Require the canonical kernel-entry serial marker and all required bootloader CI jobs.
- Preserve the QEMU configuration, logs, and artifacts that prove the marker was reached.

This is a kernel-entry milestone, not a claim that the ARMv7 operating system is complete.

### Gate 2: complete the ARMv7 kernel, userspace ABI, and storage foundation

After kernel entry, complete the ARMv7 foundations required by a full operating system:

1. Kernel runtime: memory management, exceptions, interrupt/timer handling, context switching, syscall entry, and stable single-core operation.
2. Userspace ABI: ELF32 loading, compiler/runtime support, Relibc, and the required syscall/scheme interfaces.
3. Storage: platform transport, block-device exposure, and a usable storage scheme. QEMU VirtIO-MMIO and physical Allwinner H3 storage are separate integrations.
4. Build foundation: make the kernel, bootloader, Relibc and the initial userspace components build reproducibly for the ARMv7 Redox target.

This gate deliberately stops before declaring the ARMv7 system fully complete. The persistent root-filesystem acceptance test depends on integrating the existing RedoxFS 0.9.1 line with the ARMv7 bootloader and userspace, not on creating a new filesystem port. A kernel reaching `kmain` is only the first gate, not completion of the kernel runtime or the OS.

### Gate 3: validate the existing RedoxFS 0.9.1 ARMv7 build and integration prerequisites

Once the ARMv7 kernel/userspace ABI and storage interface are sufficiently established, validate the existing RedoxFS 0.9.1 codebase against the target integration requirements. This is an integration and verification gate, not a filesystem port: the software already compiles for ARMv7, and no RedoxFS source change or version bump is required merely to claim that compilation capability.

The reviewed RedoxFS line is crate version 0.9.1 and exposes an asynchronous `Disk` abstraction. Its core is conditionally `no_std`; separately verify the exact bootloader adapter, Redox userspace mount process, target dependencies, and tools. Do not confuse those integration checks with a need to make the filesystem compile for ARMv7.

Validate separately:

- the existing `no_std` ARMv7 build as a reproducible regression check, rather than as an uncompleted port;
- the Redox ARMv7 userspace build of the filesystem tools and their `std`, syscall, scheme, and storage dependencies;
- the async disk contract, including the generated `Send` variant and safe ownership of MMIO-backed state;
- create/open/read/write/unmount behavior on ARMv7;
- compatibility with existing filesystem images and the on-disk format.

Do not bump the crate version merely to label the work. Publish a new version only when implementation, tests, and release notes justify it.

### Gate 4: finish the complete ARMv7 system using RedoxFS 0.9.1

After the existing RedoxFS 0.9.1 userspace dependencies and the bootloader's 0.9.1 async-API integration pass their target tests, finish the persistent ARMv7 system:

1. Adapt the ARMv7 bootloader disk backend to the async RedoxFS API and validate the no_std executor, byte-count contract, MMIO ownership, and DMA lifetimes.
2. Validate kernel block-device and scheme interfaces against the actual RedoxFS userspace API and dependency graph. The kernel does not need to link the RedoxFS filesystem library directly.
3. Build the RedoxFS mount process and required tools for ARMv7 Redox userspace.
4. Create, mount, read, write, unmount, remount, reboot, and boot from a persistent ARMv7 RedoxFS root filesystem.
5. Preserve complete CI, QEMU, and physical-board evidence where available.

Only when this gate passes should ARMv7 be called a complete, persistent Redox system for the declared target profile.

### Gate 5: complete RISC-V and AArch64 against the updated stack

Only after the complete ARMv7 system is validated against the existing RedoxFS 0.9.1 line, bring RISC-V and AArch64 to the same full-system standard.

For each architecture:

- complete its bootloader-to-kernel handoff and kernel runtime;
- align kernel syscall, block-device, and scheme interfaces with the maintained RedoxFS userspace;
- build and run the maintained RedoxFS tools for that architecture;
- validate filesystem creation, mounting, persistent reads/writes, unmount, shutdown, and reboot;
- migrate and test its bootloader backend against the maintained RedoxFS line;
- publish architecture-specific CI and emulator or physical-device evidence.

Do not call an architecture complete because an old branch compiles or because it still uses a historical RedoxFS version.

## Dependency inventory at the planning baseline

This is a snapshot of inspected declarations, not a claim that the versions are mutually compatible:

| Repository / branch | Declared RedoxFS dependency |
| --- | ---: |
| Upstream `redox-os/bootloader` `master` | `0.8` |
| Upstream `redox-os/bootloader` `riscv-update` | `0.6.0` |
| Upstream `redox-os/bootloader` `aarch64-revival` | `0.5.0` |
| Upstream `redox-os/bootloader` `0.4.1` | Unknown: Cargo.toml could not be retrieved |
| Maintained `danimesq/bootloader` `main` | `0.8` |
| Maintained `danimesq/bootloader` `riscv-update` | `0.6.0` |
| Current ARMv7 handoff work | `0.8` |

The `0.4.1` row is intentionally unknown. Do not infer a dependency version from a branch name.

The crate version and on-disk format version are different. At the reviewed RedoxFS 0.9.1 revision, the crate version is 0.9.1 while the format constant remains `VERSION = 8`. An API migration does not, by itself, authorize an on-disk format change.

## Ownership boundaries

- **Bootloader:** pre-kernel transport, boot-time disk adapters, and the execution strategy needed to call the filesystem library in a no_std boot environment.
- **Kernel:** architecture runtime, syscalls, block-device drivers, and storage schemes/ring interfaces consumed by userspace. The kernel should not gain a direct RedoxFS library dependency merely because it exposes storage.
- **RedoxFS:** filesystem format and algorithms, generic disk abstraction, and host/Redox userspace tools. It consumes a stable storage interface rather than reimplementing platform drivers.
- **Rdux-meta:** cross-repository sequencing, compatibility gates, and evidence checklist.

## Completion evidence

For each architecture and dependency transition, record repository, branch, commit, Rust toolchain, target, lockfile, build/test results, QEMU or hardware configuration, serial kernel-entry logs, and filesystem create/mount/read/write/unmount/reboot results. Record on-disk compatibility and all known exceptions.

A green compile is not a boot. A boot to `kmain` is not a complete OS. A core library compiling for ARMv7 does not prove its Redox userspace mount process works there.

## Related plans

- [Redox engineering roadmap](redox-engineering-roadmap.md)
- [Bootloader RedoxFS 0.9+ migration plan](https://github.com/danimesq/bootloader/blob/main/docs/REDOXFS-0.9-MIGRATION-PLAN.md)
- [Kernel RedoxFS 0.9+ integration plan](https://github.com/danimesq/kernel/blob/main/docs/REDOXFS-0.9-KERNEL-INTEGRATION-PLAN.md)
- [RedoxFS ARMv7 integration plan](https://github.com/danimesq/RedoxFS/blob/main/docs/armv7-port-plan.md)
