# Rollstack — Design Generation (Growth Hack)

This project generates on-brand **Rollstack** graphic assets (banners, booth panels,
two-pagers, carousels) directly into Figma, from the Claude Code chat interface. Rollstack
automates the "last mile" of analytics — turning BI dashboards into slides, docs, and reports.

Two ways to generate, both from chat:

- **`/rollstack-design` skill** — a guided flow that collects seven inputs and builds the asset.
- **Plain language** — just ask ("make a Finance banner in Figma file X about …"). This file
  ensures the brand rules below load for any request in this folder.

## Rules (the source of truth — read these before generating)

- **`.claude/rule/brand-voice.md`** — tone, vocabulary, sentence rhythm, structural templates,
  do/don't cheat sheet. Follow for all copy and captions.
- **`.claude/rule/graphic-design-language.md`** — the visual system: typeface (DM Sans), colors
  (`#003D57`, sky `#E5F4FB`), the five gradient moods, canvas sizes, and the **extract-then-
  rebuild** workflow (§5) plus the **throttle gate** (§5a). This governs every visual asset.

## How generation works

**Default — exact reproduction.** Extract the real elements from the Rollstack source library
(`figma.com/design/qqVEp1a4Ni6adEItafRGLv`) and rebuild them node-for-node into the user's
destination file, swapping only copy / illustration / caption. Never approximate a lookalike,
never redraw the logo. Keep to a few deliberate Figma calls (ideally one extract, one rebuild).

**When Figma is throttled.** Lower seats cap the Figma MCP to ~one call per window. If the
source genuinely can't be reached after a few spaced retries, **don't approximate silently and
don't retry forever** — surface the choice (§5a): **Stop**, or **build from the design language**
(a labeled, brand-faithful approximation from the tokens only, no source reads). Only enter
approximation mode if the user explicitly picks it.

## Key principles

- **"Last mile"** is the signature metaphor — use it.
- Always name specific tools (Tableau, Power BI, Looker), specific people, specific metrics.
  Never be vague.
- Confident, founder-y, warmly technical — never corporate-stiff or hype-driven.
- Avoid: "revolutionize," "disrupt," "synergy," "leverage," "empower," "solutions."
- Short sentences. Em dashes. Concrete proof points. Clear CTAs.
- DM Sans, line-height 120%, letter-spacing 0; heading `#003D57` on light / white on dark;
  sky `#E5F4FB`-anchored gradients; one big headline or number owning each asset.

## Engine settings

Generation uses your current Claude Code session's model and effort. Set them with `/model`
(Opus is best for the reasoning-heavy Figma layout work) before running `/rollstack-design`.
