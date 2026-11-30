# DOT GYM — Technical Audit Report

**Project:** DOT GYM (باشگاه بدنسازی دات), Lahijan, Gilan, Iran
**Repository:** `fardad-maboudi/dot-gym` — branch `arena/88739b8f-dot-gym`; scaffold available on `main` @ `3e5f857`
**Joorchin app ID:** `6b0d60728d5ceb68dfe8d998` (Studio)
**Audit date:** 2026-11-30 · revised after the scaffold, app ID and reference image were supplied
**Status:** Discovery only. No application code was written, and no existing behaviour was modified.
**Platform:** Joorchin generated-site (native React + Vite), package `@joorchin/client-sdk` v0.3.2 / generated-site v1.0.117

---

## 0. Executive summary

At the first pass the repository held **one file**, `README.md`, describing a scaffold that was absent. That is no longer true: `main` now carries the full J-T scaffold (333 files, `scaffoldRevision 3a3552ba…`, v1.0.117), the Joorchin app ID is known (`6b0d60728d5ceb68dfe8d998`), and the visual reference is committed as `public/images/reference-image.jpg`. This branch still holds only the two documents — bringing `main` in is the first mechanical step of implementation.

So the honest starting position is:

1. **The working branch was empty; `main` now carries the scaffold.** At the time of the first pass this repository held only `README.md`. The owner has since pushed the J-T scaffold to `main` (`2e2b84d set the structure`, `3e5f857 add reference-image`, 333 files) and supplied the Joorchin **app ID `6b0d60728d5ceb68dfe8d998`** and the reference image. The scaffold is therefore real and verified in-repo (§2.1); it is **not yet on this working branch**, which is a mechanical, one-command step once implementation is approved.
2. That promised architecture was verifiable upstream. I inspected the real starter (`tahalahij/J-T`, the public scaffold this README is copied from) and the public SDK, so the target architecture, the immutable/editable file split, routing, auth and booking contracts are all documented below with evidence — not guessed.
3. **Nothing about DOT GYM's own backend is known or verified.** There is no `VITE_APP_ID`, no Joorchin app, no installed plugins, no seeded services/resources, and no credentials in this repo or in this session. Everything server-side is contract-level only.
4. **The visual reference is now in hand.** The Pinterest URL is TLS-blocked from this sandbox, but the owner committed the file as `public/images/reference-image.jpg`, and `DESIGN.md` §2 is written from the pixels: a desktop landing page (header, hero, stats band, programs section) plus a three-screen app triptych. It corrected five assumptions from the earlier metadata-only pass.
5. **There are zero brand assets in the repository** — no logo file, no photography. `public/images/reference-image.jpg` is a *design reference*, not a brand asset. Instagram confirms the brand exists and gives contact facts; it does not give us licence to reuse its images.

**Recommendation:** do not start page implementation yet. First resolve four decisions (§9): scaffold restoration, Joorchin app identity, plugin installation, and assets/reference confirmation. Everything else is designed and ready.

---

## 1. Method and evidence

| # | Source | What it establishes | Confidence |
|---|---|---|---|
| 1 | Local repo + `origin/main` (`git fetch`, `git ls-tree`, `git show`) | `main` @ `3e5f857` carries the full J-T scaffold (333 files); this working branch still holds only docs | **Verified** |
| 2 | `README.md` + `package.json` + `joorchin/project.json` on `main` | Intended platform, page rules, commands — now backed by real files (`scaffoldRevision 3a3552ba…`, v1.0.117) | **Verified** |
| 3 | `tahalahij/J-T` via GitHub API | The real scaffold this README is derived from: file inventory, hash manifest, routing, auth/booking clients, styles, fonts, exporters | **Verified upstream** (public repo, `scaffoldRevision 3a3552ba…`, `generatedSiteVersion 1.0.117`) |
| 4 | `@joorchin/client-sdk@0.3.2` from npm (109 files, type declarations + bundled routes) | Platform API surface: entities, auth, bookings, functions, integrations, plugins, push, payments, websocket | **Verified**, contract-level only (no live calls) |
| 5 | `https://www.instagram.com/dot__gym/?hl=en` | Brand identity, audience, contact facts, content style | **Verified** (public profile page) |
| 6 | `public/images/reference-image.jpg` on `main` (736 × 1104) | Visual reference: desktop landing page + 3 app screens | **Verified** (pixels inspected; see `DESIGN.md` §2) |
| 7 | `fardad-maboudi/inorth-clinic-booking`, `inorth-jerka` (same owner, prior integrations) | How this owner has integrated the same platform before; known platform defects; `DESIGN.md`/`FEATURES.md` house style | **Verified as prior art**, treated as *claims to re-verify*, not as SDK truth |

No backend call was made with real credentials, because none exist. No statement in this report should be read as "this endpoint works" — only "this endpoint is in the published contract".

---

## 2. What exists today

### 2.1 Repository inventory

**Branch `arena/88739b8f-dot-gym` (this working branch, base `a0b5c21`)**

```
/home/user/dot-gym
├── .git/
├── README.md
├── AUDIT.md      ← this document
└── DESIGN.md
```

**`origin/main` @ `3e5f857`** — the real scaffold, verified in-repo:

```
a0b5c21  first commit            (README only)
2e2b84d  set the structure       (J-T scaffold: 332 files)
3e5f857  add reference-image     (public/images/reference-image.jpg)
```

| Check | Result |
|---|---|
| File count on `main` | **333** tracked files |
| `package.json` | `generated-site` v**1.0.117**, `packageManager: pnpm@12.3.4`, same scripts as upstream J-T |
| `joorchin/project.json` | `{"contractVersion":1,"runtime":"native","scaffoldRevision":"3a3552ba744cd27890a2d49e7772f9d05207cdb254d89d301296fb0634612528"}` — **matches the upstream manifest exactly** |
| Platform-owned manifest | `joorchin/contracts/native-scaffold.json` present (145 hashed files) |
| Locked/editable split | identical to upstream: `src/App.jsx`, `src/api/**`, `src/lib/**`, `vite*.config.js`, `index.html`, `vendor/site-ui/**`, `public/fonts/**` are pinned; `src/pages/**`, `src/components/ui/**`, `src/styles/*`, `joorchin/*.json`, `public/images/**` are authored |
| Pages present | `src/pages/Home.jsx` only (the scaffold's sample page — it must be replaced) |
| Models | `joorchin/models.json` — one sample `inquiry` model (public create, read/update/delete denied) |
| Assets | `joorchin/assets.json` → `sample`; `public/images/` → `sample.png` + `reference-image.jpg` (**the latter is undeclared**, see §2.3) |
| Excluded from the repo | `node_modules/`, build output (normal `.gitignore`) |
| Not present | `.env`, any app ID or credential file — the app ID is supplied out of band (§9) |

**Consequence:** the earlier blocker is gone. What remains is (a) fast-forward/merge `main` into the working branch, (b) inject `VITE_APP_ID=6b0d60728d5ceb68dfe8d998` at build/run time, (c) install plugins on the app (§7 R3). The README's commands now apply to real files.

### 2.2 README promises vs. reality (now reconciled)

| README claim | `main` |
|---|---|
| `src/pages/**/*.jsx` are the pages | ✅ `src/pages/Home.jsx` present, router discovers it |
| `vendor/site-ui` vendored unchanged | ✅ present (v0.1.8, `file:` dependency) |
| `joorchin/models.json` defines models/permissions | ✅ present (sample `inquiry`) |
| `public/images/` + `joorchin/assets.json` for images | ✅ present (`sample` declared; `reference-image.jpg` intentionally undeclared) |
| `pnpm install --frozen-lockfile --ignore-scripts`, `pnpm dev/test/build`, `pnpm export:*` | ✅ `pnpm-lock.yaml` + all scripts present — **not yet executed by us** |
| Platform entry files must not be modified | ✅ 145 files hash-pinned; `check:joorchin` enforces |

### 2.3 The reference image (now available in-repo)

`public/images/reference-image.jpg` — 109,420 bytes, 736 × 1104. Not "six app screens in a row": it is a **composite of a desktop landing page (header, hero, stats band, programs section) plus a three-screen mobile app triptych** for a fictional "STRONGER FITNESS" brand. The full transcription and the rules extracted from it are in **`DESIGN.md` §2**; that analysis corrected five earlier assumptions (red budget, photographic treatment, corner radii, hero composition, and the reference's own structure).

Two asset-handling facts worth recording:

- It is **not declared in `joorchin/assets.json`**, so `image('reference-image')` would throw — correct, because no page should use it.
- It sits in `public/`, which Vite copies wholesale, so it **would ship in the published bundle**. Recommendation: relocate it to a non-published path (e.g. `docs/reference/`) before export. Not changed in this pass (no code or asset moves were requested).

### 2.3 The architecture (verified in `origin/main`, identical to upstream `tahalahij/J-T`)

The starter is a real, self-contained Vite/React scaffold with a hard split between **platform-owned** and **author-owned** files, enforced by a hash manifest.

**Stack (from upstream `package.json`, `generatedSiteVersion 1.0.117`)**

- React `19.2`, React DOM `19.2`, `react-router-dom` `7.18`
- Vite `7.2` (+ `@vitejs/plugin-react` 5.1), Tailwind CSS `4.1` via `@tailwindcss/postcss`, PostCSS, autoprefixer
- Radix UI primitives (accordion, checkbox, dialog, dropdown-menu, label, popover, radio-group, select, separator, slider, slot, switch, tabs)
- `framer-motion` 12, `lucide-react` 0.561, `@iconify/react`, `@keyline-icons/react`
- `@tanstack/react-query` 5, `sonner` (toasts), `vaul` (drawers), `cmdk` (command menu), `recharts` 3 (charts), `class-variance-authority`, `clsx`, `tailwind-merge`
- `workbox-window` 7.4 + `vite-plugin-pwa` (PWA), `@joorchin/site-ui` (`file:vendor/site-ui`, v0.1.8)
- Babel parser/generator/traverse/types (used by the platform checkers), `ajv`, `tar` (dev)
- Package manager pinned: **`pnpm@12.3.4`**
- **Note:** the root starter does **not** depend on `@joorchin/client-sdk`. The delivered app talks to the API through its own `src/api/*` transport (see §3). The public SDK is the *documentation of the same API* and the supported path for BYF/customer-hosted apps — they must not be mixed.

**Scripts**

```json
"dev":        "vite --config vite.standalone.config.js",
"build":      "pnpm check:joorchin && pnpm typecheck && vite build --config vite.standalone.config.js",
"lint":       "eslint src",
"typecheck":  "tsrs --noEmit -p jsconfig.json",
"check:joorchin": "node scripts/check-compat.mjs",
"test":       "node --test scripts/*.test.mjs",
"export:joorchin": "node scripts/export-source.mjs",
"export:bundle":   "node scripts/export-bundle.mjs"
```

**The immutable/editable split** — `joorchin/contracts/native-scaffold.json` lists **145 hash-pinned files** (`revision 3a3552ba744c…`, `sourceCommit e509092…`). Notably:

| Locked (must stay byte-identical) | Editable / authored |
|---|---|
| `index.html`, `vite.config.js`, `vite.standalone.config.js`, `jsconfig.json`, `postcss.config.js` | `src/pages/**/*.jsx` (**zero** pages are locked) |
| `src/main.jsx`, `src/App.jsx` (platform router) | `src/components/ui/*` (all primitives), `src/components/Layout.jsx` |
| `src/api/**` (joorchin, auth, plugins, backoffice, hooks, validate, telegram-session) | `src/styles/{tokens,base,site,components,utilities}.css` |
| `src/lib/{images,asset-url,money,page-routes,cart-context,i18n-context,viewport-recovery}.js` | `src/config/{site,plugins}.js` (platform also overwrites `plugins.js`) |
| `src/components/{BuildingPlaceholder,PageSkeleton,RouteErrorBoundary}.jsx`, `src/components/push/*` | `src/components/{ThemeToggle,JoorchinBuiltBy}.jsx`, new components |
| `src/config/pwa.js`, `src/styles/miniapp.css`, `src/miniapp/**`, `public/{fonts,icons,*.js,*.svg}`, `vendor/site-ui/**` | `joorchin/{models,assets,project}.json`, `public/images/**` |

Practical meaning for this project: **the entire design system is ours to write** (`src/styles/*.css` + `src/components/ui/*`), while the router, API clients, image helper, fonts and exporters are fixed. That is a comfortable split and it removes the "don't touch existing functionality" worry — we simply must not edit locked files.

**Routing model** (from the locked `src/App.jsx`, which is heavily documented in-file):

- Pages are discovered by `import.meta.glob("./pages/**/*.jsx")`; dropping a file in creates the route (Vite HMR even watches file *add*).
- `pages/Home.jsx` or `pages/Index.jsx` → `/`; otherwise the first page is promoted to `/`.
- `pages/About.jsx` → `/about`; `pages/Shop/ProductList.jsx` → `/shop/product-list`; `pages/Shop/index.jsx` → `/shop`.
- `pages/Product/[id].jsx` → `/product/:id` (path params are supported — use them, not `?id=`).
- `*Routes.jsx` files are route-table helpers, **not** pages.
- `src/components/Layout.jsx` (or `components/**/Layout.jsx`) wraps `<Routes>` if present — this is the sanctioned place for site chrome.
- Every route is `lazy` + wrapped in `RouteErrorBoundary`; anything rendered in `App()` sits **outside** `<BrowserRouter>` and must not use router hooks.
- `BrowserRouter` basename is `import.meta.env.BASE_URL`, so preview deploys under `/app/<appId>/` work — hardcoded `/`-absolute asset paths break.
- Plugins (cart, i18n) mount lazily from `src/config/plugins.js` (`enabledPlugins`).

**Build/export pipeline:** `check:joorchin` validates compatibility and scaffold hashes; `export:joorchin` and `export:bundle` independently rebuild at `/` **and** `/app/joorchin-compat/` before emitting a source tarball and a full bundle (`manifest.json`, `app.json`, `entities.json`, nested `source.tar.gz`). Joorchin re-validates on import with its own trusted copy — editing the local checker cannot bypass it.

### 2.4 Brand assets

- **Logo:** none. No `.svg`/`.png`/`.ai` in the repo. The Instagram avatar is neither downloadable here nor licensed to us. `DESIGN.md` §5.3 ships a *typographic lockup* (`DOT` / `GYM` + red square) until an owned file exists.
- **Photography:** none. `public/images/` contains only the scaffold's `sample.png` and the design reference.
- **Icons:** lucide + `@iconify/react` + `@keyline-icons/react` ship with the scaffold.
- **Brand facts that do exist** (Instagram, public profile): name "باشگاه بدنسازی دات" / `@dot__gym`; phone `09333305509`; address Lahijan, Kamarbandi, opposite the new terminal, inside the alley; coordinates `37.209896, 50.028282`; hours **08:00–22:00**; ~2,431 followers; bodybuilding content with a strong women's-training emphasis (`#باشگاه_بانوان`); most recent posts Sep 2026.

**Implication:** the reference gives us the *system* (composition, type behaviour, red usage, card grammar) but **no usable brand imagery**. Photography-first sections remain blocked on owner-supplied, licence-cleared assets (Q-B), and the design must degrade to type + hairlines + the dot motif without looking unfinished.

---

## 3. Backend integration capabilities

### 3.1 Two transports, one API — pick one

| Transport | Where it lives | Used by |
|---|---|---|
| **Generated-site transport** | `src/api/joorchin.js` (locked) — `joorchinFetch`, `parseJoorchinResponse`, `asRowList`, error copy, app-scoped base `/api/v1/apps/${APP_ID}` | **This project.** All visitor data goes through `@/api/joorchin` + `@/api/plugins/*` |
| **Public SDK** `@joorchin/client-sdk@0.3.2` | npm package, `createClient({ appId, serverUrl, tokenStorageKey })` | Customer-hosted / BYF apps. Documents the same routes; **not installed here** |

Verified helpers exported by the generated-site transport (`src/api/joorchin.d.ts`, 43 exports): `entitiesUrl`, `joorchinFetch`, `parseJoorchinResponse`, `surfaceJoorchinError`, `joorchinResponseError`, `asRowList`, `listEntities`, `getEntity`, `createEntity`, `updateEntity`, `deleteEntity`, `bulkCreateEntities`, `bulkDeleteEntities`, `listPluginRecords`, `getPluginRecord`, `createPluginRecord`, `updatePluginRecord`, `deletePluginRecord`, `requestAppApi`, `getPluginAction`, `requestPluginAction`, `postPublicPluginAction`, `postIntegrationAction`, `getPublicSettings`, `getPublicSiteSettings`, `track`, plus payment helpers (`asPaymentOutcome`, `normalizeGatewayReturn`, `paymentRedirectOf`, `isSandboxPayment`, `redirectToPayment`, `appUrl`, `appBasePath`) and `APP_ID`, `JOORCHIN_ERROR_COPY`.

Its error contract is worth adopting as-is: thrown `Error` whose `message` is short Persian copy safe to render, with `status`, `code`, `details`, `diagnostic`, `retryable` carried separately; gateway 502/503/504 are mapped; "Failed to fetch" is normalised. Lists resolve to `Array` **and** answer to `.items/.data/.results/.rows/.total` (no response-shape guessing).

### 3.2 Route surface (from `@joorchin/client-sdk@0.3.2` bundled routes + J-T clients)

Base: `/api/v1/apps/${appId}/`

| Area | Routes |
|---|---|
| **Entities** (generic models) | `GET/POST entities/{entityName}`, `GET/PATCH/PUT/DELETE entities/{entityName}/{id}`, bulk create/delete, `entities/User/me` |
| **Auth (customer)** | `auth/initiate`, `auth/verify-otp`, `auth/login/password`, `auth/forgot-password`, `auth/reset-password`, `auth/update-password`, `auth/logout`, `auth/refresh`; app-scoped aliases under `/apps/:appId/auth/*`; OTP also via `/api/v1/auth/initiate|verify-otp` + `x-app-id` |
| **Auth (site staff)** | `auth/admin/initiate`, `auth/admin/verify-otp`, `auth/admin/login/password`, `auth/admin/forgot-password`, `auth/admin/reset-password` — requires active site membership |
| **Profile** | `users/me` (GET/PATCH), `members`, `roles` |
| **Functions** | `functions/{functionName}` |
| **Integrations** | `integration-endpoints/Core/{endpoint}`, `integration-endpoints/installable/{pkg}/integration-endpoints/{endpoint}` |
| **Plugins (generic)** | `plugins/{pluginId}/schema`, `plugins/{pluginId}/status`, `plugins/{pluginId}/data/{entity}` CRUD (staff), plugin `action` endpoints |
| **Bookings plugin** | `plugins/bookings/availability`, `slots`, `slots/{id}`, `slots/{id}/book`, `slots/{generate,bulk-delete,delete-range,recurring}`, `bookings`, `bookings/{id}` + `cancel/check-in/complete/confirm/no-show/reschedule`, `my`, `calendar`, `services`, `services/{id}/package/purchase`, `events`, `events/{id}/{book,cancel,package/purchase,registrations}`, `credits`, `credits/my`, `credits/{id}/consume`, `clients/{id}/credits`, `locations`, `google/{status,disconnect,oauth/start,oauth/callback}` |
| **Assets / publishing** | `assets/`, `assets/policy`, `assets/upload`, `assets/{permalink}`, `publish`, `rollback`, `subdomain`, `custom/reassign` |

Routes marked staff-only (`bookings/*` manager view, `members`, `roles`, `publish`, `rollback`, `plugins/{id}/data/*` writes) require a **site membership + capability**; a customer token gets **403**, and a preview token never grants staff authority.

### 3.3 Guest-session headers the API expects

`x-booking-session: <uuid>` (guest booking identity, J-T stores it in `localStorage` as `joorchin-booking-session`), `x-cart-session` (ecommerce), `x-app-id` (customer OTP), `x-joorchin-surface: telegram-miniapp` (Mini App), `X-Joorchin-Client` (client identity). These must be sent by the existing clients — page code must never hand-roll them.

---

## 4. Authentication and authorization

### 4.1 Audiences (verbatim contract from `.joorchin/AUTH.md`)

| Audience | Helpers | Token audience |
|---|---|---|
| Customer / member | `requestOtp`, `verifyOtp`, `loginWithPassword` | `site_user` |
| Shop owner / admin / invited staff | `requestAdminOtp`, `verifyAdminOtp`, `loginAdminWithPassword` | `site_admin` (needs membership) |
| Anonymous visitor | none | public content only |
| Studio preview | platform-managed | `preview` — **does not prove staff membership** |
| Joorchin operator | Admin panel only | `platform_staff` (forbidden in site pages) |

**"Admin" means staff of this site.** A customer token, a `preview` identity, or `role: 'admin'` on a user object cannot confer staff capability; the server's membership/capability check is authoritative and can be revoked mid-session.

### 4.2 Session mechanics (verified)

- Customer OTP login → `{ token, refreshToken?, user }`; the delivered client stores the user token in `localStorage` under `joorchin_user_token:${VITE_APP_ID}` with the refresh token beside it, while the Studio preview token lives in `sessionStorage`. `getAuthHeaders()` prefers the runtime/user token over the preview token.
- `refreshSession()` posts the refresh token to `/api/v1/auth/refresh`; 401s are retried **once** with a single-flight refresh (`withSession`), so parallel calls do not stampede the refresh endpoint.
- 401 = "needs a valid session"; 403 = "session lacks permission". The contract explicitly forbids falling back to customer login or a preview token to make a denied staff call succeed.
- `me()` / `users/me` resolves live identity; `logout()` clears the stored pair.
- Iranian mobile numbers are normalised to `+989XXXXXXXXX` and displayed as `09XXXXXXXXX`; Persian/Arabic digits are handled (`normalizeIranianMobile`, `formatIranianMobile`, `toLatinDigits`).
- Passkey (`@simplewebauthn/browser` in the sibling project) and magic-link schemas exist in SDK types; **neither is wired in this scaffold** — treat as unavailable unless added.

### 4.3 Authorization for data

Model and field permissions are declared per action (`read`/`create`/`update`/`delete`) as an audience: `{ public: true }`, `{ authenticated: true }`, `{ owner: true }`, `{ roles: [...] }`, `{ deniedRoles: [...] }`. **An empty permission denies**; a denied role wins over a granted one. Field types: `string, number, boolean, date, array, object, objectId, user`. Limits: **max 25 models per app**.

This matters for DOT GYM: member health/progress data must use `{ owner: true }` on read, never `{ authenticated: true }`.

---

## 5. Data models and operations available

### 5.1 Generic entities (app-defined) — **no backend work needed**

Defined in `joorchin/models.json` as `[{ name, schemaDefinition: { label, description, required[], properties{...} } }]` with Persian labels. Full CRUD for staff; visitor create/read only where the model permits. The starter ships a single example model:

```json
[ { "name": "inquiry",
    "schemaDefinition": { "label": "...", "required": ["name","message"],
      "properties": { "name": {"type":"string",...}, "message": {"type":"string",...} } } } ]
```

This is the honest, supported way to add DOT GYM-specific content (FAQs, contact messages, coaches if the bookings plugin is unavailable, progress logs) **without inventing an API**.

### 5.2 Bookings plugin — the closest thing to a gym domain

Verified schemas (`contracts/schemas/bookings.d.ts`):

| Model | Fields (abbreviated) |
|---|---|
| `BookingService` | `name, group, slug, description, kind: solo\|group, durationMinutes, bufferBefore/AfterMinutes, price, depositAmount, capacity, resources[], requiresConfirmation, autoConfirm, color, location, savedLocationId, sortOrder, active, intakeFields[]` |
| `BookingResource` | `name, kind: chair\|court\|equipment\|other\|room\|staff\|table, title, avatar, color, capacity, active` |
| `BookingSlot` | `startsAt, endsAt, capacity, capacityTotal, available, service, resource, price, title` |
| `Booking` | `slotId, customerName, customerPhone, customerEmail, status: pending\|confirmed\|cancelled\|completed\|no_show\|rescheduled, startsAt, endsAt, service, resource, seats, partySize, notes, staffNotes, intake, paymentStatus: unpaid\|paid\|deposit_paid\|credit\|refunded, price, paidAmount, creditId, source: web\|miniapp\|phone\|staff\|telegram\|walk_in, cancelledAt/By/Reason, rescheduledTo/From, checkedInAt, completedAt, noShowAt, guestSession` |
| `BookingCredit` | `clientId, clientPhone, packageId, packageName, serviceIds[], totalSessions, remainingSessions, usedSessions, status: active\|exhausted\|expired\|revoked, expiresAt, grantedAt, grantReason` |
| `BookingEvent` + registration | recurring events, capacity, registrations |
| Admin-only extras | `calendar`, `availability`, walk-ins, credit granting, Google Calendar/Meet OAuth |

Visitor operations available to us: list active services, list active resources, read availability/slots, read one slot, book a slot (guest or member), cancel, reschedule, my bookings, my credits, list/book events.

**This covers:** class/training-session scheduling, per-trainer resource calendars, capacity, deposits, punch-card session credits, events (e.g. workshops, in-body testing days).

### 5.3 Ecommerce plugin

`EcommerceProduct` + `EcommerceOrder` (`PENDING, PROCESSING, SHIPPED, DELIVERED, CANCELED, FAILED, RETURNED`), cart session header, server-side price recomputation (totals from the browser are ignored by design), payment redirect + gateway-return normalisation, card-to-card flow, sandbox-payment detection. Disabled by default (`enabledPlugins.ecommerce: false`).

### 5.4 Other verified capabilities

- **Payments (core contracts):** gateways include `zarinpal, zibal, idpay, payping, nextpay, sadad, saman, parsian, mellat, vandar, toman, digipay, snapppay, ghesta, torobpay, azkivam, bazaarpay, novapay, asanpardakht, cardtocard, cod`; statuses include `pending, verifying, awaiting_manual_approval, paid, failed, cancelled, refunded, refund_requested, refund_failed, partially_refunded, disputed`; currencies `IRR`/`IRT`. **The gateway must be configured per app by the platform/owner** — the contract existing does not mean a gateway is enabled.
- **Assets:** `image(key)` from `@/lib/images` reads `joorchin/assets.json` + a generated `joorchin-assets.generated.json`; without `VITE_APP_ID` it falls back to `BASE_URL` + file path; with an app, the asset must have been imported or it **throws** (`Image X has not been imported`). Never hardcode `/images/...`.
- **PWA/push:** `src/config/pwa.js`, `vite-plugin-pwa`, `public/push-sw.js`, `components/push/*` (enable notifications, permission state, preferences, reminder time picker, install hint). Push is BYF-capable (`site.push` in the public SDK) — availability for this app depends on plugin install.
- **SEO:** `src/seo/StorefrontHead.jsx` per-route meta, `EnamadSeal.jsx`, telemetry, offline page, visual-edit overlay.
- **Telegram Mini App runtime:** `src/miniapp/**` + `miniapp/index.html` are part of the locked scaffold (separate Vite entry) — a Mini App surface is possible later without restructuring.
- **Realtime:** SDK exposes `RoomsSocket`; the generated-site scaffold has no wired socket client — do not assume live updates.

### 5.5 What does **not** exist (verified absences, not opinions)

| Need for DOT GYM | Available today | Verdict |
|---|---|---|
| Memberships / subscriptions / plans ("3 months unlimited") | No membership model in the bookings domain; core `CorePayment.purposes` mentions `subscription`/`plan_upgrade`, but no site-facing subscription CRUD or purchase flow is exposed in the visitor transport | **Gap** — needs backend support, or model as ecommerce product + manual credit grant |
| Class schedule with recurring weekly timetable | `slots/recurring` is a **staff** route; visitors can only read generated slots | Site can display, not self-schedule — scheduling is done by staff/Studio (acceptable) |
| Purchasing session credits online | `services/{id}/package/purchase` exists in routes, but a prior integration's notes (`inorth-clinic-booking/FEATURES.md`) record that it *"mints credits with no payment and no owner link"*. **Unverified here, and unsafe to expose as a paid flow.** | **Gap / risk** — needs platform confirmation |
| Trainer profiles as first-class content | `BookingResource{kind:'staff'}` has `name, title, avatar, color` only (no bio, specialties, certifications) | **Partial** — bios need a custom entity or a `description`-carrying type |
| Body metrics / progress tracking (weight, BF%, photos) | Generic entities (owner-scoped permissions) only; no charts/integration | **Custom model required**; privacy-critical |
| Workout programming / member logbook | Nothing | **Out of scope** without a real model + rules |
| Payments from visitor pages for memberships | Payment contracts + ecommerce checkout (plugin, disabled by default); no generic "pay invoice" visitor endpoint | **Gap** |
| SMS/WhatsApp/Instagram messaging, booking reminders | `integration-endpoints` (`Core/SendSms`, installable packages) exist; nothing configured, no templates | **Gap** — needs integrations enabled + templates |
| Analytics / reports dashboard | `recharts` is bundled; backoffice `data-export` module exists; platform Studio has reports | Staff analytics = **out of scope** for the visitor site |
| Blog / CMS articles | Generic entities + pages | **Supported** if modelled |
| Multi-language (fa/en) | i18n provider + `src/locales/{fa,en}.json` exist, `enabledPlugins.i18n: false`; DOT GYM is Persian-first | **Not needed now** |
| File uploads from visitors | `assets/upload` exists but is staff/app-scoped | **Gap** for member photo progress |

---

## 6. Existing functionality that can be reused

If/when the scaffold is restored, we get all of the following for free and should not rebuild any of it:

1. **Routing + lazy pages + per-route error boundary** (locked `App.jsx`) — including preview basename handling.
2. **API transport** with Persian error copy, retry semantics, refresh single-flight, list normalisation (`@/api/joorchin`).
3. **Auth client** for OTP/password + session storage + `me()` (`@/api/plugins/auth`).
4. **Bookings visitor client** (`@/api/plugins/bookings`: `listServices`, `listResources`, `listAvailability`, `listSlots`, `getSlot`, `bookSlot`, `cancelMyBooking`, `rescheduleBooking`, `listMyBookings`, `myCredits`, events).
5. **UI primitives**: button, card, badge, dialog, sheet, drawer (vaul), dropdown, popover, select, radio-group, switch, tabs, table, input, textarea, label, form + `useFormState`, pagination, sonner toasts, breadcrumb, upload-progress button.
6. **`@joorchin/site-ui`** helpers: `Price`, `ProductCard`, `QuantitySelector`, `AddToCartButton`, `CartCount`, `CartLine`, `OrderStatus`, `PaymentResult`, `SandboxBadge`, `EmptyState`, `ErrorState`, `Skeletons`, `RTL`, `OwnerSetupHint`, `Pagination` (Persian copy built in).
7. **Self-hosted font set** (Vazirmatn variable, Estedad 400/500/700, Sahel 400/700, Inter, plus Cairo/Almarai/Changa/Lalezar/Reem Kufi/IBM Plex Sans Arabic/Noto Kufi/El Messiri/Markazi/Amiri catalog) with `unicode-range` splits — **no CDN, so we can pick a display face without adding a dependency**.
8. **Money formatting** (`@/lib/money`: `formatMoney`, `formatPrice`, `DEFAULT_CURRENCY`), page-route vocabulary, viewport recovery, cart/i18n contexts.
9. **PWA + push components**, offline page, telemetry, Enamad seal.
10. **Mini App runtime** for a future Telegram surface.
11. **Export/verification pipeline** that builds at both `/` and `/app/joorchin-compat/`.

---

## 7. Technical risks

| # | Risk | Severity | Evidence | Mitigation |
|---|---|---|---|---|
| **R1** | **Resolved, with a sequencing caveat:** the scaffold lives on `main`, not on this working branch. Implementing here before merging would stack pages on a repo with no router, no client and no `package.json`. | Low (mechanical) | `git ls-tree origin/main` → 333 files; working tree → docs only | Bring `main` into the working branch as step 0, then `pnpm install` |
| **R2** | **App identity known but not wired.** App ID `6b0d60728d5ceb68dfe8d998` exists in Studio; nothing in the repo sets `VITE_APP_ID`, so writes stay disabled and `image()` cannot resolve tenant assets until it is injected. | High | `Home.jsx` gates on `VITE_APP_ID`; `src/lib/images.js` | Inject `VITE_APP_ID` for `dev`/`build`; verify with one real entity write |
| **R3** | **No plugin install verified.** `enabledPlugins` are all `false` in the starter snapshot; bookings/auth/ecommerce are inert until installed on the app. | High | `src/config/plugins.js`; `.joorchin/AUTH.md` ("Install the auth plugin before importing its client") | Install `bookings` (+`auth`, optionally `ecommerce`) on the app; re-verify |
| **R4** | **No live verification of any endpoint.** All capability claims are contract-level. Prior art documents real defects (e.g. `booking_credit` / `booking_event_registration` not registered in Mongo on real deployments). | High | `inorth-clinic-booking/FEATURES.md` notes | Smoke-test each used endpoint against the real app before UI sign-off |
| **R5** | **Adopting the public SDK alongside the delivered transport** would double token storage/refresh and break `getAuthHeaders()` precedence. | Medium | Root `package.json` has no SDK dep; both store `joorchin_user_token:*` | Use `@/api/*` only; do not add `@joorchin/client-sdk` |
| **R6** | **Editing a hash-pinned file silently kills import/export.** 145 files are locked; Joorchin re-validates with its own copy. | High | `native-scaffold.json`, `AGENTS.md` | Restrict work to pages/styles/ui/components/models/assets; run `pnpm check:joorchin` before every hand-off |
| **R7** | **Preview vs published base path.** Absolute `/images/...` or `/foo` links 404 under `/app/<appId>/`. | Medium | J-T `docs/FINDINGS.md` defect #4; `vite.config.js` `base` | Use `image()`, `BASE_URL`, `<Link>` from react-router |
| **R8** | **Image key lifecycle.** `image(key)` throws if the key is undeclared or the app hasn't imported the asset (`joorchin-assets.generated.json` mismatch). | Medium | `src/lib/images.js` | Declare every image in `joorchin/assets.json` in the same commit as the file; only reference imported keys |
| **R9** | **No brand assets, and no licence to Instagram media.** Building photography-first without owner-supplied files means placeholder/stock — which the brief forbids quietly doing. | High | Repo has zero assets; IG images are not ours | Get logo + photo pack (or written permission); design must degrade gracefully to type/graphic-only sections |
| **R10** | **Reference fidelity.** `DESIGN.md` §2 now matches the actual composite, but two divergences remain by necessity: no condensed display font is shipped (R18) and no licensed photography exists (R9). | Medium | `DESIGN.md` §2.3/§2.5 | Sign off `DESIGN.md` §2, then compare the first built hero against the JPG side by side |
| **R11** | **Membership/payment gap.** The most commercially important flow (sell a membership online) has no verified site-facing endpoint. A cheat using `services/:id/package/purchase` may mint credits without payment. | High | §5.5 | Do **not** ship a fake purchase flow. Launch with "reserve / enquire / pay at the desk" and document the required backend feature |
| **R12** | **Persian date/time handling.** Slots are ISO timestamps; there is **no Jalali library** in dependencies. | Medium | `package.json`; bookings `startsAt` | Use `Intl.DateTimeFormat('fa-IR', {calendar:'persian', timeZone:'Asia/Tehran'})`; format Persian digits; no new dependency |
| **R13** | **Guest booking identity.** Guest bookings ride on `x-booking-session` in `localStorage`; clearing storage orphans "my bookings". | Medium | `src/api/plugins/bookings.js` | Always offer OTP sign-in for members; explain guest-session scope in UI copy |
| **R14** | **RTL/locale traps.** Latin-only fonts break Persian word shapes; `dir` on badges/counters flips; Persian digits in inputs. | Medium | `tokens.css` comments; prior `DESIGN.md` | Enforce RTL-first with logical properties; `dir="ltr"` + `unicode-bidi:isolate` for numbers/stars/clocks only |
| **R15** | **Bundle weight.** `framer-motion` + `recharts` + Radix already in the bundle; heavy hero video/3D would hurt a mobile-first audience on Iranian mobile networks. | Medium | `package.json` | CSS-first motion, `prefers-reduced-motion`, no autoplay video above the fold, lazy-load charts |
| **R16** | **Preview tier instability is documented upstream.** `docs/FINDINGS.md` records a dev case where the import job reported `ready` while every module failed with 500, and a ~2m15s failure tail. | Low-Med | J-T `docs/FINDINGS.md` P1–P3 | Treat "preview renders + one real write succeeds" as the readiness gate, not "ready" |
| **R17** | **Content authority.** All copy is Persian and brand-specific (women's training emphasis, hours, address). | Medium | Instagram | Owner signs off copy; no machine-translated tone |
| **R18** | **No condensed display face.** The reference's heavy condensed grotesque is not among the shipped families, and `public/fonts/**` is hash-pinned, so matching it needs an approved, licensed addition. | Low | `public/fonts/catalog.json`; `native-scaffold.json` | Ship the Montserrat/Estedad approximation (`DESIGN.md` §5.2) or get Q-F approved |
| **R19** | **Reference image would ship publicly.** `public/images/reference-image.jpg` is copied into the build although no page uses it. | Low | `public/` is copied wholesale by Vite | Move to a non-published path before export (`DESIGN.md` §2.6) |

---

## 8. Recommended implementation architecture

### 8.1 Layers

```
src/pages/**/*.jsx                 route entry (thin: compose sections, no fetch)
src/components/site/**             DOT GYM sections (hero, program, timetable, ...)
src/components/**/Layout.jsx       site chrome: header, mobile action bar, footer
src/components/ui/**               primitives (owned, themeable)
src/styles/{tokens,site,components}.css   design tokens + utilities (owned)
src/lib/**                         locked helpers only (images, money, page-routes)
src/api/**                         locked transport/clients — never re-implement
joorchin/{models,assets}.json      data contract + named images
public/images/**                   actual image bytes
```

Rules: pages never fetch with `fetch()` directly; they call `@/api/plugins/*` or `@/api/joorchin`. Visitor pages never import `@/api/backoffice/*`. No `@/api/backoffice` UI in this app in phase 1 (see Q3).

### 8.2 Proposed route map (fits the page-discovery convention exactly)

| Route | File | Purpose | Data source |
|---|---|---|---|
| `/` | `pages/Home.jsx` | Hero, the two-CTA fork (شروع کن / ورود), programs, timetable teaser, coaches, gallery, location, contact | static copy + `listServices` + `listResources` |
| `/programs` | `pages/Programs.jsx` | Training programs / class types | `listServices` (booking_service, active) |
| `/programs/[id]` | `pages/Programs/[id].jsx` | Program detail + next slots + CTA | `listServices`, `listAvailability` |
| `/schedule` | `pages/Schedule.jsx` | Weekly timetable, day switcher, capacity chips | `listAvailability` / `listSlots` |
| `/book` | `pages/Book.jsx` | Booking wizard (service → slot → details → confirm) | bookings visitor client |
| `/book/[slotId]` | `pages/Book/[slotId].jsx` | Deep link from schedule into a slot | `getSlot`, `bookSlot` |
| `/coaches` | `pages/Coaches.jsx` | Trainers | `listResources` (kind staff) + optional custom entity for bios |
| `/coaches/[id]` | `pages/Coaches/[id].jsx` | Trainer profile + their next slots | `listResources`, `listAvailability` |
| `/membership` | `pages/Membership.jsx` | Plans + what's included + "enquire / pay at the desk" | custom `membership_plan` entity (read-only) — **no fake checkout** |
| `/gallery` | `pages/Gallery.jsx` | Space/equipment photography | static `image(key)` set |
| `/about` | `pages/About.jsx` | Story, hours, women's-session policy | static |
| `/contact` | `pages/Contact.jsx` | Address, map link, hours, phone, message form | `createEntity('contact_message', …)` public create |
| `/faq` | `pages/Faq.jsx` | Practical answers (hours, first session, dress code) | custom `faq` entity |
| `/auth/login` | `pages/Auth/Login.jsx` | OTP + password, `AUTH_LOGIN_PATH` | `@/api/plugins/auth` |
| `/account` | `pages/Account/index.jsx` | Member hub (needs session) | `me()`, `listMyBookings`, `myCredits` |
| `/account/bookings` | `pages/Account/Bookings.jsx` | Upcoming/history, cancel/reschedule | bookings visitor client |
| `/account/credits` | `pages/Account/Credits.jsx` | Session credits with expiry | `myCredits` |
| `/account/profile` | `pages/Account/Profile.jsx` | Name/phone, sign out | `me`, `updateMe`, `logout` |
| `/privacy`, `/terms` | `pages/Privacy.jsx`, `pages/Terms.jsx` | Required for health-adjacent data + Enamad | static |
| `/miniapp/` | platform | Telegram Mini App entry (already scaffolded) | later phase |

Notable omissions by design: no `/shop`, no `/admin`, no member workout logbook, no online membership payment — all blocked on backend support (§5.5, Q3).

### 8.3 State and data handling

- `@tanstack/react-query` for all reads (stale-while-revalidate; availability short `staleTime`, content long). Query keys centralised.
- Mutations: `useMutation` + sonner toasts + inline field errors; **never** optimistic on booking (capacity is authoritative).
- Four explicit states per data view: loading (skeletons), empty (site-ui `EmptyState`), error (`ErrorState` + retry, Persian copy from the transport), success.
- Session-aware header: anonymous → "ورود / ثبت‌نام"; member → avatar menu with حساب من / رزروها / خروج. Server remains authoritative on 401/403.
- Booking flow keeps the slot `id` in the URL so refresh/back behaves; on success, show the booking reference and clear the drafts.

### 8.4 Delivery phases

| Phase | Scope | Exit gate |
|---|---|---|
| **P0 — Preconditions** | Merge `main` into the working branch; inject `VITE_APP_ID=6b0d60728d5ceb68dfe8d998`; confirm installed plugins; confirm API origin; logo + photo pack; relocate the reference image out of `public/` | `pnpm install/dev/check/build` green; one real entity write and one real booking succeed |
| **P1 — Foundations** | Design tokens, typography, layout/chrome, primitives theming, 404/error/loading patterns, SEO defaults | Lighthouse a11y ≥ 95; no locked file touched; `pnpm check:joorchin` green |
| **P2 — Marketing surface** | Home, Programs(+detail), Coaches(+detail), About, Gallery, FAQ, Contact | All four states implemented; content signed off |
| **P3 — Booking** | Schedule, Book wizard, Book/[slotId], guest + member paths, confirmation, cancellation | Real booking created and cancelled on the live app |
| **P4 — Member area** | Auth pages, Account hub, bookings, credits, profile, privacy/terms | 401/403 handled on every guarded route; guest→member upgrade explained |
| **P5 — Hardening** | PWA/push, Mini App (optional), performance, SEO, export artifacts | Both exports produce artifacts; published preview verified |

---

## 9. Decisions required before implementation

| # | Question | Options | Recommendation |
|---|---|---|---|
| **Q1** | ~~How does the scaffold get restored?~~ **Answered:** the owner pushed the J-T scaffold to `main` (`2e2b84d`), `scaffoldRevision 3a3552ba…` matching upstream. | — | Merge/ff `main` into the working branch as step 0; do not re-copy or hand-edit the scaffold |
| **Q2** | ~~Joorchin app identity~~ **Answered:** app ID `6b0d60728d5ceb68dfe8d998`. | Still needed: API origin if not the default `https://api.joorchin.ai`, and the plugin set actually installed on the app | Nothing fake will be substituted; writes stay disabled until the ID is injected |
| **Q3** | Scope of staff tooling | **A)** No staff panel in the site (ops in Joorchin Studio/Telegram); **B)** a gated `/admin` panel using `@/api/backoffice/*` | **A** for phase 1–4; revisit after member area ships |
| **Q4** | Assets — reference **received**; still needed: logo file + photo pack (or written permission for specific Instagram posts) | Hero imagery, gallery, coach cards, OG image | Without them those sections stay typographic (type + hairlines + dot motif), never grey placeholders |
| **Q5** | Commercial model | Which is true: per-session pricing, monthly memberships, punch cards, or "call us"? | Determines whether `/membership` is an enquiry page or a checkout — no invented checkout |

**What I will not do regardless of answers:** invent endpoints, ship mock data behind a real-looking UI, present a credit-granting route as a paid purchase, edit hash-pinned files, or claim a feature is verified when only its contract exists.

---

## 10. Evidence index

| Claim area | File / URL |
|---|---|
| Repo contents, commits, branches | local `git ls-files`, `git log`, `git status`; `git ls-tree -r origin/main`; commits `a0b5c21`, `2e2b84d`, `3e5f857` |
| In-repo scaffold identity | `origin/main`: `package.json` (v1.0.117), `joorchin/project.json` (`scaffoldRevision 3a3552ba…`), `joorchin/contracts/native-scaffold.json` |
| Joorchin app identity | App ID `6b0d60728d5ceb68dfe8d998`, supplied by the owner from Joorchin Studio |
| Scaffold inventory, stack, scripts, hash manifest | `github.com/tahalahij/J-T`: `package.json`, `joorchin/contracts/native-scaffold.json`, `src/App.jsx`, `src/api/*`, `src/lib/images.js`, `src/config/*`, `src/styles/tokens.css`, `.joorchin/AUTH.md`, `docs/{REPOSITORY_CONTRACT,JOORCHIN_INTEGRATION,FINDINGS,FLOW}.md`, `AGENTS.md`, `START_HERE.md` |
| Page/route rules | locked `src/App.jsx` header contract |
| API surface and schemas | `@joorchin/client-sdk@0.3.2` (npm): `dist/types/**` (`sdk`, `site-api`, `auth`, `entities`, `bookings`, `functions`, `integrations`, `plugins`, `session`, `contracts/schemas/{bookings,core-auth,core-user,core-entity,core-payment,gallery,ecommerce,iranian-mobile}`), `dist/sdk.js` route extraction |
| Brand facts | `instagram.com/dot__gym` public profile |
| Visual reference (now in-repo) | `public/images/reference-image.jpg` (736 × 1104) on `main`; earlier metadata via `r.jina.ai` on the pinimg URL and the Pinterest pin description |
| Prior-art defects | `github.com/fardad-maboudi/inorth-clinic-booking` (`FEATURES.md`, `README.md`, `DESIGN.md`) |
