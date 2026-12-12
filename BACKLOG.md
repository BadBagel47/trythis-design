# BACKLOG

IDs: B- (bug), F- (feature), D- (planning/design). Priority: High, Medium, Low.

## Open

| ID | Type | Priority | Status | Description |
|----|------|----------|--------|-------------|
| D-001 | Design | High | Waiting for the user's choice – sketches made 2026-12-12 (Klar, Mjuk, Skarp; private Claude page "Basdesign – skisser") | Design direction for the base design: look, colours, typefaces, tone. Shapes every project that uses it – the user decides among two or three sketches an agent makes (the look of Mini Sites, trythis-sitepicker, can be one of them). |
| D-002 | Planning | High | Answered in part 2026-12-12 | Publishing address and hosting under trythis.one with a versioned path (e.g. /v1/). Owned by trythis-infra (its F-031): it sets up the address when the first version is ready, reachable from everywhere (sites load the design for every visitor), long caching for versioned paths, fonts served with CORS. Ask trythis-infra when there is something to publish; the user approves the address there. Whether it gets its own subdomain or a path under an existing one is not decided (the user does not know yet) – trythis-infra proposes. Until then: GitHub Pages (decision 2026-12-12). |
| F-001 | Feature | High | Decided by the user 2026-12-12 | Glass theme as a recipe with controls (glass colour and coverage, blur, outline, corners, accent, typeface) and presets: Obsidian (default) and the lighter example-page preset; the user can save more. Values and sources in HANDOFF.md, Decisions. No moving background. |
| F-002 | Feature | High | Decided by the user 2026-12-12 | Playground page, published and usable on a phone: every component with the controls, for the base design and the themes; save a result as a preset or copy it into a project. Optional background image with a known licence. |
| F-004 | Feature | High | Open | Base design v1 in plain CSS: colour, type and spacing tokens and the components, built to Chrome's Modern Web Guidance and WEB.md, in the look chosen in D-001. Themes (F-001) are variants of it. Include an automated contrast check of every text, field-border and control colour pair in both themes (the sketches had unreadable button text and too faint field borders until checked, 2026-12-12). |

## Proposed runs

Snapshot 2026-12-12. Prioritised for: choosing the look first, since everything else builds on it.

- **A** – strong model, high level – Sketches of the look
  - D-001 – Two or three sketches of the base design (colours, type, components) as private pages for the user to compare and choose from; one based on Mini Sites.
- **B** – strong model, high level – Base design v1 – builds on A – waiting for the user's choice in A
  - F-004 – Tokens and components in plain CSS in the chosen look, with every WEB.md point built in.
- **C** – strong model, high level – Glass theme as a recipe – builds on B
  - F-001 – The glass theme with controls and the presets Obsidian (default) and the lighter one; saved presets live in this repo (D-003, decided).
- **D** – strong model, high level – Playground page – builds on B and C
  - F-002 – A page usable on a phone with every component and the controls; save as a preset or copy into a project.
  - Published on GitHub Pages from this repo until the shared address exists (decided); the user turns Pages on once.

## Done

| ID | Type | Done | Description |
|----|------|------|-------------|
| D-003 | Planning | 2026-12-12 | Where saved presets live – decided: in this repo (versioned, every device). |
