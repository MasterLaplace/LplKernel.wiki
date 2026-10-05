# Conventions live where their reader is

*Decided on 2026-10-04.*

## Context

The project's conventions were not written where contributors look. Some lived in issues, some only
in the code, and some had already become false (an Astro version, a build glob, a smoke file path)
without anything saying so.

## Options

- **One document for everything**: everything in one place; nobody reviews it, so it drifts in silence.
- **Move everything to a wiki**: readable by people; a wiki holds dated things, so the rules would expire there unseen.
- **Sort each rule by its reader**: each rule goes where the person who needs it already looks.

## Decision

Each rule goes where its reader looks: the shared CONTRIBUTING for what every repository follows, a
repository's CONTRIBUTING for what only that repository follows, the Doxygen of a symbol for its
contract, an automatic check when the rule can be checked, the repository settings for a bound, and
this wiki for a dated decision.

## Consequences

A rule that does not hold yet says so where it is written.
