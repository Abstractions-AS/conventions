---
name: abstractions-conventions-library
description: The conventions of an Abstractions repository of packages (a library) - every project in src is a package, versions from git tags, the release channels alpha, beta, preview and release-candidate and their branches, pull requests into the stable branch only from release branches and hotfixes, the decide step that skips a release that has nothing new, compatibility within a major version and Obsolete names, package READMEs, the package metadata, packages with agent skills, analyzers, a library that also ships an application or a Visual Studio extension, and the local version of a repository whose projects replace its own packages. Use when working in a repository that publishes NuGet packages, releasing, versioning, merging between channel branches, or changing a public API.
---

# The conventions of a library repository

What a repository of packages adds to `abstractions-conventions`, which it follows too. Which feeds a repository uses, where its packages and its documentation package are published, and how its pipeline authenticates are the repository's or its organization's own choice, not part of these conventions: its `CLAUDE.md`, or the organization's own skill, says what they are.

## Layout

- **`src/` holds the packages, and nothing else**: every project in it is packed, named after its package id. A project that is not a package goes in `tests/`, `tools/` or `site/`, whose `Directory.Build.props` sets `IsPackable` to `false`; the documentation library, in `tools/` (or `site/`, with a site of the repository's own), sets it back to `true`.
- **The README of a package is `docs/packages/<PackageId>.md`**, packed as `README.md` by `Directory.Build.targets`; packing a package without one fails, with an error code of the repository's (as `EXAMPLEDOC001`). The page is linked into its project as `README.md`, for Solution Explorer only, so a project has no README of its own.
- **The root `README.md`** has a table of the packages, each pointing to its page in `docs/packages`.
- **A scratch app in `tools/`** references the packages as projects, and imports their build props and targets as an app that installs them would, so that it gets what an app gets.
- **`assets/`** holds what is packed besides the code: icons, build files.
- **`analyzers/` and `generators/`** hold a repository's analyzers and source generators, a project each, packed inside the package they belong to rather than as packages of their own.

## The package projects

- **Shared metadata in one place**: the license (`PackageLicenseExpression`), `Company`, `Authors`, `PackageProjectUrl` (the documentation of the package), the repository, `PackageReadmeFile`, SourceLink, the debug symbols embedded (`DebugType embedded`, `EmbedUntrackedSources`), and the version from the pipeline: in `Directory.Build.props`, or from a build package of the organization's that writes it for every repository, which the organization's own skill names. A project file adds only its `Description` and `PackageTags`.
- **A package on nuget.org does not show a private repository's address**: its repository is a public one (as a mirror on GitHub), or none. A package published only to the organization's own feeds may keep the private address, for the team. SourceLink stays on either way, pointing the debug symbols at the source, which the team can read.
- **`GenerateDocumentationFile` is on**: public and protected members have XML documentation, which ships with the packages.
- **The target frameworks** are the repository's, in its `CLAUDE.md`; do not add or remove one without asking. The tests run on every one of them, and the pipeline runs each.
- **A package that ships build files** uses `build/`, `buildMultiTargeting/` and `buildTransitive/`. NuGet imports `buildTransitive` instead of `build` when a package has both, also for a direct reference, so `buildTransitive` imports the files of `build`.
- **A reference to a build tool is private** (`PrivateAssets="all"`). A package that is itself a build tool marks all its references private, with `DevelopmentDependency`, except `Abstractions.AgentSkills.Targets` when it has skills (below).
- **A package that carries others' code** (their binaries, code derived from theirs, or a JavaScript bundle of npm packages) packs their notices, as `THIRD-PARTY-NOTICES.md` beside the package's own license: MIT, BSD and Apache-2.0 require the notice to go with the code. The package's own license is still its metadata.
- **A package with agent skills**: folders of Markdown in `skills/<PackageId>/<skill-name>/`, packed as `skills/<skill-name>`, with a build file that adds them to the copy step (an item, `<AbstractionsAgentSkillFile Include="$(MSBuildThisFileDirectory)..\skills\**\*" />`; the step still reads its first name, `HerreruudAgentSkillFile`, which older packages use), and a dependency on `Abstractions.AgentSkills.Targets`, which copies them into a consumer's repository when it sets `AbstractionsAgentSkills`. A skill is written for an agent working in an app that uses the package, from the code, and changes with the API it describes.
  - **The dependency flows to the consumer**, with every asset (`PrivateAssets="none"`), also in a build tool that marks its other references private: without it, the consumer gets no copy step. It goes no further than the consumer, as a development dependency is added with `PrivateAssets="all"`. A package that packs without dependencies (`SuppressDependenciesWhenPacking`) lets this one through.
  - **At a minimum version, not a floating one**: the version where the copy step last changed in a way its users need (a fix they would notice, as a wrong warning or wrong files; not every patch, which would make every repository with skills raise it for nothing), and at least the one that `Abstractions.Conventions` requires, as a project of the repository gets both, and a lower version in its `Directory.Packages.props` fails the restore with NU1605: raise it when the conventions raise theirs. A floating version records the newest as the minimum, which a consumer's restore may not see yet (NU1107), and the version a project gets is the lowest that its packages allow, so the projects of a repository can run different versions of the step side by side (the step keeps the layout of its lists for them). The minimum is what the packages require; a project of the repository that references the step itself (tests that use it, a tool) takes the highest version that any package in that project requires, with `VersionOverride` under central package management, or restore fails with NU1605 (a downgrade).
  - **The repository's own build floats**: a private reference to `Abstractions.AgentSkills.Targets` in the root `Directory.Build.props`, at `1.*` in `Directory.Packages.props`, so that every project runs the newest step; the project that packs skills keeps the minimum for its users, with `<PackageReference Update="Abstractions.AgentSkills.Targets" VersionOverride="<minimum>" PrivateAssets="none" />`.
  - **Tests that run the copy step** (as tests of a package's skills, which build a probe project) set `AbstractionsAgentSkillsOnBuildServer=true` in that project: the step copies nothing on a build server (`TF_BUILD`, `CI`), which the tests' MSBuild inherits in the pipeline, so they pass on a developer's machine and fail there.
  - **A package's own targets that run after the step check `AbstractionsAgentSkillsRequested`**, which keeps what was asked for, not `AbstractionsAgentSkills` or `HerreruudAgentSkills`, which the step clears once it has copied, so that the older copies of the step do nothing. A package that copies its skill by default, without being asked (as into a `.claude` or `.agents` folder that exists), keeps that in its own targets, and skips it when `AbstractionsAgentSkillsRequested` is set.
- **A repository that packs a copy step of its own** (an `AgentSkills.targets`, as `build/` and `buildTransitive/<PackageId>.targets`) moves to `Abstractions.AgentSkills.Targets`: it replaces the copy with the build file above and depends on the package. Packages released before keep their copy, which defines the same target, identical, so the two coexist in a consumer. A stable package may only depend on a stable version (NU5104): a stable package keeps its own copy until `Abstractions.AgentSkills.Targets` has its 1.0, and moves on the prerelease channels; while a package depends on a prerelease of it, its consumers map it to the feed that has it (`nuget.org` has it from preview on).

## The public API

- **A stable version is compatible within its major version**: a public type, member, parameter or component is not removed or renamed, and a parameter keeps its meaning.
- **A name that has to change** gets the new name, and keeps the old one as `[Obsolete]`, pointing to the new one, until the next major version.
- **A change that can not be made compatibly waits for the next major version**, and goes in `CHANGELOG.md` under "Breaking", with what to change.
- **Do not remove or rename a public type or member, change a package id or a namespace, or change the target frameworks, without asking.**

## Analyzers and source generators

- **They reference the Roslyn of the oldest SDK that the consumers use**, as an exact version (a compiler can not load a generator built against a newer Roslyn, and only warns, so its output is silently missing); do not raise it without a reason an older compiler can not meet.
- **A new diagnostic goes in `AnalyzerReleases.Unshipped.md`**, and moves to `AnalyzerReleases.Shipped.md` at a release; a change in what a rule reports goes in `CHANGELOG.md`, where a repository with analyzers may give them sections of their own: "Analyzers that now report more", "… report less", "… report differently", and "New and removed analyzers".
- **They are tested by running them on source text**, loaded as the compiler loads them, with a violating and a compliant case for each rule.

## Blazor libraries

A library of Blazor components also follows `abstractions-conventions-blazor`: render modes, WebAssembly and trimming (its packages are trim-safe, with the trim analyzer on for `src/`), scripts, styles, bUnit tests, and checking a change in a browser.

## A library that also ships something else

A repository of packages may also ship what is not a NuGet package: an application (a server, as a container image and self-contained builds), or a Visual Studio extension. The first line of its `CLAUDE.md` says so: "A repository of packages (library), which also ships an application (a container)". It is a library repository, with these additions:

- **Its kind** (`AbstractionsRepositoryKind`, which decides the skills it gets): `library-with-application` where it ships an application, as the application's runtime conventions apply to it; `library` where it ships a Visual Studio extension, to which they do not (containers, `/healthz`).

- **The release is the library's**: the same version, branches and channels as the packages, published by the same pipeline; not the release flow of `abstractions-conventions-application` (feature branches into `main`, `major.minor.counter`, one build promoted through environments).
- **An application follows the runtime conventions of `abstractions-conventions-application`**: the container, `/healthz`, typed options and configuration, secrets, logging.
- **Its projects are named in `CLAUDE.md`**: in a root folder of their own (as `server/`), or in `src/` as an exception to "every project in `src/` is a package" (as an old-style project of a Visual Studio extension), which `Directory.Build.props` or the project marks `IsPackable=false`, and the pipeline does not pack.
- **Where its format can not mark a prerelease** (a VSIX's version has numbers only), a prerelease is not published where the release is (the Visual Studio Marketplace): it is a pipeline artifact to install by hand, numbered between the last release and the next. A container image is tagged with the package version, a prerelease included.
- **The documentation library lists where it is published** as a distribution of its own (the Marketplace, a container registry), with the channels it has there.
- **The changelog may be split by audience** when one release has two: "Upgrading: the packages" and "Upgrading: the server" first, then the usual sections.

## Versions and channels

Five branches publish; every other branch only builds and tests.

| Branch | Channel | Package version | For | The API |
| --- | --- | --- | --- | --- |
| `alpha` | alpha | `2.6.0-alpha.30` | The maintainers' own applications | Can change at any time |
| `beta` | beta | `2.6.0-beta.12` | Anyone, for testing | Unstable |
| `preview` | preview | `2.6.0-preview.3` | Anyone, for testing | More stable, not promised |
| `release-candidate` | rc | `2.6.0-rc.2` | Anyone, for testing the release | Stable: only fixes from here |
| `main` (or `master`) | stable | `2.6.0` | Everyone | Compatible within the major version |

- **All the packages of a repository have the same version**, and are published together.
- **`major` and `minor`** are set in one place on each branch (the pipeline's variables, or a file that both the build and the pipeline read); the branches can be on different minor versions.
- **The patch** is one more than the highest `v<major>.<minor>.<n>` git tag, or 0 for a new minor version, which has none. A stable build is tagged `v<version>`.
- **The prerelease number** is a pipeline counter per channel and minor version (`2.6-beta`); it does not start over with a new patch.
- **The assembly version** of a prerelease is `major.minor.patch.<offset + counter>`, with offsets 0 (alpha), 16000 (beta), 32000 (preview) and 48000 (rc); a stable build's is `major.minor.patch.65534`. The pipeline fails a prerelease whose counter reaches its channel's 16000 revisions, where it would pass the next channel's (an alpha above the betas of its version), which the order of assembly versions must never do. A repository changes its offsets when its version moves (right after a release, with a new patch or minor version), not between the prereleases of one version: a new beta (`.16001`) would sort above a preview of the same version from before the change (`.2005`). A prerelease version is not a valid assembly version, so the pipeline passes `Version`, `AssemblyVersion`, `FileVersion` and `InformationalVersion` separately.
- **The decide step**: a version is built and tested, and not published, when nothing that goes into the packages changed (`packagedPaths`: `src`, `skills`, `docs/packages` and the root's build files, with what else the packages pack) since the latest release of its minor version or since the last run of its branch that published (tagged `published`), so that a change to the docs, the tests or the tools alone publishes nothing; a prerelease not when nothing that goes into the packages changed since a commit that a later channel or the stable branch published, a copy of it under another version; and a prerelease not when a later channel or the release already has its version (read from the feed). Versions that only a tool or a site uses go in a `Directory.Packages.props` of its own folder, which imports the root's, so that they are not packaged paths; the documentation package is published with the packages. The run says why, and is named `<version>-not-published`; on a branch that does not publish, it says that.

## How a change moves

1. **On a feature branch**, merged into the earliest prerelease branch that should have it. A minor change may be pushed to a prerelease branch directly, held to what the channel promises: **`release-candidate` only takes fixes**.
2. **Promoted by merging a branch into the next one**: `alpha` into `beta`, `beta` into `preview`, `preview` into `release-candidate`. Each merge publishes that channel, and the proposals it brings get the channel as their status. A change made on a later branch is merged back into the earlier ones, so that they do not drift apart: **when an earlier branch is next used** (as when `alpha` moves on to the next minor version, or gets a change of its own), not after every push to the later one, and not as a step of a promotion. A branch that is only moved to the commit a later branch has already built and tested builds and tests the same tree again, and publishes nothing, as the later channel has its version.
3. **Into the stable branch only through a pull request**, from `release-candidate`, or a `release/<version>` branch made from it (for what the release itself needs, without publishing another release candidate). Completing it publishes the stable version and tags it. A branch policy requires the pull request, and the pipeline's job `PullRequestSource` checks where it comes from.
4. **A hotfix** is a fix to the stable version that can not wait: a `hotfix/<name>` branch from the stable branch, with a pull request of its own. It keeps `major` and `minor`, and has no commit of a prerelease branch (the pipeline refuses it otherwise). After it is completed, merge it forward into the prerelease branches, `release-candidate` included.

## The pipeline

**Start from `references/azure-pipelines.yml`**, a pipeline that runs, with the repository's values marked TODO: copy it and fill them in, rather than writing one; a repository's pipeline differs from it only where the repository does (more stages, as a GitHub mirror). What it does:

One `azure-pipelines.yml`, on every branch: a stage that builds, packs (with the version and the decide step) and runs the unit tests on every target framework; and a stage that publishes, which tags the stable version **before** pushing (a tag without packages only skips a version; packages without a tag would repeat it), then pushes. It packs `src/*/*.csproj`, and the documentation library (in `tools/`, or `site/`), into a folder of its own, as it goes to the feed of the documentation, not with the packages. **A stable package never depends on a prerelease**, but of a .NET not yet released in the group of its own target framework (the toolchain's ABSTOOL006 when a stable version is packed, in place of NU5104; not for the documentation library), which every consumer would get.

## Releasing

**Before publishing**: build the solution, run the tests on every target framework, try the change in the documentation site or the scratch app, and add what changes for the users to `CHANGELOG.md`.

**Before the release candidate**: the library's own dependencies have stable versions, but .NET's own packages for a target framework whose .NET is a preview (`net11.0` beside `net10.0`). A package that floats over the previews of a dependency (`1.*-*`) records the prerelease it restored as its minimum, and finds out only when the stable version is packed (ABSTOOL006). A local pack with a stable version (`dotnet pack -p:Version=<major>.<minor>.0`) finds it first, as a warning (an error only on the stable branch and in a pull request into it).

**A .NET preview** is supported from the previews that are far enough along, typically the middle ones, which often have go-live support: a target framework of its own, with .NET's packages floating over its prereleases (`11.0.*-*`). A stable release may then depend on them in that framework's group only, which only the consumers of the preview get. **When that .NET is released**, the repository floats the stable range (`11.0.*`), an edit to `Directory.Packages.props` that the decide step publishes as a release built against it, so that the group does not keep the preview as its minimum.

**A stable version**:

1. Branch `release/<version>` from `release-candidate`.
2. Give the Unreleased section of `CHANGELOG.md` the version and the date (`## 1.0.0 (2026-12-15)`).
3. Give the proposals the release brings the status "Released in `<version>`", and move them to `proposals/released/`.
4. Move the analyzers' rules from `AnalyzerReleases.Unshipped.md` to `AnalyzerReleases.Shipped.md`.
5. Check that no package depends on a prerelease, but of a .NET not yet released in its framework's group: `dotnet pack -p:Version=<version>` gives no ABSTOOL006.
6. Open the pull request into the stable branch; completing it publishes and tags the version.

**After it**:

1. Merge the stable branch into `release-candidate`, and on into the earlier branches (the decide step publishes nothing for a merge that brings nothing new).
2. **Raise `minor` on `alpha` in the same push as its first change for the next version, never in a commit of its own**; no tag is needed, as its first version is `.0`. A new major version is the same, with `major` raised and `minor` set to 0. Until then, `alpha` stays on the current version, and the decide step publishes nothing for it. A raise alone publishes a copy of the release candidate under a higher version, which every consumer that floats over prereleases takes and keeps, as no later version of the current one is higher (Herreruud.Framework: 5.1.0-alpha.1 was 5.0.0-rc.1, above 5.0.0-rc.2 and 5.0.0).

## For the users of the packages

- **`docs/release-channels.md`** says what the channels mean for the people who use the packages, and how to float on one: `2.6.*-beta*` follows the betas and the release; a pattern ending in `-*` follows every channel, alpha included. With central package management, floating needs `CentralPackageFloatingVersionsEnabled`.
- **`RELEASING.md`** has the rules above as the repository applies them, with its own exceptions.

## The documentation

- **What it covers**, for the developers who use the packages:
  - **Getting started**: installing the packages, the setup an app needs (services, build files, styles, imports), and a first page or call that works;
  - **every public component, type or feature** has a page or a section of one, with an example (a live example, for a component);
  - **the README of every package** (below), and `docs/release-channels.md`, what the channels mean for the users and how to float on one.
- **The documentation library** (see `abstractions-conventions`) is packed and published with the packages, with their version, for the shared documentation sites, which show it with the other libraries.
- **A package README stands on its own**, as it is read on the feed, where the repository is not: what the package is for, how to install it, the setup it needs, and a minimal example; no links into the repository, which the reader can not follow; links to public pages are fine.

## The local version

When the repository's own projects replace its own published packages in one build (as its documentation site, which has the projects, and packages that depend on them), a build without a version gets `major.minor.65534`: above every published version of its minor version, so that NuGet takes the project for the package, and .NET loads the project's assembly where a package was compiled against the published one.
