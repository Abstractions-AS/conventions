# Why the conventions are as they are

The reasons behind the rules of `abstractions-conventions`, under the same headings: the maintainer's own. Read the section of a rule when it is
questioned, when a case is unclear, or before proposing to change it.

## Which kind of repository

- **The kind is confirmed with the user**, as an agent can not always tell it from the files: a library that also ships a server looks like both.
- **Release and upload signing keys are never committed**, also in a private repository: whoever has one can push builds as the organization, until it
  is reset. A debug keystore signs only development builds, which no store accepts, and a shared one gives every developer's build the same signature
  (which an API key bound to the certificate's fingerprint needs).

## How the conventions apply

- **A restructured repository keeps its structure**: its differences from the conventions were decided in its restructuring, and undoing them would
  reverse decisions.
- **The version in "Restructured to the conventions (<version>)"**: a convention added since then was not considered in the restructuring, so it is
  proposed once rather than taken as decided; without the version, a restructured repository would fall behind without anyone noticing.
- **A restructuring is proposed once**, and the outcome recorded: so that an agent does not propose it again in every session.
- **A repository that was never restructured gets its restructuring proposed, not done**: a restructuring is large and reviewed phase by phase, and the
  maintainer may skip a phase for reasons an agent can not see.
- **Phase by phase**, so that each phase can be reviewed and reverted alone.
- **Overrides are written into `CLAUDE.md`**, so that the next agent does not propose the same change again.

## Working in a repository

- **The maintainer commits**: they own the code and should understand it, and they review every change before it is committed.
- **Names are not changed without asking**: pipelines, project references and solution files use them.

## Files every repository has

- **`global.json` selects the test runner**: the Azure DevOps pipelines' test step runs `dotnet test`, which uses Microsoft.Testing.Platform only when
  `global.json` selects it, and runs a test project of the `MSTest` package only when that opts in too (`EnableMSTestRunner`), so both are needed.
- **`nuget.config` is in the repository, with the sources cleared**: a repository may use extra feeds; a clone on a new machine, or a build agent,
  restores only if its feeds are in the repository, not in that machine's configuration; and the feeds a repository uses are part of its code.

## The stable branch

- **Never renamed, also in a restructuring**: pipelines, branch policies, clones and links name it.
- **Protected by a policy, not only an agreement**: an agreement is broken by accident; a policy can not be.

## Repository layout

- **One level down, named after the project**: an understandable, tidy and consistent structure across the repositories. And the pipeline of a library
  packs `src/*/*.csproj`, so a package deeper down is not published.
- **`tools/` sets `IsPackable` to `false`, or does not import the root's props**: tools are not packages, and need none of their settings.
- **Every file a solution item, where it is**: every file is visible in Visual Studio's Solution Explorer, in a tidy and predictable place. A file that
  is not shown is forgotten, and inconvenient to edit; and seeing every file where it is helps a developer understand how the repository works.
- **`$(RepoRoot)`, never `..`**: so that a path does not depend on how deep a project sits.

## Project settings

- **`LangVersion` always set, to the newest**: to use the newest language's features (unless the conventions say otherwise, as for primary
  constructors), also when targeting older frameworks, as the language version does not follow the target framework. Agents tend to assume an older C#
  for an older target; that is wrong here.
- **`Nullable` off**: null is, and should be, a valid value of a reference type, which differs from a value type. The feature went the wrong way: an
  annotation that a reference can not be null (as `string!`) would have been the right one.
- **`ImplicitUsings` off, and no `global using`**: they hide what a file uses. Every file declares its own.
- **`ImplicitUsings` allowed with Razor components**: Razor is a different kind of file; that what enables Razor is imported for its files feels
  natural there, and declaring it in each would be clunky. `_Imports.razor` is Razor's own mechanism for it.
- **Deterministic builds**: a version with a wildcard (`3.14.*`) differs between two builds of the same commit. Older repositories have it, with
  `Deterministic` off, because database provisioning once needed a version that changed with every build; it no longer does, so a restructuring removes
  it. The dependencies float anyway: a build tool such as the organization's build package is meant to reach every repository at its next restore.
- **A build tool's reference is private**: so that the users of a package do not get it.
- **Assembly versions sort as the semantic versions do** (the library's offsets for prereleases, `65534` for a release and for a local build of the
  repository's own projects): tidy, and essential where code compares assembly versions to decide something, as an ORM that
  upgrades the database when the version rises.

## Code style

- **A clean build**: a list of messages that is short or empty does not hide what matters. A warning kept on purpose is the exception, as it is
  the signal itself (as a Visual Studio extension that keeps MSB3277, which tells when one of its assemblies conflicts with Visual Studio's); naming it in
  `CLAUDE.md` keeps an agent from "fixing" it.
- **No primary constructors in classes**: the parameters they capture are mutable fields. Records keep theirs.
- **`var`**: it reads better, and it pushes the code to be clear by itself, through its names and expressions, rather than through the declared type.
- **Namespaces need not follow folders**: folders structure files, namespaces structure functionality. Files may be grouped by kind (`Enums`,
  `Interfaces`) or in subgroups that still belong to one namespace.
- **One type per file**: tidiness; every type visible at a glance in Solution Explorer, as a second type in a file is hidden until the file is opened;
  and two types that seem to belong in one file mean the folders are lacking: group them in a folder instead.
- **Collection expressions**: the newest form, they read better, and the compiler picks the best form for the target type.
- **`[LoggerMessage]` on a hot path**: performance. Off a hot path, readability comes first. The exception's text in the message is needed where a logging provider does not
  record an exception's details otherwise.

## Tests

- **One unit test project**: one build and one run for the repository, and fewer projects. (A recommendation the maintainer adopted, without strong
  views.)
- **The name `Tests.*.UnitTests`**: the pipelines run that pattern, so a project that does not match is not run.
- **MSTest 4's asserts**: the old forms make the analyzers suggest switching, and the list of messages should stay short or empty.
- **Parallel**: mostly speed, as the pipelines are slow already and local runs should be fast; never at the cost of quality, so a test that can not
  run in parallel is marked so rather than weakened.
- **A stand-in the tests control** is fine where the real thing can not be made to fail, stall or answer late on demand (as a server that a test needs to fail or
  stall),
  beside tests against the real one.
- **Real dependencies, and no test decided by its own mocks**: a test brings value only if it tests something real. Tests built on fakes and mocks
  often test only themselves, and many unit tests of code that is not pure logic are of no use.
- **A missing key makes a test Inconclusive**: for tests that call real external services, which need keys; where no key is at hand for a
  service, its tests are shown as not run, rather than failing or passing.

## Packages

- **Central package management**: one place for every version, so that raising a version is less work and less risk.
- **Framework lines over previews**: for simplicity; a released line gets no more previews, so the `-*` takes only released versions there.
- **Our own packages over previews until released**: packages that depend on each other can not reach a stable release independently; until one is
  released, the others can only take its previews.
- **A stable package depends on a prerelease only of a .NET not yet released, in its own framework's group** (ABSTOOL006): a packed package records the version it
  restored as its minimum dependency, so a prerelease there reaches every consumer. NuGet gives each target framework only its group's dependencies, so a
  .NET preview's packages in that preview's group (`net11.0`) reach only the consumers who chose that preview's SDK and target framework, and a library's
  releases need not wait for .NET's. The toolchain checks the packed nuspec, as NU5104 warns of every prerelease in every group. Once that .NET is
  released, the repository floats the stable range (`11.0.*` for `11.0.*-*`), an edit to `Directory.Packages.props` that publishes a release built against
  it: otherwise the group keeps the preview as its minimum, and a Blazor WebAssembly app on the released .NET would ship the preview's assemblies; the
  check fails it then. A documentation library is not checked: it goes only to the feed of the documentation, which only the sites restore, and they
  take the prereleases of Abstractions.Documentation.Packaging anyway.
- **A pinned version, `[1.2.3]`**: `Update-Package` leaves it alone. Its comment: references are kept up to date as a rule, so a pinned one is the
  exception, and the comment says why (as the version of Roslyn a source generator is built against, which the oldest compiler
  that loads it decides).
- **Each package mapped to one source**: central package management requires it with more than one source (NuGet warns otherwise, NU1507).

## Line endings and encoding

- **`.gitattributes`**: every checkout the same, on every machine and build agent; without it, a build that writes a file with other line endings
  shows it as changed.

## Generated files

- **Committed when a tool in the .NET build writes it**: every machine has the tool through NuGet, and a change to the output is seen in review.
- **Not committed when an outside toolchain makes it**: not every machine has the toolchain, and the pipeline pins it; and such output (bundles) is large
  and changes with every build.

## Documentation

- **The documentation library is required**: the packages' project address leads to their pages on the documentation site, which are the
  library's, and the catalog and the sites are built from it; without it, those lead nowhere.
- **Creating the documentation library is a task of its own**: it is a real piece of work, which an agent should not start
  inside an unrelated change.
- **Documentation in the same change as the code**: later, it is forgotten; and it is written by whoever knows the change best, while they know it.

## The changelog

- **Written for the users**: they decide from it whether and how to upgrade.

## Proposals

- **Not documentation**: a reader trusts `docs/` to describe what exists, so a page that describes a proposal leads them to use what is not built, and an
  agent writing from it builds on it. And a proposal kept as a proposal remains the record of why a change was made, after its documentation has moved on.

## Secrets

- **Nothing a public artifact carries**: a private repository's development secrets are fine only while they stay private; an image on a public
  registry, or a public download, carries its `appsettings.json` to anyone.
- **A private repository may commit development and low-value secrets**: the cost of keeping a low-value secret out is often greater than the risk, and development secrets should just work on a fresh clone.

## Agent skills

- **The lists of the copy step are not committed**: every build writes them again.
- **Nothing copied on a build server**: no one commits there, and a container build would write the copies into its image.
- **The kind's exclusions**: in a library, the application skills only mislead an agent (as with a release flow that is not the library's). A library
  that also ships an application keeps `abstractions-conventions-application`, as its runtime conventions apply to its server.
