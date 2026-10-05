# No compatibility promise before 1.0

*Decided on 2026-10-04.*

## Context

Some choices refused to reinterpret images already written; another said backward compatibility did not matter.

## Options

- **Strict compatibility of every format**: safe, and heavy for a project without a single release.
- **Break loudly or not at all**: a value is never reinterpreted in silence.
- **No constraint before a published version**: freedom while the formats are still moving.

## Decision

No compatibility constraint before a version is published; SemVer then makes it explicit, with nothing promised until `1.0.0`.

## Consequences

A format may change shape freely now; once released, a break moves the major number.
