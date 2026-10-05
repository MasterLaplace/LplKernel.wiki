# Phases and gates never share a label

*Decided on 2026-10-04.*

## Context

The roadmap page showed two different "P11": OSDev phases and parity gates. "P1–P6" could be read four ways.

## Options

- **Rename the gates**: every gate already written as `gate Pn` would move.
- **Rename the phases**: phases become `Phase n`; the gates keep their names.

## Decision

Gates are written `gate P13 history`, numbered at delivery and never reserved. Phases are written `Phase 11`, never `P11`.

## Consequences

Phase smoke files and the roadmap chips are renamed (LplKernel#423).
