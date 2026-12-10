# Ethical and technically precise terminology in Rdux

## Purpose

Rdux is intended to be an ethical and accelerated fork of RedoxOS. Its terminology policy should make the codebase more welcoming without sacrificing technical precision, compatibility, or clarity.

The personal motivation behind this proposal came from RedoxOS and its creator, Jeremy Soller. One concrete goal for Rdux is to remove the terms `master` and `slave` from the kernel and related project terminology, replacing them with neutral, technically precise names. This is an ethical and maintainability choice: software terminology is part of the environment people work in, and projects should be able to improve it.

This is not meant to be a blind global replacement. The correct replacement depends on what a name actually describes: a device, a channel, a controller, a role in a protocol, a branch, or something else.

## IDE/PATA terminology proposal

For the legacy IDE/PATA device-selection terminology, the preferred Rdux naming is:

| Legacy term | Rdux terminology | Meaning |
| --- | --- | --- |
| `master` | `device0` | First selectable device on an IDE channel |
| `slave` | `device1` | Second selectable device on an IDE channel |
| `primary` | `channel0` | First IDE channel |
| `secondary` | `channel1` | Second IDE channel |

Illustrative layout:

```text
IDE controller
├── channel0
│   ├── device0
│   └── device1
└── channel1
    ├── device0
    └── device1
```

The names describe the channel and the device's selectable position, rather than implying a hierarchy between devices. They are also short and easy to use in code, logs, documentation, and debugging output.

For example, a Rust representation could look like:

```rust
enum IdeDevice {
    Device0,
    Device1,
}

enum IdeChannel {
    Channel0,
    Channel1,
}
```

These are Rdux-facing names. They must not change the actual ATA protocol, register layout, device-selection bit, wire-level behavior, or hardware compatibility. The implementation should preserve the protocol's required numeric values and behavior while using neutral names in Rdux APIs and documentation.

### Other possible naming schemes

| Scheme | First device | Second device | Assessment |
| --- | --- | --- | --- |
| Numeric | `device0` | `device1` | Preferred: concise and explicit |
| Unit-based | `unit0` | `unit1` | Reasonable, but less descriptive |
| Positional | `position0` | `position1` | Accurate but verbose |
| Indexed | `index0` | `index1` | Too generic |
| Endpoint-based | `endpoint0` | `endpoint1` | May be confused with communication endpoints |

The preferred terminology is therefore `channel0/device0` and `channel1/device1`.

## A broader terminology policy

Rdux should prefer names that describe actual technical meaning. Useful terms include:

- `device`: a physical or logical device.
- `controller`: a hardware controller.
- `channel`: a communication or device channel.
- `port`: a physical or logical port.
- `interface`: a communication interface.
- `bus`: a hardware or software bus.
- `endpoint`: a communication endpoint.
- `host`: the system acting as host in a protocol where that is the correct technical role.
- `primary/secondary`: only when they accurately describe ordering, priority, or a defined protocol role, and not as automatic replacements for every occurrence of the legacy terms.

Names such as `host` and `device` have legitimate, established meanings in protocols such as USB. They should not be changed merely because they appear near terminology being reviewed.

Likewise, `primary` and `secondary` are not universally neutral or precise replacements. For IDE/PATA, channel numbering is clearer. In other subsystems, names such as `controller/target`, `initiator/target`, `leader/follower`, `active/standby`, `source/destination`, or `parent/child` may be appropriate, but only when they match the real relationship and the relevant protocol.

## Scope: kernel, bootloader, and the wider Redox ecosystem

The terminology review must not stop at the kernel.

The following repositories are directly relevant to the Rdux work:

- [danimesq/kernel](https://github.com/danimesq/kernel): the kernel fork.
- [danimesq/bootloader](https://github.com/danimesq/bootloader): the bootloader fork.
- [danimesq/redox](https://github.com/danimesq/redox): another Redox fork in the same GitHub profile, representing the wider project tree that should also be reviewed.

The review must search for potentially problematic, outdated, harmful, ambiguous, or technically inaccurate language beyond `master` and `slave`. Those two terms are explicit targets, not an exhaustive list. Search for `blacklist`/`whitelist` and related variants or compound identifiers, preferring `denylist`/`allowlist` where those terms accurately express the intended behavior. Also inspect context-sensitive terms such as `grandfathered` and `sanity check`. Do not turn this into a blind replacement list: evaluate each occurrence, preserve established technical meanings, and record the rationale for every change.

The audit should include, where applicable:

- kernel and bootloader source code;
- drivers, hardware abstractions, and device descriptions;
- comments, identifiers, error messages, logs, and debug output;
- documentation, examples, tutorials, and diagrams;
- tests, fixtures, snapshots, and test names;
- build scripts, CI workflows, configuration files, and developer tooling;
- generated files and templates;
- vendored or copied code, while respecting upstream provenance and licensing;
- repository metadata and branch names, separately from source-code terminology.

The repository `danimesq/redox` currently uses `master` as its default branch name. That is a repository/branch naming detail, distinct from occurrences in source code or protocol terminology, but it should be included in the broader review and considered for migration to a neutral default branch name. Any migration must account for existing clones, automation, links, and downstream users.

A search result that does not find a term is not proof that the entire repository or its history is free of it. The audit should use repository-wide searches and inspect matches, including case variants and compound identifiers. It should record the repository, file, line, context, proposed replacement, and rationale for each finding.

## Compatibility and upstream relationship

Rdux should be able to improve its own codebase even if upstream RedoxOS does not accept the corresponding changes. The fork should maintain its terminology policy independently and document intentional divergences.

Where an upstream contribution is appropriate, the proposed changes should be small, technically justified, and easy to review. If upstream declines an ethical terminology improvement, Rdux can still retain the improvement in its own maintained code. Conversely, Rdux should not claim that a change is technically correct merely because it is ethically motivated: every replacement must preserve behavior and accurately describe the underlying system.

Compatibility aliases may be retained temporarily when needed for old configuration files, external interfaces, or migration. New APIs and documentation should use the preferred terminology. Aliases should have a clear deprecation plan rather than silently perpetuating legacy names indefinitely.

## Guiding principle

**Change the terminology, not the hardware semantics.**

Rdux should use language that is respectful, descriptive, and technically exact. The goal is not cosmetic word substitution. It is a maintainable vocabulary across the kernel, bootloader, drivers, documentation, tooling, and the wider Redox-derived ecosystem.
