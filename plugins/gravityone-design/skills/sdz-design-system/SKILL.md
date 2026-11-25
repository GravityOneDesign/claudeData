---
name: sdz-design-system
description: The SDZ (StrategyDotZero) design system - tokens, components, rules and a ready CSS file for prototypes. Use only after the person has confirmed the work is for SDZ and should follow the SDZ design system (the design-router skill asks), or when they name SDZ or the SDZ design system themselves. Covers prototypes, mockups, interactive pages, dashboards and app screens. Not for documents or presentations.
---

# SDZ design system

The SDZ Figma file is the source of truth: https://www.figma.com/design/GOoqbxrNv9TxD8dmxoZ7O5/Design-system-SDZ (file key `GOoqbxrNv9TxD8dmxoZ7O5`). This skill is the packaged, agent-readable copy of it, taken from the SDZ Control Tower prototype (the reference implementation) and checked against Figma on 25 Nov 2026.

## What's here

| File | Use it for |
|---|---|
| `assets/sdz.css` | The whole system as CSS: every token and every shared `.ds-*` component. Link it; don't copy parts of it. |
| `assets/starter.html` | A working page (header, tabs, KPI cards, section, toolbar, table, chips, CTA). Start every prototype from it. |
| `assets/filters.html` | Working filters: the side drawer filter (toggles, switches, chips, checkbox list, date and number ranges) and the popover multi-filter with its trigger. Copy the markup for any filter UI. |
| `assets/background-pattern.png`, `frontdoor-bg.webp`, `patterns/`, `sdz-logo-main-white.svg` | Images the CSS and shell use (shell background, hero banner, front-door card patterns, logo). |
| `references/registry.md` | Every allowed component, its Figma node, its class names and when to use it. Read before building a screen. |
| `references/tokens.md` | Exact token values and component specs (sizes, states, colours) from Figma. |
| `references/color-rules.md` | What each colour family is for (Figma "Color UI rules"). |
| `references/figma-changes.md` | What changed in Figma since the tokens were captured, and what isn't packaged yet. |

## How to build an SDZ prototype

1. Copy `assets/starter.html`, `assets/sdz.css` and the images next to your page (or link them by path). Keep the DM Sans font link and the Lucide icon script.
2. Read `references/registry.md` and pick components from it. Use the class names exactly as listed.
3. Write only page layout in your own CSS, with the layout tokens: `--page-gutter`, `--section-gap`, `--panel-padding`, `--tile-gap`. Never restyle a `.ds-*` class or a shared control (`.btn`, `.cta`, `.input`, `.search`, `.ds-table` and the rest of the locked list).
4. Colours, spacing, radius, shadows and type come from tokens only (`var(--...)`). No raw hex, no raw px for gaps, padding or margins, no new font sizes.
5. Before you hand back, check the page against the rules below.

## Rules that catch most mistakes

- **Font:** DM Sans only. Type scale: 10/12, 11/16, 12/16, 14/20, 16/24, 20/24 (page titles), 24/32 (big numbers). Weights 400, 500, 600.
- **Surfaces:** grey page canvas (`--global-bg-subtle`); each section is one white card with a 1px `--global-border-subtle` border, radius 12, padding 16, no shadow. Inside a white card, tiles are grey. Never a card inside a card inside a card.
- **Tabs:** primary tabs (`.ds-tabs`) first, then secondary tabs (`.ds-subtabs`, at the top inside the white frame they switch), then toggles (`.ds-toggle`). The first tab row on a page is always primary.
- **Buttons:** every primary action (Save, Create, Add, Done) is the Primary CTA `.cta` with a trailing `.cta__icon` (plus to add, check to save), at the right end of the toolbar. `.btn` is for Cancel, export, filters and menus.
- **Toolbar controls** are all 36px tall. Form inputs 44. Icon buttons 28. Icons 16 (20 in headers).
- **Filters:** a few filters from a toolbar = `.ds-filter-trigger` opening a `.ds-filter-popover`; many filters = a `.ds-filter-drawer` with one `.ds-filter-group` card each. Build them from `filters.html`; the registry's Filters table says which control fits which filter.
- **Status colours** (red, amber, green) are for status only: Off track, Alert, On track. Categories use the utility hues (blue, purple, violet, teal and so on). Plain labels are neutral unfilled chips.
- **Copy:** sentence case; sub-lines under titles are one short phrase with no full stop.
- **Accessibility:** native elements first (`button`, `details`, `table`), visible focus (`--focus-ring`), the right `aria-*` state.

## When something is missing

Don't invent a style. Follow the gap protocol in `references/registry.md`:

1. Search the Figma file for it (Figma MCP `search_design_system`, then the relevant page).
2. Reuse the nearest registered component or a modifier of it.
3. Otherwise derive it from SDZ tokens only, following the registry's base rules.
4. Tell the person: "Gap: <component> - built from <rule>". Gaps found in a prototype are reported back to the design owner; this package isn't edited from inside a prototype.

## Keeping this package current

`assets/sdz.css`, `references/registry.md` and `references/tokens.md` are generated from the SDZ Control Tower repo (`app/src/styles.scss`, `DESIGN_SYSTEM.md`, `DESIGN_TOKENS.md`). Update them there, then recompile and copy (see the repo README). Never edit them here by hand.
