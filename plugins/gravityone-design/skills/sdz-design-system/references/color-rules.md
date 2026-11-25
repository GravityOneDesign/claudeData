# SDZ colour rules

From the Figma page Colors, frame "Color UI rules" (node `1219:40409`), read 25 Nov 2026. Token values are in `tokens.md` §1.

| Colour family | Role | Use it for | Tokens |
|---|---|---|---|
| Primary (blue) | Main brand identity and emphasis | Main theme imagery and effects; CTA accents (the solid circle behind CTA icons, primary icons); active and focused input fields; icons inside primary components; main side navigation; lighter shades for card backgrounds and brand highlights | `--primary-*`, `--utility-primary-*` |
| Secondary (gold) | Supporting brand accent | Icons inside secondary components; secondary tab underline and accents; selection marks in third-level side navigation; selected chips and other selection states | `--secondary-*`, `--utility-secondary-*` |
| Supporting neutral (blue-grey) | Backgrounds and surfaces | Page and section backgrounds; surface fills for containers; neutral CTA fills; card backgrounds and depth | `--global-bg-*`, `--global-surface-*`, `--utility-neutral-*` |
| Status | State of an element or process | Red for errors and negative states; amber for warnings and things needing attention; green for success and positive states. Always the same meaning | `--success-*`, `--warning-*`, `--error-*` |
| Utility (violet, purple, teal, orange, lime, pink, blue) | Data and categorisation | Label chips; series and categories in graphs and charts; other elements that need colour difference beyond primary, secondary and status | `--utility-*` |
| Grey shades | Neutral UI hierarchy | Primary, secondary and supporting text; disabled text, icons and elements; default, subtle and supporting icons; neutral details with no brand or status meaning | `--global-text-*`, `--global-icon-*`, `--global-border-*`, `--gray-*` |

Rules that follow from it:

- Never use a status colour for a category, or a utility colour for a status.
- Gold marks selection and secondary navigation; blue marks the primary action and brand. Don't swap them.
