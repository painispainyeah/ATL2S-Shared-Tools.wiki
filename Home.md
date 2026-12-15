
# ATL2S Shared Tools

**Shared development tools, executable-format utilities, filesystem utilities, and userspace development resources for the ATL2S operating-system family.**

ATL2S Shared Tools is the supporting development repository for the ATL2S project. It contains host-side utilities, executable-format tooling, filesystem image tools, SDK examples, and experimental development utilities.

The repository is maintained separately from the operating-system kernels to keep reusable tooling and development resources independent of the individual ATL2S editions.

**Development status:** `Experimental`

Current documented target: **ATL2S HYPER (x86-64 UEFI)**

---

## Wiki Documentation

| Section | Description |
|---|---|
| [A2EX](https://github.com/painispainyeah/ATL2S-Shared-Tools/wiki/A2EX) | Executable format, packing, inspection, and validation utilities. |
| [A2FS Host Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools/wiki/A2FS-Host-Tools) | Filesystem image utilities and host-side operations. |
| [HYPER SDK](https://github.com/painispainyeah/ATL2S-Shared-Tools/wiki/HYPER-SDK) | Application development, syscall interface, and examples. |
| [Experiments](https://github.com/painispainyeah/ATL2S-Shared-Tools/wiki/Experiments) | Experimental utilities, compiler work, and development notes. |

---

## Repository Components

| Component | Purpose |
|---|---|
| `formats/A2EX/` | A2EX executable packer, inspector, and validation code. |
| `formats/A2FS/host/` | Host-side A2FS filesystem image utility. |
| `SDK/examples/` | HYPER Ring 3 application and compiler examples. |
| `tools/` | Additional development and recovery utilities. |
| `documentation/` | Technical documentation and usage guides. |
| `boot-contract.md` | Early boot handoff notes for ATL2S editions. |

---

## Core Technologies

### A2EX

A2EX is the native executable format designed for the ATL2S operating-system family.

This repository contains the host-side utilities used to package and inspect A2EX executables.

Current tooling includes:

- A2EX executable packaging.
- Executable inspection.
- Architecture identification.
- Header and structure validation.
- Static ELF64 input support for HYPER.

The current implementation wraps supported statically linked ELF executables. It is not yet a dynamic-linking system or a complete application ABI.

### A2FS

A2FS is the native filesystem format developed for ATL2S.

Shared Tools contains host-side utilities for working with A2FS filesystem images.

Current operations include:

- Listing filesystem contents.
- Creating directories.
- Importing files.
- Extracting files.
- Removing filesystem entries.

The host utility uses the A2FS implementation from the HYPER source tree.

### HYPER SDK

The HYPER SDK provides examples and development resources for native Ring 3 applications.

It includes:

- Application examples.
- Build configurations.
- Compiler experiments.
- A2EX packaging workflows.
- Syscall interface documentation.

The SDK currently targets ATL2S HYPER.

### Experimental Utilities

The repository also contains experimental tools that support development and recovery.

These include filesystem recovery experiments and A2CC-related compiler work.

Experimental tools should not be confused with stable, general-purpose utilities. Some are intentionally narrow in scope.

---

## Build and Development

Shared Tools is designed to work alongside the ATL2S HYPER source repository.

A typical workspace looks like this:

```text
workspace/
├── HYPER/
└── ATL2S-Shared-Tools/
```

Clone both repositories:

```bash
git clone https://github.com/painispainyeah/ATL2S-HYPER.git HYPER
git clone https://github.com/painispainyeah/ATL2S-Shared-Tools.git ATL2S-Shared-Tools
```

### Build A2EX Utilities

```bash
make -C formats/A2EX
```

This builds:

- `a2ex-pack`
- `a2ex-inspect`

### Build A2FS Host Utility

With the HYPER repository available alongside Shared Tools:

```bash
make -C formats/A2FS/host
```

### Build SDK Examples

For example:

```bash
make -C SDK/examples/hello
```

Refer to the individual documentation pages for requirements, commands, and implementation limitations.

---

## Relationship to the ATL2S Family

| Project | Architecture | Boot Environment |
|---|---|---|
| [ATL2S HYPER](https://github.com/painispainyeah/ATL2S-HYPER) | x86-64 | UEFI |
| [ATL2S SQUARE](https://github.com/painispainyeah/ATL2S-SQUARE) | i386 | Legacy BIOS |
| ATL2S Shared Tools | Host-side utilities | Development environment |

Shared Tools is maintained independently of both operating-system kernels.

Although some formats are intended for the wider ATL2S family, the current documented workflows target HYPER. SQUARE-specific tooling and integration remain outside the current supported scope.

---

## Development Priorities

The repository's ongoing development focuses on:

- Improving A2EX validation and interoperability.
- Hardening A2FS host utilities.
- Expanding SDK examples and documentation.
- Improving filesystem recovery tooling.
- Clarifying the future of the A2CC compiler experiment.
- Establishing more reliable testing and development workflows.

See the [Shared Tools issue tracker](https://github.com/painispainyeah/ATL2S-Shared-Tools/issues) for the current development tasks.

---

## Source Code and Resources

- [ATL2S Shared Tools Repository](https://github.com/painispainyeah/ATL2S-Shared-Tools)
- [Issue Tracker](https://github.com/painispainyeah/ATL2S-Shared-Tools/issues)
- [ATL2S HYPER](https://github.com/painispainyeah/ATL2S-HYPER)
- [ATL2S SQUARE](https://github.com/painispainyeah/ATL2S-SQUARE)

---

**ATL2S Shared Tools · A2EX · A2FS · HYPER SDK · GPL-3.0**
