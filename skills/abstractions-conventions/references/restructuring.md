# Restructuring an existing repository

The phases of a repository of packages (a library). An application has no recipe of its own yet: propose the phases that fit it (the root files, the
layout, central package management, the documentation library and tests), and ask about the rest.

A repository that has never been restructured to the conventions (its `CLAUDE.md` has no line "Restructured to the conventions", and records no
decision about a restructuring) gets these phases proposed, once. Before the first, read the repository and tell the user which phases apply, which do
not, and what each will change; start once they agree. A phase that the repository already satisfies (as a repository restructured before the line
existed, with its layout and central package management already in place) is left out of the proposal, and the proposal says so.

- **Each phase is a commit of its own**, built and tested before the next, so that a phase that goes wrong is reverted alone. The agent prepares it; the
  maintainer reviews it and commits, or explicitly asks the agent to commit it. Agreeing to a phase is not asking for its commit.
- **The outcome goes into `CLAUDE.md`**: the phases done, those the user skips (under the conventions it overrides, with the reason), or that the
  restructuring was declined, with the differences that remain listed as overrides. Once it is there, the restructuring is not proposed again, and the
  repository keeps its structure.
- **A restructured repository** whose line names an older version gets the conventions added since then (`changes.md`, the changelog in the package)
  proposed once, as phases of their own, and the line updated to the current version.

## Before you start

- [ ] Work on a branch of its own (or a worktree), never on the stable branch.
- [ ] Build and test the repository as it is, and note what fails already: a phase must not be blamed for an old failure.
- [ ] Pack the packages as they are (`dotnet pack -o baseline`), to compare each phase's packages with: the files, the dependencies and the metadata.
- [ ] Work out the kind of the repository (see Which kind of repository), confirm it with the user, and write it in the first line of `CLAUDE.md`.

## 1. The toolchain and the package metadata

| Step | Why |
| --- | --- |
| Move `Directory.Build.props` (and `Directory.Build.targets`, `Directory.Packages.props`, where they exist) to the root, if they are in `src/` | `AbstractionsAgentSkillsRoot=$(MSBuildThisFileDirectory)` puts the skills next to it, where an agent at the root finds them |
| Reference the organization's build package from the root `Directory.Build.props`, private, with `AbstractionsAgentSkills` and `AbstractionsAgentSkillsRoot`. Without central package management yet (phase 5), the version is on the reference (`Version="1.*"`); phase 5 moves it to `Directory.Packages.props`. With central package management already there, the version goes in `Directory.Packages.props`, with `CentralPackageFloatingVersionsEnabled`, which leaves pinned versions pinned | The metadata and the skills, in every project. A reference without a version needs central package management (NU1015), and central package management forbids the other references' versions (NU1008) until phase 5; a floating version needs `CentralPackageFloatingVersionsEnabled` (NU1011) |
| Set `AbstractionsRepositoryKind` (`library`, or `library-with-application`), and `AbstractionsBlazorUI=false` where there is no Blazor UI | Leaves out the skills that do not apply |
| Map the organization's packages to their feed in `nuget.config` | The restore finds them |
| Delete the metadata the build package writes (`Company`, `Authors`, `Copyright`, the license, `PackageProjectUrl`, the icon, unless a package packs one of its own) | Otherwise the old values win; packing warns of each that is left (ABSTOOL002) |
| Remove every property set to `$(Version)` (`AssemblyVersion`, `FileVersion`, `AssemblyFileVersion`, `InformationalVersion`, `ApplicationVersion`, `ProductVersion`), a local `3.14.*` with `Deterministic` off, and a fixed local version (`<Version>3.14.0</Version>`): a local build then has the SDK's default (`1.0.0`), or `major.minor.65534` where the repository's projects replace its own published packages | A prerelease version is not a valid assembly or file version (CS7034, CS7035); the pipeline passes the versions separately |
| Give every package a `Description`, and a README: its page `docs/packages/<PackageId>.md`, packed by the `Directory.Build.targets` of `templates.md`, with `RepoRoot` in `Directory.Build.props`, which that template needs (set here, not left to phase 2). A repository that keeps its READMEs elsewhere (as `docs/<PackageId>.md`) keeps them there, as an override in `CLAUDE.md`, when its own targets pack them | Not the SDK's "Package Description"; the feed shows both (ABSTOOL004) |
| Set `AbstractionsDocumentationPage=false`, and "No documentation library yet" in `CLAUDE.md`, until phase 6 creates the library; where a documentation library exists but does not list the packages (their READMEs elsewhere than `docs/packages`), the same, with "The documentation library does not list the packages yet." | Otherwise packing warns (ABSTOOL003), or the packages' address leads to a page that says the site does not document them |
| For each folder the repository copies the skills to (`.claude`, `.agents`, as `AbstractionsAgentSkills` says): `<folder>/skills/.abstractions-agent-skills/` in `.gitignore`, and `<folder>/skills/** text=auto eol=crlf` in `.gitattributes`; build, and commit the copied skills | The skills are committed in CRLF, their lists are not |

Pack (ABSTOOL002, 003 and 004 show when packing, not in a build), and compare the packages with the baseline: only the metadata and the README may
differ.

## 2. The root files

- [ ] `.editorconfig`, from `references/templates.md`. An older repository with its own may keep it (an override in `CLAUDE.md`); a new one does not
      reformat code in the same commit: formatting is a commit of its own, or none.
- [ ] `.gitattributes` with `* text=auto eol=crlf`, then `git add --renormalize .` in a commit of its own, which changes only line endings.
- [ ] `global.json` with the test runner, once there are tests, and in the same commit the test projects' opt-in (`tests/Directory.Build.props` of
      `templates.md`, or `EnableMSTestRunner` and `OutputType` `Exe` in each), or `dotnet test` fails ("All projects must use that test runner"); and the
      pipeline's test step, which runs on the new runner from this commit: the platform's arguments (`--report-trx`, not `--logger trx`), and not the
      task's `publishTestResults`, which passes VSTest's (the test step of the reference pipeline, ahead of phase 7); `nuget.config` with the sources
      cleared and mapped.
- [ ] `CHANGELOG.md` with an Unreleased section, and `README.md` with the table of the packages. No `LICENSE`, unless the license needs its full text
      (a license other than MIT-0): the packages' metadata has it.

## 3. The layout

- [ ] The solution at the root, as a `.slnx` named after the repository (`dotnet sln migrate`), with the solution folders mirroring the file system.
- [ ] Every project one level down in a root folder: packages in `src/`, tests in `tests/`, scratch apps and tools in `tools/` (with a
      `tools/Directory.Build.props` that sets `IsPackable` to `false`).
- [ ] Move projects with `git mv`, so their history follows, and fix the project references, `$(RepoRoot)` paths and the pipeline's globs in the same
      commit. Close the solution in Visual Studio first: it holds the folders (a move fails with "Permission denied"), and writes its copy of the solution
      back where it was; delete such a copy after the move.
- [ ] A Claude Code session is filed under the folder it started in: when the solution moves to the root, a session started in the old folder (as one
      that Visual Studio started where the solution was) is no longer listed from the root. Resume it from the old folder, `claude --resume <id>`, or
      start a new one at the root, and say so to the maintainer.
- [ ] Every file that no project owns is a solution item, in the solution folder of its folder.

Build and test, and compare the packages with the baseline: the same files.

## 4. The build steps

- [ ] A build step that an organization's build package does, written by hand in the repository (as npm targets: `NpmInstall`, `NpmRunBuild`), is
      replaced by the package (`Abstractions.Build.Npm`, whose README has the steps): its targets and the items that only served them removed, a bundle
      that was committed taken out of git (`git rm --cached`, and `.gitignore`), and what the package needs added (`.node-version`, `engines.node`).
- [ ] Pack from a clean checkout, and compare the packages with the baseline: the same files.

## 5. Central package management

- [ ] `Directory.Packages.props` with `ManagePackageVersionsCentrally` and `CentralPackageFloatingVersionsEnabled`, every version from the project files
      (and the build package's, from phase 1), floating where the conventions say, pinned exactly where a reason says (with the reason). Where
      central package management is in place already, only float the versions that are pinned without a reason, or with one that floating handles:
      that an update can change what the build writes, where that is committed and reviewed (as compiled CSS).
- [ ] Remove the versions from the project files and `Directory.Build.props`.
- [ ] `dotnet restore --force-evaluate`, and compare the restored versions with those before (`obj/project.assets.json`): a floating version may take a
      newer one, which is a change to test, not to hide.

## 6. The documentation library and the repository's tests

- [ ] The package READMEs, in `docs/packages/<PackageId>.md` since phase 1, each standing on its own: what the package is for, how to install it, the
      setup it needs, and a minimal example.
- [ ] The documentation library in `tools/<Product>.Documentation`, named in the root `Directory.Build.props` (`AbstractionsDocumentationLibrary`), with
      the guide in `docs/guide` (getting started first), which lists the packages' READMEs; then `AbstractionsDocumentationPage=false` and its line in
      `CLAUDE.md` are removed. The library packs a README of its own (`templates.md`).
- [ ] For a library of Blazor components, its documentation site in `site/`, which registers the library and runs its examples, with the frame's
      browser checks in the pipeline (`abstractions-conventions-blazor`, "The documentation site of a component library"), if the repository has none.
- [ ] The test project, `tests/Tests.<Product>.UnitTests`, on the test framework of the conventions, if the repository has none; with the repository's
      tests (`references/repository-tests.md`): the solution items, every package has its README, every package is a page of the documentation library.

## 7. The pipeline

- [ ] `azure-pipelines.yml` of a library: from `abstractions-conventions-library`'s `references/azure-pipelines.yml`, with the repository's names,
      feeds, packages and target frameworks filled in. Not written from scratch.
- [ ] The branches of the channels, created when a change is first promoted to them, and the branch policy on the stable branch.
- [ ] Run it on a feature branch first (it builds, packs and tests, and publishes nothing), then on `alpha`.

## After the last phase

- [ ] `CLAUDE.md`: the kind, the layout, how to build and test, the decisions to keep, and the overrides (the phases skipped, with their reasons).
- [ ] The line "Restructured to the conventions (<version of Abstractions.Conventions>)." in `CLAUDE.md`, after the kind: it tells the next agent that
      the repository's differences from the conventions are decisions, not leftovers.
- [ ] Compare the packages with the baseline once more, and tell the user what differs and why.
