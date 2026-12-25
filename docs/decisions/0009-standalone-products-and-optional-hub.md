# 0009. Standalone products as members, optional hub

- Date: 2026-12-24
- Status: accepted (owner approved 2026-12-24)

## Context

[ADR 0008](0008-multi-repo-projects.md) describes the members of a multi-repo project as components and defines the hub repository, but leaves two cases open: a project whose repositories are separate products (for example, one repository per game), and a project that has no repository named exactly as the Project ID.

## Decision

1. A member repository may be a component or a standalone product. Its own release cycle does not make it a sub-project; its own assistant project does.
2. The hub is optional. Create it when members share rules or code.
3. Without a hub, each member's `AGENTS.md` governs that member only, and the assistant project's instructions list the member repositories.

## Consequences

- ADR 0008 stands; this record extends its decisions 4 and 9.
- A project can start with one product repository and add others without a rename or an empty hub.
- Without a hub there is no project-level `AGENTS.md`. A rule that several members need is the signal to create one.
- No existing repository needs action.
- Rejected: requiring a hub from the start (an extra repository to maintain with nothing to share); making every standalone product a sub-project (each would need its own assistant project).
