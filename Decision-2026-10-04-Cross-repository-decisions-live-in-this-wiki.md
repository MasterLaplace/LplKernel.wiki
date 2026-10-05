# Cross-repository decisions live in this wiki

*Decided on 2026-10-04.*

## Context

A GitHub wiki belongs to one repository, and some decisions bind several (the determinism contract, the direction of dependencies, gate numbering).

## Options

- **The wiki of the .github repository**: neutral, and attached to a repository of configuration files.
- **Each repository its own, with links**: nothing to choose, and the same decision written several times.
- **This wiki**: LplKernel links every other repository into its image.

## Decision

This wiki holds the decisions that bind several repositories, dated, with the options weighed. A reversed decision gets a new page that names the old one; a page is never edited to say something else.

## Consequences

LplPlugin's wiki keeps the decisions that only bind the engine; its pages that describe the present state are to be replaced by derived documentation.
