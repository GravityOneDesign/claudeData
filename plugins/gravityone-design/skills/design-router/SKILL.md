---
name: design-router
description: Use at the start of ANY request to create something interactive or visual for a screen - a prototype, mockup, wireframe, interactive page, web app, dashboard, landing page, UI component, HTML artifact or clickable demo - before choosing any colours, fonts or layout. Asks whether the work is for SDZ and whether it should follow the SDZ design system, then loads the right design system. Not for documents, reports or presentations.
---

# Design router: ask before building

GravityONE keeps its design systems in this plugin. Before building anything interactive, find out which one applies. Don't guess from the topic: a strategy dashboard isn't automatically SDZ.

## Step 1: check whether it's already decided

Skip the questions and follow the stated system when any of these is true:

- The current repo's `CLAUDE.md` names a design system (for example the SDZ Control Tower repo mandates the SDZ Figma file).
- The person already said in this conversation which design system to use, or that none applies.
- The person is editing an existing prototype that already uses a design system (its CSS links `sdz.css`, for example): keep that one.

## Step 2: ask, before any design work

Ask these as one short exchange (use the question tool if you have one), then wait for the answer:

1. **Is this related to SDZ (StrategyDotZero)?** Yes / No
2. Only if yes: **Should it follow the SDZ design system?** Yes (recommended) / No, I want a different look

Do not write files, pick colours or start a layout until they answer.

## Step 3: act on the answer

| Answer | Do this |
|---|---|
| SDZ, follow the SDZ design system | Load the `sdz-design-system` skill and build from its `starter.html` and `sdz.css`. Its rules override any other design skill (Hallmark, UI UX Pro Max and the like). |
| SDZ, but not the design system | Confirm once that they want to depart from it, note it at the top of the file ("Not on the SDZ design system, by request"), then use whatever look they ask for. |
| Not SDZ | No GravityONE design system is packaged for this yet. Ask whether they have a brand or reference to follow; otherwise use your normal approach. Say which you chose. |

## Scope

- Applies to prototypes and interactive creations only. Documents and presentations have their own references (to be added to this plugin later).
- One question per piece of work, not per file or per edit.
