# 0010. License is a Copier answer

- Date: 2026-12-25
- Status: accepted (owner requested 2026-12-25)

## Context

The template always rendered an MIT `LICENSE`. Private repositories therefore carried an MIT grant that would take effect if they were ever made public. Four downstream repositories had deliberately replaced it with a proprietary notice, and because `LICENSE` is template-controlled they failed the drift check.

## Decision

1. `license` is a Copier answer with two choices: `proprietary` (all rights reserved, no license granted) and `mit`.
2. The default is `mit` for public repositories and `proprietary` for private ones.
3. `LICENSE` stays template-controlled, so the drift check compares it with the chosen variant.
4. The template repository itself stays MIT.

## Consequences

- Release: minor (a new question with a default).
- On update, an existing private repository gets the proprietary `LICENSE` unless `license=mit` is passed; see `procedure-downstream-migration.md`, Section 6.
- A downstream proprietary notice passes the drift check only if it matches the template text.
- The stored answer does not follow a later visibility change. `proprietary` is rejected for a public repository.
- The drift check now renders the recorded version; repositories generated before v1.6.0 carry the older script, which compares against the latest tag, so they fail `template-drift` from the v1.6.0 tag until they update.
- Rejected: making `LICENSE` project-owned (the license would no longer be checked); keeping MIT and letting each repository override it (the drift check fails).
