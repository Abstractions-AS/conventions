---
order: 20
summary: The skills in the package, what each covers, and when an agent uses it.
---
# The skills

<!-- navigation -->
[Abstractions Conventions](index.md) › The skills
<!-- /navigation -->

`Abstractions.Conventions` has a skill for what every repository shares, and one for each kind of repository. An agent loads a skill when its
description matches the work, so each covers one area, and stays short.

<!-- navigation -->
**On this page**

- [The skills](#the-skills)
- [The code style](#the-code-style)
- [The organization's own choices](#the-organizations-own-choices)
<!-- /navigation -->

## The skills

| Skill | What it covers |
| --- | --- |
| `abstractions-conventions` | What every repository follows: the files at its root, the stable branch, the layout, the project settings, the code style, the tests, packages and their versions, line endings, generated files, documentation, the changelog, proposals, secrets and agent skills |
| `abstractions-conventions-library` | A repository of packages: the packages and their READMEs, the public API and its compatibility within a major version, analyzers and source generators, versions from git tags, the release channels and their branches, the pipeline, releasing, and the documentation package |
| `abstractions-conventions-application` | An application: its branches and pull requests, the pipeline, a build promoted through the environments, versions, configuration with typed options, containers, health checks at `/healthz`, and its documentation for the developers |
| `abstractions-conventions-multi-repo-application` | A part of an application spread over several repositories: which part owns the shared packages and the database, how the parts stay in step, and the order of deployment |
| `abstractions-conventions-blazor` | Blazor UI, in a library or an application: render modes, trimming in WebAssembly, scripts in TypeScript, styles in Sass, bUnit tests, and checking a change in a browser |

`abstractions-conventions` also has templates, which an agent uses for a new repository or a missing file: `CLAUDE.md`, `.editorconfig`,
`Directory.Build.props`, `.gitattributes`, `.gitignore`, `nuget.config`, `Directory.Packages.props`, `global.json` and `CHANGELOG.md`, and a proposal and
the index of the proposals.

## The code style

The rules an agent follows in every file, set in the template of `.editorconfig` where it can set them:

- no primary constructors in classes: a constructor that assigns fields, with `this.field = field;` (records keep theirs);
- `var` wherever possible, and private fields in camelCase, without `_`;
- nullable reference types off, implicit usings off (allowed in a project with Razor components), and never a hand-written `global using`;
- `LangVersion` always set, to `latest` or `preview`;
- one type per file, and namespaces that need not follow the folders.

## The organization's own choices

The conventions leave out what is an organization's own choice: which feeds a repository uses, where its packages are published, the Azure DevOps setup,
and the services its applications use. A repository's `CLAUDE.md` says what they are, or an organization's own package of skills does, beside the
conventions.

<!-- navigation -->
---

[‹ Previous: Getting started](getting-started.md) · [Up: Abstractions Conventions](index.md) · [Next: Kinds of repository ›](kinds-of-repository.md)
<!-- /navigation -->
