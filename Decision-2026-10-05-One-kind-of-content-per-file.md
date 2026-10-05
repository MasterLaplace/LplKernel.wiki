# One kind of content per file

*Decided on 2026-10-05.*

## Context

Headers held implementations: 597 multi-line function bodies in 148 LplPlugin headers, and inline assembly in two of them.

## Options

- **Every body in a .inl, accessors included**: headers hold declarations only, and every accessor is written twice.
- **Bodies longer than one line in a .inl**: an accessor still reads at a glance in its class.
- **Exempt C**: C headers keep their `static inline` bodies.

## Decision

Headers declare; a body longer than one line goes in a `.inl` the header includes at its end; C is not exempt. CUDA lives in `.cu` and `.cuh`. Assembly lives in `.s`/`.S`; an intrinsic or a standard function replaces it where one exists, and the benchmark's do-not-optimise barrier is the one named exception. A `.inl`, like a `.cpp`, carries no file block.

## Consequences

A conformance pass per repository (LplPlugin#367, LplKnowledge#89) and automatic checks (.github#40).
