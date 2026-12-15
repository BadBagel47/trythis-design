# HANDOFF

Rules version: 1.17
Inventory: 2026-12-12
Project language: English (product text and README)
Publishing method: GitHub Pages from this repo for now (decision 2026-12-12). The later shared address under trythis.one (versioned path, e.g. /v1/; own subdomain or not is undecided) is owned by BadBagel47/trythis-infra (see D-002).

## Purpose

The shared base design and themes for the user's web projects (WEB.md point 9). Themes are variants of the base design and live in this repo. Published versions never change; projects link to a fixed version.

## Current state

- 2026-12-12: Repo was empty (no commits, branches, issues or pull requests). `main` created with AGENTS.md, HANDOFF.md and BACKLOG.md.
- 2026-12-12: The user's existing start = the decisions passed on by trythis-infra (see Decisions); no design files yet. Confirmed with the user in the run proposal.
- 2026-12-12: trythis-infra added the user's decisions so far (see Decisions) and backlog items F-001, F-002 and D-003, on the user's request; a design session takes over from here.

- 2026-12-14: Adapted to rules v1.17. Most relevant here: AR-046 – this design session owns the base design, its themes and the playground; projects propose changes here. AR-047 – no filler (what could stand on any site), but the project's own tone, wit, illustrations, fitting emoji and motion are welcome; style points are defaults that may be broken for a reason; nothing invented (needed reviews or quotes are marked placeholders listed in the backlog). AR-048 – the base design is a foundation to build character on, not a ceiling. Nothing else needed changing: no auto-merge workflow (the agent pushes to main) and no agent pointer files. The user's comparison: https://claude.ai/artifact/FFLRckS8q3cupisXPRfMjF

## Next steps

1. D-001: three sketches made 2026-12-12 as a private Claude page, "Basdesign – skisser" (https://claude.ai/artifact/2SjpE4rUzaZDt5mX1hA7uz, only the user can open it): **Klar** (from Mini Sites: Inter, indigo #3B5BDB, hairlines, radius 10), **Mjuk** (Figtree, warm grey ground, teal #0F766E, soft shadows, pill buttons), **Skarp** (Space Grotesk + Inter + JetBrains Mono, black/white, orange #C2410C, radius 6). Each in light and dark. Waiting for the user's choice; then B–D of the approved run (F-004, F-001, F-002) continue – the user said "Kör alla" on 2026-12-12.
3. Get the publishing address and hosting from trythis-infra (D-002): trythis-infra sets it up when the first version is ready; it must be reachable from everywhere, since sites load it for every visitor.
4. Build the base design v1 (F-004), then the glass theme as a recipe with presets (F-001) and the playground page (F-002); decide where saved presets live (D-003).

## Documentation map

- [docs/input/](docs/input/) – input from other projects, e.g. cleanup's glass refinements for F-001.

## Decisions

Collected by trythis-infra on the user's request (2026-12-12). The user made these in the agent-rules session (AR-045) and they were passed on to trythis-infra F-031:

- **What this repo is (2026-12-12):** a shared, modern base design for web projects that do not need a design of their own, as a simple alternative to Google's Material Design: colours, type, spacing and components in plain CSS, built to Chrome's Modern Web Guidance and the web rules (WEB.md). The look is chosen by the user among two or three sketches an agent makes; the look of Mini Sites (trythis-sitepicker) can be one of them.
- **Themes (2026-12-12):** the glass theme and other shared themes are variants of the base design in this repo.
- **Glass theme = the glass, not the background (2026-12-12):** the theme is the glass panes, the type and the details. The moving background (sliding colour blobs and diagonal stripes) was a test and is not part of it. Cleanup keeps its moving background for now; no action there.
- **Glass theme as a recipe (2026-12-12):** built as a recipe with controls: glass colour and coverage, blur, outline, corners, accent colour and typeface, with ready presets. The user can save more presets.
  - Default preset **Obsidian** (from Noxari): dark glass at 58 % coverage (large sheets 74 %), 24 px blur, slight saturation, 1 px hairline, ice blue accent `#A9C2FF` for selection, amber `#F3C76E` only for "best/now", Inter, rounding sheets 28 / cards 22 / controls 14. Source: BadBagel47/noxari `docs/design/dark-2026-11/README.md`.
  - Lighter preset from the user's example page "Glaseffekt – exempel" (a private Claude page): white glass at 18 % coverage, 16 px blur, `saturate(160%)`, light border, 20 px corners, orange accent `#ff9f1c`, Bricolage Grotesque (JetBrains Mono for numbers and labels). Source: BadBagel47/cleanup `HANDOFF.md`, "Design reference: the glass theme".
- **Playground page (2026-12-12):** a published page the user reaches from the phone, showing every component with the controls, for the base design and the themes; a result can be saved as a preset or copied into a project. It may show a simple background image behind the glass so the effect is visible; the image must have a known licence (the example page's background images do not).
- **Versions (2026-12-12, web rules):** the version is in the path (for example `/v1/`) and a published version never changes, so projects can cache it for a long time and update at their own pace.
- **Saved presets live in this repo (2026-12-12, D-003):** versioned and available on every device; the playground saves a preset by getting it added here.
- **GitHub Pages for now (2026-12-12):** the base design and the playground are published on GitHub Pages from this repo until trythis-infra sets up the shared address. Whether that address is its own subdomain under trythis.one is not decided.
- **Ownership (2026-12-12):** a design session of its own owns this repo (base design, themes, playground). The publishing address belongs to trythis-infra (agent rules AR-040).

## One-time actions

- Done 2026-12-12 (by the user): secret scanning and push protection. Dependabot security updates were already on.
- Pending (user does it): turn on GitHub Pages – Settings → Pages → Deploy from a branch, `main`, `/ (root)`. Needed before the playground (F-002) can be seen.
- Later: CodeQL default setup, once the repo contains code it can analyse.

## Environment notes

- 2026-12-12 (cloud session): agent can push to `main`, but repository settings cannot be changed from this environment (the GitHub proxy blocks settings writes) – security settings must be turned on by the user. No access to BadBagel47/trythis-infra from this session.

## Pending adaptation

None.
