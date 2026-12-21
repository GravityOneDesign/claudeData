> Copied from the SDZ Control Tower repo (`DESIGN_TOKENS.md`) on 2026-12-16. File paths and component names below (for example `app/src/styles.scss`, `app-pmo-drawer`) refer to that Angular app, the reference implementation. In a plain HTML prototype, use the same class names with `assets/sdz.css`. Do not edit here; see the repo README.

# SDZ Design System: Tokens and Component Specs

Source: Figma file `GOoqbxrNv9TxD8dmxoZ7O5` ("Design system SDZ"). The values were read through the Figma MCP (variables, design context and page metadata) and nothing in the file was edited.

- Values marked **(inferred)** were not read directly from Figma.
- Montserrat appears only in the documentation frames. Do not use it in the UI.
- The file never names a custom-property format. The CSS names below are kebab-case versions of the Figma variable paths. For example, `Global/text primary` becomes `--global-text-primary`, and `Utility colors/Primary/utility Primary 900` becomes `--utility-primary-900`.

---

## 1. `:root` token block (ready to paste)

```css
:root {
  /* ---------- Font ---------- */
  --font-body: "DM Sans", system-ui, -apple-system, "Segoe UI", sans-serif; /* Figma: Font/Body = DM Sans; opsz 14 */
  --font-weight-normal: 400;     /* font/weight/normal */
  --font-weight-medium: 500;     /* font/weight/medium */
  --font-weight-semibold: 600;   /* font/weight/semibold */
  --font-weight-bold: 700;

  /* ---------- Global (semantic) ---------- */
  --global-brand-primary: #0736bb;
  --global-white: #ffffff;
  --global-inverse: #ffffff;          /* Global/Inverse: text/icons on dark surfaces */
  --global-inverse-bg: #0b0b0b;       /* "Inverse" swatch on the semantic page (inferred naming) */
  --global-bg-base: #ffffff;
  --global-bg-subtle: #f5f7fa;
  --global-bg-raised: #e9edf3;
  --global-surface-default: #ffffff;
  --global-surface-subtle: #f5f7fa;
  --global-surface-raised: #e9edf3;
  --global-surface-disabled: #fafafa;
  --global-border-subtle: #e6e6e6;
  --global-border-default: #d3d3d3;
  --global-border-strong: #a3a3a3;
  --global-text-primary: #0b0b0b;
  --global-text-secondary: #404040;
  --global-text-tertiary: #727272;
  --global-text-disabled: #d3d3d3;
  --global-icon-default: #404040;
  --global-icon-subtle: #727272;
  --global-icon-light: #a3a3a3;
  --global-icon-disabled: #d3d3d3;

  /* ---------- Primary (semantic) ---------- */
  --primary-bg-subtle: #edf5ff;
  --primary-bg-raised: #d6e9ff;
  --primary-bg-bold: #1e79ff;
  --primary-surface: #edf5ff;
  --primary-border-subtle: #b5d8ff;
  --primary-border-default: #489fff;
  --primary-border-strong: #0736bb;
  --primary-text-default: #0736bb;
  --primary-icon-default: #0736bb;

  /* ---------- Secondary / gold (semantic) ---------- */
  --secondary-bg-subtle: #f9f5ed;
  --secondary-bg-raised: #f1ead0;
  --secondary-bg-bold: #ba8938;
  --secondary-surface: #f9f5ed;
  --secondary-border-subtle: #e5d4a3;
  --secondary-border-default: #ca9f49;
  --secondary-border-strong: #a06c2e;
  --secondary-text-default: #a06c2e;
  --secondary-icon-default: #ba8938;

  /* ---------- Status / RAG (semantic) ---------- */
  --success-bg-subtle: #f0fdf4;
  --success-bg-default: #dcfce7;      /* also "success bg raised" */
  --success-bg-raised: #dcfce7;
  --success-bg-bold: #15803d;
  --success-surface: #f0fdf4;
  --success-border-subtle: #bbf7d0;
  --success-border-default: #4ade80;
  --success-border-strong: #15803d;
  --success-text-default: #15803d;
  --success-icon-default: #15803d;
  --success-icon-subtle: #22c55e;

  --warning-bg-subtle: #fffbeb;
  --warning-bg-default: #fef3c7;      /* also "warning bg raised" */
  --warning-bg-raised: #fef3c7;
  --warning-bg-bold: #b45309;
  --warning-surface: #fffbeb;
  --warning-border-subtle: #fde68a;
  --warning-border-default: #fbbf24;
  --warning-border-strong: #b45309;
  --warning-text-default: #b45309;
  --warning-icon-default: #b45309;
  --warning-icon-subtle: #f59e0b;

  --error-bg-subtle: #fef2f2;
  --error-bg-default: #fee2e2;
  --error-bg-bold: #b91c1c;
  --error-surface: #fef2f2;
  --error-border-subtle: #fecaca;
  --error-border-default: #f87171;
  --error-border-strong: #b91c1c;
  --error-text-default: #b91c1c;
  --error-icon-default: #b91c1c;
  --error-icon-subtle: #ef4444;

  /* Info: the file has no dedicated info set. Use Primary (alerts and toasts do this). */
  --info-bg-subtle: var(--primary-bg-subtle);
  --info-border-strong: var(--primary-border-strong);
  --info-text-default: var(--primary-text-default);

  /* ---------- Transparent layers ---------- */
  --surface-5: rgba(255, 255, 255, 0.05);    /* Transparent layers/Surface transparent/surface 5% */
  --surface-10: rgba(255, 255, 255, 0.10);
  --surface-15: rgba(255, 255, 255, 0.15);
  --surface-25: rgba(255, 255, 255, 0.25);
  --surface-50: rgba(255, 255, 255, 0.50);
  --surface-75: rgba(255, 255, 255, 0.75);
  --inverse-5: rgba(11, 11, 11, 0.05);       /* Inverse transparent: hover overlay on light UI */
  --inverse-10: rgba(11, 11, 11, 0.10);
  --inverse-15: rgba(11, 11, 11, 0.15);
  --inverse-25: rgba(11, 11, 11, 0.25);
  --inverse-50: rgba(11, 11, 11, 0.50);
  --inverse-75: rgba(11, 11, 11, 0.75);
  --subtle-5: rgba(233, 237, 243, 0.05);     /* Subtle transparent (#e9edf3) */
  --subtle-10: rgba(233, 237, 243, 0.10);
  --subtle-15: rgba(233, 237, 243, 0.15);
  --subtle-25: rgba(233, 237, 243, 0.25);
  --subtle-50: rgba(233, 237, 243, 0.50);
  --subtle-75: rgba(233, 237, 243, 0.75);
  --primary-5: rgba(7, 54, 187, 0.05);       /* Primary transparent (#0736bb) */
  --primary-10: rgba(7, 54, 187, 0.10);
  --primary-15: rgba(7, 54, 187, 0.15);
  --primary-25: rgba(7, 54, 187, 0.25);
  --primary-50: rgba(7, 54, 187, 0.50);
  --primary-75: rgba(7, 54, 187, 0.75);
  --secondary-5: rgba(186, 137, 56, 0.05);   /* Secondary transparent (#ba8938) */
  --secondary-10: rgba(186, 137, 56, 0.10);
  --secondary-15: rgba(186, 137, 56, 0.15);
  --secondary-brand-25: rgba(186, 137, 56, 0.25); /* "Secondary transparent/Brand 25%": selected nav item */
  --secondary-50: rgba(186, 137, 56, 0.50);
  --secondary-brand-75: rgba(186, 137, 56, 0.75);
  /* Legacy: "Transparent layers/Brand transparent/Brand 25%" = #20aca840 (teal). It is not used in the SDZ screens. */

  /* ---------- Primitive ramps ---------- */
  /* Primary (blue) */
  --utility-primary-50: #edf5ff;  --utility-primary-100: #d6e9ff; --utility-primary-200: #b5d8ff;
  --utility-primary-300: #82c0ff; --utility-primary-400: #489fff; --utility-primary-500: #1e79ff;
  --utility-primary-600: #065bff; --utility-primary-700: #0047f5; --utility-primary-800: #0736bb;
  --utility-primary-900: #0d369b; --utility-primary-950: #0d225e;
  /* Secondary (tan / gold) */
  --utility-secondary-50: #f9f5ed;  --utility-secondary-100: #f1ead0; --utility-secondary-200: #e5d4a3;
  --utility-secondary-300: #d6b86e; --utility-secondary-400: #ca9f49; --utility-secondary-500: #ba8938;
  --utility-secondary-600: #a06c2e; --utility-secondary-700: #805028; --utility-secondary-800: #6c4227;
  --utility-secondary-900: #5d3926; --utility-secondary-950: #351d13;
  /* Supporting neutral (blue-grey) */
  --utility-neutral-50: #f5f7fa;  --utility-neutral-100: #e9edf3; --utility-neutral-200: #d5dbe5;
  --utility-neutral-300: #b8c1cf; --utility-neutral-400: #8d99aa; --utility-neutral-500: #687589;
  --utility-neutral-600: #4f5b6d; --utility-neutral-700: #3d4758; --utility-neutral-800: #293241;
  --utility-neutral-900: #1c2431; --utility-neutral-950: #101722;
  /* Gray (Primitives/Gray/G*) */
  --gray-50: #fafafa;  --gray-100: #f5f5f5; --gray-200: #e6e6e6; --gray-300: #d3d3d3;
  --gray-400: #a3a3a3; --gray-500: #727272; --gray-600: #535353; --gray-700: #404040;
  --gray-800: #272727; --gray-900: #1a1a1a; --gray-950: #0b0b0b;
  /* Success (green) */
  --success-50: #f0fdf4;  --success-100: #dcfce7; --success-200: #bbf7d0; --success-300: #86efac;
  --success-400: #4ade80; --success-500: #22c55e; --success-600: #16a34a; --success-700: #15803d;
  --success-800: #166534; --success-900: #14532d; --success-950: #052e16;
  /* Warning (amber, Y*) */
  --warning-50: #fffbeb;  --warning-100: #fef3c7; --warning-200: #fde68a; --warning-300: #fcd34d;
  --warning-400: #fbbf24; --warning-500: #f59e0b; --warning-600: #d97706; --warning-700: #b45309;
  --warning-800: #92400e; --warning-900: #78350f; --warning-950: #451a03;
  /* Error (red, R*) */
  --error-50: #fef2f2;  --error-100: #fee2e2; --error-200: #fecaca; --error-300: #fca5a5;
  --error-400: #f87171; --error-500: #ef4444; --error-600: #dc2626; --error-700: #b91c1c;
  --error-800: #991b1b; --error-900: #7f1d1d; --error-950: #450a0a;
  /* Violet */
  --utility-violet-50: #f1f2fc;  --utility-violet-100: #e5e7fa; --utility-violet-200: #cfd1f6;
  --utility-violet-300: #b2b4ef; --utility-violet-400: #9793e6; --utility-violet-500: #8579dc;
  --utility-violet-600: #745ecd; --utility-violet-700: #644eb4; --utility-violet-800: #514192;
  --utility-violet-900: #453a75; --utility-violet-950: #292244;
  /* Purple */
  --utility-purple-50: #fbf6fd;  --utility-purple-100: #f8ecfb; --utility-purple-200: #ecd8f6;
  --utility-purple-300: #dfbaed; --utility-purple-400: #cc90e2; --utility-purple-500: #b566d1;
  --utility-purple-600: #9945b4; --utility-purple-700: #803695; --utility-purple-800: #6a2e7a;
  --utility-purple-900: #5a2a65; --utility-purple-950: #381141;
  /* Teal (the chart rules call this "Cyan"; see section 7) */
  --utility-teal-50: #f2fbfa;  --utility-teal-100: #d2f5f1; --utility-teal-200: #a4ebe4;
  --utility-teal-300: #79dcd6; --utility-teal-400: #41c0bc; --utility-teal-500: #28a4a2;
  --utility-teal-600: #1d8477; --utility-teal-700: #1b696a; --utility-teal-800: #1a5355;
  --utility-teal-900: #1a4647; --utility-teal-950: #09282a;
  /* Blue (only step 300 is exposed) */
  --utility-blue-300: #98c7f8;
  /* Orange */
  --utility-orange-50: #fff7ed;  --utility-orange-100: #ffedd5; --utility-orange-200: #fed7aa;
  --utility-orange-300: #fdba74; --utility-orange-400: #fb923c; --utility-orange-500: #f97316;
  --utility-orange-600: #ea580c; --utility-orange-700: #c2410c; --utility-orange-800: #9a3412;
  --utility-orange-900: #7c2d12; --utility-orange-950: #431407;
  /* Lime */
  --utility-lime-50: #fbfde9;  --utility-lime-100: #f4faca; --utility-lime-200: #edf699;
  --utility-lime-300: #e2ef5e; --utility-lime-400: #d9e72e; --utility-lime-500: #c1cd18;
  --utility-lime-600: #a9ae11; --utility-lime-700: #888711; --utility-lime-800: #6e6b15;
  --utility-lime-900: #5e5a17; --utility-lime-950: #363408;
  /* Pink */
  --utility-pink-50: #fcf3f7;  --utility-pink-100: #fbe8f0; --utility-pink-200: #f8d2e2;
  --utility-pink-300: #f3aeca; --utility-pink-400: #eb7ba6; --utility-pink-500: #dd4077;
  --utility-pink-600: #ce3462; --utility-pink-700: #b2244b; --utility-pink-800: #94203e;
  --utility-pink-900: #7b2038; --utility-pink-950: #4b0c1c;

  /* ---------- AI accent ---------- */
  --ai-highlight-text: #351a8d;  /* highlighted phrase in insights; a raw hex, not a variable */

  /* ---------- Gradients ---------- */
  --gradient-dark-blue: linear-gradient(180deg, #0d369b 0%, #0d225e 100%); /* "Gradient dark blue": side nav */
  --gradient-shell: linear-gradient(90.19deg, #0d225e 0%, #330f75 99.8%);  /* shell bg, applied over an image in color-burn; see 3.1 */
  --gradient-multi-dark-1: linear-gradient(180deg, #0d369b 0%, #3b2986 100%); /* "Multi dark linear 1" */
  --gradient-multi-dark-2: linear-gradient(180deg, #3b2986 0%, #0d369b 100%); /* "Multi dark linear 2" */
  --gradient-multi-light: linear-gradient(180deg, #d6e9ff 0%, #dee0ff 100%);  /* "Multi LT linear 1/2" */
  --gradient-blue-light-1: linear-gradient(180deg, rgba(255,255,255,0) 0%, #edf5ff 100%); /* "Blue LT Linear 1" */
  --gradient-blue-light-2: linear-gradient(180deg, #edf5ff 0%, rgba(255,255,255,0) 100%); /* "Blue LT Linear 2" */
  --gradient-blue-light-radial-1: radial-gradient(ellipse at top right, #edf5ff 0%, rgba(255,255,255,0) 100%); /* "Blue LT Radial 1" (approximation, inferred) */
  --gradient-blue-light-radial-2: radial-gradient(ellipse at bottom left, #edf5ff 0%, rgba(255,255,255,0) 100%); /* "Blue LT Radial 2" (approximation, inferred) */
  --gradient-ai-digest: linear-gradient(51.3deg, rgba(55,100,246,0.10) 3.97%, rgba(191,137,191,0.10) 55.27%, rgba(233,129,52,0.10) 98.4%);
  --gradient-frontdoor-card: radial-gradient(ellipse at top right, rgba(30,121,255,0.10) 0%, rgba(30,121,255,0) 100%), #ffffff; /* approximation of a 10%-opacity radial #1e79ff (inferred) */

  /* ---------- Spacing (Spacing & Radius page) ---------- */
  --spacing-none: 0px;   --spacing-xxs: 2px;   --spacing-xs: 4px;    --spacing-sm: 6px;
  --spacing-md: 8px;     --spacing-lg: 10px;   --spacing-xl: 12px;   --spacing-xxl: 16px;
  --spacing-3xl: 20px;   --spacing-4xl: 24px;  --spacing-5xl: 32px;  --spacing-6xl: 40px;
  --spacing-7xl: 48px;   --spacing-8xl: 64px;  --spacing-9xl: 80px;  --spacing-10xl: 96px;
  --spacing-11xl: 112px; --spacing-12xl: 128px; --spacing-13xl: 144px; --spacing-14xl: 160px;
  --spacing-15xl: 192px; --spacing-16xl: 224px; --spacing-17xl: 256px;
  /* Aliases used in some components: spacing/1 = 4px, spacing/2 = 8px, spacing/3 = 12px */

  /* ---------- Corner radius ---------- */
  --corner-none: 0px;  --corner-xxs: 2px;  --corner-xs: 4px;  --corner-sm: 6px;
  --corner-md: 8px;    --corner-lg: 10px;  --corner-xl: 12px; --corner-xxl: 16px;
  --corner-3xl: 20px;  --corner-4xl: 24px; --corner-5xl: 32px; --corner-full: 999px;

  /* ---------- Effects ---------- */
  --shadow-basic: 0 2px 8px 0 rgba(11,11,11,0.05);                                  /* "Shadow basic" */
  --shadow-primary: 2px 4px 8px -2px rgba(11,11,11,0.05), 2px 8px 12px -4px rgba(11,11,11,0.10); /* "Shadow primary": menus, hover cards */
  --shadow-subtle: 0 1px 1px 0 rgba(11,11,11,0.05), 0 2px 4px 0 rgba(11,11,11,0.10); /* "Shadow subtle" */
  --shadow-2: 0 1px 4px 0 rgba(1,10,15,0.04), 0 4px 10px 0 rgba(1,10,15,0.08);      /* "Shadow 2": chart cards, toasts */
  --shadow-panel: 0 1px 1px 0 rgba(1,10,15,0.04), 0 2px 4px 0 rgba(1,10,15,0.08);   /* quick-links panel in 286:35292 */
  --shadow-icon-tile: 0 1px 0.5px rgba(1,10,15,0.04), 0 2px 2px rgba(1,10,15,0.10); /* white icon tiles (drop-shadow) */
  --shadow-doc-card: 0 8px 16px -4px rgba(7,42,44,0.08);                            /* swatch/doc cards; not in product UI */
  --focus-ring: 0 0 0 4px rgba(7,54,187,0.10);                                      /* "Focus blue" = Primary 10% */
  --focus-ring-error: 0 0 0 4px #fee2e2;
  --blur-glass: 24px;   /* banner glass panels: backdrop-filter blur(24px) on var(--surface-15) */
  --blur-header: 4px;   /* header icon buttons and search */

  /* ---------- Layout ---------- */
  --shell-width: 1440px;
  --canvas-inset: 8px;          /* white canvas is 1424 wide, radius 12 */
  --header-height: 72px;        /* 40px content + 16px top and bottom padding */
  --sidenav-collapsed: 52px;
  --sidenav-expanded: 240px;
  --grid-columns: 12;
  --grid-gutter: 16px;
  --grid-margin: 16px;
}
```

---

## 2. Typography

The family is **DM Sans** (with `font-variation-settings: "opsz" 14` in every component), at weights 400, 500, 600 and 700. The scale below comes from the Typography page (13:3). Components mostly use `Text md`, `sm`, `xs` and `xxs`.

| Style | Size / line-height | Letter-spacing |
|---|---|---|
| Display xl | 48 / 64 | -2% |
| Display lg | 40 / 52 | -2% |
| Display md | 32 / 44 | -2% |
| Display sm | 28 / 40 | -1% |
| Display xs | 24 / 36 | -1% |
| Text xl | 18 / 28 | -0.5% |
| Text lg | 16 / 24 | -0.5% |
| Text md | 14 / 20 | 0 |
| Text sm | 12 / 16 | 0 |
| Text xs | 11 / 16 | 0 |
| Text xxs | 10 / 12 | 0 |

Each style comes in Regular 400, Medium 500, SemiBold 600 and Bold 700. Other variable aliases seen in the file:

- `Body S` is 12/16.
- `Caption S` is 10.
- `Button S` is 12.
- `Overline` has a line-height of 16.
- `heading-s` is 16/24.
- `heading-m` is 18/24 with -0.09 tracking (used for alert titles).

```css
body { font-family: var(--font-body); font-variation-settings: "opsz" 14; color: var(--global-text-primary); }
.display-xl { font-size: 48px; line-height: 64px; letter-spacing: -0.02em; }
.display-lg { font-size: 40px; line-height: 52px; letter-spacing: -0.02em; }
.display-md { font-size: 32px; line-height: 44px; letter-spacing: -0.02em; }
.display-sm { font-size: 28px; line-height: 40px; letter-spacing: -0.01em; }
.display-xs { font-size: 24px; line-height: 36px; letter-spacing: -0.01em; }
.text-xl  { font-size: 18px; line-height: 28px; letter-spacing: -0.005em; }
.text-lg  { font-size: 16px; line-height: 24px; letter-spacing: -0.005em; }
.text-md  { font-size: 14px; line-height: 20px; }
.text-sm  { font-size: 12px; line-height: 16px; }
.text-xs  { font-size: 11px; line-height: 16px; }
.text-xxs { font-size: 10px; line-height: 12px; }
.fw-regular { font-weight: 400; } .fw-medium { font-weight: 500; }
.fw-semibold { font-weight: 600; } .fw-bold { font-weight: 700; }
```

**How the screens use the scale:**

| Element | Style | Colour |
|---|---|---|
| Page and section title ("Quick links", "Daily Digest", "Timeline & milestones") | text-lg SemiBold 16/24 | text-primary |
| Widget card title | text-md Medium 14/20 (SemiBold 14/20 on chart widgets and front-door cards) | |
| Card description | text-xs Regular 11/16 | text-secondary |
| Labels, tabs, buttons | text-sm Medium 12/16 | |
| Status chips | text-xs Medium 11/16 | |
| Axis and legend labels | text-xxs 10/12 | |
| Big KPI number | 24/32 SemiBold, with a target in 14/24 Medium text-tertiary (e.g. "41% /52%") | |
| Banner KPI values | 12/16 SemiBold white; sub-labels 11/16 Regular | |

---

## 3. Layout and shell

### 3.1 Dark shell (Main layout 985:82686, Overview 286:35292 / 340:2222)

**Shell behaviour (confirmed with the user from 286:35292, 2026-11-02):**
- The page never scrolls. The shell is exactly the viewport height; the blue background frames the white canvas on all four sides (header on top, 8px left, right and bottom).
- Only the columns inside the white canvas scroll: the middle content column scrolls on its own, and the right rail is a full-height panel with its own scroll.
- The left rail is collapsed (52px, icons only) by default, with a 24px white round toggle holding a blue `chevron-right` (`chevron-left` when expanded). Icon size (20px), stroke (2px), colour (`--surface-75`, white when selected) and spacing (36px items, 4px gap, section label space kept) are identical in the collapsed and expanded states, using the expanded rail as the standard, so icons never move when toggling (user decision 2026-11-02); the selected item is a light circle (`--subtle-15`) with a 3×22 light bar (`--primary-bg-subtle`) at its left edge. Each icon has a tooltip label.
- **Section separation (updated 2026-11-04 from the Tasama PMO Hub):** grey canvas → every section is a white card with a 1px `--global-border-subtle` border (radius 12, padding 16, no shadow) with 16px gaps → groups inside a section are grey (`--global-surface-subtle`, radius 10), and a white card may sit inside a grey group → never two white surfaces touching without a border, never grey on grey without a white card between.
  - Shared classes (styles.scss): `.ds-section` (+ `__head`, `__title` with a 16px gold icon, `__sub`), `.ds-subsection`, `.ds-info-tiles` / `.ds-info-tile` (key facts: grey tile, white icon disc, label 12/16 tertiary, value 14/20 SemiBold), `.ds-banner` (`--gold` for decisions pending, `--warning`, `--info`, `--error`; state, then next step, then right-aligned `__meta`), `.ds-table` (grey pill header row 36px, 12/16 Medium, 1px × 14px column dividers; rows padding 12 with a 1px `--global-border-subtle` line). PMO's `.panel` and `table.t` follow the same rule.
- **Spacing rule (2026-11-03, applies to every page in the app):** 16px page gutter (`--page-gutter`), 16px from the tab rows (or the frame top) to the first section, 16px between sections (`--section-gap`), 16px panel padding (`--panel-padding`), 12px between tiles inside a panel (`--tile-gap`). The shell sets the top spacing; a page sets only its side and bottom gutter and never its own top padding. All values come from the design system spacing scale (`--spacing-*` in `app/src/styles.scss`). Every `gap`, `padding` and `margin` in the app is written as a `--spacing-*` token, never raw px (applied app-wide 2026-11-10; off-scale values were snapped to the nearest step). Only 0 and 1px hairline nudges stay raw. Items inside a panel are grey tiles (`--global-surface-subtle`, radius 8) that lift with `--shadow-primary` on hover. The right rail is a separate full-height white panel.
- **Titles (updated 2026-11-03, follow the components):** section headings are black 16/24 SemiBold. Widget and KPI card titles are black too (`--global-text-primary`, 14/20 SemiBold on chart widgets, Medium on KPI cards), as in 340:2222 and 362:50171. Widget arrows sit in a small white circle with `--shadow-subtle`.
- **Shared components in code (2026-11-03, every module and screen):** `app/src/styles.scss` holds one class set per design-system component. Pages use these, never local copies:
  - `.ds-tabs` / `.ds-tab`: primary tab (869:60488), the main nav row of a module and section switches with icons. Selected: white pill with `--tab-selected-shadow`, `#0736bb` icon, Medium text; unselected Regular (Figma 362:50329, §4.3).
  - `.ds-subtabs` / `.ds-subtab`: secondary tab (869:60565), a page's own sections. 1px `#ca9f49` underline when selected.
  - `.ds-toggle`: toggle tab (869:60648), views and choices inside a page or third-level switches. Works with buttons, links or radio labels.
  - `.ds-frontdoor`: front-door card (887:26612) with the five card patterns (887:26548 to 887:26552) in `app/public/patterns/`, used in order 1 to 5. Fixed height 190px for every card instead of the file's 240px frame, and the pattern sits at the bottom-left corner (user, 17 Nov 2026: the fixed height wasted vertical space).
  - `.ds-quicklinks` / `.ds-quickcard`: quick links panel and detailed quick card (896:27853), gold `--secondary-icon-default` icon.
  - `.ds-snav`: Side nav, nestled (521:86786). Parent row (`.ds-snav__parent`, a `<summary>`: pill, padding 10, 14/20 Medium text-secondary; open = `--global-surface-raised` with a 4×20 `--primary-border-strong` bar 8px to its left; chevron down, up when open) and its children (`.ds-snav__children`: 8px indent beside a 1px vertical line; `.ds-snav__item`: pill, padding 8, 12/16 Regular text-secondary; selected `.on` = white with text-primary). Counts are `.ds-snav__count` (10/12 text-tertiary, right) on parents and children alike. Frame `--global-surface-subtle`, padding 16/12/12, radius 12. On the grey page canvas use `.ds-snav--white`: white frame with a 1px `--global-border-subtle` edge, closed parents get a `--global-surface-subtle` pill, and the selected child takes `--global-surface-subtle` (Medium) instead of white (user, 17 Nov 2026; adaptation, the SDZ frame is drawn on white). The line colour is inferred (`--global-border-subtle`). Use it for any left list of grouped categories; one group open at a time (`name`). A flat menu (no children) uses `.ds-snav__link` rows: the parent style (pill, padding 10, 14/20 Medium, optional 16px icon), `.on` = raised fill + blue bar. Used by every left menu in every module (17 Nov 2026). Group labels in a flat menu: `.ds-snav__heading`; a second line under a label: `.ds-snav__sub` (gaps, §7 item 15).
  - `.ds-collapse`: collapsible section (`<details open>` + `<summary>` header with title, optional count and a trailing `.ds-collapse__chev` chevron-down that turns to point right when closed; content in `.ds-collapse__body`). Not in the SDZ file (gap, §7 item 14); built from SDZ tokens only. Rule: make grouped lists, register groups and long sections collapsible wherever a user benefits from hiding them. In a set, only one is open at a time: give every `<details>` the same `name` and open the first, or the one holding the current selection (user, 16 Nov 2026).
  - `.ds-widget` and `.ds-cta-pill`: chart widget and its "View details" button (362:50171). Built as one white card (1px `--global-border-subtle`, radius 12, padding 16) with the chart directly inside, not the file's grey card holding a white body, and charts top-aligned (user, 17 Nov 2026: no box inside a box). PMO charts space label, bar and value 12px apart.
  - `.ds-chip` plus one colour modifier (`--green`, `--amber`, `--red`, `--blue`, `--gold`, `--purple`, `--violet`, `--teal`, `--lime`, `--orange`, `--pink`, `--neutral`, `--disabled`), with `--unfilled` (Fill=false) and `--sm`: the static chip (14:9, §4.5). Colours only from §4.5; level chips use the severity colours of sheet 409:80851 (Critical red, High orange, Moderate amber, Low green) with signal icons; Threat is red, Opportunity green; stages run amber, blue, green.
  - `.ds-radio-group` / `.ds-radio`: radio buttons (Checkbox base, Type=Radio, 642:10482): 16px circle, white with a gray-300 ring; hover and checked gold-50 fill with a gold ring, checked adds a 6px gold dot; focus 4px raised-surface ring; disabled `--global-bg-disabled`. Use for single choices such as View By's All / Active / Closed (not `.ds-toggle`).
  - `.ds-hero` / `.ds-glass`: hero banner (Article 362:50350), the smoke image (`app/public/frontdoor-bg.webp`) under `linear-gradient(90deg, rgba(16,6,159,.35) 0%, .42 40.75%, .63 71.31%, .70 100%)`, with glass panels (white 15%, blur 24, padding 12, radius 10).
  - Shared controls (UI audit phase 1, 17 Nov 2026): `.btn` (+ `--sm`, `--white`, `--ghost`, `--danger`, `--success`), `.cta` + `.cta__icon` (+ `--lg`), `.icon-btn` (+ `--filled`), `.field` / `__label` / `__hint` / `__error`, `.input` (+ `--sm`), `.search` (36 pill, border-subtle), `.filter`, `.ichip`, `.toolbar` (`__start`, `__end`, `__label`), `.menu` (`__panel`, `__item`), `.empty` (`__title`, `__text`, `--inline` for a one-line note or table cell) and, on `.ds-table` / `table.t`, `th .sort`, `tr.clickable` and `.end`. One global copy in styles.scss for every module, Strategy & Horizon Scanning included (phase 4 removed the temporary `.ds-scope` wrapper); never redefine them in a component. One pager (`shared/pager.ts`, `app-pmo-pager`, 10 rows) and one centred modal (`shared/modal.ts`, `app-bp-modal` / `app-pp-modal`, sm 400, md 560, lg 720).
  - Hierarchy: primary tabs, then secondary tabs, then toggles. Never a primary row under a secondary row. The first tab row on a page is always primary (with 16px icons), even when the shell hides its own rows (third-level pages such as the admin page tabs and Set up Framework).

**Shell background**
- The page background is an image overlaid with `linear-gradient(90.19deg, #0d225e 0%, #330f75 99.8%)` in `mix-blend-mode: color-burn`.
- The image is the DS "Background pattern" (node 985:83459), downloaded to `app/public/background-pattern.png` (1024×683).
- In HTML: `background-image: var(--gradient-shell), url("assets/background-pattern.png"); background-blend-mode: color-burn, normal; background-size: cover; background-color: #0d225e;`

**Header**
- Full width 1440, padding 16px 24px, `justify-content: space-between`. See 4.2.

**Canvas**
- The white content area (`--global-white`) is 1424 wide.
- It has an 8px gutter on the left, right and bottom, plus 8px top padding on the shell, and `border-radius: 12px`.
- Overflow is hidden. The side nav is docked inside its left edge.

**Content area**
- It starts 16px from the canvas top and 16px to the right of the side nav (left = 52 + 16 = 68).
- Vertical gap between sections: 12px.
- Right-hand AI rail: 328px wide, top 16, on a white panel with `--shadow-icon-tile` and radius 10.
- Main column: 996 wide with the rail, 1070 on the KPI overview.

**Grid (page 0:1)**
- 12 columns, 16 gutter, 16 margin, stretch.
- Content width is 1340 with a collapsed nav, 1152 with an expanded nav, and 1392 with no nav.
- Only the ≥1440 breakpoint is defined.

### 3.2 Portfolio banner (340:2222)

**Banner container**
- Rounded 12. Uses the same dark gradient (`90.9deg #0d225e → #330f75`, color-burn over an image).
- Padding 12 to 16 **(inferred)**.
- Title: 16/24 SemiBold white. "Last updated on: …" is 12/16 white (the label is Regular, the value Medium) with a 16px `history` icon.
- Description: 12/16 Regular white.

**Glass panels**
- `background: rgba(255,255,255,0.15); backdrop-filter: blur(24px); border-radius: 10px; padding: 12px`.
- People panel: 264px wide.
- KPI panels: flex 1, 120px tall.

**Icon disc**
- `linear-gradient(180deg, rgba(255,255,255,0.25), rgba(255,255,255,0.06))`, radius 999, padding 6 (20px icon) or 4 (16px icon).

**KPI panel contents**
- Header: icon disc + 12/16 Medium label.
- Rows "All / Reported": 11/16 label and 12/16 SemiBold value, with "(29%)" in 10px Regular.
- Status counts: a 12px `bolt` icon + 11/16 Medium number.
- A 4px-high segmented RAG bar (radius 999, 2px gaps) in `--success-border-default`, `--error-border-default` and `--warning-border-default`.

---

## 4. Component specs

### 4.1 Sidebar navigation (page 15:12, set 506:85577)

**Container**

| Property | Collapsed | Expanded |
|---|---|---|
| Size | 52 × full height | 240 wide |
| Background | `--gradient-dark-blue` (#0d369b → #0d225e, top to bottom) | same |
| Padding | 16 top / 24 bottom / 8 horizontal | same |
| Gap | 16 to 24 | 16 |
| Toggle at top | 20px `panel-left-open` icon | 20px `panel-left-close` icon, top-right |

- A primary group sits at the top and a utility group (Help/Tour guide `compass`, `settings`) at the bottom, using `justify-content: space-between`.
- In the screens the nav has `border-radius: 12px 0 0 12px` on the left.
- A white 24px circular "collapse" button (16px icon) floats at left 14, top 15.

**Collapsed item (set 474:83757)**
- 36×36, padding 8, 20px icon, radius full.
- States: active (no bg, white icon), hover (`--surface-10`), selected (`--secondary-brand-25`), disabled.
- **Selected indicator:** a bar 4×20 at left -8px, top 8px, radius 999, colour `--secondary-border-subtle` #e5d4a3.
  - Older variant in 286:35292: bg `--subtle-15` with a 3×22 `--primary-surface` bar.
  - Use the component version.
- Badge: 14px at top -2, left 24.
- Nesting marker: 12px arrow at left 30, top 12.

**Expanded item (set 474:83947)**
- Parent 224×36. Child 200×32.
- Padding 8, gap 8, radius full, 20px icon.
- Label: 12/16 Medium (child labels are 12/16 Regular).

| State | Background | Label |
|---|---|---|
| Active (default) | none | `--surface-75` |
| Hover | `--surface-10` | `--surface-75` |
| Selected | `--secondary-brand-25` + the #e5d4a3 bar | `--global-inverse` white |
| Selected, nested parent | `--surface-10` + a `--global-surface-raised` bar + 16px chevron-up | white |
| Disabled | none | `--surface-25` |

- Count pill: 16 high, min-width 16, radius full, bg `--subtle-15`, 10/12 white.

**Light secondary nav panel ("Side Nav 1", set 521:86789)**
- 264 wide, bg `--global-surface-subtle`, radius 12, padding 16/12/12, gap 12.
- Section header: 11/16 Medium `--global-text-tertiary` with a 16px chevron. Sections are separated by a 1px `--global-border-subtle` bottom border with 12px padding below.
- Parent item: padding 10, radius full, 14/20 Medium `--global-text-secondary`.
- Selected parent: bg `--global-surface-raised` + a 4×20 `--primary-border-strong` bar at left -8.
- Children: indented 8px with a 1px guide line, padding 8, 12/16 Regular. Selected child: bg white, `--global-text-primary`.

**Light filter-list item (set 521:87090)**
- 36 high, padding 10, radius full, 12/16 Medium.

| State | Background | Text |
|---|---|---|
| Selected | `--secondary-surface` | `--global-text-primary` |
| Hover | `--inverse-5` | |
| Disabled | | `--global-text-disabled` |

### 4.2 Top header on the dark shell (1044:63785)

**Left side**
- Logo (SVG, about 172×32), a 24px-tall vertical divider line, and the app name "PMO Console" in 14/20 Regular white. Gap 16.

**Right side (gap 12)**
- **Header icon button:**
  - 40×40, padding 8, radius full, `backdrop-filter: blur(4px)`.
  - bg `--surface-15`; hover `--surface-25`. The screens show `--surface-10`.
  - 20px white icon (`search`, `bell`). Notification badge is 16px at top -2, left 26.
  - Small variant: padding 6.
- **Search:**
  - Collapsed: 40 wide, bg `--surface-10`, 1px `--surface-15` border.
  - Expanded: 320 wide, bg `--surface-15`, border `--surface-50`, placeholder 14/20 `--surface-50` ("Search for portfolios, programs, projects, etc"). A 16px `x` clears it.
- **User block:**
  - Right-aligned name in 14/20 Medium white.
  - Role in 12/16 Regular `--surface-75`.
  - Avatar: 40px circle, bg `--surface-25`, initials 16/24 white. The component says Medium 500 with -0.08 tracking; the screens use SemiBold. Prefer the component.

**Profile menu and role switcher (Gap: base rule, user 21 Dec 2026)**

The header's user block opens the account menu. Figma has the user block but no menu, so this is built from the §4.7 menu panel and SDZ tokens. Every SDZ product builds it this way, with these class names.

- **Trigger** `.profile-chip`: the user block above as one `<button>` (name, role, `.avatar`), `aria-haspopup="menu"`, `aria-expanded`, `aria-controls` the menu id, and an `aria-label` that says the name and role ("Account menu, Sara Al-Harbi, PMO Hub"). Focus: `--focus-ring` around the whole chip. An optional presence dot on the avatar is 10px `--success-icon-subtle` with a 2px ring in the header colour (token gap below).
- **Panel** `.user-menu`, `role="menu"` with an `aria-label` ("Account menu"):
  - min-width 260, `--global-white`, 1px `--global-border-subtle`, radius `--corner-lg` (10), padding `--spacing-sm` (6), `--shadow-primary`.
  - `--spacing-sm` below the trigger, anchored with `inset-inline-end: 0` (never `right: 0`), z-index above the header.
- **Header** `.user-menu-header` (`aria-hidden="true"`: the trigger already names the user): gap `--spacing-lg`, padding `--spacing-md` `--spacing-lg`.
  - `.user-menu-avatar`: 36px circle, `--primary-bg-raised`, initials 14/20 SemiBold `--primary-text-default`; a photo fills the circle (`object-fit: cover`).
  - `.user-menu-copy`: name 14/20 SemiBold `--global-text-primary`, current role 12/16 Regular `--global-text-tertiary`. Both one line with an ellipsis.
- **Divider** `.user-menu-divider`: 1px `--global-border-subtle`, margin `--spacing-xs` 0, `role="separator"`.
- **Switch role** `.switch-role-section`, `role="group"`, `aria-label="Switch role"`:
  - `.switch-role-label` "Switch role": 11/16 Medium `--global-text-tertiary`, sentence case (not upper case), padding `--spacing-sm` `--spacing-lg` `--spacing-xs`, `aria-hidden="true"` (the group label is read instead).
  - One `.switch-role-item` per role, `role="menuitemradio"`: a 16px `users` icon (or the product's own icon for that role), the role name in `.switch-role-name` (flex 1, ellipsis), then the 8px `.switch-role-dot` at the inline end.
  - Order: the product's fixed role order, the same every time. The active role stays in its place; it never jumps to the top.
- **Actions** `.user-menu-item`, `role="menuitem"`: 16px leading icon, then the label. "My profile" (`user`), a divider, then "Log out" (`log-out`, `.logout`). Products may add rows between My profile and the last divider (for example Settings, Reset demo); Log out is always last and alone.
- **Rows** (role items and actions alike) use the §4.7 menu item metrics: min-height 36, padding `--spacing-md` `--spacing-xl`, radius `--corner-full`, gap `--spacing-md`, 12/16 Regular `--global-text-primary`, icon `--global-icon-default`, `text-align: start`, width 100%.

| State | Rows | Role item | Log out |
|---|---|---|---|
| Rest | transparent | dot hidden | text and icon `--error-text-default` |
| Hover | `--inverse-5` | `--inverse-5` | `--error-bg-subtle` |
| Focus (keyboard) | `--focus-ring`, no outline | same | same |
| Active role | | `aria-checked="true"`, `aria-disabled="true"`, Medium, `--global-text-primary` at full strength (never dimmed: it is the current role, not an unavailable one), dot `--primary-bg-bold`, no hover fill | |
| Switching | | the chosen row shows a 12px `.switch-role-spinner` (`--global-border-default` ring, `--primary-bg-bold` arc) in place of the dot; every role row is `aria-disabled` until it ends | |
| Switch failed | | `.switch-role-error` under the list: 12/16 `--error-text-default`, `role="alert"`, padding 0 `--spacing-lg`; the old role stays checked | |
| Disabled | `--global-text-disabled`, no hover | | "Logging out…" while it runs |

**When to show Switch role.** Only when the signed-in user holds two or more roles. With one role, leave out the label, the group and the divider after it; never show a list of one, a disabled list or an empty group. The role under the name (trigger and header) always shows.

**Keyboard and screen readers** (WAI-ARIA menu button pattern):
- Enter, Space or Arrow Down on the trigger opens the menu and moves focus to the first row; Arrow Up opens it on the last row.
- Arrow Down and Arrow Up move through every row, the active role included, and wrap; Home and End jump to the first and last row. One row has `tabindex="0"`, the rest `-1`. Dividers, the label and the header take no focus.
- Enter or Space on a role switches to it; on the active role it does nothing. Enter or Space on an action runs it.
- Escape closes the menu and puts focus back on the trigger. Tab closes it and lets focus move on. A click outside closes it.
- After a role switch, close the menu, return focus to the trigger (now showing the new role) and announce it through a polite live region ("Switched to Executive").
- The active role uses `aria-disabled`, not the `disabled` attribute, so arrow keys still reach it and screen readers read it as checked.

**RTL (Arabic).** Build with logical properties only (`inset-inline-end`, `padding-inline`, `margin-inline`, `text-align: start`); nothing mirrors on its own, because the products do not run rtlcss. In RTL the chip sits at the header's left, the menu opens from the left edge of the chip, icons lead on the right and the dot trails on the left. Mirror only the directional `log-out` icon (`[dir="rtl"] .logout svg { transform: scaleX(-1) }`); `users` and `user` stay as they are. Names and roles in Arabic keep the same type sizes.

**Copy.** "Switch role", "My profile", "Log out" (the verb; "Logout" is the noun). Role names as the product defines them, in title case only when they are proper names of modules (PMO Hub).

**Footer (1044:63929)**
- 32 high, border-top 1px `--global-border-default`, padding 12 / 12 / 4, space-between.
- "made by" in 11/16 `--global-text-tertiary`.

### 4.3 Tabs (page 15:22)

**Placement (user, 17 Nov 2026):** secondary tabs (`.ds-subtabs`) sit at the top inside the white frame they switch, never on the grey canvas. The frame is the page body frame `.ds-body` (DESIGN_SYSTEM.md, user 15 Dec 2026): every page's body sits in one white frame below its title and primary tabs; cards inside keep their own border, and a side menu inside is grey with a white selected row.

**Primary pill tab (component 869:60488; the main nav row in 286:35292)**
- **Decided 11 Nov 2026 (user):** the main and page navigation rows follow the screen frame **362:50329**, not the component's blue fill. This replaces the earlier "component is the source of truth" note.
- Row height 36, gap 0.
- Each tab: height 36, padding 8px 16px, gap 4, radius full, 16px leading icon, label 12/16 in `--tab-label` (#2f2f2f): Regular unselected, Medium selected. Icon `#0736bb` when selected, `--tab-label` otherwise, `#d3d3d3` disabled.
- **Gap:** #2f2f2f and the 0 1px 2px 14% black shadow are not on the Colors or Effects pages; they are read off the frame and held as `--tab-label` and `--tab-selected-shadow` in styles.scss.

| State | Background | Text |
|---|---|---|
| Selected | white + `--tab-selected-shadow` | `--tab-label`, Medium |
| Unselected | transparent | `--tab-label`, Regular |
| Hover | `--inverse-5` | |
| Disabled | | `--global-text-disabled` |

- Count pill: 16 high, min-width 16, 10/12 Regular `--global-text-tertiary`. Its bg is white on a selected tab and `--inverse-5` otherwise.
- Badge dot: 14px.
- **Overflow (decided 2026-11-05, user):** PMO Framework Settings' primary row (12 tabs, `/pmo/framework`) stays on one line and scrolls sideways with the scrollbar hidden; tabs don't shrink (`pages/pmo/framework/pmo-framework.scss`). This replaces the earlier wrap onto a second row there. Other primary rows (for example the PMO rooms in `rooms.scss`) still wrap until the user decides otherwise. **Gap:** the design system has no overflow cue (edge fade or scroll arrows), so nothing shows that more tabs sit off-screen.

**Secondary (underline) tab**
- Height 28, padding 4 / 12 / 8, label 12/16 Regular.
- Selected: 1px bottom border `--secondary-border-default` #ca9f49, `--global-text-primary`.
- Unselected: `--global-text-secondary`.

**Toggle tab / segmented control ("Tab toggle")**
- Component: Toggle tab group (869:60725), toggle tab (869:60648). The component wins over the older screens (user, 16 Dec 2026).
- Container: bg `--subtle-75` (#e9edf3 at 75%), padding 4, radius full. (Older screens drew `--global-bg-subtle` #f5f7fa.)
- Segment: min-width 48, padding 6px 12px, height 28, gap 6 between icon, label and count, radius full, 12/16 Medium in both states.
- Selected segment: bg white, `--global-text-primary`, leading icon `--primary-icon-default` (blue).
- Unselected segment: transparent, `--global-text-secondary` text and icon.
- No shadow.

### 4.4 Cards and widgets (page 15:15 and screens)

**Widget / KPI card (340:2222)**
- bg white, radius 10, padding 12, gap 8, height 204 in a 4-up row with 11 to 12 gap. No border or shadow on the grey canvas.
- **Card header:** title 14/20 Medium `--global-text-primary`, with a 16px `arrow-right` icon right-aligned (optionally in a 24px circle, padding 4, radius 19).
- **Chart widget variant (907:28143):**
  - Outer bg `--global-surface-subtle`, padding 12, radius 12.
  - Title 14/20 SemiBold.
  - Ellipsis button: 1px `--global-border-subtle`, padding 8, radius full.
  - **Arrow CTA:** solid `--primary-bg-bold` #1e79ff circle, padding 6, 20px white arrow.
  - Inner body: white, radius 8, padding 8.
- **KPI value:** 24/32 SemiBold + "/52%" in 14/24 Medium tertiary. Caption 12/16 Medium tertiary.
- **Progress bar:** see 4.10. A delta line ("-11% than the planned schedule") is 11/16 Medium in a status text colour.
- **Status trend row:** 32px round icon chips (padding 8, radius 999) with 16px icons:
  - success-bg-subtle + `circle-check`
  - secondary-bg-subtle + `triangle-alert` (Alert)
  - error-bg-subtle + `circle-x`

**Card primary (set 948:76810)**
- 320 wide, bg `--global-surface-subtle`, padding 12, gap 8, radius 10.
- Top row: 16px icon tile (white, padding 8, radius 8, `--shadow-subtle`), count chip ("4 items", 11/16 Medium tertiary, 1px border-subtle, radius full), and a white arrow CTA (padding 4, radius full).
- Title 14/20 SemiBold (max 2 lines). Body 12/16 secondary (2 lines, ellipsis). Meta labels 11/16 tertiary.
- **Hover:** `--shadow-primary` + `--focus-ring` on the CTA.
- Disabled: `--global-surface-disabled` + `--global-text-disabled` **(inferred)**.

**Front-door / hero link card (887:26612, five across in 286:35292)**
- 240 tall, flex 1 (about 190 wide), padding 12, radius 10, **4px white border**, `--shadow-basic`, bg `--gradient-frontdoor-card`.
- Contents:
  - Icon tile: white, padding 8, radius 8, `--shadow-icon-tile`, 20px icon.
  - Title 14/20 SemiBold.
  - Description 11/16 Regular secondary.
  - Bottom-right CTA: white pill, padding 4px 8px, radius 19, 16px `arrow-right`.
- A decorative 120px white pattern sits bottom-left (left -36, top 148): Card Patterns 887:26553, five variants, exported to `app/public/patterns/pattern-1.svg` to `pattern-5.svg`.
- Background: Gradient light blue, a radial from the top-right corner, `#f5f7fa` to `#1e79ff` at 10% over white (`--gradient-frontdoor-card`).
- **Hover:** `--shadow-primary` + CTA ring.

**Quick link card (896:27853)**
- Panel: bg `--global-surface-subtle`, padding 12, radius 10, `--shadow-panel`, gap 12. Header "Quick links" 16/24 SemiBold.
- Grid: 5 columns, 12 gap.
- Card: white, 1px `--global-surface-subtle` border, radius 8, padding 13 (12 + border), height 132.
  - Content: 16px icon, title 14/20 Medium, description 11/16 secondary (fixed 32px high).
  - Pin button: 12px `pin` in a `--global-surface-subtle` circle (padding 4) at top-right.
  - Hover: bg `--inverse-5`.
  - The "Governance" title uses `--secondary-icon-default` as an accent.

**Interactive card (933:75455)**
- 254 wide, white, 1px border-subtle, radius 12, padding 12, gap 12, `--shadow-primary`.
- Contents: purple static chip, title 12/16 Medium, owner row (24px circle on `--inverse-5` + 12/16 tertiary name).

### 4.5 Chips and status badges (page 14:9)

**Static chip**
- Default size: height 24, padding 4px 8px, gap 4, 1px border, radius full, label 11/16 Medium, 16px leading icon.
- Small size: height 20, padding 2px 6px, 11/16 Regular, 14px icon.
- `Fill=false` drops the bg and keeps the border and text.

| Colour | bg | border | text |
|---|---|---|---|
| green (**On track**) | `--success-bg-subtle` | `--success-border-subtle` | `--success-text-default` |
| amber (**Alert**) | `--warning-bg-subtle` | `--warning-border-subtle` | `--warning-text-default` |
| red (**Off track**) | `--error-bg-subtle` | `--error-border-subtle` | `--error-text-default` |
| blue | `--primary-bg-subtle` | `--primary-border-subtle` | `--utility-primary-700` |
| gold | `--secondary-bg-subtle` | `--secondary-border-subtle` | `--secondary-text-default` |
| purple | purple-50 | purple-200 | purple-700 |
| violet | violet-50 | violet-200 | violet-700 |
| teal | teal-50 | teal-200 | teal-600 |
| lime | lime-50 | lime-200 | lime-700 |
| orange | orange-50 | orange-200 | orange-700 |
| pink | pink-50 | pink-200 | pink-700 |
| neutral | `--inverse-5` | `--global-border-subtle` | `--global-text-tertiary` |
| disabled | `--global-surface-disabled` | `--global-border-subtle` | `--global-text-disabled` |

The status mapping (On track = green, Alert = amber, Off track = red) is **(inferred)** from the chip colours. The screens confirm it:

- **Timeline table status cell:**
  - Pill height 24, padding 4px 8px, radius 999, 11/16 Medium, no border.
  - On track: `--success-bg-subtle` / `--success-text-default`.
  - Alert: `--warning-bg-subtle` / `--warning-text-default`.
  - Off track: in the screen it is #fff0f0 / #c03737 (raw hex). Use the error tokens.
- **Large status pill ("Current Portfolio Status"):**
  - Padding 6px 8px, radius 999, 1px border, 16px leading icon (`circle-x`, `circle-check`, `triangle-alert`), label 14/20 Medium.
  - Off track uses `--error-bg-subtle`, `--error-border-subtle` and `--error-text-default`.

**Interactive chip**
- Height 24, padding 4px 8px, radius full, 12/16 Medium.

| State | Background | Text |
|---|---|---|
| Default | `--secondary-bg-subtle` | `--global-text-secondary` |
| Hover | + `--inverse-5` overlay | |
| Selected | `--secondary-bg-bold` | white |
| Selected + hover | + `--inverse-10` overlay | |

**Filter chip**
- Height 32, 1px `--global-border-subtle`, radius full, padding 8, gap 8, bg `--global-surface-subtle`.
- Contents: 16px leading icon, 12/16 Medium `--global-text-secondary` label, 16px `chevron-down`.
- Focus: `--focus-ring`.

### 4.6 Buttons (page 13:5)

None of the buttons has a border. Focus is shown with `--focus-ring` (a 4px Primary 10% ring).

**Primary CTA**
- A pill containing a label and a trailing solid blue icon circle.
- Padding 4px 4px 4px 12px, gap 8.
- Pill bg `--primary-bg-subtle`, label `--global-text-primary`.
- Circle `--primary-bg-bold` with a white icon (white is **(inferred)**).

| Size | Height | Label | Icon circle |
|---|---|---|---|
| sm | 32 | 12/16 Medium | 24 (16px icon) |
| md | 36 | 12/16 SemiBold | 28 (16px icon) |
| lg | 40 | 14/20 SemiBold | 32 (20px icon) |

- Hover: pill `--primary-bg-raised`, circle `--utility-primary-600`.
- Disabled: pill `--global-surface-disabled`, label and circle #d3d3d3.
- Icon-only: just the circle, at 24, 28 or 32.

**Secondary / secondary-white / tertiary (Other CTA)**

| Size | Height | Padding | Label | Icon |
|---|---|---|---|---|
| sm | 24 | 4px 12px | 11/16 Medium | 14 |
| md | 32 | 8px 12px | 12/16 Medium | 16 |
| lg | 36 | 8px 16px | 14/20 Medium | 16 |

Labels are `--global-text-secondary` in every type (the screens use text-primary with 0.12px tracking on "Report builder"). Disabled is `--global-text-disabled`.

| Type | Default | Hover | Disabled |
|---|---|---|---|
| Secondary | `--global-surface-subtle` | `--global-surface-raised` | `--global-surface-disabled` |
| Secondary white | white | `--inverse-5` | `--global-surface-disabled` |
| Tertiary (ghost) | transparent | `--inverse-5` | transparent |

**Icon-only button:** 24, 28 or 32 square, padding 4 or 6, radius full.

**Usage (decided 11 Nov 2026):** the Primary CTA is for every primary action, including Add / Add New / Create and drawer-footer Save, Update and Done; secondary buttons for everything else. Add and create CTAs sit at the right end of their toolbar or header. Operating Model first shipped with secondary buttons (leading + icon) for primary actions and Add New on the left, because its pages were written without reusing the PMO and Planning toolbars; fixed the same day.

There is no pressed state and no separate "ghost" type; Tertiary covers that role.

### 4.7 Inputs and dropdowns (pages 14:7, 14:8)

**Input field**
- Layout: label, field, hint, stacked with gap 8. Width 320.
- Field: height 44, padding 12, gap 8, **radius full**, 1px `--global-border-default`, bg white.
- Label: 12/16 Medium secondary.
- Value: 14/20 Regular secondary. Placeholder: 14/20 `--global-text-disabled`.
- Hint: 11/16 tertiary.

| State | Field | Other changes |
|---|---|---|
| Focus | border `--primary-border-default` + `--focus-ring` | |
| Error | border `--error-border-default` | 16px `circle-alert` on the right; hint in `--error-text-default`; focus ring becomes `--focus-ring-error` |
| Read-only | bg `--global-surface-subtle`, no border | |
| Disabled | bg `--global-surface-disabled`, border subtle | text #d3d3d3 |

**Dropdown**
- Trigger: same as the input, with a 16px `chevron-down`.
- Menu panel: white, 1px border-subtle, radius 10, padding 8, gap 8, `--shadow-primary`, 8px below the trigger.
- Menu item: height 40, padding 12, radius full, 12/16 Regular.
  - Selected: `--secondary-surface`, text-primary.
  - Hover: `--inverse-5`.
- Multi-select checkbox: 16px, radius 4, bg #f9f5ed, border `--secondary-border-default`.
- Search inside the menu: height 36, pill, 12/16 placeholder tertiary.

### 4.8 AI elements (Daily Digest rail, 286:35292)

The AI elements page (15:30) is empty. Everything below comes from the finished screen.

**Rail panel**
- White, radius 10, `--shadow-icon-tile`, 328 wide, padding 12.
- Title "Daily Digest" 16/24 SemiBold. Sections stacked with a 16px gap.

**Insight card ("Portfolio Insights")**
- bg `--gradient-ai-digest`, radius 8, padding 12, gap 8.
- Header: 16px icon + 12/16 Medium text-primary.
- Insight rows: white, radius 8, padding 8 (16px vertical on the first row), gap 8.
  - A **12px `sparkle` (Lucide) icon**.
  - Text 12/16 Regular `--global-text-secondary`, with the **key phrase highlighted in 12/16 SemiBold `--ai-highlight-text` #351a8d**.
- Pager dots under the card: 44×6 **(styling inferred)**.

**Secondary rail cards ("Onboarding tips", "Thought for the day")**
- bg `--global-surface-subtle`, radius 12, padding 12, gap 8.
- Header: 16px icon + 12/16 Medium, with a 16px arrow on the right.
- Inner items: white, radius 12, padding 8, 11/16 secondary text (the quote uses 12/16 Italic).

**Floating AI assistant orb:** about 80px at the bottom-right of the canvas. It is a complex raster/vector asset; use a placeholder.

### 4.9 Alerts and toasts (page 15:24)

**Alert (589:3255)**
- Styles: Subtle and Colored. States: Default, Primary, Warning, Destructive, Success.
- Padding 20px 16px, gap 16, radius 12.
- 24px leading icon, title 18/28 Medium, 24px `x` close.
- The Colored style adds a **2px left border** and colours the title in the status text colour.

| State | bg | Colored border | Text / icon |
|---|---|---|---|
| Default | `--global-bg-subtle` | `--gray-400` | `--global-text-primary` / `--global-icon-default` |
| Primary | `--primary-bg-subtle` | `--primary-border-strong` | #0736bb |
| Warning | `--warning-bg-subtle` | `--warning-border-strong` | #b45309 |
| Destructive | `--error-bg-subtle` | `--error-border-strong` | #b91c1c |
| Success | `--success-bg-subtle` | `--success-border-strong` | #15803d |

**Toast / Notification (636:9691)**
- 400 wide, white, 2px left border in the status colour, radius 12, padding 16, `--shadow-2`.
- Header: 20px icon + 12/16 Medium status label + 20px `x`.
- Title: 18/28 SemiBold. Body: 14/20 Regular #2f2f2f.
- Optional CTA: a secondary pill.

### 4.10 Progress bar (from screens; page 15:25 is empty)

- Track: `--inverse-5` (rgba(11,11,11,.05)), radius 999. Height 8 for a simple bar, 16 for the schedule bar.
- Fill: `--utility-teal-600` #1d8477, radius 999.
- A "planned" marker is a 1px vertical line, 20 tall, at the planned position.
- Date labels below: 11/16 Regular tertiary, at each end.
- Caption: 11/16 Medium secondary ("76% of the planned budget spent").

### 4.11 Timeline / Gantt and tables (340:2222; page 15:27 is empty)

**Rows and borders**
- Rows are 40 high. Cell borders are 1px #eeeeee (raw hex; `--global-border-subtle` is the closest token).
- Name column: 160 wide, 11/16 Medium secondary, with ellipsis.
- Count badge: 16px, bg #f7f7f7, 10px `--secondary-text-default`.

**Bars and markers**
- Bars: 12 high, radius 4, `--success-bg-raised` (or the status bg-raised tokens).
- Milestones: 14px diamonds (squares rotated 45deg, radius 1).
  - Done: `--success-icon-default`. Upcoming: `--global-icon-light` with a white border.
  - Alert: `--warning-icon-default`. Off track: `--error-icon-default`.

**Period columns and markers**
- Week headers: 10/12.
- Holiday band ("Eid"): `--secondary-bg-raised` at 50% opacity.
- "Today" line: 2px `--secondary-border-default`.

**Legend**
- White, radius 6, padding 12, gap 12.
- 10px diamonds + 10/12 Medium secondary labels.

### 4.12 Side drawer, tooltip and avatar

The pages for all three (15:14, 15:16, 15:34) are **empty** in Figma.

- **Avatar:** the only reference is the header avatar (40px circle, `--surface-25`, initials 16/24 white). On light surfaces, use a 24px circle on `--inverse-5` with a 16px user icon (from the interactive card) or initials in 10/12 Medium `--secondary-text-default` on white (from the avatar chip).
- **Tooltip (inferred):** `--global-inverse-bg` #0b0b0b, white 11/16 or 12/16 text, radius 8, padding 6px 8px, `--shadow-primary`.
- **Side drawer (decided 11 Nov 2026, user: the Strategy & Horizon Scanning drawer is the one look for every module):** floating white panel inset 16 from the window (`--drawer-inset`), radius 16 on all corners (`--drawer-radius`), shadow `--drawer-shadow`, blurred scrim `--drawer-scrim` + `--drawer-scrim-blur`. Header: uppercase 11/16 SemiBold eyebrow in primary, title 20/26 SemiBold, sub-line 12/16 tertiary, round 32px icon buttons on the grey body colour. Body: grey (`--drawer-body-bg`) holding the content in a white card (radius 16, 1px `--drawer-card-border`, padding 20). Footer white with a top border. Widths: 560 (form), 720 (wide), 960 (record detail, Horizon Scanning). Implementations: `shared/drawer-host` and `shared/form-drawer` (Strategy & Horizon Scanning), `PmoDrawer` in `pages/pmo/framework/pmo-ui.ts` (every other module; sizes md 560, wide 720, xl 960; footer slot `[drawer-footer]` or `[drawer-foot]`), `pages/pmo/portfolio/drawer.scss`. `RoomDrawer` and `GrDrawer` are thin wrappers over PmoDrawer. Tokens in `styles.scss` (`--drawer-*`); the radius 16 is not on the Figma Spacing & Radius page (gap: the scale ends at 12 + full).

---

### 4.13 Filters (page Filter Components 1325:61311, read 25 Nov 2026)

Classes in DESIGN_SYSTEM.md "Filters". Values read with the Figma MCP (design context of each frame).

**Side drawer filter**
- Panel 480 wide, white. New effect "Shadow side drawer": `-4px 0 8px 0` Inverse 10% (`--shadow-side-drawer`).
- Header (1352:63216, 3 variants): padding 16, gap 12, 1px border-subtle bottom. 32px white icon tile (padding 8, radius 8, `--shadow-icon-tile`, 16px `list-filter` in primary). Title "Filters" 18/28 SemiBold, tracking -0.09. Applied chip: blue static chip ("3 applied", 11/16 Medium utility primary 700). "Clear all" 11/16 Medium error text. Close: 28px surface-subtle disc, padding 6, 16px `x`.
- Body: grey (`--global-bg-subtle`), padding 12, cards 8 apart.
- Footer (1352:63284, 2 variants): padding 16, 1px border-subtle top. Left: Reset, 14/20 Medium text-secondary with 16px `rotate-ccw`, padding 8/16, no fill. Right, 12 apart: Cancel (secondary, surface-subtle, padding 8/16, 14/20 Medium) and the Primary CTA "Show 128 results" (12/16 SemiBold, 28px blue circle with a 16px `save` icon). Variant 2 drops Reset.

**Filter group card** (Demo frames): white, radius 12, padding 12, gap 12. Header row gap 12: title 16/24 SemiBold tracking -0.08; optional "Clear" 11/16 Medium error text; 24px chevron disc (surface-subtle, padding 4, 16px `chevron-up` open, `chevron-down` closed).

**Controls inside a group**
| Control | Spec |
|---|---|
| Text toggle | Toggle group bg-subtle, padding 4, pill; segments min 48, padding 4/12, 12/16 Medium; selected `--primary-bg-bold`, white text |
| Dropdown single select | `.input`: 44 high, padding 12, pill, 1px border-default, 20px leading icon, 14/20 Regular text-secondary, 16px `chevron-down` |
| Chips multi selection | Interactive chips 24 high, padding 4/4/4/8, 12/16 Medium; default secondary-bg-subtle + white count badge; selected secondary-bg-bold, white text, count on subtle 15% |
| Boolean toggle | Rows 12 apart: 14/20 Regular text-primary label, switch 52×32 pill. On: primary-bg-bold, padding 4, 24px white knob. Off: gray-100, 2px border-default, padding 8, 16px icon-light knob |
| Dropdown multiselect | `.input` then removable interactive chips (secondary-bg-subtle, 12/16 Medium text-secondary, 16px `x`), wrapping 8 apart |
| Checkbox select | Rows: pill, padding 10/8/10/10, gap 8. Checkbox 20, radius 6: unchecked white with gray-300 border; checked secondary-bg-subtle, border secondary-icon-default, gold tick. Label 14/20 Regular (text-primary checked, text-secondary otherwise). Count badge 16 high, inverse-5, 10/12 tertiary |
| Owner select | As checkbox select, with an initials avatar or a status chip after the checkbox |
| Date range | Preset interactive chips (Last 7 days, Last month, Custom; selected = bold gold), then From / To fields 12 apart: label 12/16 Medium text-secondary, `.input` with 20px `calendar-days`, placeholder DD/MM/YYYY in text-disabled |
| Number range | Track 24 high: 6px bars border-subtle (radius 4) either side, selected part secondary-bg-bold, two 20px handles (white with a gold ring, read from the screenshot). From / To inputs with a unit prefix ("INR" 12/16 + 16px chevron, 1px border-default right edge, padding-right 8) then the value 14/20 |

**Filter trigger** (1376:66724): 32 high pill, padding 8, gap 8; 16px `list-filter`, "Filter" 12/16 Medium text-secondary, count badge, 16px `chevron-down`. Shown open/applied: primary-bg-subtle, 1px primary-border-default, `--focus-ring`.

**Popover multi-filter** (1376:66314, also 1376:66931 and 1377:67918): 640 × 480, white, 1px border-subtle, radius 12, `--shadow-primary`.
- Header: padding 12, 1px border-subtle bottom; toggle tab group (subtle 75%, padding 4; tabs 12/16 Medium, padding 6/6/6/12, selected white, with count badges) and "Clear all" right.
- Left list: 200 wide, padding 12, 1px border-subtle right. Items padding 10, radius 8, 12/16 Medium text-secondary; selected secondary-surface, text-primary; count 10/12 tertiary with no fill.
- Right: padding 12, gap 12. Search input padding 10, pill, 1px border-default, 16px `search`, 12/16 placeholder tertiary. Option rows as in checkbox select.
- Footer: 48 high, padding 12, 1px border-subtle top; "3 of 15 selected" 14/20 tertiary, "Clear" right.

**Gaps:** the Figma page has no hover, focus or disabled states for the drawer, groups or popover sections; the code uses the base rules (hover `--inverse-5`, `--focus-ring`). The range handle is an image in Figma; its ring colour is read from the render. The page's "Design note" frames hold placeholder text and are ignored.

## 5. Icons

- **The library is Lucide.** The Icons page (13:6) holds 1,694 Lucide symbols, 24×24 master size.
- Layer names used in the screens include `house`, `rocket`, `spline`, `chart-column-decreasing`, `clipboard-check`, `book-open`, `compass`, `settings`, `panel-left-open`, `panel-left-close`, `search`, `bell`, `arrow-right`, `sparkle`, `brain-circuit`, `pin`, `telescope`, `quote`, `history`, `shield-user`, `user-star`, `shapes`, `pyramid`, `bolt`, `circle-check`, `circle-x`, `triangle-alert`, `circle-alert`, `table-properties`, `notepad-text`, `layout-list`, `folder-tree`, `chart-column`, `book-open-text`, `chevron-down`, `chevron-right`, `ellipsis-vertical`, `calendar-clock` and `x`.
- **Sizes in use:**

| Size | Used for |
|---|---|
| 24 | Alerts |
| 20 | Navigation, header, card icon tiles, toasts |
| 16 | Tabs, buttons, card arrows, chips, inputs |
| 14 | Small chips, segmented control |
| 12 | Sparkle in insights, pin, `bolt` counts |

- **Stroke:** Lucide default 2px **(inferred; not exposed)**. Keep 2px at every size (no absolute stroke scaling) **(inferred)**.
- **Colour:** `--global-icon-default` on light surfaces, `--global-icon-subtle` for secondary icons, white (`--global-inverse`) on the dark shell and nav, and the status `*-icon-default` tokens for status icons.
- Use the Lucide icon font or SVG from cdnjs/jsdelivr. Do not use Figma asset URLs.

---

## 6. Usage rules written in the file

**Colour (Colors page)**
- "Base colors form the foundation of the product's visual identity. They are used across primary UI elements such as navigation, buttons, interactive states, and key highlights."
- The swatches show WCAG contrast. Primary 500 #1e79ff (4.01) and Secondary 500 #ba8938 (3.12) fail AA for text on white. Use Primary 800 #0736bb and Secondary 600 #a06c2e for text.

**Charts (Visual Direction 367:18305)**
1. **Pick by meaning.** Health status (on track, delayed, priority, risk) uses RAG, and "Nothing else may use RAG colours." One series means one colour from the rotation. Plan vs actual uses a light and a dark step of one hue. Ordered categories use one ramp from light to dark. Above/below a baseline uses two hues with a grey midpoint. Anything else uses the multi-series order.
2. **Allowed colours:** Violet 200–500, Purple 200–400, Cyan 200–500, Blue 300, Secondary (bg default → border strong), Orange 50–200, Gray 300/400.
   - **Not allowed:** Citrus/lime (too acidic), Yellow (collides with RAG amber), Orange 300+ (reads as Alert), Utility Primary (charts disappear into it), and anything above 500.
3. **Single-series rotation:** Violet 400 #9793e6 → Cyan 300 #79dcd6 → Sec border default #ca9f49 → Purple 400 #cc90e2 → Blue 300 #98c7f8 → Orange 200 #fed7aa. Single-series charts have no legend; the card title names the measure.
4. **Multi-series:**
   - "Always pair a cool token with a warm one." Safe pairs: Violet 400 + Sec border default, Violet 400 + Orange 200, Cyan 400 + Sec border default.
   - Order for 3–5 series: **Violet 400 · Sec border default · Cyan 300 · Orange 200 · Purple 400**.
   - Series caps: 5 for bars, stacks and lines; 4 for donuts and pies; 2 for scatter and bubble. Overflow goes into "Other" (Gray 400 #a3a3a3), which is always last.
   - A series keeps its colour, so filtering never repaints. Never use two 300-step colours together.
5. **Ramps:** Violet 200→500; Secondary bg default → border subtle → border default → bg bold; Cyan 200→500. With three stages, use 300/400/500.
6. **Plan vs actual:** Plan is Violet 300 #b2b4ef, dashed or outline. Actual is Violet 500 #8579dc, solid.
7. **Baseline:**
   - Above: Secondary border strong (large) or border default (small).
   - Below: Violet 500 (large) or Violet 300 (small).
   - Midpoint: Gray 300.
   - No red or green unless it is a status verdict.
8. **RAG:** "Never lighten, re-tint or reuse it as 'series 3'." Keep Orange 200 and Secondary tan out of any chart that shows RAG. "Status always has a text label, never colour alone."
9. **Readability:**
   - Value labels are required, because all pastels are under 3:1 contrast on white.
   - Any chart with 2+ series has a legend.
   - Legends and value labels use Global/text tokens, never the series colour.
   - Gridlines use `--global-border-subtle`; axes use `--global-border-default`.
   - On the navy banner, use the 300–400 steps.
10. **Chart card (Chart Library 15:26):** white, radius 24, padding 16, gap 12, `--shadow-2`. Axis and legend text is 10/12 Regular `--global-text-secondary`. Legend items have padding 4 and gap 4, with a 16px swatch.
    - The bar chart in the 340:2222 screen uses `--utility-teal-600` and `--utility-orange-500`, and the chart-widget component uses `--utility-primary-300` at 80% opacity. Both pre-date these rules.
    - A legacy "Colors Guidelines" frame (Segoe UI) conflicts with these rules. **Follow Visual Direction.**

**Components (page notes, verbatim)**
- Buttons: "Each button variant communicates a different level of importance…"
- Tabs: "Tabs allow users to navigate between related sections of content within the same interface."
- Inputs: "Input states communicate system status and user interaction through visual cues such as focus, validation, helper text, and error messaging."

---

## 7. Known discrepancies and gaps

1. **"Cyan" has no variable.** The frames that the chart rules call Cyan are bound to the **Teal** tokens, so Cyan 300 is taken as Teal 300 #79dcd6 **(inferred)**. The rule text also says "no teal ramp", which contradicts this.
2. **Blue ramp:** only Blue 300 #98c7f8 is exposed.
3. **Swatch fills that differ from their labels.** The CSS block uses the labels and variables.
   - Teal 600: swatch fill #0d8f8c, label and variable #1d8477.
   - Purple 50/100: fills #fcf6fd and #f6ecfb.
   - Pink 50: fill #fef2f3.
4. **Brand colour.** `Global/brand primary` is #0736bb (Primary 800). The dark nav uses 900/950.
5. **Off-track colours in the screen.** The 340:2222 table uses raw #fff0f0 / #c03737 for Off track. Use the error tokens instead.
6. **Selected state in the 286:35292 nav** uses an older style (`--subtle-15` bg with a `--primary-surface` bar). The component uses `--secondary-brand-25` with a #e5d4a3 bar. Follow the component.
7. **Header icon background:** the component says `--surface-15`; the screens use `--surface-10`.
8. **Empty pages:** Side drawers, Tooltips, Avatar, AI elements, Effects, Progress Indicators and Tables have no nodes. Their specs above come from the screens or are inferred.
9. **Not exposed in Figma:** a blur token (only raw values 24 and 4 appear), an icon stroke width, a scrim/overlay colour, breakpoints below 1440, a pressed button state, and a selected filter-chip state.
10. **Shell background:** the dark shell depends on a raster image blended with a gradient. `--gradient-shell` alone is an approximation.
11. **Planning & Performance build (5 Nov 2026): components the design system lacks**, built from existing tokens and flagged here:
    - removable chip (co-owners, stakeholders, recipients, filter chips): a static chip with a small `x` button;
    - menu / popover (row "More" menus): the §4.7 dropdown menu panel;
    - confirm dialog (delete): an inline "Delete? Delete / Cancel" in the row;
    - master–detail list item (plan objectives, configuration left menus): the SDZ side nav `.ds-snav` with `.ds-snav__link` rows (§3.1; the PMO `.side-nav` pattern was retired 17 Nov 2026);
    - expandable table row (Planning Register): an icon button with `aria-expanded` and a grey `ds-subsection` detail row;
    - table totals row (`tfoot`), tree checklist (mandatory plans) and part-ticked checkbox;
    - multi-select dropdown with search; searchable select for long lists (119 business units) — `app-select` has no search;
    - bubble chart and two-part split bar (Investment Review and Prioritisation): inline SVG on the chart rules' series colours;
    - "Overdue" marker: `ds-chip--red ds-chip--sm`; a Retire icon (none registered; `eye-off` used).
    - `shared/select.ts` (`app-select`) still uses raw hex in its own styles.
12. **Modal / confirm dialog (Planning actions audit, 6 Nov 2026):** the sandpit uses centred modals for Add/Edit forms and delete confirmations. The SDZ "Modals / popups" page is not specified in this file, so Planning & Performance has local modals (`BpModal` in `pages/planning/profile/bp-shared.ts` and `config/bp-ui.ts`, `PpModal` in `investment/investment-ui.ts`, `PpNoteModal` in `register/register-ui.ts`) built from the side drawer's tokens (white, radius 12, `--shadow-2`, `--inverse-50` scrim). Replace them with one shared `.ds-modal` once the Figma page is read. Also missing: a people multi-picker (built as select + removable avatar chips) and a donut gauge (Strategic Alignment Score).
13. **Popup vs side drawer in Planning & Performance (decided 10 Nov 2026, follows the sandpit):** centred **popups** for adding or editing a single record (Add/Edit Objective, Output, BAU Activity, Capability, Risk, Strategic Driver, Key Document, Workforce row, KPI quick add "Add New KPI", KPI Category/Dimension, every BP Configuration list, User Access people, Add to Plan picker, Shortlist/Reject comment, plan Approve/Endorse/Request Info note) and for **delete confirmations**. **Side drawers** where the sandpit uses a side panel: Create Thematic/Business Plan (Setup | Workflows), the KPI drawer, "Filter by" panels, Comments, Attachments, Activity Log and the expanded KPI table.
14. **No accordion / collapsible component.** The SDZ file has none (search 16 Nov 2026 found accordions only in other libraries). `.ds-collapse` fills the gap with SDZ tokens; replace it if the file adds one.
15. **Navigation gaps (UI audit phase 2, 17 Nov 2026)**, built from SDZ tokens and registered in DESIGN_SYSTEM.md as Gap: base rule: a side-nav sub-line `.ds-snav__sub` and flat-menu group label `.ds-snav__heading`; a count inside a toggle segment `.ds-toggle__count`; a one-line scrolling tab row `.ds-tabs--scroll`; the page header `.ds-page-head` (32px back button, h1 20/24, optional meta line, actions right); the in-page back link `.ds-back-link`; the Manage my work summary tab cards. Replace them if the file adds equivalents.

16. **Removable chip (UI audit phase 4, 17 Nov 2026).** The Chips & Filters page has no remove control. Built as `.ichip--remove` (interactive chip, 2px right padding) with a trailing `.ichip__x` button (20px round, transparent, hover `--inverse-5`, focus ring); a whole-button chip that clears a filter carries a trailing 12px x icon instead. Plain static labels in Strategy & Horizon Scanning stay white: `.ds-chip--neutral.ds-chip--unfilled` (user, 17 Nov 2026).

17. **Profile menu and role switcher (21 Dec 2026).** The Header & Footers page draws the user block (name, role, avatar) but no menu. Every SDZ product needs one, and the Control Tower shell and the SPMO product had each built it with the same class names but different sizes, label case and behaviour. Now one Gap: base rule (§4.2, registry *Shell and navigation*). Token gaps: there is no presence ("online") token, so the avatar dot uses `--success-icon-subtle`; no `--error-icon-default`, so the Log out icon takes `currentColor` (`--error-text-default`); no avatar size tokens (36 in the menu, 40 in the header). Ask the design owner to add the menu, a presence colour and avatar sizes to Figma.