# 0011. Guarantee the project section across template updates

- Date: 2026-12-29
- Status: proposed (owner agreed the direction 2026-12-29; not implemented)

## Context

[0004](0004-ownership-markers-and-state-file.md) makes the `## Project` section of `AGENTS.md` project-owned and marks it "template updates never change this section". Copier does not enforce that. It has no notion of a section: `copier update` re-renders the recorded version, diffs it against the repository, renders the new version and re-applies the diff, on whole files. The section survives because the template text around it rarely changes, so the three-way merge carries the project's edits over. That is a convention kept by merge behaviour, not a guarantee.

Two cases can break it: a template release that changes lines at or next to the project heading, and an update run with a new `purpose` or `scope` answer after the section was edited by hand. Step 6 of the update procedure asks a person to confirm by eye that the section is unchanged.

Checked on 2026-12-29 against the Copier stable documentation (configuring, updating, FAQ): every protection setting (`_skip_if_exists`, `_exclude`) works on whole files or paths, and `--conflict` and `--context-lines` only tune how hunks are merged and reported. The issue tracker and source were not checked.

## Decision

1. `AGENTS.md` stays one file holding the template-owned sections and the project-owned section.
2. `scripts/check_governance.py` gains a check, selected with `--base REF`: when `_commit` in `.copier-answers.yml` differs between `REF` and the working tree, the project-owned section of `AGENTS.md` must be identical to the one at `REF`. The check does nothing when the base has no answers file (first adoption) or the version has not moved. When Git or the ref is unavailable it warns and skips, as `--drift` does.
3. The `governance` workflow passes the pull request base to the check, so a template-update pull request is detected without anyone remembering a flag.
4. The update procedure replaces the by-eye confirmation of the project section with this check.

## Consequences

- Release: minor (a new optional argument; the workflow fetches full history to reach the base).
- A repository is protected only after it has taken the release that carries the check, so the first protected update is the one after rollout.
- A template-update pull request can no longer change project content. Such an edit goes in its own pull request, which the one-logical-change rule already requires.
- The check covers the project section only. `README.md`, `docs/decisions/README.md` and `docs/agent/state.md` are already protected by `_skip_if_exists`.
- Rejected: splitting project content into a second file such as `AGENTS-PROJECT.md` referenced from `AGENTS.md`. Copier could then protect it as a whole file, but tools do not share an import syntax (0004, item 2). At least one widely used assistant loads at most one instruction file per directory and documents no include mechanism (its `AGENTS.md` documentation, checked 2026-12-29), so the second file would load only where a tool supports imports or a model chooses to follow a prose pointer.
- Rejected: moving governance into each tool's global instruction file and leaving a project-only `AGENTS.md`. Governance would not travel with the repository into hosted sessions or other machines.
- Rejected: forking Copier to add section ownership. A permanent maintenance cost for one template.
- Rejected: a Copier task or Jinja extension that restores the section. Both need `--trust` and reverse [0001](0001-adopt-copier.md).
