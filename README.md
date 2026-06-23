# Rollstack Design Generator

Generate on-brand **Rollstack** graphic assets (banners, booth panels, two-pagers, carousels)
directly into Figma — from the **Claude Code chat interface**. No app, no server: the brand
rules and the workflow live in this repo, and Claude Code does the work.

---

## Use it

Open this folder in Claude Code, then either:

- **Run the guided skill:**
  ```
  /rollstack-design
  ```
  It walks you through seven inputs — destination Figma file → design brief → inspiration
  screenshots → format → industry illustration → single/carousel → caption — then extracts the
  real elements from the Rollstack source library and rebuilds them into your file.

- **Or just ask in plain language**, e.g.
  *"Make a Finance banner in Figma file `<key>` about our Looker→Slides launch, carousel of 3,
  and write a caption in our brand voice."*
  The project `CLAUDE.md` auto-loads the brand rules, so ad-hoc requests stay on-brand.

---

## Prerequisites (per machine)

1. **Claude Code**, signed in. Each person's runs bill to their own subscription. Opus is best
   for this (set with `/model`).
2. **Figma plugin + Figma login** — the `figma@claude-plugins-official` plugin available in
   Claude, and a Figma account authenticated. The plugin is enabled for this project via
   `.claude/settings.json`.
3. **Figma file access:**
   - **Write** access to whatever destination file you point it at (any file you own).
   - For **exact reproduction**, **view** access to the Rollstack source library
     (`figma.com/design/qqVEp1a4Ni6adEItafRGLv`). Without it, you can still use **fallback**
     ("build from design language") mode, which needs no source file.

> **Figma seat note:** lower seats (e.g. a View seat) throttle the Figma MCP to roughly one call
> per window, so exact runs may hit the rate-limit gate quickly. See
> `.claude/rule/graphic-design-language.md` §5 / §5a.

---

## Repo layout

| Path | What it is |
|---|---|
| `.claude/skills/rollstack-design/` | the guided `/rollstack-design` skill |
| `.claude/rule/` | brand voice + graphic design language (the source of truth) |
| `.claude/settings.json` | enables the Figma plugin for this project |
| `CLAUDE.md` | auto-loaded context — workflow + brand principles |
| `outputs/` | (gitignored) generated artifacts, if any |

No API keys or auth live in this repo — authentication is your local Claude + Figma login.

---

## How generation works

**Default — exact reproduction.** Extract the real elements from the source library and rebuild
them node-for-node into your destination file, swapping only copy / illustration / caption.
Never approximates a lookalike; never redraws the logo.

**When Figma is throttled.** If the source genuinely can't be reached after a few spaced
retries, the skill stops and offers a choice — **Stop**, or **build from the design language**
(a labeled, brand-faithful approximation from the tokens only). It never approximates without
your explicit say-so. Details in `.claude/rule/graphic-design-language.md` §5a.
