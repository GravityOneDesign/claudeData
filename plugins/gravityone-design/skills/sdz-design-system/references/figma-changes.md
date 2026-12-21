# Figma changes since the tokens were captured

Checked 25 Nov 2026 against the SDZ Figma file (`GOoqbxrNv9TxD8dmxoZ7O5`). `tokens.md` and `registry.md` were written from the file between 2 and 17 Nov 2026.

## Unchanged

- Colour values: the 50 or so colour variables the Filter components frame uses (global, primary, secondary, status, transparent layers, some utility steps) all match `tokens.md` §1. Utility ramps not used on that frame were not re-read.
- Spacing and corner scales, Shadow subtle and Shadow primary.
- Font: DM Sans (the file now also names it `Font/Brand` for display styles).

## Changed or new

| What | In Figma now | Status in this package |
|---|---|---|
| Visual Direction page | Renamed "Visual Direction (For testing only)" (`285:35266`) | Don't take styles from it |
| Filter Components page | New page (`1325:61311`): side drawer filter, popover multi-filter, and a working area of filter patterns | **Packaged 25 Nov 2026:** registry "Filters", tokens §4.13, `sdz.css` `.ds-filter-*` classes, `assets/filters.html`. The working area on the left of the page ("Filter patterns", `1337:62370`: tree select, applied-filter bars, other containers) is not packaged; treat those as gaps |
| Color UI rules | New frame on Colors (`1219:40409`) | Added as `color-rules.md` |
| Type style names | Sizes moved up one name: Text lg = 14/20, Text xl = 16/24, Text xxl = 18/28 (16/24 tracking -0.08, 18/28 tracking -0.09) | Sizes are unchanged, only names. `tokens.md` §2 still uses the old names (Text md = 14/20, Text lg = 16/24, Text xl = 18/28) |
| Shadow side drawer | New effect: `-4px 0 8px` Inverse 10% | `--shadow-side-drawer`, used by `.ds-filter-drawer`. Other drawers keep the `--drawer-*` tokens |
| Toggle tab group | Component `869:60725`: track Subtle transparent 75% (#e9edf3bf), Medium in both states, gap 6, selected icon primary blue | **Packaged 16 Dec 2026:** `.ds-toggle` now follows the component (was `--global-bg-subtle`, Regular unselected); new token `--subtle-75`; tokens §4.3 |

## To do (in the SDZ Control Tower repo, then re-package)

- Rename the type styles in `DESIGN_TOKENS.md` §2 to the new Figma names.
- Package the "Filter patterns" working area once it's final.
