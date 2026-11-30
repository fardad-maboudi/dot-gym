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
| **Pending** | Blocked on a missing input (reference pixels, logo file, photography, women-only/mixed session policy) |

Everything numeric in the token tables is a **Decision** unless flagged. The palette is built from the brief's black / white / red, not sampled from the reference (whose pixels we could not obtain — see §2.5).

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

## 2. Reading the visual reference

### 2.1 What we could and could not retrieve (Evidence)

The reference `https://i.pinimg.com/736x/df/1b/24/df1b2492f83a3f2709f13aee3c19248c.jpg` is **not fetchable from this environment** (TLS-blocked; `fetch_page` → 500, `curl`/`urllib` → TLS EOF/000, Pinterest page → 403). Only its metadata was recoverable, via a text-extraction proxy and the pin's own description:

> "Six designed mobile screens for stronger fitness app in a row"
>
> "A collage of six smartphone screens displaying a fitness app interface. The top left screen shows a motivational message: 'BE HEALTHY BE STRONGER BE YOURSELF' with options to 'Join Now' or 'Log In.' The top right screen features a profile section with a photo, name, and progress indicators."

### 2.2 What that licenses us to borrow (Evidence-based)

1. **Mobile-screen composition as a design language** — the hero is a *row of app screens*, i.e. the brand is expressed through product-like UI cards, not a stock photo collage.
2. **Oversized uppercase display type carrying a motivational imperative** in three beats (BE HEALTHY / BE STRONGER / BE YOURSELF → three-line Persian equivalent).
3. **A two-CTA acquisition fork** (Join Now / Log In) as the primary hierarchy — mirrored here as `شروع کن` / `ورود اعضا`, which maps exactly onto our two real journeys (guest booking, member account).
4. **A profile module with photo, name and progress indicators** as a first-class component — mirrored as the member hub (profile + upcoming session + credit balance).
5. **Screen cards with data on them**: the reference shows product UI, not brochure pages. Our cards must likewise carry real numbers (ظرفیت، ساعت، مربی، تعداد جلسه).

### 2.3 What we explicitly do **not** borrow

- **Colours and typeface**: unknown. We use the brief (black / white / red) and shipped fonts.
- **App-store chrome** (status bars, iOS tab bars, phone frames): a website is not an app mockup. We take the *language*, not the bezel. No fake device frames.
- **Copy**: the English motivational line is not translated verbatim; the Persian line is written for this gym.

### 2.4 Translation from "six mobile screens" to a website (Decision)

| Reference device | Website translation |
|---|---|
| Row of six app screens | Home hero: **one dominant composition** — a 2-up/3-up staggered "screen card" cluster on desktop (live: next session, this week's schedule, your credits); a single swipeable card stack on mobile. Cards contain **real data** when available, and are typographic when not. |
| Join Now / Log In fork | Header CTA + hero dual CTA + mobile action bar, consistently in the same order and colours |
| Motivational 3-beat headline | Hero H1 in three lines, each line revealing in sequence |
| Profile + progress indicators | `/account` hub: avatar/name, next booking, credit balance as a **ring or bar with a real number** — never a decorative fake percentage |
| Six screens = a system | Every page is built from the same 6-ish section archetypes (§11), so the site reads as one product |

### 2.5 Pending

- **Exact pixel fidelity** requires the JPG in the workspace (drag it in, or paste a screenshot). Until then, §2.2 is the contract and the values below are our system.
- Several Pinterest-adjacent images were reviewed only to calibrate genre (dark UI, red/white/black fitness kits); **none of them is the reference and none is used as an asset.**

---

## 3. Visual direction

### 3.1 Statement

> **Black room. White light. One red line.**
> The site behaves like the gym at 8pm: dark, high-contrast, warm-lit metal, one red strip of light along the floor. Type is big and physical. Photography is duotone and grainy. Nothing decorative that isn't load-bearing.

### 3.2 Three pillars

1. **Strength, not decoration.** Weight and hierarchy come from scale and contrast. If an element doesn't help someone decide or book, it is removed.
2. **Red is a signal, not a surface.** Red marks *the one action*, the active state, and the progress. Red never becomes a background wash behind body text.
3. **Proof over promises.** Real hours, real address, real coaches, real capacity, real prices. Empty states are honest ("برنامه این هفته هنوز منتشر نشده") rather than filled with invented content.

### 3.3 Art direction for photography (Pending — needs owner assets)

- **Treatment:** duotone in `#0A0A0B` → `#E10600`, contrast +18%, highlight rolloff, subtle 6–10% film grain, black vignette at 15%.
- **Subjects:** hands on knurled bars, chalk, plates stacked, a coach correcting a lift, the room's red light strip, a member mid-set. Faces only with consent.
- **Framing:** 4:5 portrait for coaches, 3:2 for space/equipment, 1:1 for crops in mosaics. Never crop a person at a joint.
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
| `--color-brand-800` | `#8F0300` | Deep gradient end, duotone shadow |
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

**≤ 10% of any viewport may be red**, with these exceptions: a full-width CTA band, the booking-confirmation band, and a single hero accent. Rationale: the strongest possible CTA is one that appears rarely; if everything is red, nothing is.

Red may appear as: primary button fill, active tab underline, 2px card rail, focus ring, progress fill, one accent word in the hero, confirmation band.
Red may **not** appear as: body text, a full-page background, an image tint over a face, more than one filled red button per section.

### 4.6 Gradients, overlays, texture (Decision)

- `dg-gradient-floor`: `linear-gradient(180deg, rgba(225,6,0,0) 0%, rgba(225,6,0,0.35) 100%)` — the "red light strip" under hero/CTA bands.
- `dg-overlay-photo`: `linear-gradient(180deg, rgba(10,10,11,0) 30%, rgba(10,10,11,0.85) 100%)` for text over images.
- Grain: 6% opacity SVG noise, `pointer-events:none`, never over body text.
- **No glassmorphism** (it fights the industrial tone and hurts contrast on cheap screens).

### 4.7 The dot motif (Decision — brand tie-in without a logo)

"DOT" becomes a **dot matrix**: an 8×8 grid of 2px dots at 8% opacity, used as a section-corner mark, on empty-state illustrations, and as the bullet for lists (a 4px red dot). It ties the name to the design without inventing a logo we don't own. When a real logo arrives, the motif stays as a secondary device.

---

## 5. Typography

### 5.1 Families (Decision — all already self-hosted in the scaffold, no CDN)

| Role | Family | Why |
|---|---|---|
| Display / headings / numerals | **Estedad** (500, 700) | Geometric, modern, slightly condensed — reads as "athletic" without a novelty face. Ships Arabic **and** Latin subsets, so the `DOT GYM` wordmark and the numerals share the same voice. |
| Body / UI | **Vazirmatn** (variable 100–900) | Best Persian screen legibility at small sizes, correct Persian glyph shapes, variable weight for fine hierarchy. |
| Fallback | `system-ui, Tahoma, sans-serif` | Tahoma keeps Persian readable if a woff2 fails; **never Inter/Roboto for Persian body text.** |

Token wiring: `--font-heading: var(--font-estedad); --font-body: var(--font-vazirmatn);` (the scaffold exposes exactly these two hooks; defaults are Vazirmatn).

### 5.2 Type scale (Decision)

Persian needs taller line-heights than Latin (+0.15 to +0.25). Values are fluid but bounded so the mobile view never wraps a headline into four lines.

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

### 5.3 Wordmark treatment (Decision)

`DOT GYM` in Estedad 700, uppercase, tracking `+0.02em`, with the **dot in red**: `DOT` + `GYM` set white, and a 0.22em red square (not circle) aligned to the baseline of the final letter — a plate, not a bullet. Persian lockup beside it: `باشگاه دات` in Vazirmatn 700 at 0.72× the Latin cap height, separated by a 1px dotted rule.

This is a **typographic lockup, not a logo** — it is what we ship until an owned logo file exists (Pending, Q-B).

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

`--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 14px`, `--radius-xl: 20px`, `--radius-button: 8px`, `--radius-pill: 9999px`.
Pills are reserved for **chips, time slots, and status badges** — not for buttons or cards. Cards use `--radius-lg`. A card's red rail is 2px, expanding to 6px on hover/active (`border-inline-start`).

### 6.4 Elevation

Borders and surface steps carry hierarchy. Shadows exist only for floating layers: `--shadow-sm` for sticky header (after scroll), `--shadow-md` for dialog/sheet/mobile action bar. No drop shadows on content cards.

### 6.5 Z-index ladder

`0` content → `10` sticky in-page subnav → `20` site header → `30` mobile action bar → `40` sheet/drawer scrim → `50` dialog → `60` toast.

### 6.6 Header & mobile action bar

- **Header**: 72px desktop / 60px mobile; transparent over the hero, then `#0A0A0B` at 92% + hairline + `--shadow-sm` after 24px scroll. Hides on scroll-down, returns on scroll-up (mobile only). Nav (desktop): خانه · کلاس‌ها · برنامه هفتگی · مربیان · گالری · تعرفه · تماس. Right side: `ورود اعضا` (ghost) + `رزرو جلسه` (primary).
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

Sizes: `sm 36px`, `md 44px`, `lg 52px` (mobile primary is always ≥48px). Icon-only buttons: 44×44 minimum, `aria-label` required. Loading: label swaps to a spinner + Persian verb («در حال رزرو…»), width locked to prevent layout shift. Disabled: 40% opacity + `cursor: not-allowed`, never removed from the tab order without reason.

### 7.2 Core components

| Component | Anatomy / behaviour | States |
|---|---|---|
| **Section header** (`dg-section-head`) | red 16px dash + eyebrow, H2, optional lead (max 60ch), optional trailing link `همه کلاس‌ها ←` | default |
| **Program card** (`dg-program-card`) | 4:5 duotone image (or type-only), name, `kind` chip (خصوصی/گروهی), duration, price, capacity meter, hover: red rail 2→6px + image zoom 1.03 | default / hover / focus / sold-out (desaturated + «تکمیل») |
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

### 11.1 Home — `/`

1. **A · Hero** (dark, 88vh desktop / auto mobile): eyebrow «باشگاه بدنسازی دات — لاهیجان»; H1 three beats («قوی‌تر از دیروز / منظم‌تر از همیشه / همین امروز شروع کن» — final wording for approval); lead (1 line, ≤90 chars); dual CTA `رزرو جلسه` + `ورود اعضا`; screen-card cluster (next session · this week · your credits — real data if available, otherwise the three cards become: hours card, women's-session card, phone card).
2. **B · Info strip**: `۸ تا ۲۲، هفت روز هفته` · `لاهیجان، کمربندی، نبش ترمینال جدید` · `۰۹۳۳۳۳۰۵۵۰۹` (tel: link).
3. **C · Programs**: 3–4 cards from `listServices`; trailing `همه کلاس‌ها`.
4. **F · Why DOT**: 4 stat/feature blocks with oversized numerals (`۷ روز`, `۲۲ ساعت`, `۱ مربی مخصوص`, `۰ بهانه`).
5. **D · Timetable teaser**: next 7 days, next available slots, capacity meters; CTA `برنامه کامل`.
6. **C · Coaches**: 3 coach cards (from `listResources kind:staff`), each with `دیدن برنامه`.
7. **G · Gallery teaser**: 5-image asymmetric mosaic → `/gallery`.
8. **H · Member words**: real quotes only; omit if none.
9. **E · Membership teaser**: what a membership includes + `هماهنگی و ثبت‌نام` (no fake checkout).
10. **I · Location & hours**: address, map link (coords), phone, Instagram; note about women's sessions (Pending Q-A).
11. **K · Footer**.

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
- **`/account`** hub — profile header + credits ring + next booking + quick links; `/account/bookings`, `/account/credits`, `/account/profile`.
- **`/privacy`, `/terms`** — long-form light band, max 68ch.
- **404** — «این صفحه پیدا نشد» + links home/schedule.

---

## 12. Content & SEO

- **Titles** (≤60 chars): `باشگاه دات | بدنسازی و برنامه تمرینی در لاهیجان`. Per-route suffix `— باشگاه دات`.
- **Meta description**: 140–160 chars, includes Lahijan + hours + phone intent.
- **JSON-LD** `HealthAndBeautyBusiness`/`SportsActivityLocation` with `name`, `telephone`, `address`, `geo`, `openingHoursSpecification` (Mo–Su 08:00–22:00), `sameAs` Instagram. **Only real data** from the Instagram profile; no invented ratings/reviews.
- **Open Graph**: 1200×630 duotone image with the wordmark; per-route override where a real photo exists.
- **Routing**: path params (`/programs/[id]`) so links are shareable; every page reachable by URL; no `?id=`.
- Persian numerals everywhere user-facing; `tel:` links in Latin digits (`tel:+989333305509`), displayed in Persian.
- No fake urgency ("۲ نفر باقی مانده" only if the API says so), no fake scarcity counters, no invented testimonials.

---

## 13. Implementation notes (how this lands in the scaffold)

| Concern | Where | Constraint |
|---|---|---|
| Tokens (ramps, semantic aliases, spacing, radius, easing) | append a second `@theme` block in `src/styles/tokens.css` | file is **not** hash-pinned; the scaffold's own comment says the agent appends a brand override block |
| Site components / classes | `src/styles/components.css`, `src/styles/site.css` + `src/components/site/**` | editable |
| Chrome | `src/components/Layout.jsx` (header, action bar, footer) | layout is discovered by glob; it must not use router hooks outside `<BrowserRouter>` |
| Pages | `src/pages/**/*.jsx` | only place routes come from; `[id].jsx` for params |
| Images | `public/images/**` + `joorchin/assets.json` keys + `image(key)` | never a hardcoded `/images/...`; a key must be declared or the helper throws |
| Data | `@/api/plugins/bookings`, `@/api/plugins/auth`, `@/api/joorchin` entities | no direct `fetch`, no `@/api/backoffice/*` in visitor pages |
| Models | `joorchin/models.json` (Persian labels, per-action permissions, ≤25 models) | owner-scoped read for any member health data |
| **Never touched** | `src/App.jsx`, `src/main.jsx`, `src/api/**`, `src/lib/**`, `vite*.config.js`, `index.html`, `vendor/site-ui/**`, `src/miniapp/**`, `public/fonts/**` (145 hashed files) | `pnpm check:joorchin` gates it |

**Asset inventory required before P1 (Pending):** logo (SVG, mono + red), 6–10 gym photographs (≥2000px, licence confirmed), 3–5 coach portraits, one OG image, favicon/app icons. Sizes: hero 1920×1080 (≤220KB WebP/AVIF), program 4:5 800×1000, coach 4:5 800×1000, gallery 1:1 1200×1200.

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
  --radius-button:8px; --radius-pill:9999px;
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
| **Q-C** | The Pinterest JPG uploaded into the workspace | Pixel-level validation of this system |
| **Q-D** | Pricing model (per session / membership / punch card / phone-only) | `/membership`, program cards, CTA copy |
| **Q-E** | Are bookings taken online at all in phase 1, or is the site "call/reserve via phone"? | `/schedule` → `/book` depth |

Until Q-A…Q-E are answered, the system above is complete and buildable **except** for the specific content and the two commerce surfaces — and it degrades honestly rather than with mock data.
