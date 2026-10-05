# The compiler enforces the architecture boundary

*Decided on 2026-10-04.*

## Context

The portable kernel calls 193 functions its architecture must provide, a list measured once and never kept. One include root holds portable and x86 headers alike, so nothing keeps a portable file from naming the APIC.

## Options

- **A CI script that lists the symbols**: finds a crossing after it is written.
- **Split `arch/` by mode and platform**: tried and cancelled on 2026-08-07: a border that had to be argued file by file.
- **Separate include roots**: a portable file that includes an x86 header does not compile.

## Decision

Two layers only. The portable kernel compiles against portable headers and one contract, `kernel/include/kernel/arch/`; x86 headers move to a root only `kernel/arch/i386/` sees. The compiler refuses a crossing and the linker refuses a missing function.

## Consequences

LplKernel#424, which blocks the x86_64 target (#276); #417 is the first step.
