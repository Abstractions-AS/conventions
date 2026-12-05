---
order: 10
summary: Install the conventions in a repository, have a build copy the skills, and tell the agent what kind of repository it is.
---
# Getting started

<!-- navigation -->
[Abstractions Conventions](index.md) › Getting started
<!-- /navigation -->

The conventions are a package of agent skills. You reference it from a project, tell the build where the skills go, and say in `CLAUDE.md` what kind of
repository it is.

<!-- navigation -->
**On this page**

- [Install the package](#install-the-package)
- [Copy the skills into the repository](#copy-the-skills-into-the-repository)
- [Say what kind of repository it is](#say-what-kind-of-repository-it-is)
- [What to expect](#what-to-expect)
<!-- /navigation -->

## Install the package

Reference `Abstractions.Conventions` from one project that builds on a developer's machine, as the test project:

```
dotnet add package Abstractions.Conventions
```

It is a development dependency: it never flows to the users of a package that references it, so a package project can reference it too.

## Copy the skills into the repository

Agents read skills from the repository, not from NuGet's package cache, so a build copies them there. Nothing is copied until the repository asks for it,
in the `Directory.Build.props` at its root:

```xml
<PropertyGroup>
  <AbstractionsAgentSkills>claude</AbstractionsAgentSkills>
  <AbstractionsAgentSkillsRoot>$(MSBuildThisFileDirectory)</AbstractionsAgentSkillsRoot>
</PropertyGroup>
```

- `AbstractionsAgentSkills`: `claude` copies them into `.claude/skills`, which Claude Code reads; `agents` into `.agents/skills`, which GitHub Copilot
  and other agents read; `claude;agents` or `all` into both.
- `AbstractionsAgentSkillsRoot`: the folder that gets `.claude` and `.agents`, here the root of the repository, so that an agent finds the skills
  wherever it starts.

Build, and the skills are in `.claude/skills`. A build copies only the files that changed, so a new version of the package updates them. Commit the copies,
so that an agent has them in a fresh clone before anything is built.

## Say what kind of repository it is

Which skills apply depends on what the repository is. Write it in the first lines of the repository's `CLAUDE.md`:

```markdown
# Example.Reports

A repository of packages (library), with Blazor UI: it follows `abstractions-conventions`, `abstractions-conventions-library` and
`abstractions-conventions-blazor`.
```

An agent reads it there, and follows the skills it names. Without it, the agent works the kind out from the repository and asks you to confirm it (see
[Kinds of repository](kinds-of-repository.md)).

## What to expect

From then on, an agent that creates a project, adds a test, writes documentation or a changelog entry, or changes a package version does it by the
conventions. In an existing repository, it keeps the structure that is there, and `CLAUDE.md` says which conventions the repository overrides (see
[How the conventions apply](how-the-conventions-apply.md)).

<!-- navigation -->
---

[Up: Abstractions Conventions](index.md) · [Next: The skills ›](the-skills.md)
<!-- /navigation -->
