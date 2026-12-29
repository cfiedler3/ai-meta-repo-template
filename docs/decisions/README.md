# Decisions

Architecture decision records for the template itself. One file per decision, numbered in order, never renumbered or deleted; a later record supersedes an earlier one by linking to it. Generated repositories keep their own decisions in their own `docs/decisions/`.

| Record | Decision |
|---|---|
| [0001](0001-adopt-copier.md) | Adopt Copier, native features only; no tasks or migrations in v1 |
| [0002](0002-governance-profiles-and-layering.md) | Three profiles, layered governance, classification of the previous rules |
| [0003](0003-link-dont-copy-and-offline-resilience.md) | Amend link-don't-copy; pinned links; local generated governance |
| [0004](0004-ownership-markers-and-state-file.md) | Ownership classes, AGENTS.md markers, project-owned state file |
| [0005](0005-enforcement-scope.md) | Deterministic enforcement scope; GitHub Free ruleset limits |
| [0006](0006-sub-project-nesting.md) | Sub-project nesting: one level, same backing and domain, flat folders |
| [0007](0007-retire-hm-prefix.md) | Retire `hm-`: a project without a repository has no backing prefix and starts with a domain |
| [0008](0008-multi-repo-projects.md) | Multi-repo projects: the Project ID is the shared prefix at the project segment; the exact match is the hub |
| [0009](0009-standalone-products-and-optional-hub.md) | Multi-repo members can be standalone products; the hub is optional |
| [0010](0010-license-choice.md) | License is a Copier answer: proprietary by default for private repositories, MIT for public |
| [0011](0011-project-section-guarantee.md) | Proposed: keep one `AGENTS.md`; the governance check guarantees the project section across template updates |
