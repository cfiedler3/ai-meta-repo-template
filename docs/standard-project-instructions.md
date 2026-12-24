# Standard: Assistant Project Instructions

Defines what an assistant's project settings (the per-project instruction field in a chat assistant) contain for a repository created from this template. Scope: `ai-` repositories. Projects without a repository carry no backing prefix and are out of scope.

## 1. Principle

`AGENTS.md` is the source of truth. Project settings hold a pointer to the repository plus the minimum needed to bootstrap a session that has not yet read it. Nothing in `AGENTS.md` is copied into project settings; drift between two authorities is the failure this standard prevents.

## 2. Required sections

1. **Identity** — one paragraph: Project ID, what it is, backing repository (`<owner>/<project-id>`; in a multi-repo project without a hub, every member repository), local clone location, primary development tool.
2. **Start of every session** — read `AGENTS.md` before the first reply, by the method the runtime supports (a chat session reads files through the repository connector and does not clone; a coding-agent session attaches and clones the repository); read every repository listed as `enabled` in its Optional Modules table the same way (cloned as a sibling at `../<module-repo>` in a coding-agent session); read any project documents `AGENTS.md` names; confirm the load in the first reply; check history and open work before proposing changes.
3. **Rules that hold before the repository is read** — the autonomy rules of the repository's profile that must bind even on a cold session: for `assisted`, per-action approval for repository changes; for `agentic` and `multi-agent`, work only within a delegation recorded in `docs/agent/state.md` and stop at approval gates. Always: no direct commits to `main`, no merging, no unrequested tooling.
4. **Environment reality** — what the session's runtime can and cannot do (for example, no access to a desktop-only tool), and how work needing the unavailable tool is handed back.
5. **Working style** — the project's brief communication preferences.

## 3. Rules

- Keep it short. If a section grows past a screen, the content belongs in the repository.
- Require a load confirmation in the first reply that names the commit `AGENTS.md` was read at, and a stop when it could not be read. Project settings are guidance, not enforcement; the confirmation shows the owner at once whether the bootstrap ran (for example, a connector disabled in that chat fails without an error).
- The Project ID appears verbatim and matches the repository name and local folder; in a multi-repo project, the hub repository's, or the members' shared prefix when there is no hub (see `standard-naming-project.md`, Section 7).
- In a multi-repo project without a hub, replace step 1's `<owner>/<project-id>` in the template below with the member repository the session works in, and read each one's `AGENTS.md` before working in it.
- Every repository the session must attach — the project repository and each enabled module — must be granted to every assistant integration the owner uses (chat connector and coding-agent app are separate installations with separate repository access lists). Grant access at repository creation.
- When `AGENTS.md` changes in a way that affects bootstrap (new module, renamed document, profile change), update project settings in the same change.

## 4. Template

```
# Project: <project-id>

<One paragraph: what it is, stack, repo <owner>/<project-id>, local clone path, primary tool.>

## Start of every session
1. Before your first reply, read AGENTS.md from <owner>/<project-id> (default branch):
   - Chat session: read it through the repository connector. Do not clone.
   - Coding-agent session: attach and clone the repository; read AGENTS.md from the clone.
2. For every module in its Optional Modules table with status `enabled`, read that module repository's AGENTS.md the same way (coding-agent session: clone it as a sibling).
3. Read the documents AGENTS.md names. AGENTS.md is the source of truth; if anything here conflicts, AGENTS.md wins.
4. Confirm in your first reply: "Loaded AGENTS.md @ <short commit SHA>". If it could not be read, say so and stop before proposing changes.
5. Check history and open work before proposing changes.

## Rules that apply before the repository is read
- assisted: every repository-modifying action needs explicit approval in this session, per action.
- agentic / multi-agent (use instead of the line above): work only within the delegation recorded in docs/agent/state.md; ask before the first push of a branch, before opening a pull request, and before anything outside the delegation.
- Never commit to main. Branch + pull request, Conventional Commits, PR body reproduces the template.
- Do not add tools, dependencies, or documents the repository does not call for.

## Environment reality
- <What this session can and cannot do; how blocked work is handed back.>

## Working style
- <Three to five lines.>
```

## 5. Change Log

| Date | Change |
|---|---|
| 2026-11-27 | Cold-session rules depend on the development profile (`standard-governance-profiles.md`) |
| 2026-11-28 | Start-of-session steps split by runtime (chat reads through the connector; coding agent clones); first reply must confirm the `AGENTS.md` commit it loaded |
| 2026-12-20 | The Project ID matches the hub repository in a multi-repo project (ADR 0008) |
| 2026-12-24 | Multi-repo projects without a hub: list the member repositories and read the `AGENTS.md` of the one being worked in (ADR 0009) |
