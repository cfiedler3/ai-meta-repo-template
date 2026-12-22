# 0007. Retire the hm- prefix

- Date: 2026-12-11
- Status: accepted (owner approved 2026-12-21)

## Context

`standard-naming-project.md` Section 4 gave every project a backing prefix: `ai-` for a project with a repository and `hm-` for a project kept only on the local filesystem. Three problems surfaced:

1. `hm-` is read as "home", and `hm-home-*` reads as "home home". The prefix began as "human-managed" and was redefined as a backing store, so its letters no longer match any meaning.
2. The prefix was never used. Every repository carries `ai-`, and projects without a repository were named from their domain with no prefix.
3. Naming guidance from cloud providers and filing systems agrees that a name should carry only what stays true for its life and leave changeable facts to metadata. Whether a project has a repository can change, and the prefix turns that change into a rename.

## Decision

1. A project with a repository keeps the `ai-` backing prefix. Nothing about `ai-` changes.
2. A project without a repository has no backing prefix. Its Project ID starts with a domain from Section 5, so the first segment always shows the backing: `ai` means a repository, a domain means none.
3. `hm-` is retired. The Copier validator and `scripts/check_governance.py` no longer list it as a backing prefix.
4. Promotion adds `ai-` to every artifact's name; demotion removes it. This replaces the `hm-` to `ai-` rename and keeps ADR 0006 rule 4 (a child carries its parent's backing) in force.

## Consequences

- No existing repository changes name. Local-only projects already named from their domain need no rename; any artifact still named `hm-` is renamed by dropping the prefix.
- A project without a repository must use a domain. A local project with no fitting domain needs one added to Section 5.
- `ai-hm-example` is no longer a double prefix; `ai-ai-example` is the double-prefix case the validators reject.
- Rejected: `local-` (clear, but renames every existing local-only project and still renames on promotion); keeping `hm-` (keeps the misreading); removing the backing marker from every name and recording it as metadata (no rename on promotion, but renames every repository, assistant project, and folder now).
