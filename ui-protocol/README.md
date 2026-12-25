# ui-protocol

A house design protocol for any HTML, CSS or JSX page: read the design system first, build on fixed design tokens, then render the page in a real browser, screenshot it at every breakpoint, and fix what the eye and the measurements find.

Built from six official design systems, read on 2026-12-25: Apple Human Interface Guidelines (Layout), Material Design 3 (canonical layouts, breakpoints), Microsoft Fluent 2 (Layout, Typography), IBM Carbon (Spacing, 2x Grid), Atlassian Design System (Spacing, Grid, Radius, Border, Typography), Ant Design (Layout, Grid). Fluent 2 is the primary system and Atlassian the secondary; the others are discarded, and all extracted values and source URLs are in `references/design-systems.md`.

## Contents

| File | What it is |
| --- | --- |
| `SKILL.md` | The four-phase protocol: steal the visual DNA, build with component blocks, apply craft and ban AI slop, stress-test in a real browser. Start here. |
| `references/DESIGN.md` | The selected design system: spacing scale, grid and breakpoints, alignment, hierarchy, whitespace, forbidden practices, token map, the inspection loop. |
| `references/tokens.css` | The one unified token layer: spacing 4–160, radius, border, type scale, breakpoints, grid, component sizes, z-index. Copy it to a project root. |
| `references/design-systems.md` | Six-source extraction with exact numbers, URLs and the selection reasoning. |
| `tools/ui-design-init` | Copies `tokens.css` and `DESIGN.md` into a project root; `--check` reports drift. |
| `tools/ui-tokens-check` | Fails on a raw px/rem/em length in spacing, radius, font-size or dimensions where a token exists. |
| `tools/ui-visual-check` | Renders the page in headless Chromium at 1440, 1024, 768, 390 and 320, saves one screenshot per width, and reports overflow, clipped text, small text, small tap targets, input zoom, heading errors and off-scale spacing/radius. |
| `tools/ui-protocol-check` | The protocol's 25 measurable page rules (contrast, fonts, motion, copy, tokens). |

## Install

1. Copy this folder into your agent's skills directory, for example `~/.agents/skills/ui-protocol/` or `.claude/skills/ui-protocol/`.
2. Copy the four scripts in `tools/` to a bin directory on your PATH (for example `~/.agents/bin/`) and keep them executable.
3. In `SKILL.md`, the paths written as `~/.agents/skills/ui-protocol/...` and `~/.agents/bin/...` are the house install; point them at your own locations if they differ.

Requirements: Python 3 (standard library only) for `ui-design-init`, `ui-tokens-check` and `ui-protocol-check`. `ui-visual-check` needs Node and `playwright-core` plus a Chromium (it finds both from `UI_PLAYWRIGHT_CORE` / `UI_CHROME`, the project's `node_modules`, the npx cache and `~/.cache/ms-playwright`).

## Use

```bash
ui-design-init <project-dir>                       # add DESIGN.md + tokens.css to a project
ui-tokens-check src/                               # after a UI edit: raw-length check
ui-visual-check http://localhost:3000/ --out shots # screenshots + measured findings per width
ui-protocol-check dist/index.html                  # the 25 page rules on a built page
```

Every tool has `--help` and a `--selftest` proof (except `ui-visual-check`, which needs a browser).

## The loop every UI change follows

1. Read `SKILL.md`, `references/DESIGN.md` and `references/tokens.css` before the first line of markup or style.
2. Build with the house tokens only (spacing, radius, type, breakpoints, grid, sizes).
3. Run `ui-tokens-check`, then `ui-visual-check --out <dir>`, then `ui-protocol-check` on the built page.
4. Open the screenshots and judge alignment, whitespace, hierarchy and mobile adaptation against `DESIGN.md`.
5. Fix every finding and re-run until clean. Report what could not be verified (for example, no browser).
