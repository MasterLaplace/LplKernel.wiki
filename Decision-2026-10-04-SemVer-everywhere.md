# SemVer everywhere, the build as metadata

*Decided on 2026-10-04.*

## Context

The kernel carried a four-part version (`0.0.0.5`, the fourth number a suggestion kept for its look). No repository had a release.

## Options

- **Keep four numbers**: no tool understands the fourth: tags, changelog generators, CITATION.cff and Zenodo expect three.
- **Version by cadence (sprint, milestone)**: a number that measures delivered work; right for a product nothing depends on automatically.
- **SemVer**: a number that says when a contract breaks.

## Decision

SemVer 2.0.0 in every repository, each with its own version: the formats the kernel reads are a contract with the tools that write them, and LplPlugin and LplKnowledge are libraries. What identifies a build travels as build metadata (`0.1.0+server.debug`).

## Consequences

While a version is `0.y.z` nothing is promised; compatibility starts at `1.0.0`. LplKernel moves from `0.0.0.5` to `0.0.5` (LplKernel#425).
