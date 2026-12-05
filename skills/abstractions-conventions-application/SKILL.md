---
name: abstractions-conventions-application
description: The conventions of an Abstractions application in one repository - feature branches and pull requests into main with the pipeline as build validation, every merge to main deploying to a test environment, a build promoted unchanged to production by a classic release pipeline or YAML environments with an approval, application versions major.minor.counter with a git tag at production, configuration with typed options and appsettings.json holding the shared development values, a git-ignored appsettings.Development.json, Docker images, health checks at /healthz, and the changelog and proposals of an application. Use when working in a repository of a web application, an API or a service, its pipelines, its configuration, its container or its deployment.
---

# The conventions of an application repository

What a repository of an application adds to `abstractions-conventions`, which it follows too. An application in several repositories also follows `abstractions-conventions-multi-repo-application`; one with Blazor UI, `abstractions-conventions-blazor`. Which feeds a repository uses, how it logs, how its database is provisioned and which packages it builds on are the repository's or its organization's own choice, not part of these conventions: its `CLAUDE.md`, or the organization's own skill, says what they are.

## Branches and pull requests

- **Work happens on feature branches** (`feature/<name>`, `fix/<name>`), merged into the stable branch (`main`, or `master` in an older repository) through a pull request.
- **The stable branch is protected**: a pull request is required, with the pipeline as build validation, which builds and runs the unit tests.
- **There are no release channels**: the environments say how far a build has come.

## The pipeline

- **On every branch and pull request**: build, and run the unit tests. This is the build validation the branch policy requires.
- **On the stable branch, after that**: build the image (or the artifact) **once**, tag it with the version, push it, and deploy it to the test environment.
- **Integration tests** (a database or an API in a container) run where the agent has Docker, at least on the stable branch. A test marked `QuotaLimited` is left out, unless the quota is meant for it.

## Environments and promotion

- **Every merge to the stable branch deploys to the test environment.** Production is deployed only through an approval.
- **The environments**: test, then production, at the least; more in between (as staging or beta) where the application needs them, named in its `CLAUDE.md`.
- **A build is promoted unchanged**: the same image or artifact moves from test to production, never a rebuild. What differs between environments is configuration, applied at deployment.
- **How it is promoted is the repository's choice**, said in its `CLAUDE.md`: a classic release pipeline, which promotes an existing image from environment to environment, or YAML stages with Azure DevOps environments, approvals and checks, which keep the deployment in the repository with the code.

## Versions

- **The version is `major.minor.<counter>`**: `major` and `minor` in one place that the build and the pipeline both read, and a pipeline counter per `major.minor`. No prerelease label: the environments say how far a build has come.
- **The image and the artifact are tagged with the version**; the build gets it as `-p:Version=…` (and a Docker build argument).
- **The commit is tagged `v<version>`** when the build reaches production, so that the history shows what was released.
- **The application shows its version**, for example through a version endpoint, so that what runs where can be told.

## Configuration

- **Typed options, always**: a class for each section of the configuration, bound to its section and validated at startup (`ValidateOnStart`), so that a missing or wrong setting fails when the application starts, not when it is first used. Never `configuration["Section:Key"]` in the code.
- **`appsettings.json` is committed, with the shared development values**, so that a fresh clone runs. In a private repository they may include the development secrets the application needs, as production values come from the deployment; a public repository keeps every secret out (see Secrets in `abstractions-conventions`).
- **`appsettings.Development.json` is git-ignored**, for a developer's own overrides of the defaults, as settings particular to their machine. The `.gitignore` has it.
- **Production values come from the deployment**, as the options pattern takes them from wherever it is given them: a release pipeline's transforms, App Service's settings, the environment variables of a container (`Section__Key`). The code is the same in every environment.

## Containers

- **A multi-stage `Dockerfile`**: a build stage with the SDK that copies the project files (and `Directory.Build.props`, `Directory.Packages.props`, `nuget.config`) first, restores, then copies the rest and publishes; a final stage with the runtime only. The restore is then cached while only the code changes.
- **A `.dockerignore`**: `bin/`, `obj/`, `.vs/`, `.git/`, `artifacts/`, and what else the build does not need; but not the files of `.git` that SourceLink reads for the commit (`!.git/HEAD`, `!.git/config`, `!.git/packed-refs`, `!.git/refs/heads/**`), or the image's build warns.
- **A feed that needs credentials** is authenticated inside the build with the pipeline's token, passed as a build argument and given to the NuGet source there, never committed.
- **Linux images.**
- **Behind a proxy, the forwarded headers are trusted** (`UseForwardedHeaders`, with the proxy's network or addresses in `ForwardedHeadersOptions`), so that the application sees the request's scheme and host: without them, an OpenID Connect sign-in sends `http` as its redirect address.

## Access

- **Every page and endpoint of an application with a sign-in has a test of who may open it**: not signed in, and signed in with and without each group or role that decides, each with what it should get (the page, a redirect to sign in, 403). With ASP.NET Core's `WebApplicationFactory` and a test authentication handler, as the real sign-in can not run in a test.
- **The test lists the application's pages and endpoints from its routing**, so that a new page fails the test until it says who may open it: an administration page without `[Authorize]` is open to anyone, with its commands, and nothing else shows it.

## Health

- **Every application exposes its health at `/healthz`**, with ASP.NET Core's health checks (`AddHealthChecks`, `MapHealthChecks("/healthz")`), checking what it really needs to work: its database, the services it can not work without.
- **The platform asks it**: App Service's health check path, Kubernetes' probes (liveness, readiness, startup, as the application needs). An App Service app that serves people has Always On.

## The changelog

- **`CHANGELOG.md` is written for the application's users**: what they will notice, what changed for them. Its intro says so ("What changes for the people who use the application").
- **The Unreleased section gets its version when that build reaches production**, not for every build that reaches test.
- **No "Breaking" section**, unless the application has an API that others call, whose users need to know what to change.

## Proposals

- **The statuses of an application** are Idea, Draft, Proposed, Accepted, Released (with the version that reached production) and Rejected: an application has no release channels.
- **A proposal's head** has `**Affects:**`, the parts or features it changes, in place of a library's `**Packages:**`.

## The documentation

- **What it covers**, for the developers who work on the application (pages for its users only where the application needs them, which it decides):
  - **Getting started**: cloning, the tools and the access it needs (feeds, Docker), and running it locally, with what `appsettings.json` already gives and what a developer may override in `appsettings.Development.json`;
  - **the architecture**: its projects, what each does, and how they work together; for a part of an application in several repositories, the parts, what each does, and which owns the shared packages and the database;
  - **the configuration**: each options section, what each setting does, its default, and where an environment overrides it;
  - **the environments and the deployment**: which environments there are, how a build reaches each, and what is approved;
  - **when something goes wrong**: its health checks (`/healthz`), where its logs are, and what to look at first;
  - **the guide** of its features, for the developers who change them.
- **The documentation library** (see `abstractions-conventions`) documents the application for its developers, in `tools/`. An application may host a site of its own for it, behind its login, rather than publish it for shared documentation sites: the library and the site's host projects are then in `site/`.
