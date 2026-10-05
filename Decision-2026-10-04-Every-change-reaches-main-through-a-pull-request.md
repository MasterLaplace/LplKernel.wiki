# Every change reaches main through a pull request

*Decided on 2026-10-04.*

## Context

On the last 60 commits of `main`, 54 were direct pushes in LplKernel and 49 in LplPlugin; 125 of LplKernel's 289 commits were unsigned. The maintainer's bypass was always on, and any automation working with the maintainer's credentials inherits it.

## Options

- **Keep the maintainer's direct pushes**: fast, and nothing reviews or checks what lands.
- **Pull requests for everyone**: the board, the roadmap and the checks see every change.

## Decision

Pull requests for everyone, the maintainer included; the rule can be bypassed only through a pull request; commits on `main` are signed; the required checks must be green. `create-release.yml`, which pushed to `main` and failed on every run, is removed.

## Consequences

The formatting bot keeps pushing its fixes on branches, and is the one tool a commit may credit. Applied through `etabli.json` (.github#45).
