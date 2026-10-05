# Siblings pinned by a lock, each versioned in its config.h

*Decided on 2026-10-05.*

## Context

LplKernel carried LplPlugin as a submodule and found LplAssistant and LplKnowledge next to it, pinned nowhere. A kernel commit therefore said which LplPlugin it was tested with but not which mind or memory, and the one pin did not hold in a worktree, where the submodule is empty and the build fell back to `../LplPlugin`. No repository but LplVesuvius had a version a build could read, and nothing checked which version of another repository a build had found.

## Options

- **Keep the submodule, add the other two as submodules**: every commit pinned, but two working trees per repository, and the same fallback in worktrees.
- **xmake packages**: versions and a lock file, but a cache and a rebuild between an edit and a boot while the repositories change together, no release to version against yet, and the shell build path cannot read them.
- **Siblings, versions in a file each, a lock in the kernel**: one working tree per repository, the tested commits pinned, and nothing between an edit and a build.

## Decision

The repositories are sibling checkouts. Each one writes its version once, in its `config.h`, a copy of the template in [MasterLaplace/.github](https://github.com/MasterLaplace/.github/blob/main/templates/config.h), and states there the oldest version of another repository it builds with: `<PREFIX>_COMPATIBLE_WITH(major, minor, patch)`, checked by the compiler in any build system. A minimum accepts later versions of the same major and never a new major. LplKernel's `DEPENDENCIES.lock` names the commit of each sibling it was tested with; `tools/deps.sh` keeps it and CI fetches exactly those commits. Every binary carries its version, its build and its commit, and the kernel prints its own and its siblings' at boot.

## Consequences

A change the kernel needs from a sibling merges first, then the kernel's pull request records the merged commit. The pull request that changes what another repository can see raises the version in its `config.h`, and the merge tags it (MasterLaplace/.github#51). Packages remain possible later, for people outside the project, once the repositories have releases. Replaces the submodule; MasterLaplace/LplKernel#431, #425, MasterLaplace/.github#50.
