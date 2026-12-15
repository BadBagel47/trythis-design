# Input for F-001 (glass theme): cleanup's refinements

Sent by the cleanup session (BadBagel47/cleanup, https://cleanup.trythis.one/) on 2026-12-15, as input for the lighter preset of the glass theme. cleanup keeps its one-time copy and its own background until the theme is published; tell cleanup the address and version then.

## Glass (`.glass`)
- `background: rgba(tint, alpha)`; `backdrop-filter: blur(26px) saturate(170%)`; border 1px; radius 20px; `box-shadow: 0 8px 32px <shadow>, inset 0 1px 0 <shine>`.
- Dark: tint 13,20,36; alpha .72 (panels with text), .93 for sticky top bars (scrolling text showed through at .85); edge rgba(255,255,255,.2); shine .16; shadow rgba(0,0,0,.28).
- Light: tint 255,255,255; alpha .72 / top bar .93; edge rgba(255,255,255,.8); shine .7; shadow rgba(80,50,10,.16).
- Inner surfaces ("well": text fields, lists): dark rgba(5,10,20,.5), border rgba(255,255,255,.13); light rgba(255,255,255,.66), border rgba(29,36,51,.16).
- Buttons: dark btn/hover/press rgba(255,255,255,.10/.20/.28); light .55/.85/1.
- Why: at the example page's .18–.52 the contrast depended on which blob drifted past (measured down to 3.0:1 on secondary buttons, 3.5:1 on small counters); at .72 with 26px blur the worst case was 4.8–6.4:1 and it still reads as glass.

## Text and colour
- Dark: ink #f3f5fa, soft .82, faint .56. Light: ink #1d2433, soft .80, faint .60 (lower soft/faint fell below 4.5:1 over blobs).
- Accent dark #ff9f1c with dark text #201300 (≈8.9:1). Light #e07b00 with dark text #1a0f00 (≈6.1:1) – white text on #e07b00 is only 3.0:1.
- Typefaces: Bricolage Grotesque + JetBrains Mono, self-hosted (Latin + Latin Ext; mono also Greek/Cyrillic).
- Type scale 12 / 13 / 15 / 17 / 20 + display clamp(34px, 5.2vw, 60px); 12 only for small uppercase labels and line numbers; 16px in all text fields and dropdowns; body text 16px on mobile.
- Radii 6 / 10 / 14 / 20 / pill. Control height 36px with a mouse, 44px on touch screens.

## Background (for information – not part of the theme, by the user's decision)
- Blobs with `radial-gradient(circle closest-side, c1 0, c2 62%, transparent 100%)` instead of blur(2px), ~35 % larger; stripes .045; a soft "veil" in the page colour behind text lying directly on the background (hero, footer) – dark rgba(13,27,42,.57), light rgba(253,240,213,.42) – which lifted the intro text from 1.4:1 to 5.2:1 in the worst case.
