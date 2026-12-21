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
| `assets/shell.css` | The page shell: 72px header, global rail with its collapse chevron, canvas and content area, as in the SDZ Control Tower. Link it after `sdz.css`. |
| `assets/starter.html` | A working screen inside the shell (header, rail, module tabs, page header, KPI cards, section, toolbar, table, chips, CTA). Start every prototype from it. |
| `assets/filters.html` | Working filters: the side drawer filter (toggles, switches, chips, checkbox list, date and number ranges) and the popover multi-filter with its trigger. Copy the markup for any filter UI. |
| `assets/background-pattern.png`, `frontdoor-bg.webp`, `patterns/`, `sdz-logo-main-white.svg` | Images the CSS and shell use (shell background, hero banner, front-door card patterns, logo). |
| `references/registry.md` | Every allowed component, its Figma node, its class names and when to use it. Read before building a screen. |
| `references/tokens.md` | Exact token values and component specs (sizes, states, colours) from Figma. |
| `references/color-rules.md` | What each colour family is for (Figma "Color UI rules"). |
| `references/figma-changes.md` | What changed in Figma since the tokens were captured, and what isn't packaged yet. |

## How to build an SDZ prototype

1. Copy `assets/starter.html`, `assets/sdz.css`, `assets/shell.css` and the images next to your page (or link them by path). Keep the DM Sans font link and the Lucide icon script.
2. Read `references/registry.md` and pick components from it. Use the class names exactly as listed.
3. Write only page layout in your own CSS, with the layout tokens: `--page-gutter`, `--section-gap`, `--panel-padding`, `--tile-gap`. Never restyle a `.ds-*` class or a shared control (`.btn`, `.cta`, `.input`, `.search`, `.ds-table` and the rest of the locked list).
4. Colours, spacing, radius, shadows and type come from tokens only (`var(--...)`). No raw hex, no raw px for gaps, padding or margins, no new font sizes.
5. Before you hand back, check the page against the rules below.

## Page level

Every SDZ screen sits in the same shell, so a prototype looks like the SDZ Control Tower before any component is placed. Build it from `starter.html`; change only what is inside `.page`.

- **Shell** (`.shell`): the Gradient shell over `background-pattern.png` (colour-burn) fills the window; only the canvas scrolls. No other page background, no white page edge.
- **Header** (`.topbar`, 72px, padding 16/24): on the shell background, no fill of its own. Left: the white SDZ logo (`sdz-logo-main-white.svg`, 32 high), a 1px white 50% divider, then where you are (module name, 14/20 Regular white). Right: search and tasks as 32px `.round-button`s, then the user (name 14/20 Medium, role 12/16 white 75%, 40px avatar on white 25%). Prototype-only controls (view-as, reset) also sit here, on the same white transparent layers.
- **Frame and canvas** (`.frame`, `.canvas`): 8px of shell on the left, right and bottom; the canvas is `--global-bg-subtle` with Corner xl (12) and holds the rail and the content.
- **Global rail** (`.sidenav`): inside the canvas on the left, Gradient dark blue. Collapsed by default: 52px, icons only (20px). Open: 240px with labels. Items (`.nav-item`) are 36px pills, 12/16 Medium, white 75%; hover white 10%; selected (`aria-current="page"`) gold 25% fill, white text and a 4×20 gold bar at the left edge (collapsed: Subtle 15% fill and a light bar). Groups are split by a white 15% divider and an 11/16 "Modules" label; Tour guide and Admin sit at the bottom.
- **Rail chevron** (`.sidenav__toggle`): a 24px white circle with a 16px primary-blue chevron, inside the rail at its top, never overlapping the canvas edge: right-aligned when the rail is open (chevron-left), centred above the icons when collapsed (chevron-right). Hover Primary bg subtle. It is the only open and close control.
- **A module's own menu** (a list of sections and their pages, when the module has one): drawn in the rail's style, not as a separate white panel: the same 36px pills, icons and gold selection for sections, and 32px 12/16 pills indented under their section for pages (selected: white 15% fill, white Medium text).
- **Module tabs** (`.module-head`, padding 16 16 0): the module's first tab row is primary `.ds-tabs` (pills with a 16px icon, selected white), its pages a secondary `.ds-subtabs` row. Inside a page, view switches are `.ds-toggle`.
- **Content** (`.outlet`; `.outlet--module` adds 16 on top; `.page-pad` adds `--page-gutter`, 16, at the sides and bottom: content sits 16 from the rail and from the canvas edge): the page starts with `.ds-page-head` (32px round back arrow, 20/24 SemiBold title, actions at the end), then sections (`.ds-section`) 16 apart. Lists and registers are a `.ds-table` inside a white section with its toolbar.
- **Breadcrumbs**, when a screen has them: one line above the page header, 12/16, links Primary text default, the current page Global text secondary.

## Rules that catch most mistakes

- **Font:** DM Sans only. Type scale: 10/12, 11/16, 12/16, 14/20, 16/24, 20/24 (page titles), 24/32 (big numbers). Weights 400, 500, 600.
- **Surfaces:** grey page canvas (`--global-bg-subtle`); each section is one white card with a 1px `--global-border-subtle` border, radius 12, padding 16, no shadow. Inside a white card, tiles are grey. Never a card inside a card inside a card.
- **Tabs:** primary tabs (`.ds-tabs`) first, then secondary tabs (`.ds-subtabs`, at the top inside the white frame they switch), then toggles (`.ds-toggle`). The first tab row on a page is always primary.
- **Buttons:** every primary action (Save, Create, Add, Done) is the Primary CTA `.cta` with a trailing `.cta__icon` (plus to add, check to save), at the right end of the toolbar. `.btn` is for Cancel, export, filters and menus.
- **One CTA per section; repeated actions alike:** the Primary CTA is only for the one main action of a page, section, form, drawer or dialog. Actions that repeat per row, card or tile in a list (Open, Read, Continue, View, Start…) are all the same secondary `.btn` with a trailing 16px `chevron-right`, even the one for the person's own item; never a CTA among them and never a mix of icons.
- **Button fill by surface:** a button's pill must never match the surface behind it. On white (cards, sections, drawers, dialogs, menus) the CTA pill is light blue (Primary bg subtle), `.btn` is grey and a filled icon button (`.icon-btn--filled`) is grey. On grey (the page canvas, grey tiles) all three are white. `shell.css` sets them per surface (`--cta-fill`, `--btn-fill`, `--icon-btn-fill`); add `.cta--white` or `.btn--white` yourself where a grey surface isn't one of the known ones.
- **Icon buttons are neutral:** secondary-grey icon on a grey or white fill, never a blue fill. Blue fills are only the CTA's icon disc and the primary text toggle (`.ds-toggle--primary`); previous / next and other navigation are `.icon-btn--filled`.
- **Toggles** (`.ds-toggle`, Figma 869:60725): pale track (Subtle 75%), the selected option a white pill with primary text and a blue icon, the others secondary grey; Medium in both states, no shadow. Never a solid blue selected segment for a view switch.
- **Toolbar controls** are all 36px tall. Form inputs 44. Icon buttons 28. Icons 16 (20 in headers).
- **Filters:** a few filters from a toolbar = `.ds-filter-trigger` opening a `.ds-filter-popover`; many filters = a `.ds-filter-drawer` with one `.ds-filter-group` card each. Build them from `filters.html`; the registry's Filters table says which control fits which filter.
- **Status colours** (red, amber, green) are for status only: Off track, Alert, On track. Categories use the utility hues (blue, purple, violet, teal and so on). Plain labels are neutral unfilled chips.
- **Copy:** sentence case; sub-lines under titles are one short phrase with no full stop.
- **Account menu:** every product's avatar opens the same profile menu (`.user-menu`, from `shell.css`): identity header, Switch role only for users with two or more roles, My profile, Log out last in red. Full spec, keyboard and RTL rules in `references/tokens.md` §4.2.
- **Accessibility:** native elements first (`button`, `details`, `table`), visible focus (`--focus-ring`), the right `aria-*` state.

## When something is missing

Don't invent a style. Follow the gap protocol in `references/registry.md`:

1. Search the Figma file for it (Figma MCP `search_design_system`, then the relevant page).
2. Reuse the nearest registered component or a modifier of it.
3. Otherwise derive it from SDZ tokens only, following the registry's base rules.
4. Tell the person: "Gap: <component> - built from <rule>". Gaps found in a prototype are reported back to the design owner; this package isn't edited from inside a prototype.

## Keeping this package current

`assets/sdz.css`, `assets/shell.css`, `references/registry.md` and `references/tokens.md` are generated from the SDZ Control Tower repo (`app/src/styles.scss`, `app/src/app/layout/shell.scss`, `DESIGN_SYSTEM.md`, `DESIGN_TOKENS.md`). Update them there, then recompile and copy (see the repo README). Never edit them here by hand.
