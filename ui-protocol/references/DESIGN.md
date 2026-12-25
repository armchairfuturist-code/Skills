# DESIGN.md — House Design System

Owner: `~/.agents/skills/ui-protocol/SKILL.md`. Read this file and `tokens.css`
before any HTML, CSS or JSX work. A project copies both files with
`ui-design-init <project-dir>`, fills the Brand layer, and keeps them.

Source pages read 2026-12-25: Apple HIG Layout, Material 3 canonical layouts
and breakpoints, Fluent 2 Layout and Typography, Carbon Spacing and 2x Grid,
Atlassian Spacing, Grid, Radius, Border and Typography, Ant Design Layout and
Grid. Full source summaries, exact values and URLs:
`references/design-systems.md` in the ui-protocol skill.

## Project context

- Project: (name)
- Positioning and target users: (from the project brief or PRODUCT.md)
- Tech stack: (Next.js / Vite / static HTML; Tailwind or CSS)
- Surfaces and modes: Persuade | Operate | Read | Experience
- Brand layer: `--font-display`, `--font-body` and the five colour roles
  `--bg`, `--surface`, `--text`, `--text-muted`, `--accent` in the project's
  own `:root`. Colour and font choice come from the brief, never from this file.
- Tokens: `tokens.css` (copied from `references/tokens.css`); never edit the
  scale per project. Add a brand layer only in the project's `:root`.

## Selected system(s) + justification

**Primary: Fluent 2 (Microsoft). Secondary: Atlassian Design System.**

Choose Fluent 2 as primary for these fit reasons:

1. **Users and device fit.** House projects are phone-first content and
   product pages. Fluent's six size classes (320, 480, 640, 1024, 1366,
   1920) cover every house test width (320, 390, 768, 1024, 1440) and its
   44 × 44 web touch target matches the house protocol.
2. **Stack fit.** Fluent's base unit is 4 px. That maps 1:1 to Tailwind's
   spacing scale (`p-4` = 16 px) and to the protocol's 4 px rem scale, so
   no framework needs remapping.
3. **Density and responsiveness fit.** Fluent supplies the spacing ramp,
   breakpoints, type ramp, alignment rules and five responsive techniques
   (reposition, resize, reflow, show/hide, re-architect). Atlassian supplies
   what the Fluent layout page does not state as numbers: grid column,
   gutter and margin values, radius scale, border and focus widths, icon
   sizes and minimum target.

Discarded, not mixed: Apple HIG (no numeric web spacing or column grid),
Material 3 (dp units, Android panes and breakpoints), Carbon (8 px mini
unit, 16-column grid at large, IBM Plex type), Ant Design (24-column grid,
8 px unit may only be used through the house scale).

**Conflict rule.** One primary rule wins: Fluent values stay. Where the
house ui-protocol is stricter than a source, the protocol wins (marked
"protocol" below). Where a secondary value conflicts, the primary value
stays and the conflict is listed here. No new value is invented.

| Conflict | Chosen | Source of the choice |
| --- | --- | --- |
| Fluent off-grid spacing 2, 6, 10, 36, 52 px | Drop; keep multiples of 4 only | Protocol: spacing is a multiple-of-4 scale |
| Fluent Body 1 14 px, Caption 10/12 px | Use `--text-label` 16 px as the floor; code 12 px stays | Protocol: body text 16 px minimum |
| Fluent 68/92 display line height | `--leading-hero: 1.1` for a one-line hero; `--leading-display: 1.3` otherwise | Protocol: display 1.0–1.2; Fluent Large Title 40/52 = 1.3 |
| Fluent 8/6/4/2 px radius (Fluent shape page unread, 404) | Atlassian radius 2/4/6/8/12/16/full | Secondary provided the numeric scale |
| Atlassian breakpoints (768, 1440, 1768) | Fluent breakpoints (480, 640, 1024, 1366, 1920); Atlassian column, gutter and margin values attach to the Fluent ranges | Primary wins, secondary values attach |
| Atlassian 8 px base, Carbon 8 px mini unit, Ant 8 px unit | 4 px base contains every 8 px multiple | Fluent primary |
| Carbon 16 columns / Ant 24 columns | Atlassian 12 columns at desktop (6 tablet, 2 phone) | Secondary grid values on primary breakpoints |

Discarded values are never used in a page (no 24-column grid, no dp unit,
no Carbon 1600+ grid, no IBM Plex ramp).

## Spacing scale

Base unit: **4 px** (Fluent). One scale in `tokens.css`; every value is a
multiple of 4 and appears in at least one of the six official sources (except
128, a protocol step).

| Token | px | rem | Sources |
| --- | --- | --- | --- |
| `--space-0` | 0 | 0 | all |
| `--space-4` | 4 | 0.25rem | Fluent 4, Atlassian space.050, Carbon 4 |
| `--space-8` | 8 | 0.5rem | Fluent 8, Atlassian space.100, Carbon 8, Ant 8 |
| `--space-12` | 12 | 0.75rem | Fluent 12, Atlassian space.150, Carbon 12 |
| `--space-16` | 16 | 1rem | Fluent 16, Atlassian space.200, Carbon 16, Ant 16 |
| `--space-20` | 20 | 1.25rem | Fluent 20, Atlassian space.250 |
| `--space-24` | 24 | 1.5rem | Fluent 24, Atlassian space.300, Carbon 24, Ant 24 |
| `--space-28` | 28 | 1.75rem | Fluent 28 |
| `--space-32` | 32 | 2rem | Fluent 32, Atlassian space.400, Carbon 32, Ant 32 |
| `--space-40` | 40 | 2.5rem | Fluent 40, Atlassian space.500, Carbon 40, Ant 40 |
| `--space-48` | 48 | 3rem | Fluent 48, Atlassian space.600, Carbon 48, Ant 48 |
| `--space-56` | 56 | 3.5rem | Fluent 56 |
| `--space-64` | 64 | 4rem | Fluent 64, Atlassian space.800, Carbon 64 |
| `--space-80` | 80 | 5rem | Atlassian space.1000, Carbon 80, Ant 80 |
| `--space-96` | 96 | 6rem | Carbon 96, protocol step |
| `--space-128` | 128 | 8rem | protocol step |
| `--space-160` | 160 | 10rem | Carbon 160, protocol step |

Fluent values 2, 6, 10 and 36, 52 exist only for icon alignment or odd
components. Do not use them; use a 1 px optical transform inside the rule
instead.

**Use the token for its range (Atlassian's three ranges):**

- **Small, `--space-4` to `--space-12`:** icon-to-text gap, badge and icon
  button padding, table cell padding, input padding, lines inside a card,
  trigger-to-menu gap.
- **Medium, `--space-16` to `--space-24`:** button and larger component
  padding, card padding, space beside a large icon or avatar, gap between
  related blocks.
- **Large, `--space-32` to `--space-80`:** space between page sections,
  alignment of large containers, page top to header.

**Responsive spacing (Fluent, Carbon):** tokens do not change by themselves.
At a breakpoint you may step down one step on the scale (e.g. `--space-32`
to `--space-16`); never jump to an off-scale number.

**Rule of relationship (Fluent, Carbon, Atlassian):** spacing inside a group
is smaller than the gap between groups; the gap between sibling groups is
smaller than the gap between sections; a heading gets more space above it
than below it. Child spacing stays at or below parent spacing and never
equals the parent's group gap. Optical nudges: at most three per page, each
commented `/* token-ok: reason */`.

## Grid & breakpoints

**Breakpoints — Fluent 2 size classes** (px; rem at 16 px root):

| Size class | Viewport | Starts at | Columns | Gutter | Margin |
| --- | --- | --- | --- | --- | --- |
| small | 320–479 px | base | 2 | `--space-12` | `--space-16` |
| medium | 480–639 px | 30rem | 6 | `--space-12` | `--space-16` |
| large | 640–1023 px | 40rem | 6 | `--space-12` | `--space-16` |
| x-large | 1024–1365 px | 64rem | 12 | `--space-16` | `--space-32` |
| xx-large | 1366–1919 px | 85.375rem | 12 | `--space-16` | `--space-32` |
| xxx-large | 1920 px and up | 120rem | 12 | `--space-16` | `--space-32` |

Column, gutter and margin values are Atlassian's official grid values,
attached to the Fluent breakpoints (primary wins). Breakpoint tokens:
`--bp-sm: 30rem`, `--bp-md: 40rem`, `--bp-lg: 64rem`, `--bp-xl: 85.375rem`,
`--bp-2xl: 120rem`. CSS `@media` cannot read custom properties: write the
same rem literal in the query, e.g. `@media (min-width: 64rem)`. Prefer
`@container` for components before page breakpoints.

**Grid rules:**

- 12 columns at desktop, 6 at tablet, 2 at phone (Atlassian).
- Gutters and margins come from the spacing tokens above; at x-large and up
  use a 16 px gutter and a 32 px margin.
- Content containers align to the columns (cards, images, text blocks,
  tables, forms). Small items (buttons, icons) use space tokens, not columns.
- Keep content out of gutters and margins. Overlays (modal, tooltip, menu)
  sit outside the grid.
- Container types: fixed-wide `--grid-max-wide: 81rem` (1296 px) max width;
  fixed-narrow `--grid-max-narrow: 54rem` (864 px) for long-form pages; both
  include the margins. Fluid grid fills the content area; use it only where
  no natural maximum exists. No extra max-widths beyond these and the 65ch
  prose measure.
- Test each breakpoint at its width and 1 px below: 320, 390, 480, 640, 768,
  1024, 1366, 1440, 1920. Always include 320 (xxs) (Atlassian).

**Responsive techniques (Fluent):** reposition (stack becomes row),
resize (margins and media scale), reflow (more columns, not bigger type),
show/hide (secondary metadata at small sizes), re-architect (list-detail
pane at expanded widths). Larger windows show more content or panes, never
the same content stretched (Material 3).

**Panes (Material 3):** compact and medium: one pane; expanded and large:
two panes; extra-large: three panes. Medium with dense content stays one pane.

## Alignment & visual hierarchy rules

- **Reading order is the hierarchy (Apple, Atlassian):** order by importance
  top to bottom, leading to trailing. One `<h1>` per page; heading levels
  descend without skips (`h1` → `h2` → `h3`).
- **One left edge, one right edge (Apple, protocol):** align elements to a
  shared content edge so the eye can scan; indent only to show
  subordination. Sibling controls share a size and align exactly.
- **Vertical, horizontal and object alignment (Fluent):** align tops,
  centres or bottoms on one horizontal plane; align left, centre or right
  edges; align images and icons centred against text and keep text
  left-aligned. Central alignment only to focus on one thing.
- **Group related items (Apple, Atlassian):** use proximity first, then a
  container or a separator only when space cannot carry the group.
- **Progressive disclosure (Apple):** show the first step; reveal depth on
  demand; never show a section that does not apply.
- **Type scale (Fluent web ramp, protocol floor):** `--text-label` 16/22,
  `--text-body` 18/27 (protocol body line 1.5; Fluent 18/24),
  `--text-subtitle` 20/26, `--text-title-sm` 24/32, `--text-title` 28/36,
  `--text-title-lg` 32/40, `--text-display` 40/52, `--text-hero` 68/92 with
  `--leading-hero: 1.1` for a single-line hero. Fluent Caption 10/12 and
  Body 14 are below the protocol floor: use 16 px (`--text-label`).
- **Hierarchy uses space, size, weight and colour (Atlassian, Carbon):**
  four text levels (primary, secondary, tertiary, muted); at most two
  weights per screen; one filled accent action per view; headings, icons
  and borders stay neutral.
- **Baseline alignment (Fluent):** align text baselines across columns;
  line heights come only from the `--leading-*` tokens.
- **Space says importance (Carbon, Fluent):** an item with more space
  around it reads as more important. Dense section allowed; crowded page not.
- **Optical adjustments (Atlassian):** use a scale unit plus at most a 1 px
  visual nudge; never a new value.
- **Controls sit next to what they change (protocol):** sibling controls
  match in size and alignment.

## Whitespace principles

1. **Proximity groups (Fluent, Carbon, Atlassian):** near elements read as
   related; more space weakens the relation. Put more space between groups
   than inside a group.
2. **Space replaces lines (Carbon, Fluent):** use whitespace to group
   content without a divider. Never add `<hr>` or a border where space can
   show the group.
3. **Space raises importance (Carbon, Fluent):** a top-level heading gets
   more space around it than a sub-heading; an important element gets extra
   room.
4. **Dense section, breathing page (Carbon):** a section may be dense; the
   whole page must have empty space for the eye to rest.
5. **Consistent rhythm on repeated items (Atlassian):** lists and tables
   use one gap token; vary spacing only for contrast or a deliberate break.
6. **Uneven zones allowed, off-scale values not (Atlassian, protocol):**
   space is earned by mass — a large gap needs a large section, not a thin
   one. Every value still comes from the spacing scale.
7. **No fake space:** no empty spacer elements, no fixed height on text
   containers, no margin collapsing hacks; use flex/grid `gap`.

## Forbidden practices

- No magic number: no raw px, rem or em for padding, margin, gap, radius,
  font size, width or height where a token exists. `ui-tokens-check` fails
  on each one. Use a `/* token-ok: reason */` comment for the at most three
  optical nudges per page.
- No arbitrary radius, font size or component dimension: radius only from
  `--radius-*`, type only from `--text-*` and `--leading-*`, sizes only from
  `--space-*`, `--size-*`, `--size-tile-*`.
- No mixing design systems: never install Material, Fluent or Carbon
  components beside the project's own foundation; borrow single primitives
  only. Never use a discarded system's value (dp, 8 px mini unit, 24-column
  grid, 16-column grid, IBM Plex ramp, Segoe UI).
- No text under 16 px (code at 12 px or more is the only exception).
- No more than five colour tokens in `:root`, no more than two font
  families, no colour outside the token block, no gradient, no emoji icon,
  no default face (Inter and the checker's list).
- No off-scale values from another system's scale.
- No duplicate token for one job (`--gap-md` beside `--space-16` is a
  defect). One name per value in one scale.
- No one-off `z-index`; use `--z-base`, `--z-dropdown`, `--z-sticky`,
  `--z-modal`, `--z-toast`.
- No invented figures, fake people, fake dashboards or hype copy.
- No `style` attribute literal; no inline lengths outside tokens.
- No extra max-widths beyond `--grid-max-wide`, `--grid-max-narrow` and the
  65 ch measure; no sideways scroll at any width.
- No `!important` to patch a token conflict; fix the token use.

## Token map

All values live in `tokens.css` (copied to the project root). Use the token,
never its value.

| Job | Token | Value | Source |
| --- | --- | --- | --- |
| Spacing | `--space-0` … `--space-160` | 0, 4, 8, 12, 16, 20, 24, 28, 32, 40, 48, 56, 64, 80, 96, 128, 160 px | Fluent ramp, Atlassian, Carbon, Ant, protocol |
| Radius, detail | `--radius-xs` | 2 px | Atlassian radius.xsmall (badges, checkboxes, key caps) |
| Radius, compact | `--radius-sm` | 4 px | Atlassian radius.small (tags, tooltips, compact buttons) |
| Radius, control | `--radius-md` | 6 px | Atlassian radius.medium (buttons, inputs, selects, nav) |
| Radius, container | `--radius-lg` | 8 px | Atlassian radius.large (cards, menus, floating UI) |
| Radius, large | `--radius-xl` | 12 px | Atlassian radius.xlarge (modals, tables) |
| Radius, video | `--radius-2xl` | 16 px | Atlassian radius.xxlarge |
| Radius, pill | `--radius-full` | 999 px | Atlassian radius.full (avatars, pills) |
| Border | `--border-width` | 1 px | Atlassian border.width |
| Selected | `--border-width-selected` | 2 px | Atlassian border.width.selected |
| Focus ring | `--border-width-focused`, `--focus-offset` | 2 px, 2 px | Atlassian border.width.focused, focus ring offset; focus radius = element radius + 2 px |
| Micro text | `--text-code`, `--leading-code` | 0.75rem (12 px), 1.67 | Atlassian font.code 12/20 |
| Label and smallest UI text | `--text-label`, `--leading-label` | 1rem (16 px), 1.375 | Fluent Subtitle 2 16/22 rounded, protocol 16 px floor |
| Body | `--text-body`, `--leading-body` | 1.125rem (18 px), 1.5 | Fluent Body large 18/24, protocol body default 18 px and 1.5 |
| Subtitle | `--text-subtitle`, `--leading-subtitle` | 1.25rem (20 px), 1.3 | Fluent Subtitle 1 20/26 |
| Title small | `--text-title-sm`, `--leading-title-sm` | 1.5rem (24 px), 1.333 | Fluent Title 3 24/32 |
| Title | `--text-title`, `--leading-title` | 1.75rem (28 px), 1.286 | Fluent Title 2 28/36 |
| Title large | `--text-title-lg`, `--leading-title-lg` | 2rem (32 px), 1.25 | Fluent Title 1 32/40 |
| Display | `--text-display`, `--leading-display` | 2.5rem (40 px), 1.3 | Fluent Large Title 40/52 |
| Hero | `--text-hero`, `--leading-hero` | 4.25rem (68 px), 1.1 | Fluent Display 68/92; protocol display 1.0–1.2 |
| Breakpoints | `--bp-sm`, `--bp-md`, `--bp-lg`, `--bp-xl`, `--bp-2xl` | 30rem, 40rem, 64rem, 85.375rem, 120rem | Fluent size classes 480, 640, 1024, 1366, 1920 |
| Grid columns | `--grid-columns` | 12 at desktop (6 tablet, 2 phone) | Atlassian grid |
| Grid gutter | `--grid-gutter`, `--grid-gutter-small` | 16 px, 12 px | Atlassian grid gutter |
| Grid margin | `--grid-margin`, `--grid-margin-small` | 32 px, 16 px | Atlassian grid margin |
| Grid frame | `--grid-max-wide`, `--grid-max-narrow` | 81rem (1296 px), 54rem (864 px) | Atlassian fixed-wide, fixed-narrow |
| Measure | `--measure` | 65ch | protocol |
| Touch target | `--size-touch` | 2.75rem (44 px) | Fluent web/iOS 44 × 44 |
| Minimum target | `--size-target-min` | 1.5rem (24 px) | Atlassian minimum target, WCAG 2.5.8 |
| Icon | `--size-icon-sm`, `--size-icon` | 0.75rem (12 px), 1rem (16 px) | Atlassian icon 16 px, small icon 12 px |
| Icon tile | `--size-tile-sm` … `--size-tile-xl` | 20, 24, 32, 40, 48 px | Atlassian icon tile |
| Input text | `--size-input-font` | 16 px | protocol: no zoom on focus |
| Stacking | `--z-base`, `--z-dropdown`, `--z-sticky`, `--z-modal`, `--z-toast` | 0, 100, 200, 300, 400 | protocol scale |
| Brand fonts | `--font-display`, `--font-body`, `--font-mono` | project | project brief |
| Brand colour | `--bg`, `--surface`, `--text`, `--text-muted`, `--accent` | project (5 max) | project brief |

## Enforcement and the visual inspection process

1. **Read first.** Read this DESIGN.md, the project's brand layer and
   `tokens.css` before any markup or style. If a project has no DESIGN.md:
   `ui-design-init <project-dir>` copies `tokens.css` and writes DESIGN.md.
2. **Token check.** After every CSS/HTML edit:
   `~/.agents/bin/ui-tokens-check <changed files or dir>` — fails on a raw
   length where a token exists.
3. **Render and screenshot.** After every UI change:
   `~/.agents/bin/ui-visual-check <url|built html> --out <dir>` — Chromium
   renders at 1440, 1024, 768, 390 and 320, saves screenshots, measures
   overflow, clipped text, edge alignment, off-scale spacing/radius, small
   tap targets, input zoom, heading order and text size.
4. **Look at the screenshots.** Check four things and fix every failure
   before done: alignment (one left edge, siblings aligned), whitespace
   (grouping, section rhythm), hierarchy (one anchor, one h1, clear levels),
   mobile (nothing past 320, 44 px targets, no zoom). Use the measurement
   report plus the screenshot; a measurement alone is not a review.
5. **Re-run until clean.** Re-run the token check, `ui-visual-check` and
   `~/.agents/bin/ui-protocol-check` on the built page. Report the quality
   line, fonts and why, tokens and contrast, fixes, and anything marked
   "Not verified" (no browser: say so).
