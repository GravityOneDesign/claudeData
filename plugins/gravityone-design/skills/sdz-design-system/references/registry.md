> Copied from the SDZ Control Tower repo (`DESIGN_SYSTEM.md`) on 2026-12-16. File paths and component names below (for example `app/src/styles.scss`, `app-pmo-drawer`) refer to that Angular app, the reference implementation. In a plain HTML prototype, use the same class names with `assets/sdz.css`. Do not edit here; see the repo README.

# SDZ design system registry

The one list of every UI component the app may use. Figma (SDZ Design System, file `GOoqbxrNv9TxD8dmxoZ7O5`) is the source; this registry maps each Figma component to the code that implements it, and records a **base rule** for everything the file does not cover yet. Detailed token values and specs stay in [DESIGN_TOKENS.md](DESIGN_TOKENS.md); this file says *what to use, where it lives and when to use it*.

`tools/ds-check` reads this file: a `.ds-*` class used in markup must be listed here (backticked), and the shared classes listed in the **Locked classes** section must not be redefined in page styles. Run it before every commit (see [Check](#check)).

## Statuses

| Status | Meaning |
|---|---|
| **SDZ** | Built from a Figma component (node id given). Follow the file. |
| **Gap: base rule** | Not in the Figma file. A base rule below defines it from SDZ tokens; every screen uses it. Flagged for the design owner to add to Figma or replace. |
| **Gap: open** | Needed, no rule agreed yet. Do not build a new variant: use the nearest registered component, then ask. |
| **Adapted** | From Figma, changed on a user decision (date and reason given). |
| **Migrating** | Standard agreed; some screens still use an old local variant (listed). New work uses the standard only. |

## Gap protocol (mandatory)

When a screen needs something this registry does not list:

1. **Search Figma first** (`search_design_system` on the file, then the relevant page). If it exists, register it as **SDZ** with its node id and build it.
2. **Check the registry** for a registered component that already does the job (a variant or modifier is better than a new component).
3. **If neither, derive a base rule from SDZ only** (section *Base rules for gaps*): nearest SDZ component's anatomy, the token scales, the type scale, colour roles and states. No raw hex, no raw px for layout, no new radius, shadow or font size.
4. **Register it here** as **Gap: base rule** (date, user decision if any, the rule, the class or component), add it to DESIGN_TOKENS.md §7, and build it as a shared class in `styles.scss` or a shared component in `app/src/app/shared/` - never inside one page.
5. **Flag it to the user** in the reply ("Gap: <component> - built from <rule>").

## Base rules for gaps

Every gap component follows these unless its entry says otherwise:

- **Tokens only**: colours from the `--global-*`, `--primary-*`, `--secondary-*`, status (`--success|warning|error-*`) and `--utility-*` roles; spacing from `--spacing-*` and the layout tokens (`--page-gutter`, `--section-gap`, `--panel-padding`, `--tile-gap`); radius from `--corner-*`; shadows from `--shadow-*`; motion from `--motion-*`.
- **Type scale only**: 10/12, 11/16, 12/16, 14/20, 16/24, 20/24 (page titles), 24/32 (big numbers). Weights 400 / 500 / 600.
- **Sizes**: every control in a toolbar or header row is 36 (search, toggle, filter select, buttons, CTA, filled icon button, filter chip; user 17 Nov 2026); compact 24-32 only inside table rows and dense lists; form inputs 44; icon buttons 28; icons 16 (20 in headers, 24 in empty states).
- **Shape**: pills (`--corner-full`) for interactive controls and chips; `--corner-xl` (12) for cards and sections; `--corner-lg` (10) for tiles inside a section; `--corner-md` (8) for small inner items.
- **Surfaces**: on the grey page canvas, one white card with a 1px `--global-border-subtle` border and no shadow (user, 17 Nov 2026). Inside a white card, grey (`--global-surface-subtle`) tiles. Never a white card inside a grey card inside a white card.
- **Fill by surface** (user, 2 and 16 Dec 2026): a control's fill never matches the surface behind it. On white (cards, sections, drawers, dialogs, menus): CTA pill `--primary-bg-subtle`, `.btn` grey, icon buttons `.icon-btn--filled` (`--global-surface-subtle`, `--global-text-secondary` icon). On grey (the page canvas, grey tiles): CTA pill, `.btn` and filled icon buttons white. Blue fills are only the CTA's icon disc (`--primary-bg-bold`) and the primary text toggle; never a blue icon button for navigation such as previous and next.
- **States**: hover `--inverse-5`; selected = the nearest SDZ selected state (raised fill `--global-surface-raised` + 4×20 `--primary-border-strong` bar for nav, white pill for toggles, primary fill for chips); focus `--focus-ring`; disabled `--global-bg-disabled`.
- **Text**: sentence case except module names and proper nouns; bylines follow the UX writing rule (one short phrase, no full stop).
- **Accessibility**: native elements first (`<button>`, `<details>`, `<table>`), visible focus, `aria-current` / `aria-selected` / `aria-expanded` as the pattern needs.

## Registry

### Foundations

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Colour, type, spacing, radius, effect tokens | SDZ | Colors, Typography, Spacing & Radius, Effects | `:root` in `app/src/styles.scss` (DESIGN_TOKENS §1-2) | Never a raw hex or px value in page styles |
| Layout tokens | Gap: base rule | Grid layouts | `--page-gutter` 16, `--section-gap` 16, `--panel-padding` 16, `--tile-gap` 12 | Page layout gaps use these only |
| Icons | SDZ | Icons | `app-icon` (`shared/icon.ts`, Lucide set) | Only registered names; 16 default |
| Chart colours | SDZ | Charts & graphs, Visual Direction | `pages/pmo/charts.ts` `SERIES`, `RAG`, `RAMP` | Status colours only for status |

### Shell and navigation

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Header and global rail | SDZ | Header & Footers, Sidebar Navigation 506:85577 | `layout/shell.*` | One shell for every module |
| Profile menu and role switcher | Gap: base rule | Header & Footers (user block 1044:63785 only; no menu in the file, searched 21 Dec 2026) | `.profile-chip` (header trigger: name, role, `.avatar`), `.user-menu` (role=menu), `.user-menu-header`, `.user-menu-avatar`, `.user-menu-copy`, `.user-menu-divider`, `.switch-role-section` (role=group), `.switch-role-label`, `.switch-role-item` (role=menuitemradio), `.switch-role-dot`, `.switch-role-name`, `.switch-role-spinner`, `.switch-role-error`, `.user-menu-item` (role=menuitem), `.user-menu-item.logout`; Control Tower `layout/shell.*`, packaged as `assets/shell.css`. The SPMO product (`app-pm-console-top-bar`) uses the same class names | The one account menu in every SDZ product (user, 21 Dec 2026): opened from the avatar at the header's inline end. Order: identity header, Switch role (only when the user holds two or more roles), My profile, Log out. Spec, states, keyboard and RTL in DESIGN_TOKENS §4.2. Migrating: Control Tower shell (physical `right: 0`, 13px and 11px text, no arrow keys), SPMO top bar (raw hex fallbacks, upper-case label, dimmed active role, no Escape) |
| Primary tabs | SDZ | Tabs 869:60488 | `.ds-tabs` / `.ds-tab` | The first tab row on any page |
| Secondary tabs | SDZ | Tabs 869:60565 | `.ds-subtabs` / `.ds-subtab` | Sections of the current primary tab. **Placement:** at the top, inside the white frame they switch (the page body frame `.ds-body`, a `.ds-section`, a panel or card, or a drawer), never on the grey canvas (user, 17 Nov 2026). Checked by DS7 |
| Page body frame | Gap: base rule | - | `.ds-body` (older name `.ds-tabframe`, same rule): every page's body sits in ONE white frame (1px `--global-border-subtle`, `--corner-xl`, `--panel-padding`) below the page title, the primary tab row and any hero banner (`.ds-hero`), which stay on the grey canvas; secondary tabs at its top. Cards inside keep their own border (frame, then bordered cards, as in Tasama); a lone card that is the frame's only content (directly or through up to two wrappers) goes flat, so there is no box in a box. A `.ds-snav` inside is grey with a white selected row (the reverse of `.ds-snav--white` on the canvas; drop that modifier inside the frame). Never a frame in a frame: embedded components rendered in another page's body add none. Fill pages give it `flex: 1; min-height: 0` (user, 15 Dec 2026; replaces the 17 Nov "flat cards" tab frame). |
| Toggle tabs | SDZ | Toggle tab group 869:60725 (tab 869:60648) | `.ds-toggle`, `.ds-toggle__count` (Gap: base rule, 11/16 tertiary count after the label) | Views or choices inside a page; never the first row. Every view switch uses it (S&HS `.pills.views`, insights `.tabs`, games `.switch`, `.segmented` and chip-tabs migrated 17 Nov 2026) |
| Scrolling tab row | Gap: base rule | - | `.ds-tabs--scroll` on `.ds-tabs` or `.ds-subtabs`: one line, scrolls sideways, no scrollbar | Rows that must not wrap (workspace areas, PMO Framework Settings, room registers) |
| Side nav (flat and nested) | SDZ | Sidebar Navigation 521:86786 | `.ds-snav`, `.ds-snav__link` (flat), `.ds-snav__group` / `__parent` / `__item` (nested), `.ds-snav__count`, `.ds-snav__label`, `.ds-snav__none` | Every left menu or category list (all modules migrated 17 Nov 2026). Grey frame inside a white card; `.ds-snav--white` on the grey canvas. Counts, scores, RAG and % go in `.ds-snav__count` |
| Side nav sub-line and group label | Gap: base rule | - | `.ds-snav__sub` (second line inside `.ds-snav__label`, 11/16 tertiary), `.ds-snav__heading` (group label in a flat menu, 11/16 Medium tertiary, sentence case) | Use instead of local group labels |
| Side nav on the canvas | Adapted | 521:86786 | `.ds-snav--white` | White frame + border; closed parents grey pills; selected child grey (user, 17 Nov 2026) |
| Page header | Gap: base rule | - | `.ds-page-head`, `.ds-page-head__back` (32px circle, 20px arrow, hover `--inverse-5`, `--focus-ring`), `.ds-page-head__title` (h1 20/24 SemiBold), `.ds-page-head__copy` + `.ds-page-head__meta` (optional 12/16 line under the title), `.ds-page-head__end` (actions right); `app-page-header` renders the same classes | Every module page header (converted 17 Nov 2026: PMO, Planning & Performance, Operating Model, Governance & Risks, S&HS via `app-page-header`). Back label: "Back to <page>" (`core/back-label.ts` for `from` targets) |
| Control Tower greeting header | Adapted | - | `control-tower.scss` `.page-head` (24/36 greeting + 12/16 byline, view toggle and tour button) | Documented exception: Control Tower Home only |
| In-page back link | Gap: base rule | - | `.ds-back-link` (12/16 Medium primary text, 16px leading arrow) | Back to a list inside the same page. "Back to X" in empty or not-found states is a `.btn` |
| Collapsible section | Gap: base rule | none (search 16 Nov 2026) | `.ds-collapse`, `.ds-collapse__chev`, `.ds-collapse__body` | `<details>`; one open at a time per set (`name`) |

### Containers

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Section | SDZ | Cards & widgets | `.ds-section`, `.ds-section__head`, `.ds-section__title` (16/24 + 16px gold icon), `.ds-section__sub` | The one container on the canvas: white, 1px `--global-border-subtle`, radius 12, padding 16, no shadow. PMO `.panel` / `__head` / `__title` / `__sub` render exactly as it (pmo.scss); S&HS `.card`, `.panel`, `.sd-card` and Control Tower `.card` use its tokens, titles 16/24 primary text (phase 3, 17 Nov 2026) |
| Sub-section | SDZ | Cards & widgets | `.ds-subsection` | Grey group inside a section; also replaces PMO's retired grey `.section` and a `.ds-widget` that sat inside a section (investment pages). Never a white card inside it inside a white section |
| Info tiles | SDZ | Cards & widgets | `.ds-info-tiles` / `.ds-info-tile`; `.ds-info-tiles--canvas` (Gap: base rule) makes each tile a white bordered card straight on the grey canvas | Key facts and summary counts; not headline KPIs. Never wrap them in a headless `.ds-section` |
| Widget (chart card) | Adapted | 362:50171 | `.ds-widget`, `.ds-widget__head`, `.ds-widget__title`, `.ds-widget__body`, `.ds-cta-pill` | One white card, chart inside (user, 17 Nov 2026) |
| Summary tabs, joined | Gap: base rule | - | `.ds-sumtabs` > `.ds-sumtabs__list` (role=tablist) of two `.ds-sumtab` (`--warm` = `--secondary-bg-subtle`, `--cool` = `--global-surface-raised`; `__copy`, `__title`, `__sub`, `__big`) and one `.ds-sumtabs__panel` (`--warm`/`--cool`, the selected tab's colour). The selected tab joins the panel: square bottom corners, a curved inner corner, no gap; the other tab floats on its own colour; `.ds-sumtabs--second` when the second tab is selected. Pattern from Tasama's Manage My Work (user, 15 Dec 2026), drawn in SDZ tokens | Manage My Work (Control Tower, PMO, Planning & Performance); two summary tabs that switch the content below |
| KPI card | Gap: base rule | §4.4 KPI card (screens) | `.ds-kpis` (row: 4, 2 at ≤1100, 1 at ≤600; cards 16 apart, tiles 12), `.ds-kpi`, `.ds-kpi--tile`, `.ds-kpi__head`, `.ds-kpi__title` (14/20 Medium primary), `.ds-kpi__icon`, `.ds-kpi__value` (24/32 SemiBold), `.ds-kpi__suffix` (14 Medium tertiary), `.ds-kpi__caption` (12/16 tertiary), `.ds-kpi__delta` (11/16 Medium; `.good` / `.bad` / `.warn`), `.on` = selected filter; `app-kpi-tile` (`[tile]` for the grey variant) renders it | White + border on the canvas (no shadow), grey tile inside a section. Done: `app-kpi-tile`, Control Tower KPIs, PMO KPI status cards, portfolio budget tiles, room budget tiles. Migrating: `.sum` (Manage my work), S&HS respond / games `.big`, `.m-value` |
| Front-door card | Adapted | 887:26612 | `.ds-frontdoor` and parts | Fixed 190px (user, 17 Nov 2026) |
| Front-door grid | Gap: base rule | - | `.ds-frontdoors`: always 5 columns, 3 at ≤1200, 1 at ≤700, gap `--tile-gap`; clamps the description to 2 lines | Same card width in every module (user, 17 Nov 2026). Used on every landing page |
| Quick links | SDZ | 896:27853 | `.ds-quicklinks__grid`, `.ds-quickcard`, `.ds-quickcard__title`, `.ds-quickcard__desc`, `.ds-quickcard__arrow` | Grey cards straight inside a `.ds-section` (no grey panel between; the old `.ds-quicklinks` panel was deleted) |
| Hero banner | SDZ | Article 362:50350 | `.ds-hero`, `.ds-glass` | Overview landing pages only |
| Landing layout with rail | Gap: base rule | - | `.ds-landing` (`1fr 328px`, gap `--section-gap`, one column at ≤1100), `.ds-landing__main`, `.ds-landing__rail` (sticky) | All module landing pages: PMO My workspace, Planning & Performance, Operating Model and Governance & Risks overviews, S&HS My Workspace. Control Tower Home keeps its own full-height rail (`.rail.ds-section`) |
| DotZ briefing rail | Adapted | AI elements 286:35292 | `.ds-brief` (AI-gradient group, one per feed) with `.ds-brief__head`, `.ds-brief__rows`, `.ds-brief__row`, `.ds-brief__icon`, `.ds-brief__none`, `.ds-brief__item`, `.ds-brief__pager`; inside an `aside` `.ds-section` titled "DotZ briefing" with the newspaper icon | Named "DotZ briefing" everywhere; PMO and S&HS "Daily Digest" renamed (user, 17 Nov 2026); the section title icon uses `--digest-icon` (purple) like the group icons, not the usual gold (user, 15 Dec 2026) |

### Data display

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Table | Gap: base rule | Tables page empty; 340:2222 screens | `.ds-table` (+ `th .sort`, `tr.clickable`, `tr.sel` / `tr.on`, `.num`, `.center`, `.end`, `td.empty`) | Header "Actions" for the actions column. Column widths or wrapping for one table: a local rule marked `ds-ok`. Migrating: `table.t` (PMO), `.rg-table` (PMO portfolio register); kept on purpose: `.cmp` (assess comparison grid), `.rp-table` / `.ab-table` (printed report and brief documents), heatmap |
| Pagination | Gap: base rule | Pagination page | `app-pager` / `app-pmo-pager` (`shared/pager.ts`) | 10 rows, right-aligned ("1–10 of n", "‹ Page 1 of 3 ›"); a page size input for registers that keep 25 |
| Chip / status badge | SDZ | Chips & Filters 14:9 | `.ds-chip` + one colour modifier, `--sm`, `--unfilled` | Static labels and status. Plain labels (tags, classifications, theme and org names) stay white: `ds-chip--neutral ds-chip--unfilled` (user, 17 Nov 2026). Red / amber / green only for status and threat / opportunity (Opportunity, You, External, Published green; Threat red; draft, warning, minority amber); categories on non-status hues (agency, sub-category, type, scheduled blue; strategy, capability purple, violet where both show; role violet; objective `--green --unfilled`; internal / grey neutral). Migrating: PMO `.gr-badge`; kept: games portfolio hero `.hchip` (glass on the hero image), printed report and brief tags |
| Interactive chip | Gap: base rule | Chips & Filters | `.ichip` (`.on`, `.selected`, `[aria-pressed]`; a radio or checkbox label shows its input's state), `.ichips` | Pressable choice and filter chips (the S&HS pills, filter chips, suggestion and tag chips) |
| Removable chip | Gap: base rule | Chips & Filters | `.ichip.ichip--remove` with a trailing `.ichip__x` button (20px round, hover inverse-5), or a whole-button chip with a trailing x icon | Active filters and linked items that can be removed (17 Nov 2026) |
| Filter chip | SDZ | Chips & Filters | `.filter` (32px select pill) | Filters above tables |
| Charts | SDZ | Charts & graphs | `pages/pmo/charts.ts` components | Axis titles centred, labels under the baseline, hover tooltip |
| Tooltip | Gap: base rule | Tooltips page empty | Dark fill `--global-text-primary`, white 11/16, radius 8, padding 6/8 | Chart tooltips (charts.ts) |
| Empty state | Gap: base rule | Empty states | `.empty`, `.empty__title`, `.empty__text`, `.empty--inline` (one-line note), `td.empty` (table cell) | Block state with icon, title and one line; one-line notes take `--inline`. Migrating: `.rail-empty` (approvals), `.empty-line` (Future Spotlight) |
| Progress bar | Gap: base rule | Progress Indicators page empty | `.progress` (pmo-ui) | Thin bar, primary fill |

### Actions and inputs

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Primary CTA | SDZ | Buttons 13:5 | `.cta` + `.cta__icon` | Save, Update, Done, Create, Add: check or plus icon; right end of the toolbar |
| Secondary button | SDZ | Buttons 13:5 | `.btn` (`--sm`, `--white` on grey only, `--danger`) | Cancel, export, filters, menus, destructive confirms |
| Icon button | SDZ | Buttons | `.icon-btn` (28px), `--filled`, `--sm` (24px, inside fields), `.on` / `[aria-expanded=true]` (pressed or open) | Toolbar and row actions |
| Input / textarea / select | SDZ | Input fields 14:7, Dropdowns 14:8 | `.field`, `.field__label`, `.field__hint`, `.field__error`, `.input`, `.input--sm`, `app-select` | Required = `<b>*</b>` + `aria-required` |
| Read-only form | SDZ token rule (DESIGN_TOKENS Input, Read-only) | Input fields | `.ds-readonly` on the `<fieldset disabled>`, a wrapper, or the component host bound to its edit flag (`host: { '[class.ds-readonly]': '!editable()' }`) | A record opened to view: white fill, subtle border, secondary text, no chevron or resize grip, so it never looks disabled. Pair with a "View only" chip and an Edit button in the page head (user, 15 Dec 2026) |
| Search | SDZ | Input fields | `.search` (36px) | Left of the toolbar end |
| Toolbar | Gap: base rule | - | `.toolbar`, `__start`, `__end`, `__label` | Filters left, actions right, CTA last; every control in the row 36px tall (user, 17 Nov 2026) |
| Register tools | Gap: base rule (PMO register pattern) | - | `.ds-regtools`, `app-search-toggle` (shared/search-toggle.ts), `TableSort` (shared/table-sort.ts) with `th .sort` | Every register in every module: title left; right of it 28px icon buttons in the order search (opens into `.search`), group (layers, menu), filter (list-filter, `.on` when a filter is set), export (download), columns, then the CTA last. Every column but Actions sorts (arrow-up-down 12px, light; primary when sorted) (user, 15 Dec 2026) |
| Status tags | Gap: base rule (Tasama plan header) | - | `.ds-statustags`, `__version` | Under a record title: "Label:" + `.ds-chip` for each status (Type, Cycle, Plan state), a Version ▾ button opening the version menu, then people as "Owner: <b>". Replaces the plain details line on Planning & Performance plan pages (user, 15 Dec 2026) |
| Menu / popover | Gap: base rule | Dropdowns | `.menu`, `.menu__panel` | Row "More" menus |
| Radio | SDZ | 642:10482 | `.ds-radio-group`, `.ds-radio` | Single choices |
| Checkbox / toggle switch | SDZ | Check boxes / radio / toggles | `.check`, `.switch` | - |

### Overlays and feedback

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Side drawer | Gap: base rule | Side drawers page empty | `app-pmo-drawer` (sizes md 560, wide 720, xl 960; slots `[drawer-actions]`, `[drawer-meta]`, `[drawer-footer]` / `[drawer-foot]`), `--drawer-*` tokens; `GrDrawer` and `RoomDrawer` are thin wrappers; S&HS `app-form-drawer` and `drawer-host` on the same tokens and the shared CTA | Record detail and multi-field forms |
| Modal / popup | Gap: base rule | Modals / popups | `app-bp-modal` / `app-pp-modal` (`shared/modal.ts`; sm 400, md 560, lg 720 or `wide`; `[modal-footer]`) | Add/edit one record, notes, confirmations |
| Confirm dialog | Gap: base rule | - | `BpConfirm` | Destructive confirmations |
| Alert / banner | SDZ | 589:3255 | `.ds-banner` (`--info`, `--warning`, `--error`, `--gold`; `__copy`, `__title`, `__meta`); Colored style: the initiative approval bar | State, then next step. Migrating: local banners (initiative `.approval`) |
| Toast | SDZ | 636:9691 | `ToastService` | Short confirmations |

### Filters

From the Figma page Filter Components (`1325:61311`, added to the file in Nov 2026). Shared classes in `styles.scss` (Filters block); specs in DESIGN_TOKENS §4.13. Not used by app screens yet: existing filter UIs keep `.filter`, `.ichip` and the drawers until they are moved over.

| Component | Status | Figma | Implementation | Rule |
|---|---|---|---|---|
| Filter trigger | SDZ | 1376:66724 | `.ds-filter-trigger` (`.on` or `aria-expanded="true"` when open or applied) with a `.ds-count-badge` | The button that opens a popover filter or a filter drawer |
| Count badge | SDZ | 487:85347 | `.ds-count-badge` | Counts in filter triggers, options, sections and toggle tabs |
| Clear action | SDZ | Other CTA 373:49631 | `.ds-clear` | "Clear" on a filter group, "Clear all" in a drawer or popover header; shown only when something is applied |
| Side drawer filter | SDZ | 1325:61332, header 1352:63216, footer 1352:63284 | `.ds-filter-drawer`, `__head`, `__title`, `__icon`, `__body`, `__foot`, `__actions` | Many filters at once (registers, workspaces). Header: list-filter icon tile, "Filters", a `ds-chip--blue ds-chip--sm` "N applied" chip, `.ds-clear` "Clear all", close `.icon-btn--filled`. Footer: Reset (`.btn--ghost` with rotate-ccw), Cancel (`.btn`), "Show N results" (`.cta` with save icon) |
| Filter group | SDZ | Demo frames 1354:63345 to 1375:65311 | `<details class="ds-filter-group">` with a `summary` (`__title`, optional `.ds-clear`, `__chev`) and `__body` | One white card per filter inside the drawer body; several may be open |
| Option row and checkbox | SDZ | 1359:64196, Checkbox base 642:10541 | `.ds-filter-options`, `label.ds-filter-option` with `input.ds-check`, `.ds-filter-option__label`, `.ds-count-badge` | Checkbox select and owner select (avatar or status chip after the checkbox) |
| Switch | SDZ | Toggle 475:20620 | `label.ds-switch-row` with a `span` and `input.ds-switch` | Boolean filters ("My items only", "Include archived") |
| Text toggle (primary) | SDZ | 1354:63345 | `.ds-toggle.ds-toggle--primary` | Yes / No style filters: selected segment blue with white text |
| Chips multi selection, date presets | SDZ | 1356:63601, 1356:63673 | `.ichips` / `.ichip` (+ `.ds-count-badge` inside) | Few options picked by tapping |
| Dropdown multiselect | SDZ | 1355:63443 | `app-select` or `.input` with the picks below as `.ichip.ichip--remove` | Many options; picks shown as removable chips |
| Range slider | SDZ | 1358:63964 | `.ds-range` holding two `input[type=range]`; script sets `--from` / `--to` | Number ranges, with `.ds-range-fields` under it |
| From / to fields | SDZ | 1356:63697, 1358:63971 | `.ds-range-fields` (two labels), `.input` for dates, `.ds-input-group` + `__prefix` for a unit | Date and number ranges |
| Popover multi-filter | SDZ | 1376:66314 | `.ds-filter-popover`, `__head`, `__body`, `__nav`, `__section`, `__main`, `__list`, `__foot` | A few filters from a toolbar: `.ds-toggle` tabs in the head, sections left, search and options right, "N of M selected" + `.ds-clear` in the foot |

## Locked classes

Shared classes that page styles must not redefine (use them, or add a modifier here). `tools/ds-check` flags a page stylesheet or component `styles` that starts a rule with one of these. A deliberate local adjustment needs a `/* ds-ok: <reason> */` comment on the line before it.

`.ds-filter-drawer` `.ds-filter-group` `.ds-filter-option` `.ds-filter-popover` `.ds-filter-trigger` `.ds-check` `.ds-switch` `.ds-range` `.ds-tabs` `.ds-tab` `.ds-subtabs` `.ds-subtab` `.ds-toggle` `.ds-snav` `.ds-snav__link` `.ds-snav__item` `.ds-snav__parent` `.ds-page-head` `.ds-page-head__back` `.ds-page-head__title` `.ds-collapse` `.ds-section` `.ds-section__title` `.ds-section__sub` `.ds-subsection` `.ds-widget` `.ds-frontdoor` `.ds-frontdoors` `.ds-landing` `.ds-brief` `.ds-kpi` `.ds-kpis` `.ds-quickcard` `.ds-chip` `.ds-table` `.ds-hero` `.ds-info-tile` `.btn` `.cta` `.cta__icon` `.icon-btn` `.input` `.field` `.field__label` `.search` `.empty` `.empty__title` `.side-nav` `.side-nav__item`

## Check

`node tools/ds-check/check.mjs` scans `app/src/app` and reports:

| Rule | Flags |
|---|---|
| DS1 locked class | A page or component stylesheet redefining a locked class |
| DS2 raw colour | A hex colour in page styles (tokens only) |
| DS3 raw spacing | A raw px value in `gap`, `padding` or `margin` of page styles |
| DS4 unregistered class | A `.ds-*` class in markup that this registry does not list |
| DS5 custom tabs | `role="tablist"` on an element without `ds-tabs`, `ds-subtabs` or `ds-toggle` |
| DS6 unknown icon | `app-icon name="…"` with a name `shared/icon.ts` does not register |
| DS7 tabs outside a frame | `.ds-subtabs` with no white frame (`.ds-body`/`.ds-tabframe`, `.ds-section`, `.ds-subsection`, a panel or card, a drawer or modal) around it in its template. A component always shown inside its parent's frame marks the row `ds-ok` with the reason |

Existing violations are recorded in `tools/ds-check/baseline.json`; the check fails only when a file gets **more** violations than its baseline (`--strict`), so the platform can only get more consistent. After fixing a file, run `--update-baseline` to lock the improvement in. A Claude Code hook runs `--strict` before every `git commit`.

## Change log

| Date | Change |
|---|---|
| 2026-11-25 | Filters: the new Figma page Filter Components (1325:61311) registered and built as shared classes (`.ds-filter-trigger`, `.ds-count-badge`, `.ds-clear`, `.ds-filter-drawer`, `.ds-filter-group`, `.ds-filter-option`, `.ds-check`, `.ds-switch`, `.ds-toggle--primary`, `.ds-range`, `.ds-range-fields`, `.ds-input-group`, `.ds-filter-popover`) and the `--shadow-side-drawer` token. App screens not moved over yet. Packaged for prototypes in the claudeData repo (user). |
| 2026-11-17 | Scrolling secondary tab rows (`.ds-subtabs.ds-tabs--scroll`) draw their baseline inside the row, so the selected gold underline is no longer clipped by the row's overflow (user). |
| 2026-11-17 | Secondary tabs placement rule: they sit at the top inside the white frame they switch, never on the grey canvas (user). New `.ds-tabframe` (Gap: base rule) and ds-check rule DS7. Moved inside a frame: Governance & Risks registers, Planning & Performance workspace, PMO Performance Tracker, Resource and Change impact views, program plan pages, KPI Configuration, trend brief. The sweep missed it because the registry named the component but not where it sits, and ds-check only checked class names. |
| 2026-11-17 | Toolbar and header-row controls all 36px (filter select, app-select, buttons, CTA, filled icon buttons, filter chips) to line up with search and toggles (user). |
| 2026-11-17 | Registry created from the platform UI audit (navigation, containers, data UI); gap protocol, base rules and ds-check introduced (user). |
| 2026-11-17 | Phase 2 (navigation): every left menu on `.ds-snav` (new `.ds-snav__sub`, `.ds-snav__heading`); custom tab and switch rows on `.ds-toggle` (new `.ds-toggle__count`) or `.ds-subtabs`; `.ds-tabs--scroll` replaces local `.one-line`; shared page header `.ds-page-head` (and `app-page-header`) at 20/24 with a 32px back button; `.ds-back-link`; Control Tower greeting header and summary tab cards registered. |
| 2026-11-17 | Phase 3 (containers): new `.ds-frontdoors`, `.ds-landing`, `.ds-brief`, `.ds-kpis` / `.ds-kpi`, `.ds-info-tiles--canvas`, `.ds-quickcard__arrow`; every landing page on them; "Daily Digest" renamed "DotZ briefing"; quick cards grey inside the section; `.ds-quicklinks` panel, global `.section-title` deleted, `.krow__card` rebuilt on section tokens; PMO `.panel` = `.ds-section`, pmo-ui grey `.section` retired for `.ds-subsection`; Control Tower cards, page head and rail bordered with no shadow, outlet sets its top spacing; S&HS cards, panels and titles on section tokens; box-in-box fixes (investment widgets, Planning action center and report rows, headless info-tile sections). |
| 2026-11-17 | Data UI (UI audit phases 1 and 4): shared controls (`.btn`, `.cta`, `.icon-btn`, `.field`, `.input`, `.search`, `.filter`, `.ichip`, `.toolbar`, `.menu`, `.empty`) moved from PMO into styles.scss and made global (the `.ds-scope` wrapper is removed); one pager (`shared/pager.ts`) and one modal (`shared/modal.ts`); PmoDrawer gains sizes and slots, GrDrawer and RoomDrawer wrap it; Strategy & Horizon Scanning tables (`.pm-table`, `.dt-table` and one-offs) on `.ds-table`, its CTAs, ghost buttons, icon buttons, fields, inputs, searches, empty states, pagers, form drawer and drawer-host CTA on the shared classes; PMO governance `.gr-btn` / `.gr-input` / `.gr-field` set and GrToolbar icon buttons retired; Planning note modal on the shared modal; back buttons on `.ds-page-head__back`; respond big numbers on `.ds-kpi` parts. |
| 2026-11-17 | Chips (UI audit phase 4, item 7): Strategy & Horizon Scanning static chips, pills and tags on `.ds-chip` (plain labels white: neutral unfilled, user decision), clickable pills and filter chips on `.ichip`, removable chips on the new `.ichip--remove` / `.ichip__x` (Gap: base rule); about 25 local chip, pill, tag and badge definitions deleted. |
| 2026-12-15 | Page body frame `.ds-body` (user): every page's body in one white frame under the title and primary tabs; cards inside keep their border; side menus inside are grey with a white selected row. `.ds-tabframe` kept as the older name, no longer flattens cards. Rolled out to every module. |
| 2026-12-15 | Summary tabs, joined (`.ds-sumtabs`) replace the local `.sumtabs`/`.sum` cards on Manage My Work (user): selected tab joined to its panel, warm and cool tints from SDZ tokens. |
| 2026-12-15 | DotZ briefing: the rail's section title icon is purple (`--digest-icon`), matching the AI group icons, instead of the section gold (user). |
| 2026-12-15 | Card text never overflows (user): `.ds-frontdoor__title` and `.ds-quickcard__title` stop at two lines with an ellipsis, `.ds-quickcard__desc` at two lines and keeps clear of its arrow; front-door gap 8px so the arrow stays inside the 190px card. |
| 2026-12-15 | Register tools shared (user: same tool icons and tables in PMO and Planning & Performance): `.ds-regtools`, `app-search-toggle`, `TableSort`; `.icon-btn.on` and `--sm` moved from PMO into styles.scss; sort arrows light, primary when sorted. PMO register table uses them. |
| 2026-12-15 | Read-only forms (user: the KPI page in view mode looked disabled): `.ds-readonly` added; KPI page view mode shows a View only chip and Edit. Rolled out (user) to every form that locks: trend analysis, response planning and detail, resilience form, cluster workbench, strategic plan, Set up Framework governance; their local disabled fills removed. |
| 2026-12-15 | Plan page header matches Tasama (user): `.ds-statustags` with labelled chips and a Version menu; the state chip moved from the title into "Plan:". |
| 2026-12-21 | Profile menu and role switcher (user: one account menu in every SDZ product): registered as Gap: base rule from the SPMO top bar and the Control Tower shell, which already share class names. Spec in DESIGN_TOKENS §4.2: anatomy, tokens, states, keyboard (menu button pattern), RTL, and Switch role only for users with two or more roles. Both implementations marked Migrating. |
