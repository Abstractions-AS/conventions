---
order: 10
summary: Agent skills that hold the conventions of the Abstractions repositories, for Claude Code, GitHub Copilot and other agents.
---
# Abstractions Conventions

The conventions that the Abstractions repositories follow, written once, as agent skills, and referenced by every repository: how a repository is laid
out, how code is written and tested, how it is documented, how packages are versioned and released, and how an application is configured and deployed.
An agent that works in a repository with the skills follows the same rules in every repository, without being told them each time.

The skills come in a NuGet package, `Abstractions.Conventions`. A build copies them into the repository, where the agents find them.

<!-- overview -->

<!-- navigation -->
1. [Getting started](getting-started.md): Install the conventions in a repository, have a build copy the skills, and tell the agent what kind of repository it is.
2. [The skills](the-skills.md): The skills in the package, what each covers, and when an agent uses it.
3. [Kinds of repository](kinds-of-repository.md): Library, application, a part of an application in several repositories, Blazor UI and mobile apps, and how an agent knows which.
4. [How the conventions apply](how-the-conventions-apply.md): A new repository follows the conventions fully, an existing one keeps what it has, and CLAUDE.md says what it overrides.
5. [Skills in a package of your own](skills-in-your-own-package.md): Ship agent skills with a package of your own, copied into its users' repositories by Abstractions.AgentSkills.Targets.
<!-- /navigation -->
