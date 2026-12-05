---
name: abstractions-conventions-multi-repo-application
description: The conventions of an Abstractions application spread over several repositories (as a web portal, a gateway service and a mobile app) - one part owns the shared packages and the database when one is shared, the shared packages carry the owner's version and the other parts float within its major.minor, a breaking change raises the owner's minor, a part that must stay in step is rebuilt by a pipeline trigger on the owner's pipeline while one with its own releases (a mobile app) is not, the owner deploys first, changes are additive until every part has moved, and what an installed app calls stays compatible. Use when working in one part of such an application, changing a package or a schema that its parts share, or deciding the order of a deployment.
---

# The conventions of an application in several repositories

What a part of an application in several repositories adds to `abstractions-conventions-application`, which it follows too, as each part is an application of its own. Which feed the shared packages are on, and how a shared database is provisioned, are the organization's own choice, not part of these conventions: the part's `CLAUDE.md`, or the organization's own skill, says what they are.

## The parts

- **Every part's `CLAUDE.md` says what it is part of**: the application's name, its other parts and their repositories, and which part is the owner (as "The gateway of Example Tracker; the portal, in Example.Tracker, owns the shared packages and the database").
- **One part owns the shared packages**, and the database when the parts share one (which they do not always). The other parts use them, and never publish packages for the others or change the shared schema.

## The shared packages

- **The owner packs the code the other parts use** (its models, its business logic, its client code) as packages, from its own repository, with its own version, `major.minor.<counter>`, on every build of its stable branch.
- **They are on a feed that every part restores from**, and every part's `nuget.config` maps them to it by their prefix (as `Example.Tracker.*`).
- **The other parts float within the owner's `major.minor`** (as `5.1.*` in `Directory.Packages.props`), so that a build takes the newest shared packages.
- **A breaking change to the shared code raises the owner's `minor`** (or `major`). The other parts stay on the `major.minor` they have, and move to the new one deliberately, with the changes the break needs.

## Keeping the parts in step

- **A floating version only helps a part that is built again**: a part that is not rebuilt keeps the shared packages it was built with, whatever its version range says, and can expect an older schema or an older API than the owner has.
- **A part that must stay in step with the owner** (as a service that shares its database) has a pipeline resource trigger on the owner's pipeline, when it completes on its stable branch: it is rebuilt with the newest shared packages, its tests run, and it is deployed to its test environment, so that a change that breaks it shows at once, in its own build.
- **A part that has releases of its own** (as a mobile app, released through the stores) has no such trigger: it takes the newest shared packages when it is next built.
- **Each part's `CLAUDE.md` says which it is.**

## The order of deployment

- **The owner deploys first**, then the parts that use what it shares, in test and in production alike, each to production through its own approval.
- **A change to what the parts share is additive until every part has moved**: new tables, columns and members first; what the old versions still use is removed only when no deployed part uses it.
- **An installed app runs old versions for a long time**: a mobile app on users' devices is not updated with the server. What it calls on the server stays compatible with the versions installed, not only with the newest build; a change that can not be made compatibly is a new endpoint or a new version of the API, beside the old one.
