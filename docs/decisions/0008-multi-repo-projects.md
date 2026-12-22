# 0008. Multi-repo projects

- Date: 2026-12-20
- Status: accepted (owner approved 2026-12-21)

## Context

`standard-naming-project.md` names one repository per project (Section 2). Some projects need several repositories, for example a hub plus a component or a `-private` companion. Without a rule, the project's own name is ambiguous: it can be read at the domain segment, which several unrelated repositories share, or at any later segment.

## Decision

1. A project that spans several repositories takes their shared prefix at the `project` segment as its Project ID: `[backing]-[domain]-[project]`.
2. Each repository keeps its full ID: `[backing]-[domain]-[project]-[descriptor]-[visibility]`. A member may differ from the hub only by `-private`.
3. A Project ID never stops at the domain segment.
4. A repository whose name is exactly the Project ID is the hub and holds the project-level `AGENTS.md`.
5. A repository without the shared prefix is not a member; it is renamed into the project or kept as a separate project.
6. The `ai-` backing prefix means backed by one or more repositories.
7. Local clones stay flat under `<projects-root>`; one clone is never stored inside another.
8. Members share the project's assistant project, named with the Project ID.
9. Descriptors are an open list. A segment after a parent's ID names a child only when that project has its own assistant project and lifecycle; otherwise it is a member's descriptor. This supersedes rule 2 of [ADR 0006](0006-sub-project-nesting.md), which made every segment outside a closed descriptor list a child.

## Consequences

- Membership is visible from names alone; no registry is needed.
- A domain shared by unrelated repositories never forms a project.
- Standards that describe `ai-` as "a repository" now say "one or more repositories"; ADR 0007 is read the same way.
- Child or member can no longer be told from the name alone; it depends on whether the repository has its own assistant project. A child stays a separate project with its own context.
- Existing repositories whose suffix was outside the old closed list become members unless they have their own assistant project. No repository is renamed.
- Rejected: keeping the closed descriptor list (turns components with other suffixes into sub-projects with their own assistant projects); counting children as members (blurs the hub's project-level `AGENTS.md`); a separate registry file listing members (one more file to keep in sync with names); nesting member clones inside the hub's folder (conflicts with flat folders in Section 2 and ADR 0006).
