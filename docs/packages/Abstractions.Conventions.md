# Abstractions.Conventions

The conventions of the Abstractions repositories, as agent skills for Claude Code, GitHub Copilot and other agents: repository layout, code style, tests, documentation, the changelog, proposals, package management and line endings, with a skill for a library, an application, an application in several repositories, and Blazor UI.

## Installation

From the root `Directory.Build.props`, so that every project has it, private to each, rather than with `dotnet add package`, which adds it to one
project:

```xml
<!-- Directory.Packages.props, with central package management: <PackageVersion Include="Abstractions.Conventions" Version="1.*" /> -->
<ItemGroup>
  <PackageReference Include="Abstractions.Conventions" PrivateAssets="all" />
</ItemGroup>
<PropertyGroup>
  <AbstractionsAgentSkills>claude</AbstractionsAgentSkills>
  <AbstractionsAgentSkillsRoot>$(MSBuildThisFileDirectory)</AbstractionsAgentSkillsRoot>
</PropertyGroup>
```

A development dependency: it never flows to the users of a package that references it. `AbstractionsAgentSkills` (see Abstractions.AgentSkills.Targets)
copies the skills into the repository.

## Release channels

The stable versions are on nuget.org, with the previews and release candidates of the next one (`dotnet add package Abstractions.Conventions --prerelease`).
A stable version keeps its skills, and the properties of the build, within its major version.

