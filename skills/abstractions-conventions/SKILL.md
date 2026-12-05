---
name: abstractions-conventions
description: The conventions that every Abstractions repository follows - repository layout, solution and project files, code style (the .editorconfig and Directory.Build.props templates, no primary constructors in classes, var, no global usings, nullable off), tests with MSTest 4 on Microsoft.Testing.Platform, documentation and package READMEs, CHANGELOG.md with an Unreleased section, proposals, floating package versions, line endings with .gitattributes, secrets, agent skills, and how they apply to a new, an existing or a restructured repository. Use when creating or restructuring a repository, adding a project, tests, documentation or a changelog entry, or deciding where a file goes or how code is written.
---

# The conventions of an Abstractions repository

The rules every Abstractions repository follows, whatever it builds. The skill of its kind adds to them (see Which kind of repository).

| Reference | What |
| --- | --- |
| `references/templates.md` | The root files: `CLAUDE.md`, `.editorconfig`, `Directory.Build.props`, `Directory.Build.targets` (a repository of packages), `.gitattributes`, `.gitignore`, `nuget.config`, `Directory.Packages.props`, `global.json`, `tests/Directory.Build.props`, `CHANGELOG.md` |
| `references/proposals.md` | A proposal, and `proposals/README.md` |
| `references/restructuring.md` | Restructuring an existing repository of packages, in phases |
| `references/repository-tests.md` | The tests of the repository itself, to copy |
| `references/reasons.md` | Why the rules are as they are; read it when a rule is questioned or a case is unclear |
| `references/changes.md` | The changelog of the conventions, in the package: what was added or changed in which version |

## Which kind of repository

| Kind | Skills |
| --- | --- |
| A library: a repository of packages | `abstractions-conventions-library` |
| A library that also ships an application (a log server as a container) | `abstractions-conventions-library`: the release of its packages; and the runtime conventions of `abstractions-conventions-application` (see A library that also ships something else in the library skill) |
| A library that also ships a Visual Studio extension (a compiler's extension) | `abstractions-conventions-library` (see A library that also ships something else) |
| An application, in one repository | `abstractions-conventions-application` |
| A part of an application in several repositories | `abstractions-conventions-application` and `abstractions-conventions-multi-repo-application` |
| A mobile app (MAUI), usually a part of an application in several repositories | The application's, where they fit (below) |
| With Blazor UI, of any kind | `abstractions-conventions-blazor` as well |

- **The kind is in the first lines of `CLAUDE.md`**, as "A repository of packages (library), with Blazor UI." Read it there, and follow the skills it names.
- **Where `CLAUDE.md` does not say**: work it out from what is there, tell the user what you concluded and why, and write it into `CLAUDE.md` once they confirm, with the conventions the repository overrides:
  - a library: the projects in `src/` are packed as packages, and the pipeline publishes them to a feed;
  - an application: a host project (a web host or a service in `Program.cs`), `appsettings.json`, a `Dockerfile` or a deployment;
  - a part of an application in several repositories: an application that publishes packages for the application's other repositories, or uses theirs;
  - Blazor UI: `.razor` files in a project that ships (a package, or the application), not only in a scratch app or a tool;
  - a mobile app (MAUI): `<UseMaui>true</UseMaui>`, or an Android or iOS target framework (`net11.0-android`, `net11.0-ios`).
- **A new repository**: ask the user first (its kind, with Blazor UI or not, a mobile app or not). Then create it with the kind in `CLAUDE.md` from the first commit, and with what that kind needs (the layout, the root files, the pipeline, and for a library of Blazor components its documentation site, `abstractions-conventions-blazor`).
- **A mobile app has no conventions of its own yet.** Follow the application's where they fit (branches and pull requests, versions shown to users, typed options, the changelog); do not apply what does not (containers, `/healthz`, promoting one build through environments); and ask the user about the rest: signing, the store builds and their tracks, and the build number the stores require to increase.
  - **Release and upload signing keys** (an Android upload or release keystore, an iOS distribution certificate) are never committed, also in a private repository: the pipeline gets them from its secure files.
  - **A debug keystore may be committed**, so that every developer's build has the same signature.

## How the conventions apply

| The repository | What to do |
| --- | --- |
| **New** | Follow the conventions fully, from its first commit, with "Created with the conventions (<version>)." in `CLAUDE.md`; it is then treated as restructured to that version |
| **Restructured to the conventions, or settled** (its `CLAUDE.md` has the line "Restructured to the conventions (<version>)." or "Created with the conventions (<version>).", the version of `Abstractions.Conventions` it was restructured against, which a restructuring's last step writes; or records the outcome of a restructuring that was proposed: declined, or some phases done and the others skipped) | Keep its structure: where it differs from the conventions, it was decided, and its `CLAUDE.md` lists it under the conventions it overrides. Do not rename a branch, move tests or rewrite files to match. A convention added since that version (`references/changes.md`) is proposed once, as a phase of its own; the outcome goes into `CLAUDE.md`, and the line gets the current version |
| **Never restructured** (an older repository adopting the conventions, whose `CLAUDE.md` has neither that line nor an outcome) | Propose a restructuring once: the phases of `references/restructuring.md` that apply, in their order (the toolchain and metadata, the root files, the layout, the build steps, central package management, the documentation library and tests, the pipeline). The user decides which to do; the outcome goes into `CLAUDE.md` (the phases done, those skipped with the reason, or that the restructuring was declined), with the differences that remain listed as overrides, and once it is there, it is not proposed again. The phases are those of a repository of packages; for an application, propose those that fit (the root files, the layout, central package management, the documentation library and tests), and ask about the rest. An evaluation proposes the phases, not a list of findings |

- **The agent never restructures on its own**: it proposes, and prepares a phase once the user agrees. Each phase is a commit of its own, which the maintainer reviews and makes, or explicitly asks the agent to make: agreeing to a phase is not asking for its commit.
- **A part that does not exist yet follows the conventions when it is added**, as tests in a repository that has none, or a `.gitattributes` in one without it.
- **`CLAUDE.md` wins** where it states a rule of its own: it says what the repository is, its layout, its decisions, and the conventions it overrides.
- **The overrides in `CLAUDE.md`**: where a repository differs from the conventions by decision (in a restructured repository, what its restructuring kept; in one being restructured, the phases the user skips), `CLAUDE.md` lists it, with the reason, under the conventions it overrides. What it usually is:
  - the stable branch (`master`, which is never renamed);
  - where the package READMEs are (as `docs/<id>.md`);
  - the assembly version of a local build (as `3.14.*` with `Deterministic` off), where a restructuring has not removed it yet;
  - `.gitattributes` (`* text=auto` without `eol=crlf`);
  - how tests run in parallel (by class, or not for integration tests);
  - the changelog's sections;
  - code style it does not follow (as `[LoggerMessage]` on a hot path);
  - the skills it leaves out (`AbstractionsAgentSkillsExclude`).
- **A missing documentation library is not an override**: it is created, as a task of its own (see Documentation).

## Working in a repository

- **Do not commit, and do not push.** The maintainer commits. The exception is a commit or push that the maintainer explicitly asks for, for that occasion only: it is not a standing permission, and it is not implied by a repository the maintainer has not written code in.
- **Never merge into or push to the stable branch** (see The stable branch).
- **Do not rename a folder, a project or a package** without asking.
- **Before calling a fix done, run a mutation check**: change the source once to undo the fix, build, run the tests and see them fail, and restore the source. Either way:
  - **in place**: fingerprint the file (SHA-256), change it, build and test, restore it in a `finally`, and check the fingerprint; nothing is committed or built for publishing meanwhile;
  - **on a copy**: a git worktree of the commit with the working tree's changes copied in, removed afterwards. Needed where a build writes outside the tracked files and would keep the changed line (npm into `node_modules`, a generator into committed output). On Windows, delete `node_modules` before `git worktree remove`, or set `core.longpaths`.

## Files every repository has

At its root (the templates are in `references/templates.md`). A new repository has them from its first commit. Another gets those it lacks in its restructuring, or when it first needs one, and keeps the equivalents it has (as a `RELEASE_NOTES.md` for the changelog), which its `CLAUDE.md` names: a restructuring may propose to rename one, but an agent never adds a second next to it.

| File | What |
| --- | --- |
| `<Repository>.slnx` | The solution, named after the repository, with every project and every file that no project owns |
| `README.md` | What the repository is, and how to build and test it; a repository of packages adds a table of its packages, pointing to their READMEs |
| `CLAUDE.md` | For an agent: the kind first, then what it is, its layout, how to build and test it, its decisions to keep, and the conventions it overrides |
| `CHANGELOG.md` | What changes for the people who use what the repository makes, with an Unreleased section |
| `.editorconfig` | The code style and formatting |
| `.gitattributes` | The line endings of every checkout |
| `.gitignore` | `bin/`, `obj/`, `.vs/`, `artifacts/`, `*.user`, the lists of the skills' copy step, and what else the repository's tools write |
| `nuget.config` | The package sources, cleared and mapped |
| `Directory.Build.props` | The settings every project shares |
| `Directory.Packages.props` | The versions of every package the projects use |
| `global.json` | The test runner, Microsoft.Testing.Platform, once the repository has tests |
| `azure-pipelines.yml` | The pipeline: what it does is the library's or the application's |
| `proposals/README.md` | The index of the proposals: in a new repository from the start, also when there are none yet; otherwise with the first proposal |

Not `LICENSE`: the license is in every package's metadata (`PackageLicenseExpression`, which the toolchain writes), and nothing reads the file. A repository has one only where the license needs its full text, as a license other than MIT-0. Others' code is another matter: a package that carries it packs their notices (see `abstractions-conventions-library`).

And in its folders: `docs/` with the documentation's pages, `tools/` with the documentation library, `src/` and `tests/`. A `Directory.Build.targets` only when the repository has shared targets (as the packing of READMEs and skills in a repository of packages).

## The stable branch

- **`main`** in a new repository; an older one created with `master` keeps it, also when it is restructured. Use the name the repository has, and never rename it.
- **Protected in every repository**: it changes only through pull requests, never a push, and a branch policy enforces it (a pull request required, with the pipeline as build validation), not only an agreement. Which branches a pull request into it may come from is the kind's: release branches for a library, feature branches for an application.
- **Work happens on a branch of its own**, named for what it does (`feature/<name>`, `fix/<name>`), never on the stable branch.

## Repository layout

- **One solution at the root**: a `.slnx` named after the repository. Its solution folders mirror the file system.
- **Every project is a folder exactly one level down** in a root folder, named exactly after its project:

  | Folder | Projects | Its `Directory.Build.props` |
  | --- | --- | --- |
  | `src/` | The packages | — |
  | `tests/` | The test projects | — |
  | `tools/` | Tools, scratch apps, the documentation library | Imports the root's and sets `IsPackable` to `false`; or does not import the root's at all, and then a packed project there (the documentation library) references what it needs of the root's itself (the package that writes the packages' metadata, and the floating reference to `Abstractions.AgentSkills.Targets` where the repository publishes skills) and sets `AbstractionsAgentSkills` itself |
  | `site/` | A documentation site of the repository's own | Imports the root's and sets `IsPackable` to `false` |

  The documentation library sets `IsPackable` back to `true` where it is packed.
- **A file that no project owns is a solution item** in the `.slnx`, each listed by name: the root files in "Solution Items", and the files of `docs/`, `skills/`, `proposals/`, the top of `tools/` and the like in the solution folder of their own folder, all the way down (`docs/guide/index.md` in `/docs/guide/`, not in `/docs/`), with a solution folder for every folder on the way (`<Folder Name="/docs/" />`). Add a new file to the `.slnx` by hand.
- **The skills' copies are not solution items** (`.claude/skills`, `.agents/skills`): the build writes them, and they change with the packages.
- **A test of the repository checks the solution items** (`references/repository-tests.md`): it fails for a file that is not listed, one that is gone, or one in the wrong solution folder. It finds the files as the working tree has them, without what git ignores (`git ls-files --cached --others --exclude-standard`, keeping only the files that exist), so that it is right before a commit too.
- **Shared files are reached through `$(RepoRoot)`**, set in `Directory.Build.props` to `$(MSBuildThisFileDirectory)`, never through `..`.
- **A project file holds only what is its own**: its description, references and targets. Shared settings are in `Directory.Build.props`, shared targets in `Directory.Build.targets`.

## Project settings

In `Directory.Build.props` (the template is in `references/templates.md`):

| Setting | Value |
| --- | --- |
| `LangVersion` | Always set: `latest`, or `preview` where the repository uses preview features or targets a .NET in preview. Never left to the default |
| `Nullable` | Off. A project that turns it on is followed in that project |
| `ImplicitUsings` | Off. Allowed in a project with Razor components, by that project's choice, with a comment saying why; `_Imports.razor` holds what is particular to the project's components |

- **Use the newest language's features also in a project that targets an older framework** (net8.0, `netstandard2.0`), except where these conventions say otherwise: the language version does not follow the target framework. Only a feature that needs a newer runtime is held back, and the compiler says which.
- **Never a hand-written `global using`**, in any project, also not in a `GlobalUsings.cs`. Every file declares its own usings.
- **Builds are deterministic**: the version of what a repository builds has no wildcard (`3.14.*`), and there is no local version by default. This is the repository's own version, not its dependencies, which float (see Packages).
- **A repository whose own projects replace its own published packages in one build** (a documentation site that has both the projects and packages that depend on them) gets a local version derived from its own: `major.minor.65534`, above every published version of its minor version. `major` and `minor` are then in one place that both the build and the pipeline read.
- **A reference to a build tool is private** (`PrivateAssets="all"`), as `Abstractions.Sass.CIBuild` and SourceLink.

## Code style

Follow `.editorconfig` (the template is in `references/templates.md`). What it sets, and what it can not:

- **A build is clean**: no warnings and no analyzer messages, so that a new one stands out. Fix a message your change causes, rather than leaving it; suppress one only where it does not apply, where it is, with the reason (as a sample that shows an analyzer's warning on purpose). A warning kept on purpose, as a signal (as MSB3277 in a Visual Studio extension, which tells of a conflict with Visual Studio's own assemblies), is named in `CLAUDE.md` with its reason.
- **No primary constructors in classes**: a constructor that assigns fields, with `this.` where a parameter has the field's name (`this.field = field;`). Records keep their primary constructors.
- **`var` by default, not dogmatically**: `var` when the type is clear from the line or does not matter; the type spelled out when it tells the reader something.
- **Expression bodies** for a method or constructor whose body is a single line or a single expression, also one that wraps onto a continuation line (`=> Call(...)` and `.Then(...)` below it); a block for more. Properties, accessors and lambdas are expression-bodied as fits.
- **An `if` whose body is a single statement has no braces**, with the statement on the next line; a body of more than one statement has braces, and so has an `if` with an `else` that is a block.
- **A blank line separates the steps of a method**: after a guard clause that returns or throws, between blocks that do different things, and before the final `return`; the statements of one step stay together. The `.editorconfig` can not check it (IDE2003 only sees a block that ends in `}`).
- **Private fields in camelCase, without `_`.** `this.` only where it is needed. Constants and `static readonly` fields in PascalCase or `UPPER_CASE`, whatever their access, which the `.editorconfig` leaves unchecked. The naming rules are suggestions, shown in the editor: a build does not check names, so "a build is clean" says nothing about them.
- **Namespaces need not follow folders**: a library keeps a few namespaces, one per area, while folders group its files. Do not change a namespace to match its folder, also when IDE0130 suggests it.
- **One type per file**: every class, record, interface and enum has a file of its own, and folders group them. A generic type and its non-generic base are `Name.cs` and `Name[T].cs`. In tests, the types that only one test class needs (its models, fakes) may be in its file, after it. Any other exception is a real constraint, said in the file.
- **`using` directives go outside the namespace.** New files use file-scoped namespaces; an edit keeps the style of the file.
- **Collection expressions**: `[a, b]` and `[.. items]`, not `new[] { }`, `.ToArray()` or `.ToList()`, where the target type supports them on every target framework.
- **Interfaces start with `I`**; types and members are PascalCase.
- **Logging through `ILogger` on a hot path uses `[LoggerMessage]`** source generation; elsewhere a plain `ILogger` call is fine where it reads better. A project whose logging provider does not record an exception's details puts the exception's text in the message.

## Tests

- **One unit test project per repository**, with a folder for each library it covers. Separate projects only by kind of test: integration tests that need infrastructure (a database, an API, containers), and code analysis. One project per library is allowed where the libraries differ much, as the repository's `CLAUDE.md` states.
- **Names**: `Tests.<…>.UnitTests` (pipelines run `**/Tests.*.UnitTests*.csproj`, so a project that does not match is not run), `Tests.<…>.Integration`. The namespace is `Tests.` followed by the library's.
- **MSTest 4 on Microsoft.Testing.Platform**: the `MSTest` package floating at `4.*` in `Directory.Packages.props`, `global.json` selecting the runner (`"test": { "runner": "Microsoft.Testing.Platform" }`), and each test project opting in with `EnableMSTestRunner` and `OutputType` `Exe` (`tests/Directory.Build.props` in `references/templates.md`): without the opt-in, `dotnet test` fails with "global.json defines test runner to be Microsoft.Testing.Platform. All projects must use that test runner. The following test projects are using VSTest test runner: …". A repository that uses `MSTest.Sdk`, which opts in by itself, keeps it.
- **Run a test project** with `dotnet test` from its folder, or with the absolute path of its project file.
- **Test classes** are `[TestClass] public sealed class`; **test methods** are named `Method_Scenario_Expectation`.
- **The asserts of MSTest 4**: `Assert.AreEqual`, `Assert.Contains`, `Assert.HasCount(n, sequence)`, `Assert.IsEmpty(sequence)`, `Assert.AreSequenceEqual`, `Assert.ThrowsExactly` and `ThrowsExactlyAsync`. Never `StringAssert` or `CollectionAssert`.
- **Tests run in parallel** (`[assembly: Parallelize(Scope = ExecutionScope.MethodLevel)]`), so they share no mutable state; a test that can not (as one that measures time) gets `[DoNotParallelize]`, rather than being weakened to fit.
- **A test that can hang** gets `[Timeout(…, CooperativeCancellation = true)]` and uses `TestContext.CancellationToken`.
- **A known bug** gets a test marked `[Ignore("Known bug: …")]`. Confirm that it fails without the attribute.
- **Pure logic is tested directly**, without rendering or I/O: parsing, mapping, validation, builders.
- **A test is not decided by its own fakes or mocks**: test what talks to something else against the real thing. A stand-in that the tests control, for what the real thing can not be made to do (a server of the tests' own that fails, stalls or answers late on demand), is fine, beside tests against the real one.
- **Integration tests use real dependencies**: a database in a container, the real API. A fake HTTP handler only for what a real call can not show, and the test says what.
- **Keys for tests** are read from `testsettings.json`, a git-ignored `testsettings.local.json`, and environment variables; a missing key makes the test Inconclusive. In a private repository, `testsettings.json` may hold working keys of the services the tests call, as development secrets (see Secrets); in a public one, placeholders only. A test that uses a limited quota is `[TestCategory("QuotaLimited")]`, and filtered out where the quota matters.

## Packages

- **Central package management**: the versions are in `Directory.Packages.props` at the root (`ManagePackageVersionsCentrally`), and a project names a package without a version.
- **Every package floats** (`CentralPackageFloatingVersionsEnabled`):

  | Packages | Version |
  | --- | --- |
  | Microsoft's framework lines | May float over previews: `11.0.*-*`, and `12.0.*-*` for a target framework still in preview, with a condition on `TargetFramework` |
  | Third-party | Without previews, within the version they are tested with: `2.*` |
  | Our own, not released yet | Over previews: `1.*-*` |
  | Our own, released | `1.*` |
  | Microsoft's packages for older targets (`System.Text.Json`, `Microsoft.Bcl.*`) | `*` is fine |

- **A version that must not move is pinned exactly**, `[1.2.3]`, with a comment saying why: a reason that floating can not handle, as a version known to break the repository or its consumers. That an update can change what a build writes is not one, where the output is committed and reviewed (as compiled CSS): it floats, and the change is looked at in the diff.
- **The exception: a package's dependency on `Abstractions.AgentSkills.Targets`** is a minimum, not a floating version (see `abstractions-conventions-library`); a repository's own build references it directly, floating, besides.
- **A version that differs between target frameworks** has a `PackageVersion` for each, with a condition on `TargetFramework`.
- **A library never ships a stable package that depends on a prerelease**, but of a .NET not yet released in the group of its own target framework, as a
  library that supports a .NET preview does: the toolchain checks it when a stable version is packed (ABSTOOL006; see `abstractions-conventions-library`).
- **`nuget.config` clears the sources** (`<clear />`), lists only the sources the repository needs, and **maps each package to one source** (`packageSourceMapping`). A new source needs a mapping, and a longer pattern wins over a shorter one.
- **After a change of versions or sources**, `dotnet restore --force` shows the real warnings.
- **Client libraries** (CSS, fonts, JavaScript) are listed in the project's `libman.json`, also when added by hand.

## Line endings and encoding

- **`.gitattributes` makes every checkout the same**, on every machine and build agent: `* text=auto eol=crlf`, and `eol=lf` for what tools write with LF (compiled CSS and JavaScript and their source maps, the TypeScript sources that the maps include, the client libraries in `wwwroot/lib`, shell scripts); `eol=crlf` for the skills' copies. The template is in `references/templates.md`.
- **Source files** (`.cs`, `.razor`, `.csproj`, `.props`, `.targets`, `.slnx`) have a BOM and CRLF; **Markdown** has CRLF without a BOM. `.editorconfig` sets the BOM through `charset`.
- **A repository that adopts the `.gitattributes`** renormalizes once, in a commit of its own: `git add --renormalize .`.

## Generated files

- **Commit the output of tools that run inside the .NET build**: the Sass compiler's CSS, `Microsoft.TypeScript.MSBuild`'s JavaScript.
- **Build in the pipeline what an outside toolchain makes** (Node, npm bundling), and keep it out of git.
- **Never edit a generated file by hand**: edit its source (the `.scss`, the `.ts`) and build. `wwwroot` holds generated assets and a few static files; the sources are in their own folders (`styles/`, `scripts/`).

## Documentation

- **Every repository documents itself with `Abstractions.Documentation.Packaging`**, whatever it builds: Markdown pages in `docs/`, and a documentation library, a project in `tools/` named `<Product>.Documentation`, that references the package, declares the library's sections and embeds the pages (and the live examples, for components). A repository that hosts a documentation site of its own (a component library's site for trying its components, an application's behind its login) has the library and the site's host projects in `site/` instead. Where the documentation is shown is the kind's: a library publishes its documentation package for the shared documentation sites, and an application may host a site of its own, behind its login.
- **The documentation library is required.** The root `Directory.Build.props` names it, `<AbstractionsDocumentationLibrary>$(MSBuildThisFileDirectory)tools\<Product>.Documentation\<Product>.Documentation.csproj</AbstractionsDocumentationLibrary>`, and packing warns while it does not (ABSTOOL003, from the toolchain).
- **An existing repository without one** sets `AbstractionsDocumentationPage` to `false`, which leaves out the packages' address and the warning, and its `CLAUDE.md` says "No documentation library yet"; both are removed when the library is there. That is a complete adoption: creating the library is a task of its own, which the maintainer schedules (or a phase of a restructuring), never started in the middle of another change. An evaluation of a repository without one names it once, as that task, rather than each thing that depends on it.
- **The skill `abstractions-documentation`** comes with the documentation library's package, and is copied with the others by the root `Directory.Build.props`'s `AbstractionsAgentSkills`; a documentation library in a `tools/` that does not import the root's props sets `AbstractionsAgentSkills`, and the repository's kind, itself, and has the floating reference to `Abstractions.AgentSkills.Targets` of the root's props too. **Follow it** for how a page is written: its front matter and navigation, the examples, package READMEs and the writing style.
- **What to document**, for developers, first those who use what the repository makes, then those who work on it, organized by what they do with the product, not by its internal structure:
  1. **Getting started**: what a developer does to begin, ending with something that works;
  2. **the guide**: a category for each area, with a page for each feature or component, from the code and with examples;
  3. what the kind adds (a library's packages and channels; an application's architecture, configuration and deployment).
- **A change to what the product does updates its documentation in the same change**, with its entry in `CHANGELOG.md`: a new or changed feature, parameter, default or behaviour gets its page or example, and a removed one loses it.
- **Write documentation from the code**, with the names exactly as in the source, not from memory, and honest about what the code does today.

## The changelog

- **`CHANGELOG.md`** records what changes for the people who use what the repository makes, written for them, in its Unreleased section, with the change itself.
- **The Unreleased section** is `## Unreleased (<major>.<minor>)`, with `###` sections as needed: Breaking, Added, Changed, Deprecated, Removed, Fixed. Where one release has two audiences (the packages and an application the repository also ships), sections for each come first, as "Upgrading: the packages" and "Upgrading: the server".
- **Each entry starts with a bold sentence** saying what is true now.
- **A change that is not compatible** goes under Breaking, with what to change.
- **The pages describe the product as it is**: "new in" and "What's new" are the changelog's.
- When the section gets its version is the library's or the application's.

## Proposals

A proposal is a change that is not built yet, written down so that it can be discussed and refined first. The templates of a proposal and of the index are in `references/proposals.md`.

- **A Markdown file each in `proposals/`**, named after its subject in kebab case (`retry-timed-out-requests.md`), listed in `proposals/README.md` under its status.
- **Its head**: the title (`# Retry a request that timed out`); `**Status:**`; `**Packages:**` (for an application, `**Affects:**`), what it changes; and, when it answers one, `**Finding:**`, the finding of an audit or a review it comes from.
- **Its sections**, in this order: `## Summary` (the change in a paragraph); `## Why`, after the summary, when the reason is not plain from what happens today; `## What happens today` (the problem, from the code); `## The idea` (for a larger one, `## Goals`, `## Not goals` and `## Design`); `## Compatibility` when it changes something that users rely on; and last `## Open questions`, which the maintainer answers before it is accepted.
- **The statuses and their folders**:

  | Status | Meaning | Folder |
  | --- | --- | --- |
  | Idea | Worth writing down, not yet meant to be built | `ideas/` |
  | Draft | Being written | `drafts/` |
  | Proposed | Ready to be discussed | `proposals/` |
  | Accepted | Agreed, not built | `proposals/` |
  | A release channel with the minor version, as "Beta (2.6)" | | `proposals/` |
  | Released in `<version>` | | `released/` |
  | Rejected, with the reason | | `rejected/` |

- **A proposal has the status of where all of it is**: a part published before the rest does not change it, and a part meant to be published on its own is a proposal of its own. The status moves with the change, in the merge that promotes it or right after; the file moves to its folder, and the links to it move with it.
- **A proposal is not documentation, and not a finding**: `docs/` describes what the code does, a proposal what it could do, and an audit what is wrong today. When a proposal is released, what it changed is in `docs/` and `CHANGELOG.md`, and the proposal stays as the record of why. A finding that needs a new feature links to its proposal, and the proposal back to the finding.

## Secrets

- **A private repository may commit secrets of two kinds**:
  - **development secrets**, so that a clone just works for a developer (a connection string for a shared development database, keys of development resources), which the pipelines replace for test and production;
  - **secrets that are the same for every target and of little value**, where keeping them out is not worth the setup (an API key of a service that every deployment uses).
- **Never committed**:
  - any secret in a public repository;
  - any secret in what a public artifact carries: a container image on a public registry, a public download, a package's content. An application that is published so keeps its secrets out of `appsettings.json`, or the build that publishes it leaves them out;
  - any secret in what is mirrored to GitHub: a mirror holds the public documentation and what the public packages carry, and its sync copies only that;
  - release and upload signing keys (see Which kind of repository);
  - secrets that would matter if they leaked (as the credentials of a production database): they come from the pipeline, or Key Vault.
- **A repository that is made public** first removes its secrets, with their history.
- **Do not move a committed secret out** of a repository on your own initiative, and **ask before committing a new one** of the second kind.
- **A sample or scratch app in a public repository** reads its key from a git-ignored file with an example beside it (`appsettings.example.json`), from user secrets, or from environment variables.

## Agent skills

- **A skill** is `skills/<PackageId>/<skill-name>/SKILL.md`, with a front matter of `name` (the folder's name) and `description` (at most 1024 characters, saying what it covers and "Use when …"), and stays under 500 lines. The front matter is YAML and the description is not quoted, so it has no `: `.
- **A repository gets the skills of the packages it uses** by referencing them and setting, in the root `Directory.Build.props`:

  | Property | Value |
  | --- | --- |
  | `AbstractionsAgentSkills` | `claude`, `agents`, or both |
  | `AbstractionsAgentSkillsRoot` | `$(MSBuildThisFileDirectory)`: without the root, a project copies them into its own folder, where an agent working at the root does not find them |
  | `AbstractionsRepositoryKind` | The kind, which leaves out the conventions' skills that do not apply: `library` (the two application skills; also a library that ships a Visual Studio extension), `library-with-application` (`abstractions-conventions-multi-repo-application`), `application` (the library's and the multi-repository application's), `multi-repo-application` (the library's) |
  | `AbstractionsBlazorUI` | `false` in a repository without Blazor UI (as its kind in `CLAUDE.md` says): leaves out `abstractions-conventions-blazor` |
  | `AbstractionsBacklogSkill` | `true` to get `abstractions-backlog`, which needs the Azure DevOps MCP server set up by each developer; left out otherwise |
  | `AbstractionsAgentSkillsExclude` | More skills to leave out, by their names, separated by `;`, added to those above |

  They add up wherever they are set (a props file or the project's own), but not with `-p:` on the command line, which the step can not clear.

- **The copies in `.claude/skills` are committed.** The lists of what the step wrote for each project, by which it removes a skill that no project's packages have any more, are not: `.claude/skills/.abstractions-agent-skills/` and `.agents/skills/.abstractions-agent-skills/` in `.gitignore`. When moving to the lists, delete `.claude/skills` once and build, so that every skill is on a list.
- **Edit a skill in the repository it comes from**, never the copy.
- **Nothing is copied on a build server or in a container build** (`TF_BUILD`, `CI`, `DOTNET_RUNNING_IN_CONTAINER`), unless `AbstractionsAgentSkillsOnBuildServer` is `true`.
- **A floating version brings a package's new skills with the next build**, also in an unrelated change: commit the changed copies on their own.
