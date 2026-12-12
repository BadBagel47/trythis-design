# HANDOFF

Rules version: 1.16
Inventory: 2026-12-12
Project language: English (product text and README)
Publishing method: not decided yet – the shared address under trythis.one (versioned path, e.g. /v1/) is owned by BadBagel47/trythis-infra (see D-002).

## Purpose

The shared base design and themes for the user's web projects (WEB.md point 9). Themes are variants of the base design and live in this repo. Published versions never change; projects link to a fixed version.

## Current state

- 2026-12-12: Repo was empty (no commits, branches, issues or pull requests). `main` created with AGENTS.md, HANDOFF.md and BACKLOG.md.
- The user has an existing start for the design and will add it to the repo. Wait for it before starting design work (D-001).

## Next steps

1. User adds the existing start to the repo.
2. Read the start and settle the design direction with the user (D-001).
3. Get the publishing address and hosting from trythis-infra (D-002).

## Decisions

None yet.

## One-time actions

- Pending (user does it; the agent is blocked from settings): turn on secret scanning and push protection (https://github.com/BadBagel47/trythis-design/settings/security_analysis). Dependabot security updates are already on.
- Later: CodeQL default setup, once the repo contains code it can analyse.

## Environment notes

- 2026-12-12 (cloud session): agent can push to `main`, but repository settings cannot be changed from this environment (the GitHub proxy blocks settings writes) – security settings must be turned on by the user. No access to BadBagel47/trythis-infra from this session.

## Pending adaptation

None.
