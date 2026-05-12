# Plum Growth Design System

Brand identity and design tokens for Plum Growth, an AI go-to-market consulting firm.

## Brand Concept

- **Plumb line**: the straightest connection between two points. Cuts through noise. Can't lie.
- **Plum**: trust, warmth, a desirable thing.
- **Visual model**: Palantir's restraint (sparse, declarative, argument-forward) with a single plum accent color used as text highlights.

## Files

| File | Purpose |
|------|---------|
| `design-system.html` | Full design system reference with rendered specimens, code blocks, and usage rules |
| `mockup-v6.html` | The current landing page mockup showing the system applied |
| `design-system.pdf` | PDF export of the design system |
| `tokens.css` | Copy-paste CSS custom properties |

## Color Palette

| Name | Hex | RGB | Usage |
|------|-----|-----|-------|
| Ink | `#0a0a0a` | rgb(10,10,10) | Headlines, body text, buttons, rules |
| Paper | `#fbfaf6` | rgb(251,250,246) | Page background |
| Mute | `#6a6660` | rgb(106,102,96) | Secondary text, labels, captions |
| Plum | `#6b2655` | rgb(107,38,85) | Text highlights, plumb-line bob, button hover |

No secondary accent colors. No gradients. No color transitions.

## Typography

Two typefaces only:

- **Geist** (Google Fonts) — all display and body text
- **JetBrains Mono** (Google Fonts) — labels, metadata, section marks, code

### Type Scale

| Role | Font | Weight | Size | Line-height | Letter-spacing |
|------|------|--------|------|-------------|---------------|
| Display / H1 | Geist | 600 | clamp(56px, 10vw, 144px) | 1 | -0.035em |
| Heading / H2 | Geist | 600 | clamp(40px, 6vw, 80px) | 1 | -0.03em |
| Heading / H3 | Geist | 600 | 24px | 1.15 | -0.015em |
| Body | Geist | 400 (bold: 600) | 19px | 1.55 | normal |
| Small | Geist | 400 | 15px | 1.5 | normal |
| Label | JetBrains Mono | 400 | 11px | 1 | 0.16em, uppercase |
| Mono | JetBrains Mono | 400 | 13px | 1.4 | 0.04em |

## Text Highlight (Primary Brand Move)

Plum background behind a key word or phrase in headlines. One per headline, maximum. The highlighted word carries the argument.

```css
.hl {
  background-image: linear-gradient(#6b2655, #6b2655);
  background-size: 100% 0.95em;
  background-position: 0 50%;
  background-repeat: no-repeat;
  color: #fbfaf6;
  padding: 0 0.12em;
  box-decoration-break: clone;
  -webkit-box-decoration-break: clone;
}
```

Uses a CSS gradient (not background-color) to control band height independently of line-height. The band is 0.95em tall, vertically centered. This prevents bleed into adjacent lines at tight line-heights.

### Rules
- Highlight the word that carries the argument
- Use on H1 and H2 headlines only
- Maximum one highlight per headline
- Never highlight body text or decorative words
- Never use background-color directly (bleeds at tight line-heights)

## Buttons

Three variants, no border-radius:

| Variant | Background | Text | Hover |
|---------|-----------|------|-------|
| Primary | `#0a0a0a` | `#fbfaf6` | bg becomes `#6b2655` |
| Ghost | transparent | `#0a0a0a` | bg becomes `#0a0a0a`, text becomes `#fbfaf6` |
| Plum | `#6b2655` | `#fbfaf6` | bg becomes `#4a1a3b` |

All buttons: Geist 500, 14px, padding 16px 26px, no border-radius. Arrow symbol on primary CTAs only.

## Plumb Line Motif

The only graphic element. Used once per page or omitted entirely.

- **Spine**: 1px line, ink color, 45% opacity, runs full page height
- **Fixing point**: 7px circle at top of spine (ink color)
- **Bob**: 32px diamond (rotated square), plum color, at rest at page bottom

### Rules
- Never animate the bob
- Never add gauge marks, ticks, or numbers on the line
- Never repeat the motif multiple times on one page
- Position left of content as a structural spine

## Layout

- **With plumb line**: content aligns 64px right of the spine. Spine position: `clamp(96px, 16vw, 220px)` from left.
- **Without plumb line**: standard gutters `clamp(24px, 5vw, 72px)` on both sides.
- **Section spacing**: `clamp(80px, 14vw, 200px)` vertical padding.
- **Section marks**: JetBrains Mono, numbered sequentially: `00 — Plum Growth`, `01 — Method`, etc.
- **Body max-width**: 56ch. H1 max-width: 14ch. H2 max-width: 18ch.
- **Rules/dividers**: hairline only `rgba(10,10,10,0.10)`. Whitespace does most separation.

## Voice

Declarative. No hedging. Every sentence should be something someone could disagree with.

### Do
- Make assertions: "A plumb line doesn't hedge."
- Short, declarative sentences. Subject verb object.
- Name things precisely: "Six agents. One line."
- Use second person: "You ship." "Your rubric."
- End with the action: "The agent drafts. You ship."
- Pair problem with position: "Most growth advice hedges. A plumb line doesn't."

### Don't
- Hedge: no "we believe," "we think," "our approach tends to"
- Use "it's not X, it's Y" constructions
- Use emdashes
- Use exclamation marks
- Use jargon without earning it
- Write more than three sentences without a bold or a break

### Key Phrases
- **plumb-true** — aligned to the plumb line; no deviation; the straightest path
- **Cut the line.** — stop deliberating, drop the plumb line, commit to the reading
- **No hedging. No theater.** — the positioning statement. Period-separated, not comma-separated.

## CSS Tokens

```css
:root {
  /* Color */
  --ink: #0a0a0a;
  --paper: #fbfaf6;
  --mute: #6a6660;
  --plum: #6b2655;
  --rule: rgba(10, 10, 10, 0.10);

  /* Layout */
  --spine-x: clamp(96px, 16vw, 220px);
  --content-x: calc(var(--spine-x) + 64px);
  --right-pad: clamp(24px, 6vw, 96px);
  --gutter: clamp(24px, 5vw, 72px);

  /* Type scale */
  --type-display: clamp(56px, 10vw, 144px);
  --type-h2: clamp(40px, 6vw, 80px);
  --type-h3: 24px;
  --type-body: 19px;
  --type-small: 15px;
  --type-label: 11px;
  --type-mono: 13px;
}
```

## Fonts

```
https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap
```
