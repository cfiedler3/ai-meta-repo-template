# 0008. Multi-repo projects

- Date: 2026-12-20
- Status: proposed

## Context

`standard-naming-project.md` names one repository per project (Section 2). Some projects need several repositories, for example a hub plus a component or a `-private` companion. Without a rule, the project's own name is ambiguous: it can be read at the domain segment, which several unrelated repositories share, or at any later segment.

## Decision

1. A project that spans several repositories takes their shared prefix at the `project` segment as its Project ID: `[backing]-[domain]-[project]`.
2. Each repository keeps its full ID: `[backing]-[domain]-[project]-[descriptor]`.
3. A Project ID never stops at the domain segment.
4. A repository whose name is exactly the Project ID is the hub and holds the project-level `AGENTS.md`.
5. A repository without the shared prefix is not a member; it is renamed into the project or kept as a separate project.
6. The `ai-` backing prefix means backed by one or more repositories.
7. Local clones stay flat under `<projects-root>`; one clone is never stored inside another.

## Consequences

- Membership is visible from names alone; no registry is needed.
- A domain shared by unrelated repositories never forms a project.
- Standards that describe `ai-` as "a repository" are read as "one or more repositories".
- Rejected: a separate registry file listing members (one more file to keep in sync with names); nesting member clones inside the hub's folder (conflicts with flat folders in Section 2 and ADR 0006).
