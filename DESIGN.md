# DOT GYM — Design System & Visual Direction

**Brand:** باشگاه بدنسازی دات / DOT GYM — Lahijan, Gilan
**Document type:** Design specification (DESIGN.md)
**Status:** Pre-implementation. No pages built yet.
**Companion document:** `AUDIT.md` (technical audit — read §2.4 and §5.5 first; they explain what is and is not verified)

---

## 0. How to read this document

This is a **specification**, not a description of shipped code. Three kinds of statement appear below and they must not be confused:

| Marker | Meaning |
|---|---|
| **Evidence** | Directly observed — Instagram profile facts, the recovered reference-image metadata, the scaffold's token/typography constraints, computed WCAG ratios |
| **Decision** | A design choice made here, justified, and open to the owner's approval |
| **Pending** | Blocked on a missing input (logo file, photography, women-only/mixed session policy, pricing model) |

Everything numeric in the token tables is a **Decision** unless flagged. The palette comes from the brief's black / white / red; the reference (§2) confirms its *register* — black canvas, red display type, hairline structure — rather than supplying hex values, which were sampled from the brief.

---

## 1. Brand foundation

### 1.1 What the brand actually is (Evidence — Instagram @dot__gym, public profile)

| Fact | Value |
|---|---|
| Name | باشگاه بدنسازی دات — "DOT Gym" |
| Handle | `@dot__gym` |
| Location | لاهیجان، کمربندی، نبش ترمینال جدید، داخل کوچه — coords `37.209896, 50.028282` |
| Phone | `09333305509` |
| Hours | 08:00 – 22:00, daily |
| Scale | ~2,431 followers, 37 following |
| Content | Bodybuilding training, equipment, coaches, motivational reels; heavy women's-training emphasis (`#باشگاه_بانوان`); most recent posts Sep 2026 |
| Tone of existing content | Blunt, motivational, community-oriented, Persian, informal-formal mix |

**Reading:** this is a neighbourhood strength gym with a strong women's membership base and a coach-led culture — not a luxury wellness club and not a chain. The site must feel **strong, direct, local and credible**, and it must make two things effortless: *"can I train here, when, and with whom"* and *"book a slot"*.

### 1.2 Audience

1. **Women 18–40, Lahijan and nearby** — the dominant content signal. Needs privacy/clarity about women's sessions, female coaches where available, and zero ambiguity about dress code and hours. **Women-only vs mixed scheduling must be confirmed before copy is written (Pending, Q-A).**
2. **Men 18–45** — strength training, coaching, equipment.
3. **Beginners** — intimidated by gyms; need "first session" reassurance, no jargon, visible human faces.
4. **Returning/committed members** — want timetable, credits, bookings, and their account; they log in, they don't read marketing.
5. **Mobile-first, on Iranian mobile data.** Assume a mid-range Android, 4G, sun on the screen, one hand, thumb near the bottom. Desktop is the minority case.

### 1.3 Personality

| We are | We are not |
|---|---|
| Direct, disciplined, warm | Aggressive, macho, shouty |
| Local and personal (a real coach knows your name) | Corporate, franchise-generic |
| High-contrast, industrial, physical | Pastel, soft, "wellness spa" |
| Confident with empty space and big type | Busy with stock photos and badges |
| Honest about price and hours | Vague "contact us for pricing" everywhere |

**Positioning line (Decision, for approval):** *«دات؛ جایی که هر جلسه یک قدم جلوتره.»* — "DOT: where every session is one step further." Deliberately contains "قدم/دات" wordplay on *dot = point*, the smallest unit of progress.

### 1.4 Voice & copy rules

- Persian, second person plural/impersonal («شما»، «تمرینت را شروع کن»), short sentences, no bureaucratic filler.
- **Numbers always in Persian digits** (`۸ تا ۲۲`), prices in تومان with thousand separators.
- Use نیم‌فاصله (ZWNJ) correctly: `می‌شود`, `برنامه‌ها`, `باشگاه‌های`.
- Latin only for the wordmark, `DOT`, and unavoidable brand/proper nouns (Instagram, Google Maps). Never uppercase a Persian word — it has no effect and breaks shaping.
- CTA verbs are imperative and concrete: `رزرو جلسه`, `دیدن برنامه هفتگی`, `تماس با باشگاه`, `ورود اعضا`. Never `بیشتر بدانید` as a primary action.
- Honesty rule: if the backend cannot sell it, the copy says "هماهنگی در باشگاه / تماس" — **never** a button that fakes a purchase (AUDIT §5.5, R11).

---

## 2. The reference, read properly

### 2.1 What the file actually is (Evidence)

`public/images/reference-image.jpg` — 109 KB, 736 × 1104. It is **not** "six app screens in a row" (that Pinterest caption was misleading). It is a **composite of a desktop landing page and three mobile app screens** for a fictional brand called **STRONGER FITNESS**:

1. **A website hero**: black header, oversized two-beat headline, dual CTA, one large photograph, a four-item stats band underneath.
2. **A programs section**: an editorial column beside four portrait training cards.
3. **A mobile app triptych** on a light-grey band: onboarding, a programs list, a dashboard.

### 2.2 Transcription (verbatim structure)

| Element | Reference |
|---|---|
| Header | black bar, no border; stacked wordmark `STRONGER` / `FITNESS` (tiny, letterspaced) at inline-start; uppercase nav `HOME · ABOUT · PROGRAMS · TRAINERS · PRICING · CONTACT` at 12–13px, letterspaced; **active item marked by a red underline**; a red rectangle `JOIN NOW` at inline-end |
| Hero headline | `TRAIN HARD.` in white, then `STAY STRONG.` **in red** — two lines, very heavy condensed uppercase, tight leading, **each line ending with a period** |
| Hero body | "Build strength, boost confidence, become your best self." — two short lines, light grey, ~15px |
| Hero CTAs | red rectangle `GET STARTED →`; secondary is a **ghost** with an outlined circular play glyph, `WATCH VIDEO` |
| Hero media | one dark photograph of a man mid-curl, occupying the inline-end half, bleeding to the top and the outside edge; desaturated, shadows crushed to black, skin warm |
| Stats band | dark raised panel directly under the hero, four items separated by hairlines: icon + `200+ WORKOUTS`, `50+ EXPERT TRAINERS`, `10K+ ACTIVE MEMBERS`, `24/7 OPEN GYM`; number large/bold, label tiny uppercase letterspaced grey |
| Programs section | inline-start: red uppercase eyebrow `TRAIN YOUR WAY`, headline `STRONGER EVERY DAY` (two lines, white), grey paragraph, red `EXPLORE PROGRAMS →`. Inline-end: **four vertical 3:5 photo cards** side by side, bottom gradient, uppercase title (`STRENGTH`, `HIIT`, `YOGA`, `ENDURANCE`), a hairline, then one line of grey description |
| App band | **light grey** full-width band containing three phone frames: (a) onboarding — same headline, red `GET STARTED`, a `BREAK BARRIERS` content card with a play affordance; (b) programs list — filter tabs `ALL / STRENGTH / HIIT / YOGA` with the active tab underlined in red, then rows of thumbnail + uppercase title + level + minutes; (c) dashboard — `WEEKLY PROGRESS 75%` in large type, a **red line chart with point markers** over `M T W T F S S`, an activity triplet (`WORKOUTS 12`, `CALORIES 3,450`, `DURATION 8h 20m`), an `UPCOMING WORKOUT` card with a red `START NOW`, and a bottom tab bar whose active tab is red |

### 2.3 Rules extracted — adopted (Decision)

1. **Two-beat headline, second beat red, lines end with a period.** This is the brand's signature and it is fully portable to Persian (§5.4).
2. **Black is the canvas; photography supplies all texture.** No decorative backgrounds, no patterns behind text.
3. **Red is type and action, never wallpaper.** Red appears as display text, one filled button per band, the active nav underline, the chart line, and status dots.
4. **Rectangles, not pillows.** Buttons and cards are near-square (2–6px); pills only for small status/timetable chips.
5. **Micro-labels are uppercase, letterspaced, tiny (10–11px) and grey** — and numbers are the loud element beside them.
6. **Hairlines and one-step surface elevation** carry structure; there are no soft shadows.
7. **Counting is a first-class visual**: `icon · big number · small uppercase label` in a row, with hairline dividers.
8. **Exactly one light band** among the dark ones, used for "product" content (in the reference: the app screens; here: the member-area preview / plan comparison).
9. **Photography shows real training action** — a lift in progress, not an empty room or a posed smile.

### 2.4 Rules we adapt rather than copy (Decision)

- **Uppercase is Latin-only.** Persian has no case, so the "shout" comes from weight (700), scale, a red second line, a full stop, and tight leading — not from case. Eyebrows in Persian get a red rule + 700 weight instead of letterspacing (letterspacing breaks Persian joining).
- **The reference's condensed, industrial grotesque is not in the shipped font set.** Families available offline are geometric/neo-grotesque (Estedad, Montserrat, Sora, Outfit, Manrope, Cairo, Poppins…); none is condensed. We approximate with heavy weight + negative tracking (§5.1) and record it as a known divergence. Matching it exactly would require adding a licensed woff2 — an approval item, because `public/fonts/**` is hash-pinned (AUDIT §2.3).
- **No invented statistics.** `200+`, `10K+`, `24/7` are marketing claims in the mock. Our stat band only carries facts we can defend: `۸–۲۲` hours, `۷` days, number of coaches/programs from the API, phone number. No fabricated member counts or ratings.
- **No fake device frames.** We do not draw phones on the website. The reference's screens become *real pages*; the home page shows one live "next session" card instead of a mockup.
- **Nav labels follow our real routes** (`خانه · کلاس‌ها · برنامه هفتگی · مربیان · گالری · تعرفه · تماس`), in the reference's order logic: identity → what you can do → who teaches → what it costs → how to reach.

### 2.5 Assumptions the reference corrects (recorded, so they are not re-introduced)

| Earlier draft assumption | Corrected to |
|---|---|
| Red budget ≤10%, never large display text | Red is **allowed and expected as large display text** (the second headline beat) and as one filled button per band; keep it off body copy and never as a background wash |
| Photography treated with a red duotone | Photography is **desaturated, near-mono, black-crushed**; red belongs to type and UI, not to the image |
| Rounded, pill-friendly components | Rectangular, 2–6px radii; pills reserved for status and time chips |
| Hero = a cluster of UI cards | Hero = **copy inline-start / full-bleed photograph inline-end**, with the stats band beneath |
| Reference = six app screens | Reference = desktop landing page + three app screens |
| Light bands only for legal/long-form | One light band is a **compositional device** for product-like content |

### 2.6 Asset handling note (Evidence + Decision)

`public/images/reference-image.jpg` is **not declared in `joorchin/assets.json`**, so `image()` cannot resolve it and no page can reference it — correct, since it is a design reference, not site content. However, everything in `public/` is copied into the build, so it would ship as a public file. Recommendation: move it to a non-published location (e.g. `docs/reference/`) once implementation starts, and keep `public/images/` for declared, licence-cleared photography only.

---

## 3. Visual direction

### 3.1 Statement

> **Black room. White light. One red line.**
> The site behaves like the gym at 8pm: black, high-contrast, warm skin against crushed shadows, one line of red type. Headlines are physical and two-beat; photographs are desaturated and grainy; red is saved for the sentence that matters. Nothing decorative that isn't load-bearing.

### 3.2 Three pillars

1. **Strength, not decoration.** Weight and hierarchy come from scale and contrast. If an element doesn't help someone decide or book, it is removed.
2. **Red is a signal, not a surface.** Red marks *the one action*, the active state, and the progress. Red never becomes a background wash behind body text.
3. **Proof over promises.** Real hours, real address, real coaches, real capacity, real prices. Empty states are honest ("برنامه این هفته هنوز منتشر نشده") rather than filled with invented content.

### 3.3 Art direction for photography (Pending — needs owner assets; treatment confirmed by the reference)

- **Treatment:** **desaturated near-mono** (saturation 15–25%), contrast +18%, shadows crushed to `#0A0A0B`, highlights rolled off, warm skin retained, 6–10% film grain, 15% edge vignette. Red is **not** applied to photographs (reference and brand both keep red for type/UI).
- **Subjects (from the reference's grammar):** a lift in progress — curl, squat, ropes, sled, sprint; hands on knurled bars, chalk, stacked plates; a coach correcting a lift. Action over posing. Faces only with consent.
- **Framing:** **3:5 / 4:5 portrait** for the program and coach cards (the reference's 4-across portrait strip), 3:2 for the hero and space shots, 1:1 for mosaic crops. Never crop a person at a joint; keep the movement inside the frame with headroom for the gradient and title.
- **What to avoid:** stock "generic smiling gym", mirror selfies, HDR gym collages, watermarked Instagram screenshots (also a licensing problem — see AUDIT R9).
- **Fallback while assets are missing:** type-only sections on black with the dot-matrix motif (§4.7) and a red rail. A missing photo must never become a grey placeholder box in production.

---

## 4. Colour system

### 4.1 Brand ramp — red (Decision)

Seeded from the brief's red, tonal steps tuned for AA on both black and white.

| Token | Hex | Use |
|---|---|---|
| `--color-brand-50` | `#FFF1EF` | Tinted fills on white, hover wash |
| `--color-brand-100` | `#FFDFDB` | Chips on white, chart grid |
| `--color-brand-200` | `#FFC0B9` | Borders on white tints |
| `--color-brand-300` | `#FF958B` | Disabled red, decorative strokes |
| `--color-brand-400` | `#FA5B4E` | Hover of red text on dark cards |
| `--color-brand-500` | `#EE2318` | Hover fill of primary button |
| **`--color-brand-600`** | **`#E10600`** | **Core brand red**: primary button, active tab, focus ring, rail |
| `--color-brand-700` | `#B00400` | Red **text** on white, pressed state |
| `--color-brand-800` | `#8F0300` | Deep gradient end, chart line shadow |
| `--color-brand-900` | `#6B0200` | Overlay tint on photography |
| `--color-brand-950` | `#3D0100` | Deepest wash, footer accent |

### 4.2 Neutral ramp — black/white (Decision)

| Token | Hex | Use |
|---|---|---|
| `--color-neutral-0` | `#FFFFFF` | Text on dark, light band surface |
| `--color-neutral-25` | `#FAFAFA` | Light band alternate |
| `--color-neutral-50` | `#F4F4F5` | Light subtle fills |
| `--color-neutral-100` | `#E7E7E9` | Borders on white |
| `--color-neutral-200` | `#D4D4D8` | Disabled border |
| `--color-neutral-300` | `#B4B4BB` | Placeholder text on white |
| `--color-neutral-400` | `#8A8A93` | Tertiary text on dark (5.78:1) |
| `--color-neutral-500` | `#6B6B75` | Muted text on white (5.27:1) |
| `--color-neutral-600` | `#52525B` | Body-muted on white (7.73:1) |
| `--color-neutral-700` | `#3F3F46` | Hairline on light, icon on light |
| `--color-neutral-800` | `#2A2A2E` | Border on dark, raised surface |
| `--color-neutral-900` | `#141416` | Card surface on dark |
| **`--color-neutral-950`** | **`#0A0A0B`** | **Page black** |

### 4.3 Semantic mapping (Decision — dark-first theme)

The site is **dark by default**; two surfaces exist and they alternate in a controlled rhythm. Both are themes over the same ramp, so a component written once works on both by switching `--background`/`--foreground` context.

**Dark context (default)**

| Alias | Value | Notes |
|---|---|---|
| `--background` | `#0A0A0B` | Page |
| `--foreground` | `#FFFFFF` | 19.79:1 |
| `--card` | `#141416` | 1 step up |
| `--subtle` | `#1D1D20` | Inputs, chips |
| `--border` | `#2A2A2E` | Hairline |
| `--primary` | `#E10600` | Button fill |
| `--primary-foreground` | `#FFFFFF` | 4.97:1 |
| `--muted-foreground` | `#A1A1AA` | 7.72:1 |
| `--ring` | `#E10600` | 2px focus, 2px offset |

**Light context (`.dg-light` band: programmes, pricing, long-form, legal)**

| Alias | Value | Notes |
|---|---|---|
| `--background` | `#FFFFFF` | |
| `--foreground` | `#0A0A0B` | 19.79:1 |
| `--card` | `#FAFAFA` | |
| `--subtle` | `#F4F4F5` | |
| `--border` | `#E7E7E9` | |
| `--primary` | `#E10600` | 4.97:1 with white text |
| `--muted-foreground` | `#52525B` | 7.73:1 |

**Verified contrast pairs** (computed, WCAG 2.1 formula):

| Pair | Ratio | Verdict |
|---|---|---|
| `#FFFFFF` on `#0A0A0B` | 19.79:1 | AAA |
| `#A1A1AA` on `#0A0A0B` | 7.72:1 | AAA |
| `#8A8A93` on `#0A0A0B` | 5.78:1 | AA |
| `#E10600` on `#0A0A0B` | 3.98:1 | **large text / graphics only** |
| `#FF3B30` on `#0A0A0B` | 5.58:1 | AA (use for red *text* on dark) |
| `#FFFFFF` on `#E10600` | 4.97:1 | AA |
| `#E10600` on `#FFFFFF` | 4.97:1 | AA (red text on white, ≥16px) |
| `#B00400` on `#FFFFFF` | 7.33:1 | AAA (preferred red text on white) |
| `#52525B` on `#FFFFFF` | 7.73:1 | AAA |

**Rule that follows from those numbers:** red at 600 is fine as a *fill* under white text and as *text* on white at 16px+, but on black it needs `brand-500`/`#FF3B30` or ≥24px. Never set 12px red text on black.

### 4.4 State colours (fill vs text)

| State | Fill | Text-safe (`-ink`) |
|---|---|---|
| error | `#E53935` | `#BB171C` (on white) / `#FF8A80` (on dark) |
| success | `#3BA55D` | `#006E1C` / `#7BE3A0` |
| warning | `#F5B301` | `#785900` / `#FFD166` |
| info | `#2196F3` | `#0061A4` / `#7CC4FF` |

Booking statuses map as: `confirmed` success, `pending` warning, `cancelled`/`no_show` neutral-outline, `completed` neutral-filled, `rescheduled` info.

### 4.5 The red budget (Decision)

**Red is a type and action colour, not a surface colour.** The reference spends red on: the second line of the hero headline, one filled button per band, the active nav underline, the chart line, and status dots — and never on body copy or a background wash.

Budget: **≤ 20% of a viewport**, and at most **one filled red button per band**. A full-width red CTA band and the booking-confirmation band are the two permitted full-red surfaces (both use white text at 4.97:1).

Red may appear as: **large display text (≥28px)**, primary button fill, active nav/tab underline, 2px card rail, focus ring, progress and chart stroke, status dots, confirmation band.
Red may **not** appear as: body copy, small text on black (3.98:1 — see §4.3), a page background behind text, or a photograph tint.

### 4.6 Gradients, overlays, texture (Decision)

- `dg-gradient-card`: `linear-gradient(180deg, rgba(10,10,11,0) 35%, rgba(10,10,11,0.92) 100%)` — the reference's card treatment: photo on top, title and description sitting in the gradient.
- `dg-gradient-hero`: `linear-gradient(90deg, #0A0A0B 0%, rgba(10,10,11,0.85) 38%, rgba(10,10,11,0) 72%)` — lets the hero photograph bleed in from the inline-end without hurting headline contrast.
- `dg-overlay-photo`: `linear-gradient(180deg, rgba(10,10,11,0) 30%, rgba(10,10,11,0.85) 100%)` for text over images.
- Grain: 6% opacity SVG noise, `pointer-events:none`, over photographs only — never over body text.
- One **red hairline** (1–2px) may separate two bands, echoing the reference's underlines; it is the only decorative red line allowed.
- **No glassmorphism** (it fights the industrial tone and hurts contrast on cheap screens).

### 4.7 The dot motif (Decision — brand tie-in without a logo)

"DOT" becomes a **dot matrix**: an 8×8 grid of 2px dots at 8% opacity, used as a section-corner mark, on empty-state illustrations, and as the bullet for lists (a 4px red dot). It ties the name to the design without inventing a logo we don't own. When a real logo arrives, the motif stays as a secondary device.

---

## 5. Typography

### 5.1 Families (Decision — all already self-hosted in the scaffold, no CDN)

| Role | Family | Why |
|---|---|---|
| Display / headings / numerals (Persian + figures) | **Estedad** (500, 700) | Geometric, modern — reads as "athletic" without a novelty face. Ships Arabic **and** Latin subsets, so Persian headlines and the numerals share one voice. |
| Latin display & micro-labels (wordmark, `DOT GYM`, uppercase eyebrows, `EN` crumbs) | **Montserrat** (700, 800) | Closest shipped approximation of the reference's heavy grotesque caps; the scaffold already exposes `--font-montserrat`. Still **not condensed** — see the divergence note below. |
| Body / UI | **Vazirmatn** (variable 100–900) | Best Persian screen legibility at small sizes, correct Persian glyph shapes, variable weight for fine hierarchy. |
| Fallback | `system-ui, Tahoma, sans-serif` | Tahoma keeps Persian readable if a woff2 fails; **never Inter/Roboto for Persian body text.** |

Token wiring: `--font-heading: var(--font-estedad); --font-body: var(--font-vazirmatn);` (the scaffold exposes exactly these two hooks; defaults are Vazirmatn). Latin display and micro-labels use the existing `--font-montserrat` token directly (`font-family: var(--font-montserrat)`), so no new `@font-face` is required.

### 5.2 Type scale (Decision)

Persian needs taller line-heights than Latin (+0.15 to +0.25). Values are fluid but bounded so the mobile view never wraps a headline into four lines.

**Condensed-type divergence (Decision):** the reference sets its headlines in a heavy *condensed* grotesque; no shipped family is condensed. We compensate with weight 700–800, tracking `-0.02em` (Latin display) and generous scale. Matching it exactly needs an added licensed woff2 (Oswald / Barlow Condensed / Archivo), which is an approval item because `public/fonts/**` is hash-pinned.

| Role | Size | Line-height | Weight | Tracking | Notes |
|---|---|---|---|---|---|
| Display XL (hero H1) | `clamp(2.4rem, 6.4vw, 4.75rem)` | 1.14 | Estedad 700 | 0 (Latin: −0.02em) | max 3 lines; `text-wrap: balance` |
| Display L (page H1) | `clamp(2rem, 4.6vw, 3.25rem)` | 1.18 | Estedad 700 | 0 | |
| H2 (section) | `clamp(1.5rem, 3vw, 2.125rem)` | 1.28 | Estedad 700 | 0 | preceded by eyebrow + red rail |
| H3 (card title) | `1.125rem – 1.25rem` | 1.42 | Estedad 700 | 0 | |
| Lead | `clamp(1rem, 1.6vw, 1.1875rem)` | 1.9 | Vazirmatn 400 | 0 | max `60ch` |
| Body | `1rem` | 1.85 | Vazirmatn 400 | 0 | max `68ch` |
| Body small | `0.875rem` | 1.7 | Vazirmatn 400 | 0 | metadata, helper text |
| Eyebrow / overline | `0.75rem` | 1.4 | Vazirmatn 700 | Latin +0.14em; Persian 0 | with a 16px red dash before it |
| Button | `0.9375rem` | 1.2 | Vazirmatn 600 | 0 | never uppercase |
| Stat number | `clamp(2rem, 5vw, 3.5rem)` | 1.05 | Estedad 700, tabular | — | `dir="ltr"; unicode-bidi:isolate` |
| Caption / legal | `0.75rem` | 1.6 | Vazirmatn 400 | 0 | `--muted-foreground` |

**Hard rules**
- No `letter-spacing` on Persian text anywhere (it breaks cursive joining). Latin token only.
- No `text-align: justify` (ruins Persian spacing).
- No `text-transform: uppercase` on Persian.
- Headings use `text-wrap: balance`; paragraphs `text-wrap: pretty` where supported, with graceful fallback.
- Minimum rendered size on mobile: **13px** for secondary text, 15px for body. Nothing smaller than 12px anywhere.

### 5.3 Wordmark treatment (Decision — modelled on the reference)

The reference stacks a large wordmark over a tiny letterspaced sub-word (`STRONGER` / `FITNESS`). We do the same:

```
DOT▮          ← Montserrat 800, tracking +0.01em, 22–26px, white; the final dot is a red square (0.2em)
G Y M         ← Montserrat 500, 0.62em of the above, tracking +0.3em, uppercase, `--muted-foreground`
```

- The red square is a **plate, not a bullet** — flat, square, optically aligned to the cap-height baseline.
- Persian lockup, used where the header is Persian-only: `باشگاه دات` (Vazirmatn 700, 0.72× Latin cap height) with the same red square before it.
- Minimum sizes: header 20px, footer 24px, print/OG 48px. Never outline, never gradient, never add a dumbbell glyph.
- This is a **typographic lockup, not a logo** — it ships until an owned logo file exists (Pending, Q-B), and the red square carries over into any future mark.

### 5.4 The two-beat headline (Decision — the brand's core copy device)

The reference's signature is a two-line headline where the **second line is red** and both lines end with a period. Persian has no uppercase, so the device is rebuilt from weight, scale and colour:

| Beat | Treatment | Example (برای تأیید) |
|---|---|---|
| Line 1 | Vazirmatn/Estedad 700, white, 1.0–1.14 leading | **سخت تمرین کن.** |
| Line 2 | same face/weight, **red `#FF3B30` (dark) or `#E10600` (light)**, same size | **قوی‌تر بمان.** |

Rules: at most **two** beats (three only on the home hero, and then the third is white); each beat is ≤ 7 words; the period is part of the design and must be a Persian full stop (`٫`/`.`); on mobile the two beats may share one visual line if both stay ≥ 32px. The pattern repeats in every section headline so the site reads as one voice.

---

### 5.5 Numerals and figures

- Persian digits everywhere user-facing (`Intl.NumberFormat('fa-IR')`), prices in تومان, grouping with the Persian thousands separator.
- `dir="ltr"; unicode-bidi: isolate` on any figure that must not reorder (`۱۸:۳۰`, `۳ / ۸`, `+۹۸…`).
- Stats use Estedad 700 tabular at `clamp(1.75rem, 4.5vw, 2.75rem)` with a `+`/unit in a smaller weight, matching the reference's `200+` treatment.

---

## 6. Layout system

### 6.1 Grid & containers (Decision)

| Token | Value |
|---|---|
| `--container-content` | `76rem` (1216px) |
| `--container-wide` | `88rem` (1408px) — gallery, full-bleed media |
| `--container-narrow` | `46rem` (736px) — forms, legal, FAQ, auth |
| Grid | 12 columns, `gap: 1rem` mobile → `1.5rem` ≥768 → `2rem` ≥1280 |
| Page gutter | `1rem` <480, `1.5rem` 480–1023, `2rem` ≥1024 |

### 6.2 Spacing (Decision — overriding the scaffold's `--space-*`)

4px base: `2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 128`.
`--space-section: clamp(3rem, 6vw, 5.5rem)` — mobile 48px, desktop 88px. Sections never sit closer than 48px.

### 6.3 Radius & borders (Decision — "industrial, controlled")

`--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px`, `--radius-xl: 12px`, `--radius-button: 4px`, `--radius-pill: 9999px`.

The reference is almost square: buttons are rectangles, cards have 4–8px corners. Pills are reserved for **time slots, filter chips and status badges** — never for buttons or content cards. Photo cards use `--radius-lg`; the red rail is 2px, expanding to 6px on hover/active (`border-inline-start`).

### 6.4 Elevation

Borders and surface steps carry hierarchy. Shadows exist only for floating layers: `--shadow-sm` for sticky header (after scroll), `--shadow-md` for dialog/sheet/mobile action bar. No drop shadows on content cards.

### 6.5 Z-index ladder

`0` content → `10` sticky in-page subnav → `20` site header → `30` mobile action bar → `40` sheet/drawer scrim → `50` dialog → `60` toast.

### 6.6 Header & mobile action bar

- **Header**: 68px desktop / 56px mobile; transparent over the hero, then `#0A0A0B` at 92% + hairline after 24px scroll (no shadow — the reference uses a hairline). Hides on scroll-down, returns on scroll-up (mobile only).
- **Nav**: 13px, weight 500, `--muted-foreground`; hover → white; **active item = 2px red underline, 10px below the text** (the reference's cue). Desktop order: خانه · کلاس‌ها · برنامه هفتگی · مربیان · گالری · تعرفه · تماس. Inline-end: `ورود اعضا` (ghost) + `رزرو جلسه` (primary rectangle).
- Nav must survive 7 items at 1024px: collapse `گالری` and `تماس` into the footer + mobile menu below 1100px rather than shrinking type.
- **Mobile action bar** (fixed, 64px + safe-area): two buttons — `رزرو` (primary, 60%) and `تماس` (outline with phone icon). Shown on all pages except `/book*` and `/account*` (where the flow's own sticky CTA replaces it) and hidden while a keyboard is open.

---

## 7. Component library

Naming: site-specific components live in `src/components/site/**` with a `dg-` CSS prefix; interactive primitives compose the scaffold's `src/components/ui/*` (button, dialog, sheet, tabs, select, switch, form…) so focus management and RTL come free.

### 7.1 Buttons

| Variant | Dark context | Light context | Use |
|---|---|---|---|
| `primary` | fill `#E10600`, text white, hover `#EE2318`, pressed `#B00400` | same | one per section max |
| `secondary` | fill `#FFFFFF`, text `#0A0A0B` | fill `#0A0A0B`, text white | the "other" CTA (`ورود اعضا`) |
| `outline` | 1px `#2A2A2E`, text white, hover border `#8A8A93` | 1px `#E7E7E9`, text `#0A0A0B` | tertiary, filter chips |
| `ghost` | text `#A1A1AA` → white on hover, bg `#1D1D20` | text `#52525B` | icon buttons, table rows |
| `destructive` | 1px red border, red text, hover fill `#E10600`/white | same | cancel booking only |

Labels: **uppercase + `+0.08em` tracking in Latin only** (`GET STARTED` style); Persian labels stay sentence-case, weight 600, 15px — never letterspaced. A primary CTA may carry a trailing `←` (RTL-mirrored arrow), 16px, 8px gap. The reference's secondary is a **ghost with an outlined circular glyph**; we use that shape only for the hero's secondary action («تماشای باشگاه»), not as a general pattern.

Sizes: `sm 36px`, `md 44px`, `lg 52px` (mobile primary is always ≥48px). Icon-only buttons: 44×44 minimum, `aria-label` required. Loading: label swaps to a spinner + Persian verb («در حال رزرو…»), width locked to prevent layout shift. Disabled: 40% opacity + `cursor: not-allowed`, never removed from the tab order without reason.

### 7.2 Core components

| Component | Anatomy / behaviour | States |
|---|---|---|
| **Section header** (`dg-section-head`) | red 16px dash + eyebrow, H2, optional lead (max 60ch), optional trailing link `همه کلاس‌ها ←` | default |
| **Program card** (`dg-program-card`) | the reference's portrait card: **3:5 photo, bottom gradient, uppercase title (or Persian 700), 1px hairline, one-line description**, plus our data (duration, price, capacity meter). Hover: red rail 2→6px + image zoom 1.03 | default / hover / focus / sold-out (desaturated + «تکمیل») |
| **Hero stats band** (`dg-stats`) | the reference's four-item strip: thin-line icon, Estedad numeral (`۸–۲۲`, `۷`, `×۵` مربی), tiny uppercase label beneath, hairline between items, on `#141416` with a 1px top/bottom border. **Facts only** — no invented member counts | default / loading (fixed-height skeleton) |
| **Filter tabs** (`dg-tabs`) | horizontal row, 13px, `--muted-foreground`; active = white text + 2px red underline (reference's `ALL / STRENGTH / HIIT / YOGA`) | default / hover / active / disabled |
| **Progress line chart** (`dg-chart`) | `recharts` line, 2px red stroke, white 4px dots with black ring, `#2A2A2E` grid at 25% opacity, no area fill unless a target is set; weekly labels in Persian digits; `aria-label` + a visually-hidden table of the same numbers | has-data / empty (dot-matrix + «هنوز داده‌ای ثبت نشده») |
| **Activity triplet** (`dg-activity`) | three inline stats (`WORKOUTS / CALORIES / DURATION` → `جلسات / دقیقه تمرین / این هفته`) with hairline dividers | default |
| **Upcoming session card** (`dg-upcoming`) | thumbnail + program name + coach + time chip + red `شروع`/`جزئیات` action; sits first in `/account` | has-booking / none («جلسه‌ای رزرو نشده» + `رزرو جلسه`) |
| **Bottom tab bar** (mobile `/account*`) | 4 items (خانه/رزروها/اعتبار/پروفایل), 56px + safe-area, active icon + label in red, icons 22px, always `aria-current` | default |
| **Slot pill** (`dg-slot`) | time `۱۸:۳۰`, capacity `۲ از ۸`, state dot | available / few-left (warning) / full (disabled, line-through) / selected (red border + red dot) / past (40% opacity) |
| **Timetable row** | day, time, program, coach, capacity bar, `رزرو` link | same as slot |
| **Coach card** | 4:5 portrait, name, title (مربی بدنسازی / مربی بانوان), 2 specialty chips, `دیدن برنامه` | hover reveals a 1px red underline on the name |
| **Stat block** (`dg-stat`) | estedad numeral + unit + caption, hairline divider between items | — |
| **Capacity meter** | 4px track `#2A2A2E`, fill red, label `۳ / ۸`; turns warning at ≤2 left | — |
| **Credits ring** | 96px SVG ring, red arc = remaining/total, numeral in centre, caption «جلسه باقی‌مانده»; **only with real data** | empty (ring at 0 + «اعتبار فعالی ندارید») |
| **Form field** | label above (12–13px, `#A1A1AA`), control 48px, helper text, error text in `--destructive` with `aria-describedby` | idle / focus (red 2px ring) / invalid / disabled / success |
| **Phone input** | `dir="ltr"` field with `+98` prefix, Persian digits accepted and normalised to `09XXXXXXXXX` for display | idle / invalid (`شماره موبایل معتبر نیست`) |
| **OTP input** | length **from server config, never hardcoded**; auto-advance, paste-aware, 44px cells, `inputmode="numeric"`, resend with 120s countdown | idle / filling / invalid / expired / resend-disabled |
| **Step indicator** | 3 steps (انتخاب کلاس → انتخاب زمان → تأیید), current step red, completed with check, clickable only backwards | — |
| **Accordion (FAQ)** | question row 56px, chevron rotates 180°, `aria-expanded`, one open at a time | default / open |
| **Dialog / Sheet** | `Dialog` ≥768px, `Sheet` (bottom, vaul) <768px; scrim `rgba(0,0,0,.6)`; focus trap; ESC closes | — |
| **Toast** (sonner) | bottom-centre above the action bar on mobile; Persian copy from the API transport verbatim | success / error / info |
| **Empty state** | dot-matrix mark + short Persian line + one action | — |
| **Error state** | icon + transport's Persian message + `تلاش دوباره`; never shows a stack or an HTML body | — |
| **Skeleton** | surface-coloured blocks matching the final layout, 1.4s pulse | — |
| **Gallery item** | 1:1 or 4:5, hover: 1.02 scale + red 2px inset ring, opens a lightbox sheet with keyboard arrows | — |
| **Info strip** (`dg-strip`) | hours · address · phone, separated by 1px dotted dividers, 44px tall on mobile | — |
| **Breadcrumb** | `خانه / کلاس‌ها / عنوان` in `--muted-foreground`, current item white | — |
| **Footer** | 4 columns desktop / stacked mobile: brand lockup + one line, quick links, hours + address, social (Instagram, phone, map). Bottom row: Enamad seal slot + `© ۱۴۰۵ باشگاه دات` + privacy/terms | — |

### 7.3 Content-bearing components (must be honest)

- **Testimonials**: render only real, attributed quotes supplied by the owner. Otherwise **omit the section** — no invented members.
- **Plans / membership cards**: if pricing is owner-approved, show it; the CTA is `هماهنگی و ثبت‌نام` → contact/phone. If online purchase is unavailable, the card must not contain a cart or a "پرداخت" button (AUDIT R11).
- **Numbers on cards** (capacity, price, credits) always come from the API or from `joorchin/models.json` records — never hardcoded in a component.

---

## 8. Motion & interaction principles

| Principle | Implementation |
|---|---|
| **Motion explains, never decorates** | Only three patterns: reveal (arrive), transition (change state), feedback (confirm) |
| **Fast** | 120ms (micro), 200ms (default), 320ms (reveal), 420ms (hero stage). Nothing over 500ms. |
| **Easing** | `--ease-out: cubic-bezier(0.16,1,0.3,1)` for entrances; `--ease-in-out: cubic-bezier(0.65,0,0.35,1)` for switches. No bounce, no spring overshoot. |
| **Reveal** | Sections enter with 8px translate + fade, staggered 60ms, once per session (`IntersectionObserver`, 12% threshold). Never on elements already in the first viewport. |
| **Hover** | Border/rail growth, 1.02–1.03 image scale, colour shift. No rotation, no wobble. |
| **Press** | `scale(0.985)` on buttons, 90ms. |
| **Booking success** | The CTA area collapses, the confirmation band expands from its top edge (320ms), a 2px red line sweeps once across it (600ms), then settles. One celebratory gesture, then stillness. |
| **Navigation** | No full-page crossfade; the new page fades in at 120ms with focus moved to the H1 and `scroll-behavior: smooth` suppressed on route change. |
| **Reduced motion** | `@media (prefers-reduced-motion: reduce)` → transforms removed, reveals become instant, the sweep is dropped. Functionality never depends on motion. |
| **Performance** | Animate only `transform`/`opacity`. Hero image `fetchpriority="high"` + explicit dimensions (no CLS). No autoplay video above the fold; if video is used, it is muted, `playsinline`, poster-first, and skipped on `prefers-reduced-motion` or `saveData`. |

---

## 9. Responsive behaviour

### 9.1 Breakpoints

`base` <480 · `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536. Design at **390×844** first, then 768, then 1440. Persian text is wider than Latin at the same size — never assume a 3-across card row fits; test with the longest real Persian program name.

### 9.2 Reflow rules

| Section | Mobile (<768) | Tablet (768–1023) | Desktop (≥1024) |
|---|---|---|---|
| Header | logo + burger + `رزرو`; nav in a full-screen sheet | logo + 4 links + CTA | full nav + dual CTA |
| Hero | single column; H1 clamped to 3 lines; screen-cards as a horizontal snap-scroll (1.15 cards visible) | 2-up cards under the H1 | 7/5 split: copy + staggered card cluster |
| Info strip | 3 stacked rows, 40px each | 3 columns | single row, right-aligned dividers |
| Program grid | 1 col | 2 cols | 3 cols (4 only if names are short) |
| Timetable | day chips (scroll-snap) + stacked rows | day chips + 2-col rows | 7-day column header + rows |
| Coaches | 1.4-card horizontal scroll | 2 cols | 3–4 cols |
| Gallery | 2-col mosaic, 5 images | 3-col asymmetric | 4-col asymmetric with one 2×2 |
| Booking flow | full-screen steps, sticky bottom CTA, no dialogs | 8-col form + 4-col summary | 7 + 5 with a sticky summary card |
| Account | tab bar under the H1, cards stacked | sidebar 4 + content 8 | sidebar + 8 |
| Footer | stacked, action bar visible | 2 cols | 4 cols |

### 9.3 Touch & ergonomics

- Minimum tap target **44×44** (48 for primary actions); 8px minimum spacing between adjacent targets.
- Primary actions within the bottom 25% of the screen on mobile (thumb zone) — hence the sticky action bar.
- No hover-only affordances: every hover state has a focus and a default equivalent.
- Safe areas: `padding-bottom: max(0.5rem, env(safe-area-inset-bottom))` on the action bar and sheets.
- Inputs: `font-size ≥16px` to prevent iOS zoom; `inputmode` set per field; no custom keyboards for numbers.

### 9.4 RTL correctness

- Document `dir="rtl"`; all spacing via logical properties (`margin-inline`, `padding-inline`, `inset-inline-*`). No `left/right` in site CSS.
- Icons that imply direction (arrows, chevrons) are mirrored; icons that imply objects (phone, clock, dumbbell) are not.
- Numbers, times, prices, phone numbers: `dir="ltr"; unicode-bidi: isolate` so `۱۸:۳۰` and `۸ / ۱۲` never reorder.
- Progress/stat rows fill **right-to-left**; chart axes mirror, chart data does not.
- Latin wordmark placement is mirrored to the inline-start in RTL layouts.

---

## 10. Accessibility (target: WCAG 2.2 AA)

1. Contrast ≥4.5:1 for text, ≥3:1 for UI/graphics — all pairs used are listed in §4.3 with computed ratios.
2. Visible focus on **everything**: 2px `#E10600` ring, 2px offset, `:focus-visible` only; never `outline: none` without a replacement.
3. Semantic landmarks: one `<h1>` per page, `<main>`, `<nav aria-label="اصلی">`, `<footer>`; skip-link «رفتن به محتوای اصلی» as the first focusable element.
4. Forms: every input has a persistent visible label (not placeholder-only), errors linked by `aria-describedby`, `aria-invalid`, and a summary `role="alert"` after submit.
5. Booking/timetable: capacity and state are conveyed by **text + icon**, never colour alone (satisfies colour-independence).
6. Images: real Persian `alt`; decorative images `alt=""`. Duotone never removes necessary detail (verify the legibility of any text baked into a photo — preferably none).
7. Motion: `prefers-reduced-motion` honoured globally; nothing flashes more than 3 times/second.
8. Language: `<html lang="fa" dir="rtl">`; Latin runs wrapped in `lang="en"`.
9. Zoom: fully usable at 200% and at 320px width (reflow, no horizontal scroll).
10. Skip heavy hero media on `saveData`/slow connections; text content must be complete without images.

---

## 11. Page blueprints

Section archetypes: **A** hero, **B** info strip, **C** card grid, **D** timetable, **E** split feature, **F** stat band, **G** mosaic gallery, **H** quote band, **I** CTA band, **J** form, **K** footer.

### 11.1 Home — `/`  (structure taken from the reference, top to bottom)

1. **A · Header over hero** — wordmark inline-start, 7-item nav with red active underline, `ورود اعضا` + `رزرو جلسه` inline-end.
2. **A · Hero** (dark, ~86vh desktop / auto mobile): copy inline-start, **full-bleed desaturated photograph inline-end** (bleeding to the top and the outside edge), `dg-gradient-hero` on the seam. Two-beat H1 (§5.4, final wording for approval) — e.g. **«سخت تمرین کن.»** white / **«قوی‌تر بمان.»** red; one-line lead (≤90 chars); red `رزرو جلسه ←` + ghost `تماشای باشگاه`. On mobile the photo drops below the copy as a 3:2 band with the gradient reversed.
3. **B · Stats band** — directly under the hero, no gap: `۸–۲۲ ساعت کار` · `۷ روز هفته` · `مربی خصوصی` · `سالن بانوان` (last item Pending Q-A). Hairline dividers, tabs on mobile.
4. **C · Programs** (the reference's second section): inline-start editorial block (red eyebrow `برنامه‌های ما`, two-beat headline, grey paragraph, red `همه برنامه‌ها ←`), inline-end **four portrait program cards** in a row (2-up scroll on mobile) from `listServices`.
5. **D · Timetable teaser**: next 7 days, next available slots, capacity meters; CTA `برنامه هفتگی کامل`.
6. **E · Why DOT** (split feature): photograph one side, four reasons the other, numbered `۰۱–۰۴` in red.
7. **C · Coaches**: 3–4 coach cards (portrait + name + specialty chips) from `listResources kind:staff`.
8. **G · Gallery teaser**: asymmetric 5-image mosaic → `/gallery`.
9. **F · Light band** (the reference's grey app band): here it carries the **member area preview** — «حساب کاربری شما»: one real upcoming-session card + credits ring + a note that it needs sign-in. If there is no session, the band becomes the plan comparison table. This is the only light band on the page.
10. **H · Member words**: real quotes only; omit if none.
11. **I · Location & hours + CTA band**: address, coords map link, phone, Instagram, women's-session note (Pending Q-A), red `رزرو جلسه`.
12. **K · Footer**.

### 11.2 Other routes

- **`/programs`** — filter chips (همه / گروهی / خصوصی / بانوان) + card grid. Light band.
- **`/programs/[id]`** — split: media/left, details + price + duration + coach + next slots/right; sticky `رزرو` on mobile.
- **`/schedule`** — day chips + rows; legend for states; empty state when no slots are published («برنامه این هفته هنوز منتشر نشده — با باشگاه تماس بگیرید»).
- **`/book` → `/book/[slotId]`** — 3 steps, summary card, Persian-validated phone, OTP if the member signs in, confirmation band with the booking reference + «افزودن به تقویم» only if the API provides it.
- **`/coaches`, `/coaches/[id]`** — profile, specialties, weekly schedule, CTA.
- **`/membership`** — plan comparison table (light band), inclusions, FAQ snippet, enquiry CTA.
- **`/gallery`** — mosaic + lightbox.
- **`/about`** — story, the room, hours, women's sessions policy, coaches.
- **`/contact`** — info + form (`createEntity('contact_message')`, public create) + map link; success state «پیام شما ثبت شد، به‌زودی تماس می‌گیریم.»
- **`/faq`** — accordion, 8–12 real questions.
- **`/auth/login`** — OTP-first, password secondary, return route preserved **within the site only**.
- **`/account`** hub — modelled on the reference's dashboard: profile header, then `UPCOMING SESSION` card first, then `پیشرفت هفتگی` (progress line chart) + activity triplet + credits ring; quick links; bottom tab bar on mobile. `/account/bookings`, `/account/credits`, `/account/profile`. **Charts render only real booking data**; with no data the block shows the empty state, never a sample curve.
- **`/privacy`, `/terms`** — long-form light band, max 68ch.
- **404** — «این صفحه پیدا نشد» + links home/schedule.

---

## 12. Content & SEO

- **Titles** (≤60 chars): `باشگاه دات | بدنسازی و برنامه تمرینی در لاهیجان`. Per-route suffix `— باشگاه دات`.
- **Meta description**: 140–160 chars, includes Lahijan + hours + phone intent.
- **JSON-LD** `HealthAndBeautyBusiness`/`SportsActivityLocation` with `name`, `telephone`, `address`, `geo`, `openingHoursSpecification` (Mo–Su 08:00–22:00), `sameAs` Instagram. **Only real data** from the Instagram profile; no invented ratings/reviews.
- **Open Graph**: 1200×630 desaturated photo + wordmark lockup; per-route override where a real photo exists.
- **Routing**: path params (`/programs/[id]`) so links are shareable; every page reachable by URL; no `?id=`.
- Persian numerals everywhere user-facing; `tel:` links in Latin digits (`tel:+989333305509`), displayed in Persian.
- No fake urgency ("۲ نفر باقی مانده" only if the API says so), no fake scarcity counters, no invented testimonials.

---

## 13. Implementation notes (how this lands in the scaffold)

| Concern | Where | Constraint |
|---|---|---|
| App identity | `VITE_APP_ID=6b0d60728d5ceb68dfe8d998` supplied at dev/build time | value is public, not a secret; never commit an env file; writes stay disabled while it is unset |
| Tokens (ramps, semantic aliases, spacing, radius, easing) | append a second `@theme` block in `src/styles/tokens.css` | file is **not** hash-pinned; the scaffold's own comment says the agent appends a brand override block |
| Site components / classes | `src/styles/components.css`, `src/styles/site.css` + `src/components/site/**` | editable |
| Chrome | `src/components/Layout.jsx` (header, action bar, footer) | layout is discovered by glob; it must not use router hooks outside `<BrowserRouter>` |
| Pages | `src/pages/**/*.jsx` | only place routes come from; `[id].jsx` for params |
| Images | `public/images/**` + `joorchin/assets.json` keys + `image(key)` | never a hardcoded `/images/...`; a key must be declared or the helper throws |
| Data | `@/api/plugins/bookings`, `@/api/plugins/auth`, `@/api/joorchin` entities | no direct `fetch`, no `@/api/backoffice/*` in visitor pages |
| Models | `joorchin/models.json` (Persian labels, per-action permissions, ≤25 models) | owner-scoped read for any member health data |
| **Never touched** | `src/App.jsx`, `src/main.jsx`, `src/api/**`, `src/lib/**`, `vite*.config.js`, `index.html`, `vendor/site-ui/**`, `src/miniapp/**`, `public/fonts/**` (145 hashed files) | `pnpm check:joorchin` gates it |

**Asset inventory required before P1 (Pending):** logo (SVG, mono + red), 6–10 gym photographs (≥2000px, licence confirmed), 3–5 coach portraits, one OG image, favicon/app icons. Sizes: hero 1920×1080 (≤220KB WebP/AVIF), program/coach portrait **3:5–4:5 800×1000**, gallery 1:1 1200×1200.

**Reference asset:** `public/images/reference-image.jpg` is a design input, not content — keep it out of `joorchin/assets.json`, and move it out of `public/` before export so it is not published (§2.6).

---

## 14. Tokens quick reference (copy-ready)

```css
@theme {
  --color-brand-50:#FFF1EF;  --color-brand-100:#FFDFDB; --color-brand-200:#FFC0B9;
  --color-brand-300:#FF958B; --color-brand-400:#FA5B4E; --color-brand-500:#EE2318;
  --color-brand-600:#E10600; --color-brand-700:#B00400; --color-brand-800:#8F0300;
  --color-brand-900:#6B0200; --color-brand-950:#3D0100;

  --color-neutral-0:#FFFFFF; --color-neutral-25:#FAFAFA; --color-neutral-50:#F4F4F5;
  --color-neutral-100:#E7E7E9; --color-neutral-200:#D4D4D8; --color-neutral-300:#B4B4BB;
  --color-neutral-400:#8A8A93; --color-neutral-500:#6B6B75; --color-neutral-600:#52525B;
  --color-neutral-700:#3F3F46; --color-neutral-800:#2A2A2E; --color-neutral-900:#141416;
  --color-neutral-950:#0A0A0B;

  --color-background:#0A0A0B; --color-foreground:#FFFFFF; --color-ink:#FFFFFF;
  --color-surface:#0A0A0B;    --color-card:#141416;       --color-subtle:#1D1D20;
  --color-border:#2A2A2E;     --color-ring:#E10600;
  --color-primary:#E10600;    --color-primary-foreground:#FFFFFF;
  --color-muted:#A1A1AA;      --color-on-brand:#FFFFFF;

  --space-section: clamp(3rem, 6vw, 5.5rem);
  --radius-sm:4px; --radius-md:8px; --radius-lg:14px; --radius-xl:20px;
  --radius-button:4px; --radius-pill:9999px;
  --shadow-sm:0 1px 2px rgb(0 0 0 / .4); --shadow-md:0 12px 32px rgb(0 0 0 / .45);

  --font-heading: var(--font-estedad);
  --font-body: var(--font-vazirmatn);
  --ease-out: cubic-bezier(.16,1,.3,1);
  --ease-in-out: cubic-bezier(.65,0,.35,1);
}
```

(The scaffold additionally exposes shadcn-style aliases — `--background/--foreground/--card/--primary/--subtle/--destructive/--border/--ring` consumed by `components.css` — so the block above sets both layers and the existing primitives inherit the DOT GYM palette without being edited.)

---

## 15. Open approvals

| # | Item | Blocking what |
|---|---|---|
| **Q-A** | Women's-only session days/hours vs mixed; female coach availability | Home hero copy, info strip, `/about`, timetable framing, FAQ |
| **Q-B** | Real logo file (SVG) + photography pack, or written permission for specific Instagram media | Hero, gallery, coach cards, OG image |
| **Q-C** | ~~Reference JPG~~ **Received** (`public/images/reference-image.jpg`) — §2 is written from it. Still needed: confirmation that this composite (desktop page + 3 app screens) is *the* direction, and whether the app screens are in scope | Final visual sign-off; scope of the member area |
| **Q-F** | Condensed display font (Oswald / Barlow Condensed / Archivo) — requires adding a licensed woff2 while `public/fonts/**` is hash-pinned | Headline fidelity to the reference; otherwise §5.2 approximation stands |
| **Q-D** | Pricing model (per session / membership / punch card / phone-only) | `/membership`, program cards, CTA copy |
| **Q-E** | Are bookings taken online at all in phase 1, or is the site "call/reserve via phone"? | `/schedule` → `/book` depth |

Until Q-A…Q-F are answered, the system above is complete and buildable **except** for the specific content and the commerce surfaces — and it degrades honestly rather than with mock data. **App ID for this project: `6b0d60728d5ceb68dfe8d998`** (AUDIT §9).
