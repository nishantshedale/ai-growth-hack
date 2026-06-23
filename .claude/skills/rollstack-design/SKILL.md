---
name: rollstack-design
description: Generate an on-brand Rollstack graphic asset (banner, booth panel, two-pager, or carousel) directly in a Figma file, from chat. Walks through destination → brief → screenshots → format → illustration → single/carousel → caption, then extracts the real elements from the Rollstack source library and rebuilds them into the destination file. Use whenever someone wants to create a Rollstack design / visual / banner / carousel in Figma.
---

# Rollstack Design (chat)

Guided generator for Rollstack graphic assets. Collect seven inputs, then build the
asset in the user's Figma file using the real design system. Source of truth:
`.claude/rule/graphic-design-language.md` and `.claude/rule/brand-voice.md`.

## Step 1 — Intake (ask these in order; don't assume)

Ask the user for each input for 1–7, always `AskUserQuestion` for all except 2. 2 is the brief where you ask user to type and provide a detailed description of what to make.
Don't proceed until you have all from 1 through 7 below.

1. **Destination Figma file** — a `figma.com/design/<key>/…` URL (or a raw file key). Required.
2. **Design brief** — what to make (audience, message, vibe, any required copy). Required.
3. **Inspiration screenshots** — optional file paths to reference for feel (not pixels).
4. **Format** — one of:
   - `banner` — Banner / social square, 1600×1600
   - `booth` — Booth panel, 938×1404
   - `twopager` — One/Two-pager, 2448×3168
5. **Industry illustration** — `None`, or one of: Energy, Finance, Retail, Healthcare,
   Technology, Manufacturing.
6. **Single or carousel** — if carousel, how many frames (2–10).
7. **Caption** — either the user provides one, or you write one to `brand-voice.md`.

Echo the collected brief back in one short summary before building.

## Step 2 — Build (EXACT reproduction, the default)

Read `.claude/rule/graphic-design-language.md` (esp. §5) and `.claude/rule/brand-voice.md`
first. Then follow the **extract-then-rebuild** workflow:

- Extract the real elements FROM the source library (file key `qqVEp1a4Ni6adEItafRGLv`):
  Banner → `Banners Selection` (3016:18080), Booth → `Booth Design 1/2`,
  Two-pager → `2 Pagers` (3016:21480), illustration → `Illustrations` (3017:27643).
- Rebuild node-for-node INTO the destination file; swap only the copy/illustration/caption.
- Reproduce actual elements — never eyeball a lookalike, never redraw the logo or a vector
  that can be read from the source.
- Keep it to a small number of deliberate Figma calls (ideally one extract, one rebuild);
  space them out if throttled. Read the `figma-use` skill before any `use_figma` write.
- For a carousel, build N sibling frames left-to-right with one narrative beat per frame
  (hook → build → payoff/CTA) and rotate the five gradient moods.
- Caption: use the user's verbatim, or write one to `brand-voice.md` and place it as a
  text/notes block near the asset.

## Step 3 — The throttle gate (if Figma is rate-limited)

Lower Figma seats throttle to ~one call per window. If reads/writes stay blocked after a few
spaced retries so you genuinely can't extract from the source, **do not approximate and do not
retry forever**. Stop and surface the choice to the user (this is `graphic-design-language.md`
§5a):

- **Stop** — abandon the run; nothing is generated.
- **Build from the design language** — only if the user explicitly picks this, enter
  approximation mode. Don't touch the source file (every call will fail) — but that locks you
  out of its *irreproducible* parts only (real logo, illustrations, exact geometry, product
  image fills), **not** §1–§4. Rebuild the full captured system, not just type:
  - **Type & color (§1–§2):** DM Sans Bold headline / Medium body, line-height 120%,
    letter-spacing 0; `#003D57` headline on light / white on dark; one of the five
    sky-`#E5F4FB`-anchored gradient moods.
  - **Canvas (§3):** the exact format size — banner 1600×1600, booth 938×1404,
    two-pager 2448×3168.
  - **Composition (§4):** pick a register (light pastel/white, or dark navy with bright
    blue/cyan accents + big stat); let one big headline or number own the layout; place a real
    product screenshot as proof if the brief supplies one (don't fabricate); flat
    single-concept tile for any named industry; generous spacing, never crowd the headline.
  - Minimize Figma calls (ideally one write). Use a labeled DM Sans Bold "Rollstack" wordmark
    as the logo placeholder, and clearly label the result a brand-faithful **approximation**.

## Step 4 — Confirm

End with: the destination Figma URL, the format/mode you built, and the caption (verbatim or
the one you wrote). If you used approximation mode, say so plainly and note the logo needs
swapping.

## Principles (always)

- "Last mile" is the signature metaphor. Name specific BI tools (Tableau, Power BI, Looker),
  people, and metrics — never vague. Avoid "revolutionize, disrupt, synergy, leverage,
  empower, solutions." Short sentences, em dashes, concrete proof, clear CTA.
- Light register: `#003D57` headlines on pastel/white. Dark register: white headlines on
  navy with bright blue/cyan accents and big stat numbers.
