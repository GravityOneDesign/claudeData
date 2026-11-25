# claudeData

GravityONE's shared library for Claude: design systems, templates and skills, packaged as a Claude Code plugin marketplace. Rules for what goes here and when to use it: [GravityONE shared AI library](https://claude.ai/artifact/9JvU8ZF2izN6xHoqaPiZKF).

## What's in it

| Plugin | Skills | What it does |
|---|---|---|
| `gravityone-design` | `design-router` | When someone starts a prototype or anything interactive, Claude first asks: is this for SDZ, and should it follow the SDZ design system? |
| | `sdz-design-system` | The SDZ design system: `sdz.css` (all tokens and components), a starter page, the component registry, token specs and colour rules |

Documents and presentations: references to be added later.

## Install

In Claude Code:

```
/plugin marketplace add GravityOneDesign/claudeData
/plugin install gravityone-design@gravityone
```

Restart Claude Code after installing. To update later: `/plugin marketplace update gravityone`.

If the repo is private, you need read access to `GravityOneDesign/claudeData` on GitHub.

### Claude.ai and Claude desktop chat

Plugins from this repo reach Claude Code only. For claude.ai chat and Claude desktop, an Owner (Taruun or Manish) uploads each skill folder as a zip under Organization settings > Plugins & skills, which gives it to every member. `design-router` and `sdz-design-system` were uploaded on 25 Nov 2026.

The zips must have the skill folder at the top with `SKILL.md` inside, and forward-slash paths. Windows' built-in zip (Explorer "Compress" and PowerShell `Compress-Archive`) writes backslashes, so build them with `zip -r` (macOS, Linux, WSL) or 7-Zip. They go in `dist/`, which git ignores.

## Layout

```
.claude-plugin/marketplace.json        the marketplace (name: gravityone)
plugins/gravityone-design/
  .claude-plugin/plugin.json
  skills/design-router/SKILL.md
  skills/sdz-design-system/
    SKILL.md
    assets/        sdz.css, starter.html, images
    references/    registry.md, tokens.md, color-rules.md, figma-changes.md
```

## Updating the SDZ design system

The source is the SDZ Figma file (`GOoqbxrNv9TxD8dmxoZ7O5`) and its reference implementation, the SDZ Control Tower repo. Change things there first, then re-package:

1. In SDZ Control Tower, update `DESIGN_SYSTEM.md`, `DESIGN_TOKENS.md` and `app/src/styles.scss`.
2. Compile the CSS into this repo:
   `app/node_modules/.bin/sass --no-source-map app/src/styles.scss <claudeData>/plugins/gravityone-design/skills/sdz-design-system/assets/sdz.css`
3. Reapply the post-compile edits (noted in the header of `sdz.css`): make `url('/…')` asset paths relative, and widen `app-icon` selectors to `:is(app-icon, svg.lucide)`.
4. Copy `DESIGN_SYSTEM.md` to `references/registry.md` and `DESIGN_TOKENS.md` to `references/tokens.md`, keeping the source note at the top.
5. Open `assets/starter.html` in a browser to check it still renders.
6. Record Figma changes in `references/figma-changes.md`, bump `version` in `plugin.json` and `marketplace.json`, and open a pull request.
7. After it merges, rebuild the changed skill's zip and upload it again in claude.ai (Organization settings > Plugins & skills). claude.ai doesn't sync from this repo.

## Adding something new

Follow the vetting checklist in the shared AI library page, then open a pull request. One plugin per area (design, documents, presentations); one skill per job.
