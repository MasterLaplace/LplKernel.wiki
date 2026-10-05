# A bounded queue declares what it does when full

*Decided on 2026-10-04.*

## Context

Every ring refused the newcomer when full, except audio capture, which overwrote the oldest sample.

## Options

- **Refuse everywhere**: safe for messages, wrong for audio, where a late sample is worth nothing.
- **Refuse everywhere, audio as a named exception**: true today, and wrong the day a second ring wants to overwrite.
- **Each ring declares its policy**: two behaviours, each chosen explicitly where a ring is built.

## Decision

The ring primitive offers two policies, refuse-and-count and overwrite-the-oldest-and-count, and each ring names its own. A ring whose drop corrupts a message may only refuse.

## Consequences

Built into the single ring primitive of LplKernel#272.
