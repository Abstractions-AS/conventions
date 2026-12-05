# Templates

The root files that a new repository starts with, and that an existing one adds what is missing from (keeping what it has, and saying in its `CLAUDE.md` what differs). `README.md` and `CLAUDE.md` are the repository's own; the templates of a proposal and of `proposals/README.md` are in `proposals.md`.

## `CLAUDE.md`

At the root of the repository; what an agent reads first. The kind comes first, as it decides which skills apply; the rest is the repository's own.

```markdown
# Example.Reports

A repository of packages (library), with Blazor UI: it follows `abstractions-conventions`, `abstractions-conventions-library` and `abstractions-conventions-blazor`.

Created with the conventions (1.0.0).

Components for reports in Blazor: …what the repository is, in a few sentences.

## Layout

- `src/`: …
- `tests/`: …

## Building and testing

- Build with `dotnet build Example.Reports.slnx`; run the tests with `dotnet test` in the folder of the test project.

## Overrides of the conventions

- …a convention the repository does not follow, and what it does instead (as `master` for its stable branch, or a test project per library).

## Decisions to keep

- …a decision an agent must not undo, with the reason.
```

The line after the kind, and one that a repository without a documentation library adds, are what the rules of `abstractions-conventions` look for:

- **"Created with the conventions (<version>)."** in a new repository, with the version of `Abstractions.Conventions` it was created with; an existing
  repository has "Restructured to the conventions (<version>)." once it is restructured, or the outcome of a restructuring that was proposed (declined,
  or the phases done and skipped). A convention added since that version is proposed once (`changes.md`, the changelog, says what changed when).
- **"No documentation library yet."** only while the repository has none (with `AbstractionsDocumentationPage=false`), or "The documentation library
  does not list the packages yet." where it has one that does not; removed when the library is there and lists them.

For an application: "An application in one repository: it follows `abstractions-conventions` and `abstractions-conventions-application`." For a part of an application in several repositories, the application's name and its other repositories: "The portal of Example Tracker, an application in several repositories (with the gateway in Example.Tracker.Gateway): it follows `abstractions-conventions`, `abstractions-conventions-application` and `abstractions-conventions-multi-repo-application`."

## `.editorconfig`

At the root of the repository. `root = true` keeps a file further up on the disk from applying.

```ini
root = true

[*]
end_of_line = crlf
charset = utf-8
indent_style = space
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true

[*.{json,yml,yaml,xml,csproj,props,targets,slnx}]
indent_size = 2

[*.{cs,razor,csproj,props,targets,slnx}]
charset = utf-8-bom

[*.md]
trim_trailing_whitespace = false

[*.cs]
# primary constructors are for records, not classes
csharp_style_prefer_primary_constructors = false:none
dotnet_diagnostic.IDE0290.severity = none

# namespaces and folders have different purposes
dotnet_style_namespace_match_folder = false
dotnet_diagnostic.IDE0130.severity = none

# var by default (silent: the IDE prefers it, and does not flag the explicit types already there)
csharp_style_var_for_built_in_types = true:silent
csharp_style_var_when_type_is_apparent = true:silent
csharp_style_var_elsewhere = true:silent

# expression bodies for methods and constructors of a single line; properties, accessors and lambdas as fits
csharp_style_expression_bodied_methods = when_on_single_line:silent
csharp_style_expression_bodied_constructors = when_on_single_line:silent

# an if of a single statement has no braces; a body of several statements, or an else block, has them
csharp_prefer_braces = when_multiline:silent

# this. where it is needed (this.field = field), not everywhere
dotnet_style_qualification_for_field = false:none
dotnet_style_qualification_for_property = false:none
dotnet_style_qualification_for_method = false:none
dotnet_style_qualification_for_event = false:none

# constants and static readonly fields in PascalCase or UPPER_CASE, whatever their access: not checked, as a naming rule can require only one
# style, and the rule of private fields below would otherwise take them for fields; a rule each, as one group can not be const or static readonly
dotnet_naming_rule.constants_any_case.symbols = constants
dotnet_naming_rule.constants_any_case.style = pascal_case
dotnet_naming_rule.constants_any_case.severity = none
dotnet_naming_symbols.constants.applicable_kinds = field, local
dotnet_naming_symbols.constants.applicable_accessibilities = *
dotnet_naming_symbols.constants.required_modifiers = const
dotnet_naming_rule.static_readonly_any_case.symbols = static_readonly_fields
dotnet_naming_rule.static_readonly_any_case.style = pascal_case
dotnet_naming_rule.static_readonly_any_case.severity = none
dotnet_naming_symbols.static_readonly_fields.applicable_kinds = field
dotnet_naming_symbols.static_readonly_fields.applicable_accessibilities = *
dotnet_naming_symbols.static_readonly_fields.required_modifiers = static, readonly
dotnet_naming_style.pascal_case.capitalization = pascal_case

# private fields in camelCase, without an underscore
dotnet_naming_rule.private_fields_camel_case.symbols = private_fields
dotnet_naming_rule.private_fields_camel_case.style = camel_case
dotnet_naming_rule.private_fields_camel_case.severity = suggestion
dotnet_naming_symbols.private_fields.applicable_kinds = field
dotnet_naming_symbols.private_fields.applicable_accessibilities = private
dotnet_naming_style.camel_case.capitalization = camel_case
```

## `Directory.Build.props`

At the root of the repository; the shared settings of every project. A repository of packages adds its package metadata (see `abstractions-conventions-library`).

```xml
<Project>
  <PropertyGroup Condition="'$(ci_build)' == 'azure'">
    <ContinuousIntegrationBuild>true</ContinuousIntegrationBuild>
  </PropertyGroup>

  <PropertyGroup>
    <RepoRoot>$(MSBuildThisFileDirectory)</RepoRoot>
    <LangVersion>latest</LangVersion>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
  </PropertyGroup>

  <!-- where the test runner writes its results (artifacts/ is ignored by git); not on a build server, which sets its own -->
  <PropertyGroup Condition="'$(TF_BUILD)' == '' And '$(CI)' == ''">
    <TestingPlatformCommandLineArguments Condition="'$(TestingPlatformCommandLineArguments)' == ''">--results-directory "$(RepoRoot)artifacts/TestResults"</TestingPlatformCommandLineArguments>
  </PropertyGroup>
</Project>
```

A stable package never depends on a prerelease, but of a .NET not yet released in the group of its own target framework: the toolchain checks the
packed nuspec of a stable version (ABSTOOL006, an error on the stable branch and in a pull request into it, and a warning anywhere else; not for a
documentation library), and turns NU5104 off, which it takes the place of. A repository of packages sets nothing for it. One that has NU5104
as an error in this file, from the template before 1.0.0-preview.38, removes it when it adopts the conventions of that version; until then it does
nothing, as the toolchain's `NoWarn` takes precedence.

A project with Razor components that turns implicit usings on says why, in its project file:

```xml
<!-- the components' @code blocks use the framework's namespaces, which the Razor SDK's implicit usings give them -->
<ImplicitUsings>enable</ImplicitUsings>
```

## `Directory.Build.targets` of a repository of packages

At the root of the repository: the README of every package in `src/`, its page `docs/packages/<PackageId>.md`, packed as `README.md` and shown in the
project in Solution Explorer, and an error that names the page when it is missing. Only for the packages in `src/`: another packable project (the
documentation library in `tools/`) packs a README of its own, and sets `PackageReadmeFile` itself. `EXAMPLE` is the repository's own prefix of codes (as `EXAMPLEDOC001`).

```xml
<Project>
  <!-- the README of every package in src/ is its page in docs/packages, packed as README.md; packing a package without one fails, and names the page -->
  <PropertyGroup>
    <_ExampleIsPackage Condition="'$(IsPackable)' != 'false' And '$(IsTestProject)' != 'true' And $([MSBuild]::NormalizeDirectory('$(MSBuildProjectDirectory)', '..').Equals($([MSBuild]::NormalizeDirectory('$(RepoRoot)', 'src'))))">true</_ExampleIsPackage>
  </PropertyGroup>

  <PropertyGroup Condition="'$(_ExampleIsPackage)' == 'true'">
    <PackageReadmeFile>README.md</PackageReadmeFile>
  </PropertyGroup>

  <ItemGroup Condition="'$(_ExampleIsPackage)' == 'true'">
    <None Include="$(RepoRoot)docs\packages\$(PackageId).md" Link="README.md" Pack="true" PackagePath="README.md" Condition="Exists('$(RepoRoot)docs\packages\$(PackageId).md')" />
  </ItemGroup>

  <Target Name="ExampleRequireReadme" BeforeTargets="_GetPackageFiles;GenerateNuspec" Condition="'$(_ExampleIsPackage)' == 'true'">
    <Error Condition="!Exists('$(RepoRoot)docs\packages\$(PackageId).md')" Code="EXAMPLEDOC001"
           Text="The package '$(PackageId)' has no README. Add docs/packages/$(PackageId).md." />
  </Target>
</Project>
```

Not `PackageReadmeFile` in `Directory.Build.props`, which every packable project would get, the documentation library too, which then fails to pack
(NU5039). The documentation library packs its own:

```xml
<PropertyGroup>
  <PackageReadmeFile>README.md</PackageReadmeFile>
</PropertyGroup>
<ItemGroup>
  <None Include="README.md" Pack="true" PackagePath="README.md" />
</ItemGroup>
```

## `.gitattributes`

At the root of the repository. Every checkout the same, on every machine and agent: text in CRLF, and in LF what tools write with LF, so that a build does not change a file it checked out.

```gitattributes
* text=auto eol=crlf

# what tools write with LF: compiled CSS and JavaScript and their source maps, client libraries as fetched; and, where the compiled scripts and their maps
# are committed, the TypeScript that the maps include (not in a repository that bundles its scripts in the pipeline). text without =auto makes git treat
# every file of the pattern as text, so only for patterns of text files alone; a folder of fetched libraries, which has fonts and images, takes
# text=auto, or a renormalize changes the CRLF pairs inside them
*.css text eol=lf
*.css.map text eol=lf
**/wwwroot/**/*.js text eol=lf
**/wwwroot/**/*.js.map text eol=lf
**/scripts/**/*.ts text eol=lf
**/wwwroot/lib/** text=auto eol=lf

# scripts that run on Linux
*.sh text eol=lf

# the agent skills that a build copies from the packages, which may ship them with LF or CRLF: committed in CRLF (the copy step leaves a copy alone
# that differs only in its line endings); text=auto, as a skill may have an image, which text alone would damage
.claude/skills/** text=auto eol=crlf
.agents/skills/** text=auto eol=crlf
```

Adjust the patterns to where the repository's generated files are, as another folder of fetched libraries (`Styles/lib/**`), with `text=auto` too.
A repository that renormalized with `**/wwwroot/lib/** text eol=lf` (until 1.0.0-preview.28), or with `.claude/skills/** text eol=crlf` (until
1.0.0-preview.31), checks that no font or image changed: `git log --stat` of that commit shows a binary file of another size. In an existing repository, renormalize once after adding it, in a commit of its own: `git add --renormalize .`.

## `.gitignore`

```gitignore
bin/
obj/
.vs/
artifacts/
*.user
# the lists of the agent skills copy step, rewritten by every build (the skills themselves are committed)
.claude/skills/.abstractions-agent-skills/
.agents/skills/.abstractions-agent-skills/
```

And what else the repository's tools write, as `node_modules/` or the copies of a package's Sass in a project's `styles/lib/`.

## `nuget.config`

At the root of the repository. The sources cleared, and every package mapped to one source; add a source only with its mapping, and a longer pattern wins over a shorter one.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

## `Directory.Packages.props`

```xml
<Project>
  <!-- every package floats; a version that must not move is pinned exactly, [1.2.3], with the reason -->
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <CentralPackageFloatingVersionsEnabled>true</CentralPackageFloatingVersionsEnabled>
  </PropertyGroup>

  <ItemGroup>
    <PackageVersion Include="MSTest" Version="4.*" />
  </ItemGroup>
</Project>
```

A target framework in preview gets its own versions, with a condition, beside the released ones:

```xml
<PackageVersion Include="Microsoft.AspNetCore.Components.Web" Version="11.0.*" Condition="'$(TargetFramework)' == 'net11.0'" />
<PackageVersion Include="Microsoft.AspNetCore.Components.Web" Version="12.0.*-*" Condition="'$(TargetFramework)' == 'net12.0'" />
```

## `global.json`

Once the repository has tests: it selects the test runner.

```json
{
  "test": {
    "runner": "Microsoft.Testing.Platform"
  }
}
```

## `tests/Directory.Build.props`

Beside `global.json`: each test project opts in to Microsoft.Testing.Platform, as `global.json` alone does not make the `MSTest` package's projects run
on it. Without it, `dotnet test` fails: "global.json defines test runner to be Microsoft.Testing.Platform. All projects must use that test runner. The following test projects are using VSTest test runner: …". It imports the root's, as a `Directory.Build.props` stops the search for one further up, and sets the
runner's properties only for the test projects (`Tests.*`), so that a helper library in `tests/` (shared fakes, a test server) stays a library;
nothing in the folder is packable.

```xml
<Project>
  <Import Project="$([MSBuild]::GetPathOfFileAbove('Directory.Build.props', '$(MSBuildThisFileDirectory)../'))" />

  <!-- nothing in tests/ is a package, a helper library neither -->
  <PropertyGroup>
    <IsPackable>false</IsPackable>
  </PropertyGroup>

  <!-- the test projects run on Microsoft.Testing.Platform, which global.json selects for dotnet test: MSTest's runner, as an executable -->
  <PropertyGroup Condition="$(MSBuildProjectName.StartsWith('Tests.'))">
    <IsTestProject>true</IsTestProject>
    <OutputType>Exe</OutputType>
    <EnableMSTestRunner>true</EnableMSTestRunner>
  </PropertyGroup>
</Project>
```

## `CHANGELOG.md`

```markdown
# Changelog

What changes for the people who use the packages: what you can do now, what behaves differently, and what to change.

## Unreleased (1.0)

### Added

- **A bold sentence that says what is true now.** And what it means for the reader, with the names of the types and members.
```

An application writes for its users ("What changes for the people who use the application"), and gives the section its version when a build reaches production.
