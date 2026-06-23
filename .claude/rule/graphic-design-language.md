# Rollstack — Graphic Design Language

Visual system learned directly from the **"Graphic Design Guidance"** page in the *Rollstack-Assets* Figma file
(`figma.com/design/qqVEp1a4Ni6adEItafRGLv`, node `3006-24712`). This is the source of truth for *graphic* assets — banners, booth panels, one/two-pagers, illustrations, and social references. It pairs with `brand-voice.md` (words) and complements any HTML-skill theming.

> Token values below were extracted from the file's own "Styles" frames (Headings Font + Gradients+Colors). Treat them as canonical. Where they differ from older hardcoded values, **prefer these**.

---

## 1. Typography

**One typeface: `DM Sans`.** Two weights in active use:

| Weight | Use |
|---|---|
| **DM Sans Bold** | Headlines, big stat numbers, emphasis |
| **DM Sans Medium** | Subheads, body, supporting copy |

Type rules baked into the file:

- **Line height: `120%`** on headings (set explicitly — don't leave at auto).
- **Letter spacing: `0%`** (no tracking adjustments).
- Headlines scale large and confident — the reference heading sits at ~120px on a 894px artboard, i.e. headlines are deliberately oversized relative to their frame.
- **Heading color: `#003D57`** (deep teal-navy) on light backgrounds; **`#FFFFFF`** on dark/navy backgrounds.

When generating any graphic asset, set the font to DM Sans, weight Bold for the headline and Medium for everything else, line-height 120%, letter-spacing 0.

---

## 2. Color & gradient system

### Anchor colors
| Role | Hex |
|---|---|
| Deep teal-navy (primary heading / dark surface) | `#003D57` |
| Sky (the universal gradient anchor) | `#E5F4FB` |
| White | `#FFFFFF` |

`#E5F4FB` ("sky") is the connective tissue — **four of the five gradients resolve into it**, so light assets share a common cool base.

### The five gradient "moods"
All are **linear gradients**. Use them as soft, low-contrast backgrounds for cards, banners, and section panels — never as loud focal elements.

| Mood | Stop 1 | Stop 2 | Feel |
|---|---|---|---|
| **Mint** | `#E6F7ED` | `#E5F4FB` | fresh / growth |
| **Cream → Sky** | `#FFFBE5` | `#E5F4FB` | warm-neutral |
| **Pink → Sky** | `#FEF0F8` | `#E5F4FB` | soft / approachable |
| **Lilac → Sky** | `#F1F1FE` | `#E5F4FB` | calm / premium |
| **Cream → Peach** | `#FFFBE5` | `#FFE5E4` | warm (the only fully-warm one) |

Rotate moods to differentiate personas or topics while keeping the family coherent. Default to a sky-anchored mood unless warmth is wanted, then reach for Cream → Peach.

> These pastels are the *light* register. Dark assets (e.g. announcement banners) invert to a `#003D57`-family navy field with white type and bright blue/cyan accents — see §4.

---

## 3. Asset formats (canvas sizes observed)

Match these aspect ratios so output drops cleanly into the asset library:

| Asset | Dimensions (px) | Ratio |
|---|---|---|
| **Banner / social square** | 1600 × 1600 | 1:1 |
| **Booth panel (standard)** | 938 × 1404 | ~2:3 portrait |
| **Booth panel (tall / hero)** | 938 × 2342 or 1875 × 2809 | tall portrait |
| **One/Two-pager** | 2448 × 3168 | ~Letter portrait (≈ 8.5:11) |
| **Industry illustration tile** | ~652 × 502 | landscape icon |
| **Hero illustration** | 784 × 1093 | portrait |
| **"Trusted by …" lockup** | 784 × 532 | landscape |

---

## 4. Visual style (from the reference assets)

- **Two registers, one family:**
  - *Light* — white or pastel-gradient background, `#003D57` headlines, generous whitespace, embedded product/dashboard screenshots, clean grid.
  - *Dark* — deep navy field, white headlines, bright blue/cyan accents and product UI cutouts (used for high-impact announcements like "New Hires," "$11M," milestone posts).
- **Big numbers as hero elements** — stats (`$11M`, `5,000+`) are set huge in DM Sans Bold and carry the layout.
- **Product is the proof** — real slide/deck/dashboard screenshots are shown rather than described. Show the artifact.
- **Generous spacing, calm density** — lots of breathing room; never crowd the headline.
- **Illustrations are flat, simple, single-concept** — one industry/idea per tile, consistent stroke and palette.
- **Logo:** use the canonical Rollstack logo only — exported from the source library as SVG during extract-then-rebuild (§5), not from a checked-in copy (this repo stores no assets). On dark/navy, place it on a small white card. (In approximation mode the logo can't be fetched — use the labeled wordmark placeholder per §5a.)

---

## 5. Reuse EXACT source elements — don't approximate

When asked to build in one of the reference styles (a banner, booth panel, two-pager, illustration lockup), **reproduce the actual elements from the source file — do not eyeball a lookalike.** The source of truth is the *Rollstack-Assets* Figma file:

- **File key:** `qqVEp1a4Ni6adEItafRGLv`
- **Page:** "Graphic Design Guidance" (`3006:24712`)
- **Reusable sections:** `Banners Selection` (`3016:18080`, frames named `1`–`5`), `Booth Design 1/2`, `2 Pagers` (`3016:21480`), `Illustrations` (`3017:27643`), `Gradients+Colors` (`3017:27935`), `Headings Font` (`3017:27947`).

**Workflow for an exact reproduction (target file ≠ source file):**

Figma's plugin API only `clone()`s *within* one file — there is no cross-file copy. So an exact reproduction is a two-step extract-then-rebuild:

1. **Extract from the source file** (one `use_figma` call on `qqVEp1a4Ni6adEItafRGLv`): dump the full node tree of the target style with every style prop — `fills`, `strokes` + `dashPattern` + `strokeAlign`, `effects`, `cornerRadius`, layout/padding/gap/alignment, font name/size/line-height, and `textAlignHorizontal`. **Export real assets**: logos and illustrations as SVG (`node.exportAsync({format:'SVG_STRING'})`) or image fills as bytes — these are the parts that cannot be faked.
2. **Rebuild in the target file** (one `use_figma` call on the target): recreate the tree node-for-node from the extracted spec, inject the exported SVGs via `figma.createNodeFromSvg(...)`, re-place image bytes via `figma.createImage(...)`, then swap only the copy (quote text, attribution, logo lockup) for the new content.

**Never** substitute a text wordmark for a real logo, re-draw a vector by hand, or guess a stroke/dash/gradient that can be read directly from the source. If a value can be extracted, extract it.

> **Rate-limit note:** the Figma MCP connection is capped on lower seats (e.g. "View seat on the Professional plan") — calls get throttled to roughly one per window. Plan exact reproductions as a small number of deliberate calls (ideally: one extract, one rebuild), not many small probes, and space them out if throttled.

### 5a. When throttled: the stop-or-approximate gate

Exact reproduction is the default and the preference. But if Figma throttling makes the source library genuinely unreachable (reads *and* writes blocked after a few spaced retries), do **not** silently approximate and do **not** retry forever — both hide the problem. Instead, **surface the choice to the requester** and let a human decide:

1. **Stop** — abandon the run; nothing is generated.
2. **Approximate from the design language** — rebuild from the canonical tokens in this file instead of the source file.

Only when the requester explicitly picks (2) do you enter **approximation mode**:

- Do **not** read, screenshot, or extract from the source file at all (every call will fail).
- **Rebuild the full captured system — not just type.** This document *is* the source, distilled. Throttling locks you out of the file's *irreproducible* parts only — the real logo, the illustrations, the exact node geometry, the product image fills — **not** out of §1–§4. Use every layer of what was captured:
  - **Type & color (§1–§2):** DM Sans — Bold headline, Medium body; line-height 120%, letter-spacing 0; heading `#003D57` on light, `#FFFFFF` on dark. Pick one of the five sky-`#E5F4FB`-anchored gradient moods (reach for Cream → Peach only when warmth is wanted).
  - **Canvas (§3):** size the frame to the exact format dimensions — banner 1600×1600, booth 938×1404, two-pager 2448×3168, illustration tile ~652×502. Don't invent a ratio.
  - **Composition (§4):** choose a register — *light* (pastel/white field, `#003D57` headline, calm density) or *dark* (navy field, white headline, bright blue/cyan accents, big stat) — and let **one** big headline or one big number own the layout. If the brief supplies a product screenshot, place it as the proof element (never fabricate one); if it names an industry, draw a flat, single-concept illustration tile. Keep generous spacing; never crowd the headline.
- **Minimize Figma calls** — build the whole asset in as few `use_figma` writes as possible (ideally one), since writes may also be throttled.
- The logo asset can't be fetched in this mode. Use a DM Sans Bold `Rollstack` wordmark as a **clearly-labeled placeholder** and flag it for later swap. This is the one sanctioned exception to "never substitute a wordmark for the logo" (§5) — and it exists *only* because approximation mode is already a declared, human-approved degradation.
- Label the result plainly as a **brand-faithful approximation, not an exact reproduction**.

This gate is part of the `/rollstack-design` skill: exact reproduction is attempted first, and only on a hard throttle does it stop and offer Stop / Build-from-design-language — never approximating without the user's explicit say-so.

---

## 6. Do / Don't

**Do**
- Use DM Sans, line-height 120%, letter-spacing 0.
- Anchor light gradients to sky `#E5F4FB`; rotate the five moods for variety.
- Let one big headline or one big number own each asset.
- Show the actual product artifact (deck, doc, dashboard).
- Keep illustrations flat and single-concept.

**Don't**
- Mix in other typefaces or apply letter-spacing/tracking.
- Use saturated, high-contrast gradient fills — these pastels are intentionally quiet.
- Crowd the layout or shrink the headline to fit more copy.
- Substitute, recolor, or redraw the logo.
- Drift the heading color — `#003D57` on light, white on dark.
