# Rdux-meta

> **Repository instructions:** Read [AGENTS.md](AGENTS.md) before making changes. Every Rdux fork must carry its own root `AGENTS.md`, linked near the top of that repository's `README.md`.

The meta repo of Rdux, the ethical and accelerated fork of RedoxOS. For planning docs.

## Planning documents

- [Ethical and technically precise terminology](docs/ethical-and-technically-precise-terminology.md): terminology proposal for the IDE/PATA kernel vocabulary and a broader audit covering the kernel, bootloader, and other Redox-derived repositories.
- [Redox engineering roadmap: pre-Dux and foundational guarantees](docs/redox-engineering-roadmap.md): planned ARMv7/ARM64 sequencing, the pre-Dux terminology branch, security audit, touchscreen/Wi-Fi/4G modem support, reproducible builds across the complete system, and full self-hosting of compilation.
- [RedoxFS 0.9+ and multi-architecture rollout](docs/redoxfs-multiarch-rollout-plan.md): ARMv7-first completion, validating the existing RedoxFS 0.9.1 ARMv7 build and integrating it without an unnecessary crate-version bump, then bringing RISC-V and AArch64 bootloader/kernel/userspace integrations to the same supported baseline.
- [Full native system self-hosting roadmap](docs/full-self-hosting-roadmap.md): staged plan for native toolchains, relibc/POSIX compatibility, kernel resource stability, Cookbook dependency closure, native RedoxFS/image generation, recovery, bootstrap verification, and release acceptance criteria.
