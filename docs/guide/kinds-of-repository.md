---
order: 30
summary: Library, application, a part of an application in several repositories, Blazor UI and mobile apps, and how an agent knows which.
---
# Kinds of repository

<!-- navigation -->
[Abstractions Conventions](index.md) › Kinds of repository
<!-- /navigation -->

The skills that apply depend on what the repository is:

| Kind | Skills |
| --- | --- |
| A library: a repository of packages | `abstractions-conventions-library` |
| An application, in one repository | `abstractions-conventions-application` |
| A part of an application in several repositories | `abstractions-conventions-application` and `abstractions-conventions-multi-repo-application` |
| With Blazor UI, of either kind | `abstractions-conventions-blazor` as well |

Every kind follows `abstractions-conventions` too. A library that also ships an application (a server, as a container) or a Visual Studio extension is a
library: it releases them with its packages, on the same channels, and an application in it follows the runtime conventions of
`abstractions-conventions-application` (the container, health checks, options, configuration).

<!-- navigation -->
**On this page**

- [In CLAUDE.md](#in-claudemd)
- [When CLAUDE.md does not say](#when-claudemd-does-not-say)
- [Mobile apps](#mobile-apps)
<!-- /navigation -->

## In CLAUDE.md

The kind is written in the first lines of the repository's `CLAUDE.md`, as "A repository of packages (library), with Blazor UI." An agent reads it there,
and follows the skills it names.

## When CLAUDE.md does not say

In an existing repository without it, the agent works the kind out from what is there, tells you what it concluded and why, and writes it into
`CLAUDE.md` once you confirm:

- **a library**: the projects in `src/` are packed as packages, and the pipeline publishes them to a feed;
- **an application**: a host project (a web host or a service in `Program.cs`), `appsettings.json`, a `Dockerfile` or a deployment;
- **a part of an application in several repositories**: an application that publishes packages for the application's other repositories, or uses
  theirs;
- **Blazor UI**: `.razor` files;
- **a mobile app (MAUI)**: a project with `<UseMaui>true</UseMaui>`, or an Android or iOS target framework.

For a new repository, the agent asks you first, and writes the kind into `CLAUDE.md` from the first commit.

## Mobile apps

There are no conventions of their own for a mobile app yet. An agent follows the application's where they fit (branches and pull requests, versions
shown to users, typed options, the changelog), leaves out what does not (containers, `/healthz`, promoting one build through environments), and asks you
about the rest: signing, the store builds and their tracks, and the build number that the stores require to increase.

<!-- navigation -->
---

[‹ Previous: The skills](the-skills.md) · [Up: Abstractions Conventions](index.md) · [Next: How the conventions apply ›](how-the-conventions-apply.md)
<!-- /navigation -->
