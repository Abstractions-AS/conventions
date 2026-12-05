---
order: 50
summary: Ship agent skills with a package of your own, copied into its users' repositories by Abstractions.AgentSkills.Targets.
---
# Skills in a package of your own

<!-- navigation -->
[Abstractions Conventions](index.md) › Skills in a package of your own
<!-- /navigation -->

A package can carry skills for the agents of the people who use it, as the conventions do: how to use its API, its options, its pitfalls. The copy step
is a package of its own, `Abstractions.AgentSkills.Targets`, from a repository of its own, which a package with skills depends on, so that its users get
the step with it.

<!-- navigation -->
**On this page**

- [What the package holds](#what-the-package-holds)
- [What its users do](#what-its-users-do)
- [Writing a skill](#writing-a-skill)
<!-- /navigation -->

## What the package holds

- **The skills**, each a folder with a `SKILL.md` and its references, packed under `skills/<skill-name>/` in the package.
- **A dependency on `Abstractions.AgentSkills.Targets`**: with every asset, not private, as the users of the package need the step, also when the package
  is a build tool that marks its other references private; and at a minimum version rather than a floating one, so that a user's restore that has not
  seen the newest version yet does not fail.
- **`build/<PackageId>.targets` and `buildTransitive/<PackageId>.targets`**, which add the package's skills to the step, with the path of the package:

```xml
<Project>
  <ItemGroup>
    <AbstractionsAgentSkillFile Include="$(MSBuildThisFileDirectory)..\skills\**\*" />
  </ItemGroup>
</Project>
```

In the project file of the package:

```xml
<ItemGroup>
  <None Include="skills\**\*" Pack="true" PackagePath="skills/" />
  <None Include="build\$(PackageId).targets" Pack="true" PackagePath="build/;buildTransitive/" />
</ItemGroup>

<ItemGroup>
  <PackageReference Include="Abstractions.AgentSkills.Targets" Version="1.0.0" PrivateAssets="none" />
</ItemGroup>
```

The version is a minimum, not a floating one, which would make the package require the newest step its pack restored: `1.0.0` once the step has
a stable version, kept through the major version, as every version of 1.x has what 1.0.0 has, and the step's fixes reach your users through their own
reference to it. Raise it only for a fix that your users need, which the step's changelog names.

The `buildTransitive` copy makes the skills reach a project that gets the package through another package. A target of the package's own that runs after
the step, as one that copies something by default, checks `AbstractionsAgentSkillsRequested` for what the user asked for: the step clears
`AbstractionsAgentSkills` once it has copied.

## What its users do

The same as for the conventions: set `AbstractionsAgentSkills` and `AbstractionsAgentSkillsRoot` (see [Getting started](getting-started.md)), and build.
The step copies the skills of every package the project uses that has them.

## Writing a skill

- **Front matter** with `name`, the folder's name, and `description`, at most 1024 characters, saying what the skill covers and "Use when …": the
  description decides when an agent loads the skill. The front matter is YAML and the description is not quoted, so it has no `: ` in it.
- **Under 500 lines.** Put what is long, as a reference of every option, in `references/`, which the skill links to.
- **Written from the code**, with the names exactly as in the source, and changed with the API it describes.
- **For an agent working in an app that uses the package**, not in the package's own repository.

<!-- navigation -->
---

[‹ Previous: How the conventions apply](how-the-conventions-apply.md) · [Up: Abstractions Conventions](index.md)
<!-- /navigation -->
