# Changelog

What changes for the people who use the packages: what you can do now, what behaves differently, and what to change.

## 1.0.1 (2026-12-13)

### Fixed

- **The reference pipeline runs the tests of the older target frameworks of a library that uses ASP.NET Core** (`abstractions-conventions-library`,
  the job `UnitTests` of `references/azure-pipelines.yml`): it installed their runtimes with `UseDotNet@2`'s `packageType: runtime`, which is .NET's
  own alone, so a test project of Blazor components, a server's package or bUnit did not start on net9.0 and net10.0 ("You must install or update
  .NET", `Microsoft.AspNetCore.App`), and the run failed with `Zero tests ran`. It now installs their ASP.NET Core runtimes, which bring .NET's own, with
  `dotnet-install.sh`, after the SDK, into its folder. **What to change**: in a pipeline made from the reference, replace the `UseDotNet@2` steps of the
  older runtimes with the step `Use the runtimes of .NET 9 and 10`, after the step of the SDK; a library whose tests do not use ASP.NET Core can keep
  them.

## 1.0.0 (2026-12-05)

The first version: the conventions of the Abstractions repositories as agent skills (`Abstractions.Conventions`), and the build step that copies the
skills of a project's packages into its repository (`Abstractions.AgentSkills.Targets`).

### 1.0 for a repository that starts with it

The sections below are the changes between the previews, which a repository restructured to an earlier preview reads for what to adopt (its `CLAUDE.md`
names the version). What 1.0 is, for a repository that has not used them:

- **The conventions as agent skills** (`Abstractions.Conventions`): `abstractions-conventions` for every repository, and one for each kind,
  `abstractions-conventions-library`, `-application` and `-multi-repo-application`, with `abstractions-conventions-blazor` for Blazor UI. They say how
  a repository is laid out, built, tested, documented, versioned and released, with the templates and the reference pipeline, and how an existing
  repository is restructured to them, phase by phase.
- **The toolchain** (`Abstractions.Conventions.Toolchain`): a private reference in every project, from the root `Directory.Build.props`. It brings the
  conventions, writes the packages' metadata (company, authors, license, icon, the project's address on the documentation site of its brand and
  channel, the repository, the public mirror on GitHub where `AbstractionsGitHubUrl` names one), and carries `abstractions-toolchain`, how Abstractions
  builds and ships.
- **What a repository sets**: `AbstractionsAgentSkills` and `AbstractionsAgentSkillsRoot` (which folder gets the skills), `AbstractionsRepositoryKind`,
  `AbstractionsBlazorUI=false` where it has no Blazor UI, `AbstractionsBacklogSkill` for the backlog's skill, and `AbstractionsDocumentationLibrary`.
- **What the toolchain checks**, when it packs and builds: ABSTOOL001 (the conventions' skills did not reach the copy step), ABSTOOL002 (metadata that
  the repository still sets itself), ABSTOOL003 (no documentation library named), ABSTOOL004 (a package without a description or README) and ABSTOOL005
  (a kind that is not one of the four), and ABSTOOL006 (a stable package that depends on a prerelease, but of a .NET not yet released in its framework's
  group; an error only where a stable version is released, and not for a documentation library).
- **The copy step** (`Abstractions.AgentSkills.Targets`) has a repository and a changelog of its own; the conventions require its `1.0.2` through 1.x
  (RELEASING.md).
- **A repository that used the copy step before 1.0.0-preview.8** may have the file `.claude/skills/.abstractions-agent-skills` (or under `.agents`),
  where the step now keeps a folder of lists. The build then fails with `MSB4018: The "AbstractionsUpdateAgentSkillsList" task failed unexpectedly`,
  `IOException: Cannot create '….claude\skills\.abstractions-agent-skills' because a file or directory with the same name already exists`. **What to do**:
  delete it if it is a file, commit the deletion, and build.

### Changed since 1.0.0-rc.6

- **The packages float on `1.*`**, now that they are stable: `Abstractions.Conventions.Toolchain`, `Abstractions.Conventions` and
  `Abstractions.AgentSkills.Targets` (the READMEs, `abstractions-toolchain`, `abstractions-conventions-library` and the restructuring). **What to
  change**: a repository that floats them at `1.*-*` floats them at `1.*`, so that the alphas of the next minor version do not reach its build.
- **The repository permissions of a pipeline that tags** (`abstractions-toolchain`): its project's build service needs Contribute and Create tag on the
  repository, which a project finds out at its first stable release (TF401027).

### Changed since 1.0.0-rc.5

- **`Abstractions.Conventions` requires the copy step 1.0.2**, not 1.0.0, so that every repository gets its fixes without referencing it: no false
  ABSSKILL001 for the same version of a package restored into another NuGet cache, and the line endings that git wants in a dev container. **What to
  change**: a repository whose package with skills requires a lower version of the step (`VersionOverride`) raises it to 1.0.2, or its restore fails
  with NU1605.
- **A package raises its minimum of the copy step for a fix its users need**, not for every patch (`abstractions-conventions-library`).
- **The decide step asks for the last publish of each later channel on its own**, not the ten most recent of every branch, behind which a series of
  `alpha` publishes could hide the last one of `release-candidate` or the stable branch; and **warns of a commit it can not fetch**, which it left out
  silently. **What to change**: a repository that took the step of rc.5 takes `Decide whether to publish` again.

### Changed since 1.0.0-rc.4

- **`minor` on `alpha` is raised in the same push as its first change for the next version, never in a commit of its own** (`abstractions-conventions-library`,
  after a release): a raise alone published a copy of the release candidate under a higher version (Herreruud.Framework, 5.1.0-alpha.1 of 5.0.0-rc.1),
  which every consumer that floats over prereleases took, and kept, as no later 5.0 is higher. Merging the later branches back into the earlier ones is
  not a step of a promotion either.
- **The decide step of the reference pipeline does not publish a prerelease that a later channel already published**: when nothing that goes into the
  packages changed since a commit that `release-candidate`, `preview`, `beta` or the stable branch published (the recent runs tagged `published`), not
  only its own branch's. **What to change**: a repository takes the step `Decide whether to publish` of `references/azure-pipelines.yml` again.
- **A version published by mistake is deleted, not unlisted** (`abstractions-toolchain`): Azure Artifacts gives unlisted versions to a restore that
  floats, from its flat container.
- **"An update can change the output" is not a reason to pin a version** whose output is committed and reviewed (`abstractions-conventions`), and
  `Abstractions.Sass.CIBuild` floats on its major version, as our released packages do (`abstractions-toolchain`, with the steps to compile all the
  Sass again after a new version). **What to change**: a repository that pins it floats it, and reviews the CSS of its next build.

### Changed since 1.0.0-rc.3

- **The toolchain's skill and README say which of our packages map to the public feed**, by id: `Abstractions.Conventions*`,
  `Abstractions.AgentSkills.Targets` and `Herreruud.*`, and `Abstractions.Build.Npm` and `Abstractions.Documentation.Packaging` where a repository uses
  them, with `*` to nuget.org for the rest; the skill has the whole `nuget.config`. "Our public ids", as it said before, was read as `Abstractions.*`,
  which also takes `Abstractions.Sass.CIBuild`, on nuget.org only, so its restore failed (NU1101) once its version floated. **What to change**: a
  `nuget.config` that maps `Abstractions.*` to the public feed maps those ids instead.
- **A repository of Blazor components has a documentation site of its own** (`abstractions-conventions-blazor`, "The documentation site of a component
  library"): a host and its WebAssembly client in `site/`, which register its documentation library, run its examples in every render mode, reference the
  projects, and have the frame's browser checks in the pipeline. A new repository has it from the start, and a restructuring adds it in phase 6; the
  conventions only said where such a site goes, so a repository got its documentation library and no site. **What to change**: a repository of Blazor
  components without one adds it.
- **The examples of the skill name no repository**: the example proposal is about retrying a request that timed out, with its finding in
  `audit/2026-01-10-client.md`, and the codes of a repository are `EXAMPLE…`; an agent that followed the examples took them for another repository's.

### Changed since 1.0.0-rc.2

- **The toolchain's skill says what to do after an update of `Abstractions.Documentation.Packaging`**: read "To adopt" in its changelog for each version
  since yours, and go through the checklist of the skill `abstractions-documentation`, as a new version can add what a library declares, which a build
  that passes does not ask for.

### Changed since 1.0.0-rc.1

- **The skill's code style has blank lines**: a blank line separates the steps of a method (after a guard clause, between blocks that do different
  things, and before the final `return`), while the statements of one step stay together. The `.editorconfig` can not check it.

### Changed since 1.0.0-preview.40

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0**, the stable copy step, and keeps that minimum through 1.x. **What to
  change**: a library repository with skills raises its `VersionOverride` to `1.0.0` (from `1.0.0-rc.2`); the last raise, as the minimum stays there.
- **The toolchain's README says that ABSTOOL006 reads the released .NET from the SDK that packs**, so an older SDK, or one pinned in `global.json`, can
  let through a prerelease that a current SDK rejects.

### Changed since 1.0.0-preview.39

- **ABSTOOL006 leaves out a documentation library** (`DocumentationPagesFolder`, from `Abstractions.Documentation.Packaging`), as ABSTOOL003 and the
  project's address do: it goes to the feed of the documentation, which only the documentation sites restore, and follows the prereleases of
  Abstractions.Documentation.Packaging. preview.39 failed the stable release of every repository with a documentation library.
- **ABSTOOL006 is an error only where a stable version is released**: on the stable branch (`main`, or `master`) and in a pull request into it. On a
  developer's machine it is a warning now, as on another branch of a build server: a local version (the repository's own, or the SDK's 1.0.0) is not a
  release, and preview.39 failed a plain `dotnet pack` there.
- **With the error, the package that the pack wrote is deleted** (its `.nupkg` and `.snupkg`), so that a script that pushes the output folder afterwards
  pushes nothing.
- **ABSTOOL006 rejects a prerelease of a .NET that is released**: a prerelease of .NET's own packages is allowed only in the group of a .NET that is not
  released yet (the newest released one is read from the SDK: its runtime's major version, or the one before while that is a preview). A stable package
  with `10.0.0-rc.1` in its `net10.0` group passed preview.39, and would have pinned every consumer on .NET 10 to that rc. **What to change**: once a .NET
  is released, float its stable range (`11.0.*` for `11.0.*-*`), as the conventions said; the check now says so where it was missed.

### Changed since 1.0.0-preview.38

- **ABSTOOL006 is an error only where a stable version is meant**: on the stable branch (`main`, or `master`), in a pull request into it, and in a pack
  on a developer's machine; on another branch of a build server, which packs a stable version only as it has no channel, a warning. preview.38 failed
  every feature branch, and pull request into a prerelease branch, of a repository whose packages still depend on a prerelease.

### Changed since 1.0.0-preview.37

- **A stable package may depend on a prerelease of .NET itself, in the group of its own target framework**: a library that supports a .NET preview
  (`net11.0` beside `net10.0`) releases without waiting for .NET, as NuGet gives that group only to the consumers who chose the preview. The toolchain
  checks the packed nuspec of a stable version (ABSTOOL006, an error) in place of NU5104, which it turns off: a prerelease dependency is allowed only of
  `Microsoft.AspNetCore.*`, `Microsoft.Extensions.*`, `Microsoft.NETCore.*` and `System.*`, with the major version of its group. Once that .NET is
  released, float its stable range (`11.0.*` for `11.0.*-*`), which publishes a release built against it (`abstractions-conventions-library`).
  **What to change**: remove NU5104 from `WarningsAsErrors` in `Directory.Build.props`, where the template had it; until then it does nothing.

### Changed since 1.0.0-preview.36

- **A library's pipeline publishes a version only when something that goes into its packages changed** (the reference pipeline,
  `abstractions-conventions-library`): `packagedPaths` (`src`, `skills`, `docs/packages` and the root's build files, with what else the packages pack),
  compared with the latest release and with the last run of the branch that published, which the stage Publish tags `published`. Before, every push to
  a publishing branch published, as there is no release before 1.0, also for a change to the docs, the tests or the tools alone, and nuget.org keeps
  every version. Versions that only a tool or a site uses go in a `Directory.Packages.props` of its own folder, which imports the root's; on a branch
  that does not publish, the decide step says so. A restructured repository adopts it from the reference pipeline.
- **The repository tests** (`references/repository-tests.md`): the solution items of a nested item folder (as `tests/Shared`) are counted from its own
  depth; and a package without a README page of its own is compared with `DocumentationLibrary.Packages`.
- **Release candidates of the conventions** (RELEASING.md): a skill's text may change, the toolchain's behaviour only for a fix, and a new rule is a
  preview. **The copy step's minimum stays `1.0.0` through 1.x** once the step has it, so that a library's `VersionOverride` keeps working.
- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-rc.2**, whose fresh copies have the line endings that git wants for
  them; a library repository with skills raises its `VersionOverride` to 1.0.0-rc.2 with it, the last such raise before 1.0.0.
- **The copy step's page has left the conventions' documentation**, as its own repository has a documentation library.

### Changed since 1.0.0-preview.35

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-rc.1**, the release candidate of the copy step: preview.36's
  message in a dev container compared the minutes since its mark, which MSBuild wrote as `0,038` with a decimal comma on the .NET 8 SDK on Windows, and as
  `6.1E-05` in a parallel build on every SDK, and failed the build (MSB4086). Restore with `--force-evaluate`; a library repository with skills raises its
  `VersionOverride` to 1.0.0-rc.1 with it.

### Changed since 1.0.0-preview.34

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.36**: the copy step of preview.35, which preview.34
  required, failed a second build in a container (a dev container, or a Dockerfile in a repository that sets `AbstractionsAgentSkills`) on the .NET 8 and
  10 SDKs. Restore with `--force-evaluate`; a library repository with skills raises its `VersionOverride` to 1.0.0-preview.36 with it.

### Changed since 1.0.0-preview.33

- **The copy step is released from a repository of its own**, `Abstractions.AgentSkills.Targets` (Abstractions Packages, mirrored to
  github.com/Abstractions-AS/agent-skills-targets), from 1.0.0-preview.34 on: the package keeps its id, and its versions continue. This repository no
  longer packs it, and `Abstractions.Conventions` requires it from the feeds, at 1.0.0-preview.35, whose step has a public place for other packages'
  targets and says in a dev container why it copies nothing, at the default verbosity. A library repository with skills raises its `VersionOverride` to
  1.0.0-preview.35 with it, or its restore fails (NU1605). Its changes from now on are in its own changelog.
- **The toolchain leaves out skills through the copy step's public target**, `AbstractionsBeforeListAgentSkills`, which the step keeps through 1.x.
- **The restructuring**: its phase 3 says to close the solution in Visual Studio before moving folders, and how to find a Claude Code session that
  started in the old folder; its phase 5 says what to do where central package management is in place already.

### Changed since 1.0.0-preview.32

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.32**, whose records the older copy steps read as
  before, and which says a removed project or skill once. A library repository with skills raises its `VersionOverride` to 1.0.0-preview.32 with it,
  or its restore fails (NU1605).

### Changed since 1.0.0-preview.31

- **The `.gitattributes` template no longer damages binary files in skills**: the copies are `.claude/skills/** text=auto eol=crlf` (and `.agents`),
  not `text eol=crlf`, which made git treat a skill's image as text and change the CRLF pairs inside it, which the copy step then took for the same as
  the package's. A repository that renormalized with the old lines checks the binary files in its skills (`git log --stat` of that commit). The
  restructuring and the toolchain's skill have the new lines.
- **The copy step's records are read by its older versions as before**: preview.30 put the project's file on the first line of a record, which the steps
  of 1.0.0-preview.24 to 28 took for the restore's file, so that preview.26's said of the newer projects that they were gone, with the advice to delete
  their lists, and preview.24's deleted their records. The first line is the restore's file again, and the project's file is on a line of its own, which
  the older steps skip. A test builds the step next to the published preview.24 and preview.26 with one `.sources/`.
- **A removed project is said once**, by the project that is there whose name comes first, and by the others in the detailed log.
- **The removal of a skill is said once also when projects remove it at the same moment**: the project that removes the skill's folder claims it by a
  move first, which only one can do, as two deletes of one folder could both succeed on Windows, and both projects said so.
- **The copy step removes the folders that a skill's deleted files leave empty** (as its `references/`), never one with a file in it.
- **On a build server or in a container, the copy step says why it copies nothing**, at normal verbosity, with the setting that copies there too: a dev
  container is a container build.
- **ABSSKILL001 on a fresh tree** comes from the build after both projects have copied, as the README now says.
- This copy step reaches repositories with the next version, 1.0.0-preview.33, right after this one, which requires it. A library repository with
  skills raises its `VersionOverride` to 1.0.0-preview.32 with it.

### Changed since 1.0.0-preview.30

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.30**, whose step decides that a project is removed
  from its project file, and gives ABSSKILL001 once for each set of versions. A library repository with skills raises its `VersionOverride` to
  1.0.0-preview.30 with it, or its restore fails (NU1605). (1.0.0-preview.29 was not published: its pipeline failed.)

### Changed since 1.0.0-preview.28

- **The `.gitattributes` template no longer damages binary files**: fetched libraries are `**/wwwroot/lib/** text=auto eol=lf`, not `text eol=lf`,
  which made git treat their fonts and images as text, so that a renormalize changed the CRLF pairs inside them. A repository that renormalized with the
  old line checks its fonts and images in that commit (`git log --stat`); the template's comment says that `text` without `=auto` is only for patterns of
  text files alone.
- **A removed project is decided by its project file**, not its restore's file: after a clean (`git clean -xdf`), a build of one project no longer says
  of the others, which are there, that their lists may be deleted. Each project's record in `.sources/` now has its project file too.
- **ABSSKILL001 is one warning for each set of versions**, naming the other projects that have them in the order of their names, not one for each
  other project.
- This copy step reaches repositories with the next version, 1.0.0-preview.31, right after this one, which requires it. A library repository with
  skills raises its `VersionOverride` to 1.0.0-preview.30 with it.
- **`static readonly` fields, as constants, may be in PascalCase or `UPPER_CASE`**: the `.editorconfig` template leaves them unchecked too. The skill says
  that the naming rules are suggestions in the editor, which a build does not check.
- **`tests/Directory.Build.props` makes nothing in `tests/` packable**, a helper library neither; only the runner's properties are for `Tests.*`.
- **`abstractions-conventions-application`**: every page and endpoint of an application with a sign-in has a test of who may open it, which lists them
  from the routing so that a new page fails it until it says; and behind a proxy, the forwarded headers are trusted, or an OpenID Connect sign-in sends
  `http` as its redirect address.
- **`abstractions-conventions-library`**: tests that run the copy step set `AbstractionsAgentSkillsOnBuildServer=true` in their probe project, as the
  step copies nothing in the pipeline.
- **The npm proposal is Beta (1.0)**, with `Abstractions.Build.Npm` 1.0.0-beta.1.

### Changed since 1.0.0-preview.27

- **Constants may be in PascalCase or `UPPER_CASE`, whatever their access**: the `.editorconfig` template leaves them unchecked, as its rule of private
  fields (camelCase) took private constants for fields (IDE1006). Add the template's rule of constants to your `.editorconfig`.

### Changed since 1.0.0-preview.26

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.26**, whose ABSSKILL001 comes only from the project with
  the older version, and which says when a removed project's list keeps its skills. A library repository with skills raises its `VersionOverride` to
  1.0.0-preview.26 with it, or its restore fails (NU1605).

### Changed since 1.0.0-preview.25

- **ABSSKILL001 comes from the project with the older version only**, once for each other project that it found with a newer one, naming each package
  with its two versions, as the package writes its id (`Abstractions.Conventions`, from its `.nuspec`, not the lower case of NuGet's folders), and the
  skills. The project with the newer version says it in the detailed log, as the other's warning says it already; where the folders are not versions of
  one package, both warn, and the text no longer has ". ." where it could not say which is older. It names the other projects it found, which in a
  parallel build are those that built before it since their last restore, not always all of them.
- **A removed project is said while its list keeps its skills**: the other projects' builds say that its restore's file is gone and which list to
  delete; its record in `.sources/` goes with its list (preview.24 deleted the record at once, and said nothing of the list).
- This copy step reaches repositories with the next version, 1.0.0-preview.27, right after this one, which requires it. A library repository with
  skills raises its `VersionOverride` to 1.0.0-preview.26 with it.
- **The reference pipeline's test step runs every test project**, also after one that fails, and fails at the end, and fails, saying so, where no project
  matches its pattern (with `set -e`, the first project that failed ended it, and the others' results were missing).
- **Without the opt-in, `dotnet test` fails** with "global.json defines test runner to be Microsoft.Testing.Platform. All projects must use that test
  runner …", not "runs no test", as preview.24 said: the skill and `templates.md` quote it. `tests/Directory.Build.props` sets the opt-in only for the
  projects named `Tests.*`, so that a helper library in `tests/` stays a library.
- **The restructuring's phase 2 changes the pipeline's test step too**, in the commit that adds `global.json` and the opt-in: the platform's arguments
  (`--report-trx`), not VSTest's (`--logger trx`), or the pipeline fails there, not in phase 7.
- **The offsets of the prerelease assembly versions change when the version moves**, right after a release: preview.24 said that the versions keep their
  order across the change, which holds within a channel, not across them, as a new beta (`.16001`) sorts above a preview of the same version from
  before the change (`.2005`).

### Changed since 1.0.0-preview.24

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.24**, whose ABSSKILL001 comes once for each package at two
  versions and stops for a project that is gone. A library repository with skills raises its `VersionOverride` to 1.0.0-preview.24 with it, or its
  restore fails (NU1605).

### Changed since 1.0.0-preview.23

- **ABSSKILL001 is given once for each package at two versions**, not for each skill and project: it names the package and both versions (as
  `abstractions.conventions 1.0.0-preview.23`, read from NuGet's folders), the other projects, the skills, and which side has the older version, and
  the folder (`.claude/skills`, where preview.22 printed `./skills`). It says to restore the solution in Visual Studio where `dotnet` can not load a
  project, or to reference the same version in both, and `NoWarn` ABSSKILL001 turns it off where the versions differ on purpose.
- **ABSSKILL001 stops when a project is removed or moved**: the step deletes the record of a project whose restore's file is gone, which kept the
  warning going for good. Its list stays, to delete, as before.
- **ABSSKILL001 sees only the projects that run the copy step of 1.0.0-preview.22 or later**, as an older step records nothing: the README and the
  toolchain's skill say so.
- This copy step reaches repositories with the next version, 1.0.0-preview.25, right after this one, which requires it. A library repository with
  skills raises its `VersionOverride` to 1.0.0-preview.24 with it.
- **Test projects opt in to Microsoft.Testing.Platform** (`EnableMSTestRunner`, `OutputType` `Exe`), which `global.json` alone does not do for the
  `MSTest` package: `dotnet test` ran no test. `abstractions-conventions` says so, `templates.md` has a `tests/Directory.Build.props`, and the
  restructuring adds the opt-in with `global.json`.
- **The library's reference pipeline runs the tests with the platform's own arguments** (`dotnet test --project`, `--report-trx`) and publishes the
  results with `PublishTestResults@2`, also when a test fails, rather than the task's `publishTestResults`, which passes VSTest's arguments where its
  version does not detect the platform.
- **The offsets of the prerelease assembly versions are 0, 16000, 32000 and 48000**, and the pipeline fails a counter that reaches 16000: with offsets a
  thousand apart, an alpha counter past 999 gave an assembly version above the betas of the same version. A repository raises them in its pipeline;
  the versions keep their order across the change, as each offset grows.

### Changed since 1.0.0-preview.22

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.22**, whose copy step a parallel build that changes what
  the projects copy does not fail (MSB3501), keeps no dropped skill, leaves no temporary file where git sees it, and warns of projects on different
  versions (ABSSKILL001). A library repository with skills raises its `VersionOverride` to 1.0.0-preview.22 with it, or its restore fails (NU1605).

### Changed since 1.0.0-preview.21

- **The copy step of preview.21 could keep a dropped skill for good**: an interrupted `File.Replace` leaves a backup (`~RF….TMP`) in the folder of the
  lists, which the step read as a project's list. Repositories do not run that step (the conventions required preview.20's), and the step of this version
  fixes it: it reads only the projects' lists, moves a list into place in one step where .NET can, and deletes what an interrupted build left once it is
  ten minutes old. Its temporary files are in `.abstractions-agent-skills/.tmp/`, which git ignores, not in the committed skills folder.
- **ABSSKILL001** warns of a skill that two projects copy from different versions of a package, which they resolved each (as when one was not restored
  again after a new version), naming both: restore every project at once, then build. Not for a project that was restored since it last copied.
- **The removal message** comes from the project that removed the skill, once, and names the folder (`.claude/skills`); the others that dropped it in the
  same build say so in the detailed log.
- This copy step reaches repositories with the next version, 1.0.0-preview.23, which requires it, right after this one. A library repository with
  skills raises its `VersionOverride` to 1.0.0-preview.22 with it.
- **The toolchain's restore advice** keeps its case for a feed with credentials (restore those projects in Visual Studio), and says what to do about
  MSB3501 until the fixed step is required. **A package that carries others' code** packs their notices (`THIRD-PARTY-NOTICES.md`):
  `abstractions-conventions-library` says so, and `abstractions-conventions` beside the optional `LICENSE`.

### Changed since 1.0.0-preview.20

- **`LICENSE` is optional again**: the license is in every package's metadata (`PackageLicenseExpression`, which the toolchain writes), and nothing
  checks or packs the file. A repository adds one only where the license needs its full text, as a license other than MIT-0; the restructuring no
  longer asks for it.
- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.20**, the first version with the copy step of preview.20
  (which required 1.0.0-preview.19, without it): a copy that differs only in its line endings is left alone, and a removed skill is said. Raise the
  version in your `Directory.Packages.props` to at least that, and the `VersionOverride` of a project that packs skills.
- **The copy step no longer fails a parallel build that changes what the projects copy** (MSB3501, a project reading a list that another was writing),
  and removes a skill that every project dropped in that build, not the next: each project writes its list in one move, reads the others' after it,
  and waits for a list or a file that another project holds; projects that delete the same skill at once no longer fail (MSB3061, MSB3231). Its
  comparison of a copy leaves out only a CR before an LF, so a file that is not text is compared exactly. The removal message names each skill once.
  This copy step reaches repositories with the next version, when `Abstractions.Conventions` can require it; until then, a repository that references
  `Abstractions.AgentSkills.Targets` directly, floating, has it.
- **A documentation library in a `tools/` that does not import the root's props** references `Abstractions.AgentSkills.Targets` itself, floating, as
  the root's props do: it is the project that copies the skills.
- **After a new version, restore the whole repository with `--force-evaluate`**: the toolchain's skill and README say so, as a floating version is
  resolved per project, and projects on different versions copy different skills into the same folder.
- **The README of `Abstractions.Conventions`** shows `1.*-*` until 1.0, as `1.*` finds no version yet (NU1102).
- **The restructuring**: its first phase sets `RepoRoot` itself, which the template of the READMEs needs, and a repository that keeps its READMEs where
  they are (as `docs/<id>.md`) skips moving them, as long as its own targets pack them.
- **A package with skills adds them to `AbstractionsAgentSkillFile`**, as the conventions' own packages now do: every version of the step that a
  package may depend on reads it. `HerreruudAgentSkillFile`, its first name, is still read, for the packages that use it.
- **The changelog's older entries are under a heading**, "Up to 1.0.0-preview.18", so that an agent proposes all of them to a repository restructured
  with an older version. **The `CLAUDE.md` template** no longer has "No documentation library yet.", which only a repository without one writes.

### Changed since 1.0.0-preview.19

- **`Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.19**, whose copy step waits for a file that another project
  is writing (under 1.0.0-preview.18). Raise the version in your `Directory.Packages.props` to at least that. (This entry said that preview.19's step leaves alone a
  copy that differs only in its line endings, and says when it removes a skill: those came with preview.20's step, which preview.21 requires.)
- **A repository that publishes skills references `Abstractions.AgentSkills.Targets` directly, floating** (`1.*-*` until 1.0), private, from its root
  `Directory.Build.props`, so that its own build runs the newest copy step; the project that packs the skills keeps the minimum for its users with
  `VersionOverride`. The toolchain's and the library's skills and READMEs say how.
- **The toolchain's settings of the skills add up wherever they are set**, also in a project file, which is read after its props: the kind, Blazor UI,
  the backlog and `AbstractionsAgentSkillsExclude` are combined when the skills are listed. Set them in a props file or a project, not with `-p:`.
- **ABSTOOL005** warns of an `AbstractionsRepositoryKind` the toolchain does not know, which left out no skill. **ABSTOOL004** names the package and
  what the feed shows that it lacks.
- **`abstractions-conventions` has the changelog** as `references/changes.md`, to propose what was added since a repository was created or restructured
  ("Created with the conventions (<version>)." in a new repository's `CLAUDE.md`, beside "Restructured to the conventions (<version>).").
- **`abstractions-conventions`**: Blazor UI is found from the projects that ship, not from a test or a scratch app; a warning that is kept is said where
  it is kept; a stand-in server of the tests counts as real; a public artifact (a package, an image, a GitHub mirror) holds no secret; Microsoft's
  compatibility packages may float on `*`.
- **The templates**: NU5104 is an error in a pull request into the stable branch too (`SYSTEM_PULLREQUEST_TARGETBRANCH`); `Directory.Build.targets`
  sets `PackageReadmeFile` only for the packages in `src/` and shows the README in the project, so the documentation library packs its own (NU5039);
  the `CLAUDE.md` template has the lines the rules look for.
- **The restructuring** leaves out a phase already done, keeps pinned versions under central package management (`CentralPackageFloatingVersionsEnabled`,
  NU1011), and asks for a README's prerequisites in its first phase. **The repository's tests** check that each package is named after its folder.
- **`abstractions-conventions-application`**: the `.dockerignore` keeps the files of `.git` that SourceLink reads.
- **The README of `Abstractions.Conventions`** installs it from the root `Directory.Build.props`; **the toolchain's README** says how to reference it
  without central package management, or with pinned versions.

### Changed since 1.0.0-preview.18

- **`abstractions-backlog` is copied only when asked for**: `AbstractionsBacklogSkill=true` in the root `Directory.Build.props`. It needs the Azure
  DevOps MCP server, which each developer sets up; a repository that does not set it loses its copy at the next build.
- **`AbstractionsAgentSkillsExclude` adds to the skills the kind leaves out**, instead of replacing them: a library that also leaves out a skill names
  only that one. **`AbstractionsBlazorUI=false`** leaves out `abstractions-conventions-blazor` in a repository without Blazor UI.
- **The copy step waits for a skill's file that another project is writing**, as the projects of a repository do in a parallel build, instead of
  retrying with a warning (MSB3026).
- **ABSTOOL004 says what is missing**: the description, the README, or both.
- **`abstractions-conventions` is rewritten**: tables and one rule per bullet, with the reasons in `references/reasons.md`. Its rules change in these:
  - **adopting the conventions**: a repository restructured to them (its `CLAUDE.md` says "Restructured to the conventions (<version>).") keeps its
    structure; one never restructured gets a restructuring proposed, once, with the outcome written into `CLAUDE.md`; a convention added since a
    restructuring is proposed once, as a phase of its own. The agent prepares a phase, and the maintainer commits it, or asks the agent to;
  - **commits**: an agent commits or pushes only when the maintainer explicitly asks, for that occasion;
  - **secrets**: a private repository may commit development secrets (test keys included) and secrets of little value; never production secrets,
    release signing keys, or anything in a public repository or a GitHub mirror;
  - **new rules**: the newest language features also for older target frameworks; a build clean of warnings and analyzer messages; no test whose result
    its own fakes or mocks decide; `[LoggerMessage]` only on a hot path; a debug keystore may be committed;
  - `LICENSE` is one of the files of a repository of packages.
- **The restructuring** (`references/restructuring.md`) has a phase for build steps (hand-written npm targets replaced by `Abstractions.Build.Npm`); its
  first phase works without central package management (the version on the toolchain's reference until then), sets the repository kind and
  `AbstractionsDocumentationPage=false`, and removes every property set to `$(Version)`.
- **The library's reference pipeline** packs on every branch (publishing from five), uses Node in its Pack job, and installs the runtimes of older
  target frameworks for the tests. **The templates** have NU5104 as an error on the stable branch, and the `Directory.Build.targets` that packs the
  READMEs. **The repository's tests** fail when git is missing, and check the root files too.
- **`abstractions-conventions-library`**: a library's own version of the copy step is at least the conventions' minimum; a library with a Visual Studio
  extension uses the kind `library`.

### Up to 1.0.0-preview.18

- The packages link to their own page on the documentation site, and to their repository on GitHub, `Abstractions-AS/conventions`.
- On nuget.org from the preview channel on, and with the release channels of the libraries (see the release channels).
- **`AbstractionsRepositoryKind`** (`library`, `library-with-application`, `application`, `multi-repo-application`) in the root `Directory.Build.props`
  leaves out the conventions' skills that do not apply to the kind; `AbstractionsAgentSkillsExclude` still names them itself where it is set.
- `abstractions-conventions` allows a mutation check in place (with a fingerprint, restored in a `finally`) as well as in a worktree; marks which files
  every repository has are only for a new one; lets a private repository track development and test keys when its `CLAUDE.md` says so; has the
  repository's own tests to copy (`references/repository-tests.md`); and gives the skill copies `eol=crlf` in the `.gitattributes` template.
- Adopting the toolchain without a documentation library is complete with `AbstractionsDocumentationPage=false`: creating the library is a task of its own.
- `Abstractions.Conventions` requires the version of `Abstractions.AgentSkills.Targets` where the copy step last changed, not its own version, so a
  restore right after a new version no longer reports NU1107 in a repository that also references `Abstractions.AgentSkills.Targets` itself.
- `abstractions-conventions-blazor` builds a JavaScript bundle that needs Node with `Abstractions.Build.Npm`, not with npm targets of the repository's own.
- The copy step copies nothing on a build server or in a container build (`TF_BUILD`, `CI`, `DOTNET_RUNNING_IN_CONTAINER`), unless
  `AbstractionsAgentSkillsOnBuildServer` is `true`. A test of a repository that checks the copies in its pipeline sets it.
- The copy step reads `AbstractionsAgentSkillFile` as well as `HerreruudAgentSkillFile`, for a package's skills (from this version on).
- The copy step keeps the layout of its lists from 1.0.0-preview.8 on, so the projects of one repository can run different versions of it.
- The copy step removes the folder of a skill that is gone on Linux and macOS too, where it left the folder empty (git does not keep it).
- **The documentation library is required**: `abstractions-conventions` says every repository with packages has one, which the root
  `Directory.Build.props` names (`AbstractionsDocumentationLibrary`), and a repository without one creates it when it adopts the conventions, or sets
  `AbstractionsDocumentationPage=false` until it does. A missing library is no longer one of the overrides a repository writes into its `CLAUDE.md`.
- **Restructuring an existing repository**: when the user asks for it, `abstractions-conventions` follows `references/restructuring.md`, six phases with
  a commit each (the toolchain and metadata, the root files, the layout, central package management, the documentation library and tests, the pipeline),
  with what the user skips written into `CLAUDE.md`. Adopting the skills alone still keeps a repository's structure.
- `abstractions-conventions-library` and the README of `Abstractions.AgentSkills.Targets` say how a repository's own reference to the copy step is
  versioned (the highest that a package in the project requires), which avoids NU1605.
- `Abstractions.Conventions` requires `Abstractions.AgentSkills.Targets` 1.0.0-preview.13, where the copy step last changed, so every project that gets the
  conventions copies nothing on a build server, and removes a dropped skill's folder on Linux too. A repository that references the copy step itself
  raises that reference to 1.0.0-preview.13 as well.
- **A library's pipeline to start from**: `abstractions-conventions-library` has `references/azure-pipelines.yml`, a pipeline that runs, with the
  repository's values marked TODO, and its release steps as checklists.
- `abstractions-conventions-library` covers a library that also ships an application (a container) or a Visual Studio extension, and packages with agent
  skills: the dependency on the copy step flows to the consumer at a minimum version, and a package's own targets check
  `AbstractionsAgentSkillsRequested`.
- `abstractions-conventions` gives the exact paths of the lists to leave out of git, an exclusion for a library that also ships an application, a
  changelog split by audience, and what a repository that adopts the conventions writes into its `CLAUDE.md` as overrides.
- The documentation: getting started, the skills, the kinds of repository, how the conventions apply, and carrying skills in a package of your own, on the
  documentation site.
