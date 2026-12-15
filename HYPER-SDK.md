# Experiments and Recovery Tools

This page records tools that are useful for development history but should not be mistaken for supported production components.

## A2CC

A2CC is an experimental native compiler targeting the x86-64 HYPER environment. It implements a restricted C/C++-style language subset and generates freestanding ELF64 executables, with support for packaging them into the ATL2S A2EX executable format.

As of Commit 500b592, the compiler currently supports a growing subset of language features, including variables, arithmetic and expressions, functions, recursion, control flow, arrays, pointers, basic structures and methods, enumerations, strings, basic console I/O, and selected preprocessor directives. It is not a complete C or C++ compiler. Full language compatibility, the C/C++ standard libraries, a conventional hosted runtime, and many advanced language features remain unimplemented.

A2CC is intended as an experimental compiler project within the ATL2S Shared Tools ecosystem. Its build utility handles compilation, ELF linking, A2EX packaging, and basic output validation. Generated executables must still comply with the capabilities and memory constraints of the target HYPER loader.

**Runtime compatibility is not yet complete.** The current HYPER shell loader has a limited executable image buffer, while A2CC itself has a substantially larger memory footprint. Consequently, successfully building and packaging A2CC does not mean that the compiler can already execute inside HYPER. Loader capacity and runtime integration remain outstanding work.

A2CC should be developed and tested in isolated build directories with disposable test inputs. Do not use experimental compiler output to build critical ATL2S components until its correctness, stability, and target-runtime compatibility have been established.

A2CC remains an experimental compiler rather than a required foundation for the ATL2S operating-system family. Its future development and role in the toolchain should be determined by measured capability and reliability, not by the fact that it was the first compiler experiment.

## A2FS unlink recovery experiment

`tools/a2fs-unlink-src.cpp` is a narrowly targeted recovery program for a specific inspected image layout.

Its behavior relies on hard-coded structural checks, including expected root-inode values, names, inode numbers, offsets, and record lengths. It writes a separate output image and refuses certain unsafe output conditions.

It does not free the removed directory's inode or data blocks. It is not a general-purpose filesystem repair utility and must not be run against arbitrary A2FS images.

## General rules for experiments

- Work on copies, never the only copy of an image or source tree.
- Keep experiments separate from normal build targets.
- Document assumptions and known destructive behavior.
- Do not promote an experiment to a supported tool until it has repeatable tests and defined failure behavior.