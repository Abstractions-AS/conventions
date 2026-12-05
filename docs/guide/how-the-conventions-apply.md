---
order: 40
summary: A new repository follows the conventions fully, an existing one keeps what it has, and CLAUDE.md says what it overrides.
---
# How the conventions apply

<!-- navigation -->
[Abstractions Conventions](index.md) › How the conventions apply
<!-- /navigation -->

<!-- navigation -->
**On this page**

- [A new repository](#a-new-repository)
- [An existing repository](#an-existing-repository)
- [Restructuring a repository](#restructuring-a-repository)
- [CLAUDE.md wins](#claudemd-wins)
- [What an agent does not do](#what-an-agent-does-not-do)
<!-- /navigation -->

## A new repository

A new repository follows the conventions fully, from its first commit: its kind in `CLAUDE.md`, the files at its root from the templates, its layout, and
what its kind needs, as the pipeline.

## An existing repository

An existing repository keeps the structure it already has: the name of its stable branch (`master`, in an older one), the layout of its tests, its
`.editorconfig`, its test framework, its release notes' file. Adopting the skills does not restructure it: an agent does not rename a branch, move tests
or rewrite files to match.

A part that does not exist yet follows the conventions when it is added, as tests in a repository that has none, or a `.gitattributes` in one without
it. The documentation library is the exception: every repository with packages has one, so one without it creates it, or says in `CLAUDE.md` that it has
none yet.

## Restructuring a repository

To bring an older repository to the conventions, ask the agent to restructure it. It reads the repository, proposes the phases that apply, and does them
in order, a commit each, building and comparing the packages after each:

1. The toolchain and the package metadata.
2. The root files (`.editorconfig`, `.gitattributes`, `global.json`, `nuget.config`, the changelog).
3. The layout: the solution at the root as a `.slnx`, every project one level down.
4. Central package management.
5. The documentation library and the repository's tests.
6. The pipeline, from the library's reference pipeline.

A phase you decide to skip is written into `CLAUDE.md`, with the reason, so that the next agent does not propose it again.

## CLAUDE.md wins

Where the repository's `CLAUDE.md` states a rule of its own, it wins over the skills. It says what the repository is: its kind first, then its layout,
how to build and test it, its decisions to keep, and the conventions it overrides, as:

```markdown
## Conventions it overrides

- The stable branch is `master`.
- The tests use xUnit.
```

## What an agent does not do

Whatever the repository, an agent working by the conventions does not commit (the maintainer does), never merges into or pushes to the stable branch,
and does not rename a folder, a project or a package without asking.

<!-- navigation -->
---

[‹ Previous: Kinds of repository](kinds-of-repository.md) · [Up: Abstractions Conventions](index.md) · [Next: Skills in a package of your own ›](skills-in-your-own-package.md)
<!-- /navigation -->
