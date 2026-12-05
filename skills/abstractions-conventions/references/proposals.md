# Proposals: the templates

## A proposal

`proposals/drafts/<subject-in-kebab-case>.md` while it is written; it moves with its status (see the skill).

```markdown
# Retry a request that timed out

**Status:** Draft

**Packages:** `Example.Client`

**Finding:** 2.4 of `audit/2026-01-10-client.md`

## Summary

The change in a paragraph: what becomes possible, and for whom.

## What happens today

The problem, from the code: what a user does now, what goes wrong or is missing, with the names of the types and members involved.

## The idea

What is built: the API, the behaviour, and what it looks like in use, with a short example.

## Compatibility

What users rely on that changes, and how they move (only when something does).

## Open questions

1. **A question for the maintainer**, with the options and the one recommended.
```

- `**Packages:**` names the packages a library's proposal changes; an application's has `**Affects:**`, the parts or features it changes.
- `**Finding:**` only when the proposal answers a finding of an audit or a review.
- A larger proposal has `## Goals`, `## Not goals` and `## Design` in place of `## The idea`, with `###` sections in `## Design`.
- `## Why`, after `## Summary`, when the reason for the change is not plain from `## What happens today`.
- An idea may stop after `## The idea`: it is worth writing down, not yet meant to be built.

## `proposals/README.md`

```markdown
# Proposals

Design proposals for changes that are not built yet, written down so that they can be discussed and refined before anything is built. A proposal is a Markdown file named after its subject, and starts with its status:

| Status | Meaning | Folder |
|---|---|---|
| **Idea** | Worth writing down, but not yet something there is an intention to build | `ideas/` |
| **Draft** | Being written and refined | `drafts/` |
| **Proposed** | Ready to be discussed with others | This folder |
| **Accepted** | Agreed, and not built yet | This folder |
| **Alpha**, **Beta**, **Preview**, **Release candidate** | Built, and available in that channel, with the minor version, as "Beta (2.6)" | This folder |
| **Released** | In a stable version, with the version, as "Released in 2.6.0" | `released/` |
| **Rejected** | Not going ahead, with the reason | `rejected/` |

A proposal has the status of the channel where all of it is available. A status is updated when the change is promoted, and the furthest branch has the true status. A proposal is not documentation: when it is released, what it changes is in `docs/` and `CHANGELOG.md`, and the proposal stays as the record of why.

## In play

None yet.

## Drafts

None yet.

## Ideas

None yet.

## Released

None yet.

## Rejected

None yet.
```

Each section lists its proposals in a table, `| Proposal | Status |`, with a link to the file: `| [Retry a request that timed out](drafts/retry-timed-out-requests.md) | Draft |`. An application, which has no release channels, keeps Idea, Draft, Proposed, Accepted, Released (with the version that reached production) and Rejected.
