# RedoxFS 0.9+ and multi-architecture rollout plan

**Status:** planning only. This document records sequencing and acceptance gates; it does not claim that ARMv7, RedoxFS 0.9+ on ARMv7, RISC-V, or AArch64 is complete.

**Planning baseline:** 2026-12-13.

## Objective

Bring ARMv7 to a working Redox system on the physical Orange Pi One (Allwinner H3) using the already-working RedoxFS 0.8 integration first. The current ARMv7 bring-up does not require RedoxFS 0.9.1, an async-API migration, a RedoxFS source change, or a crate-version bump.

Only after Redox is already booting and operating on the Orange Pi should the project schedule a separate migration of the bootloader and relevant userspace components to the existing RedoxFS 0.9.1 line. After that updated ARMv7 stack is complete, bring RISC-V and AArch64 to the same full-system standard and align them with the maintained RedoxFS line.

The RedoxFS 0.8 code used by the current bootloader already compiles for ARMv7 without changes to the RedoxFS repository. Keep that proven integration stable while completing the platform.

## Sequencing gates

### Gate 1: finish the current ARMv7 QEMU kernel handoff

Reach the real ARMv7 kernel entry (`startup::kmain`) through the production bootloader, retaining RedoxFS 0.8.

- Keep the existing RedoxFS 0.8 dependency and matching lockfile/tooling.
- Keep the current ARMv7 VirtIO-MMIO transport and RedoxFS 0.8 adapter in the bootloader.
- Do not migrate the bootloader to RedoxFS 0.9.1 as part of the QEMU handoff work.
- Do not change RedoxFS source or version merely to reach `kmain`.
- Require the canonical kernel-entry serial marker and all required bootloader CI jobs.
- Preserve the QEMU configuration, logs, and artifacts that prove the marker was reached.

**Gate 1 validation (2026-12-13):** the production ARMv7 bootloader reached the real kernel entry on QEMU virt with RedoxFS 0.8. Bootloader CI run [49061162966, attempt 6](https://github.com/danimesq/bootloader/actions/runs/49061162966) completed with all seven jobs successful. The serial evidence includes PAGE TABLE LIVE MAPS VERIFIED, the complete TTBR0/TLBIALL barrier sequence, PAGE TABLE ACTIVE, PERCPU READY, DEVICES READY, KMAIN ENTERED, and entry into the scheduler. This closes the QEMU kernel-handoff gate only. The test's initfs is intentionally an 8-byte magic-only fixture, so a later bootstrap-entry assertion fails after kmain; userspace execution is not part of this acceptance test. Gate 2 (a Redox system booting and operating on the physical Orange Pi One) remains open.

This is a kernel-entry milestone, not a claim that the ARMv7 operating system is complete.

### Gate 2: make Redox run on the physical Orange Pi

Use the stable RedoxFS 0.8 integration while completing the ARMv7 hardware path for the Orange Pi One / Allwinner H3.

- Complete the board-specific boot chain, memory map, interrupt controller, timer, serial console, storage transport and persistent root-filesystem path.
- Bring up the kernel runtime and enough userspace/storage services for the installed Redox system to boot and operate on the board.
- Validate persistent filesystem create, mount, read, write, unmount and reboot behavior with the current RedoxFS 0.8 integration.
- Preserve serial logs, boot media/image details, kernel/bootloader commits and hardware test notes.

The acceptance condition for this gate is an actually running Redox system on the physical Orange Pi, not merely a successful cross-build or QEMU boot.

### Gate 3: schedule the later RedoxFS 0.9.1 integration

Only after Gate 2 is satisfied should the project migrate the bootloader and relevant Redox userspace consumers to the existing RedoxFS 0.9.1 line.

This is an API-integration project, not an ARMv7 port of the filesystem. The existing RedoxFS 0.9.1 codebase already compiles for ARMv7; its asynchronous `Disk` API and target-specific dependency graph must be integrated and validated by its consumers.

Validate separately:

- the exact 0.9.1 `no_std` ARMv7 build as a regression check;
- the Redox ARMv7 userspace build of filesystem tools and their `std`, syscall, scheme and storage dependencies;
- the async disk contract, including generated `Send` futures and safe ownership/lifetimes for MMIO-backed state;
- create/open/read/write/unmount behavior on ARMv7;
- compatibility with existing filesystem images and the on-disk format.

Do not bump the crate version merely to label the integration. Publish a new version only when a change to RedoxFS implementation, tests and release notes justifies it.

### Gate 4: complete the updated ARMv7 system with RedoxFS 0.9.1

After the physical Orange Pi system works with RedoxFS 0.8 and the 0.9.1 consumer migration passes its own tests:

1. Adapt the ARMv7 bootloader disk backend to the async RedoxFS 0.9.1 API and validate the executor boundary, byte-count contract, MMIO ownership and DMA lifetimes.
2. Validate kernel block-device and scheme interfaces against the actual RedoxFS userspace API. The kernel does not need to link the RedoxFS filesystem library directly.
3. Build the RedoxFS mount process and required tools for ARMv7 Redox userspace.
4. Create, mount, read, write, unmount, remount, reboot and boot from a persistent ARMv7 RedoxFS root filesystem.
5. Preserve complete CI, QEMU and Orange Pi hardware evidence.

Only when this gate passes should the ARMv7 system be called complete against the maintained RedoxFS 0.9.1 stack. The earlier Orange Pi milestone remains valid evidence that ARMv7 Redox already ran using 0.8.

### Gate 5: complete RISC-V and AArch64 against the updated stack

Only after the updated ARMv7 system is validated against the maintained RedoxFS 0.9.1 line should RISC-V and AArch64 be brought to the same full-system standard.

For each architecture:

- complete its bootloader-to-kernel handoff and kernel runtime;
- align kernel syscall, block-device and scheme interfaces with the maintained RedoxFS userspace;
- build and run the maintained RedoxFS tools for that architecture;
- validate filesystem creation, mounting, persistent reads/writes, unmount, shutdown and reboot;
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
