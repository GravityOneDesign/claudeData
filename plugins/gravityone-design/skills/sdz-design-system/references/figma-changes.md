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
| Filter Components page | New page (`1325:61311`): triggers and applied filters, filter controls (search, dropdowns, tree select, date and number ranges, toggles), containers, side drawer filter, popover multi-filter | **Not packaged yet.** For filters, read this page in Figma first; until it's in the registry, treat any new filter pattern as a gap |
| Color UI rules | New frame on Colors (`1219:40409`) | Added as `color-rules.md` |
| Type style names | Sizes moved up one name: Text lg = 14/20, Text xl = 16/24, Text xxl = 18/28 (16/24 tracking -0.08, 18/28 tracking -0.09) | Sizes are unchanged, only names. `tokens.md` §2 still uses the old names (Text md = 14/20, Text lg = 16/24, Text xl = 18/28) |
| Shadow side drawer | New effect: `-4px 0 8px` Inverse 10% | Not in `sdz.css` yet; side drawers use the `--drawer-*` tokens |

## To do (in the SDZ Control Tower repo, then re-package)

- Register the Filter Components page in `DESIGN_SYSTEM.md` and build its shared classes.
- Rename the type styles in `DESIGN_TOKENS.md` §2 to the new Figma names.
- Add `--shadow-side-drawer` and decide whether drawers use it.
