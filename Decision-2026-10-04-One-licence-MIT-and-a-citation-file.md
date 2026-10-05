# One licence: MIT, and a citation file

*Decided on 2026-10-04.*

## Context

LplKernel and LplPlugin were GPL-3.0, the other repositories MIT, and 634 LplPlugin files already said MIT. What the maintainer wants in return for the work is to be credited.

## Options

- **GPL-3.0**: keeps derivatives open, and keeps away everyone who cannot publish theirs.
- **Apache-2.0**: permissive, with a patent grant and a NOTICE file every redistributor reproduces.
- **MIT**: permissive, twenty lines, the most widely known.

## Decision

MIT in every repository, with a `CITATION.cff` in each (a licence makes nobody cite; a citation file makes GitHub show "Cite this repository"). Authors appear by their alias, with the ORCID. LplKernel's outside contributor and LplAssistant's owner agreed.

## Consequences

VkWrapper, the Vulkan wrapper LplPlugin carries as a sub-project (`render/src/vk/`), moves to MIT with it, keeping its own name and version. Each `CITATION.cff` lands before its repository's first release, because a Zenodo record is permanent.
