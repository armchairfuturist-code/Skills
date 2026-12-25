# Six official design systems: extraction and selection

Read 2026-12-25 with `web-excerpt` (pages cached; not tracked). Every number below is copied from the named official page. Each summary covers base unit, spacing scale, grid, breakpoints, hierarchy, whitespace and hard constraints.

## 1. Apple Human Interface Guidelines: Layout

https://developer.apple.com/design/human-interface-guidelines/layout

- **Base unit / spacing scale:** none numeric on this page. Spacing comes from layout guides and safe areas.
- **Grid:** no column grid on iOS, iPadOS or macOS. tvOS offers 2 to 9 column grids; the 2-column grid has 860 pt content width, 40 pt horizontal spacing and 100 pt minimum vertical spacing.
- **Breakpoints:** size classes. Compact or regular on each axis, set by available space, not device or orientation.
- **Visual hierarchy:** order content by importance in reading order (top to bottom, leading to trailing). Align to make scanning easy; indent to show subordination. Group related items with negative space, container shapes or separators. Use progressive disclosure. Differentiate controls from content.
- **Whitespace:** negative space and separators show which items belong together. Keep partially hidden content symmetrical.
- **Hard constraints:** respect safe areas (tvOS 60 pt top and bottom, 80 pt sides). Avoid controls at the bottom of a macOS window. visionOS control centres at least 60 pt apart. watchOS: at most 3 glyph buttons or 2 text buttons in a row. Keep function the same when the size class changes.

## 2. Google Material Design 3: Layout and canonical examples

https://m3.material.io/foundations/layout/canonical-examples/overview

- **Base unit / spacing scale:** not on these pages (spacing has its own M3 token page).
- **Grid / canonical layouts:** feed (configurable card grid), list-detail (two side-by-side panes), supporting pane (primary about two thirds, secondary the rest). Scaffold regions: bar, rail, pane.
- **Breakpoints (dp):** compact under 600, medium 600 to 839, expanded 840 to 1199, large 1200 to 1599, extra-large 1600 and up.
- **Panes:** 1 at compact and medium; 2 recommended at expanded and large; 3 considered at extra-large. Larger space means more panes, not the same thing at a larger size.
- **Shape (M3 Expressive corner tokens):** large increased 20, extra large increased 32, extra extra large 48, full.
- **Type:** one type scale, 15 baseline and 15 emphasized styles; Major Second ratio with 14 as key base size.
- **Whitespace / hierarchy:** layout signals hierarchy and draws attention to key actions. Hidden parts can appear at larger breakpoints.
- **Hard constraints:** medium with high information density should stay single pane. Panes depend on the breakpoint, and rotation can change the breakpoint.

## 3. Microsoft Fluent 2: Layout

https://fluent2.microsoft.design/layout

- **Base unit:** 4 px. Global spacing ramp: 0, 2, 4, 6, 8, 10, 12, 16, 20, 24, 28, 32, 36, 40, 48, 52, 56 (tokens sizeNone, size20 to size560; suffix is px times 10). Values 2, 6 and 10 exist for icon alignment.
- **Grid:** 12 columns is common (halves, thirds, fourths, sixths). Anatomy: columns, gutters (multiples of the base unit), margins, regions. Grid types: baseline, column, manuscript, modular.
- **Breakpoints (px):** small 320 to 479, medium 480 to 639, large 640 to 1023, x-large 1024 to 1365, xx-large 1366 to 1919, xxx-large 1920 and up.
- **Alignment:** vertical, horizontal and object alignment. Align objects (images, icons) centred against content and align text left. Central alignment to concentrate focus.
- **Visual hierarchy / whitespace:** proximity shows relationship; more space around an element raises its importance. Space denotes groups without lines. White space lets the eye rest.
- **Responsive techniques:** reposition, resize, reflow, show/hide, re-architect. Spacing changes with device scale. Touch targets: iOS and Web 44 by 44, Android 48 by 48. Use spacers as a tool, not blind consistency (align text left, icons centred).
- **Type ramp (web, px / line px):** Caption 2 10/14, Caption 1 12/16, Body 1 14/20, Subtitle 2 16/22, Subtitle 1 20/26, Title 3 24/32, Title 2 28/36, Title 1 32/40, Large Title 40/52, Display 68/92. Weights Regular and Semibold. Baseline alignment sets vertical rhythm.

## 4. IBM Carbon: Spacing and 2x Grid

https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview
https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/overview

- **Spacing scale (px / rem):** 2/0.125, 4/0.25, 8/0.5, 12/0.75, 16/1, 24/1.5, 32/2, 40/2.5, 48/3, 64/4, 80/5, 96/6, 160/10. Multiples of two, four and eight.
- **Grid:** 2x Grid, base mini unit 8 px. Fluid grids divide by twos. Padding always 16 px. Gutter optional; 32 px when present.
- **Breakpoints (px / rem), columns, margin:** small 320/20, 4 columns, margin 0; medium 672/42, 8 columns, margin 16; large 1056/66, 16 columns, margin 16; x-large 1312/82, 16 columns, margin 16; max 1584/99, 16 columns, margin 24.
- **Sizing scale (px):** 8, 16, 24, 32, 48, 64, 80. Aspect ratios: 1:1, 2:1, 2:3, 3:2, 4:3, 16:9.
- **Type:** one size formula from 12 px, 12 to 92; productive and expressive sets.
- **Whitespace / hierarchy:** near items read as related. More space around an element raises importance. Space can show groups without dividers. Sections may be dense; the whole page must not be crowded. Avoid off-scale increments. Tokens do not change at breakpoints, but may jump one step at a breakpoint.

## 5. Atlassian Design System: Spacing, Grid, Radius, Border, Typography

https://atlassian.design/foundations/spacing
https://atlassian.design/foundations/grid
https://atlassian.design/foundations/radius
https://atlassian.design/foundations/border
https://atlassian.design/foundations/typography

- **Base unit:** 8 px (`space.100`). Scale: 0, 2, 4, 6, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80. Three ranges: small 0 to 8 (icon gaps, small components, input padding, card line gaps, trigger to menu); medium 12 to 24 (larger component padding, card spacing, content gaps); large 32 to 80 (page spacing, layout alignment).
- **Grid:** main content area, 12 columns, gutters and margins from space tokens. Containers align to columns; small elements (buttons, icons) do not, they use space tokens. Nothing overflows into gutters or margins. Overlays sit outside the grid.
- **Breakpoints (px):** xxs 320 to 479, 2 columns, gutter 12, margin 16; xs 480 to 767, 6 columns, gutter 12, margin 16; s 768 to 1023, 6, 12, 16; m 1024 to 1439, 12, 16, 32; l 1440 to 1767, 12, 16, 32; xl 1768 and up, 12, 16, 32. Fixed-wide 1296 px, fixed-narrow 864 px (margins included).
- **Radius (px):** xsmall 2, small 4, medium 6 (buttons, inputs, nav), large 8 (cards, menus), xlarge 12 (modals, tables), xxlarge 16 (video), full 999, tile 25 percent. Focus ring: offset 2 px, corner radius = element radius + 2 px.
- **Border widths:** 1 px default, 2 px selected, 2 px focused.
- **Typography (rem / px / line px):** headings bold 2/32/36, 1.75/28/32, 1.5/24/28, 1.25/20/24, 1/16/20, 0.875/14/20, 0.75/12/16. Body: 1/16/24, 0.875/14/20, 0.75/12/16. Code 12/20. Metric 28/32, 24/28, 16/20. One h1, descending heading levels. Weights regular, medium, bold.
- **Icons:** 16 px default, 12 px small; tiles 20, 24, 32, 40, 48. Minimum target 24 by 24.
- **Whitespace / hierarchy:** proximity, similarity, hierarchy, and visual rhythm. Optical adjustments use scale units with judgement.

## 6. Ant Design: Layout

https://ant.design/docs/spec/layout
https://ant.design/components/grid

- **Base unit:** 8. Common scales are multiples of 8.
- **Grid:** 24 columns. Gutter 16 + 8n px: 8, 16, 24, 32, 40, 48. At 1440 board width the content area is 1168 px. Columns flex; gutter fixed.
- **Breakpoints (px):** xs under 576, sm 576, md 768, lg 992, xl 1200, xxl 1600, xxxl 1920.
- **Adaptation:** left-right layout (fixed nav, fluid work area) and top-bottom layout (minimum side margins, fluid centre).
- **Whitespace / hierarchy:** grid unit 8 gives visual order. Even numbers everywhere. Name gutter, column, start and end column. Inspiration, not limitation.
- **Typography:** not on these pages.

## Selection for this house

**Primary: Fluent 2. Secondary: Atlassian.**

1. **Users:** house sites serve phone-first readers (clients, coaching prospects) on marketing and editorial pages, with some tool-like screens. Fluent's breakpoints (320, 480, 640, 1024, 1366, 1920) surround the widths the house already tests (320, 390, 768, 1024, 1440), and its 44 px touch target matches the protocol.
2. **Stack:** Next.js, Vite, React, Tailwind and static HTML. Fluent's 4 px ramp is exactly Tailwind's default spacing scale, so `p-4` is 16 px and `gap-6` is 24 px with no remapping. Tokens stay in CSS custom properties.
3. **Density and responsiveness:** Fluent supplies the breakpoints, the spacing ramp, alignment rules, type ramp and the five responsive techniques. Atlassian fills the primitives Fluent's layout page leaves unstated: column, gutter and margin values per breakpoint; radius; border widths; focus ring; the three spacing ranges; icons; minimum target.

**Discarded:** Apple HIG (no numeric web layout values; platform-safe-area rules only), Material 3 (dp units, Android panes, no web grid), Carbon (8 px mini unit, 16-column grid at large, IBM Plex type), Ant Design (24-column grid, 8 px unit, enterprise density).

**Conflict resolution:** the primary wins. Fluent breakpoint boundaries replace Atlassian's 768, 1440 and 1768 boundaries. Atlassian column, gutter and margin values attach to the Fluent breakpoints. Atlassian's 8 px base is a subset of the 4 px base, so every Atlassian value remains a multiple of 4.
