# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Dev server at localhost:3000
npm run build    # Clears .next/, sitemap, next build → /out, flattens RSC payloads, verifies /out. ALWAYS use this, never bare `next build`
npm run flatten-rsc  # Renames nested __next.*/ payload dirs to the flat names the client requests (Windows exporter bug; see below)
npm run verify   # Post-build gate: fails on 404 pages, empty listings, or any nested __next.* dir left in /out
npm run start    # Serve built output (npx serve out)
npm run lint     # ESLint (eslint-config-next core-web-vitals + typescript)
```

No test suite is configured. TypeScript strict mode is enabled. Package manager: **npm** (package-lock.json committed).

## Project Overview

**AstroEshop** is an Indian astrology e-commerce storefront targeting the Hindi/Indian market (INR, vedic content, GST number). It is a **fully static Next.js export** that fetches all data from a **WordPress + WooCommerce backend** at `https://api.astroeshop.com`. Business entity: **AVIS TRADERS**, GST `06BNGPK0966D1Z6`, Gurugram.

## Static Export Constraint

`next.config.ts` sets `output: "export"`, `trailingSlash: true`, `images.unoptimized: true`. Critical implications:

- **No API routes** — `/app/api/` cannot exist. All data fetching goes to the external WordPress REST API.
- Pages are statically generated at build time. Dynamic routes (`/product/[slug]`, `/blog/[slug]`, `/shop/[category]`) use `generateStaticParams()` to pre-render all known slugs.
- Image optimization is disabled (`unoptimized: true`).
- No server-side middleware — there is no `middleware.ts`.
- Non-`NEXT_PUBLIC_*` env vars (e.g. `WC_CONSUMER_KEY`) exist only at build time; they are **not** available to client bundles. This is why `wcRequest()` works in server components but would send empty credentials if called from a client component.
- **`npm run build` clears `.next/` first** via `npx rimraf`. Turbopack's incremental cache has silently failed to detect `generateStaticParams()` on dynamic routes after large refactors — always building from a clean cache prevents this. If `npm run dev` ever reports the same detection issue after a big refactor, stop and restart the dev server to clear the hot-reload cache.

**API timeout awareness:** `wpRequest`/`wcRequest` in `src/lib/api/client.ts` have a 30-second timeout. A single `getPosts({ per_page: 100, _embed: true })` against a slow WP backend can exceed it and silently return `[]` (rendering "No Blog Posts Found" into the built HTML). Always use the parallel batching helpers when fetching many items at build time: `getAllPosts(100, 25)` from `src/lib/api/blog.ts` and `getAllProducts(100, 25)` from `src/lib/api/products.ts`. They split into 4× per_page=25 parallel requests (~5s total instead of 30s+).

**Silent build failures — the most dangerous class of bug here.** Under `output: "export"` a failed build-time fetch does not fail the build, it *renders*. `getProductBySlug` returning null makes the page call `notFound()`, so Next writes the styled 404 page to `out/product/<slug>/index.html` and exits 0; an empty listing renders "No products found." the same way. One build shipped **47 of 96 product pages as static 404s** plus an empty homepage, with a green build log, because `wcRequest` had no retry while `wpRequest` did. Two guards now exist and both must stay: the shared retry core in `client.ts`, and `scripts/verify-build.mjs` (`npm run verify`, chained into `npm run build`) which re-reads `/out` and exits non-zero if any content route came out as a 404 or an empty critical listing. **Never deploy `/out` from a build where verify did not pass.**

**Missing pages are invisible unless you check for them.** On 2026-10-02 a build exited 0 with verify green while shipping **50 of 87 product pages**: two of four `generateStaticParams` slug batches hit `fetch failed` (dropped connection), the retry core then gave up on non-timeout errors, and `getProducts` turned the failures into `[]`. Three guards now exist: dropped connections are retried for GET/HEAD (never POST); `getAllProducts` **throws** if any batch fails instead of returning a partial catalog; and `verify` checks **sitemap-to-build parity** - every `<loc>` in `out/sitemap.xml` must have a built `index.html`. The sitemap is fetched by a separate script through a separate code path, so it is an independent source of truth; `generate-sitemap.mjs` therefore exits non-zero if any collector fails or truncates, stopping the build before `next build`.

**Windows-only Next.js exporter bug — client-side navigation 404s.** The client requests a route's RSC payload as the FLAT file `__next.<seg>.__PAGE__.txt` (`segment-value-encoding.js` replaces every `/` with `.`), but the exporter builds that name from a filesystem walk, and on Windows the walk yields backslashes that the replace() leaves alone — `path.join` then turns them into directories, writing the NESTED `__next.<seg>/__PAGE__.txt` instead (`next/dist/export/index.js` ~689). Every deploy built on Windows therefore had every nav click 404 its payload (seen live as `blog/__next.blog.__PAGE__.txt 404`) and fall back to a full reload — double latency, no transition. `scripts/flatten-rsc-payloads.mjs` renames them (980 files / 79 MB per build) and is chained into `npm run build`; `verify` fails if any nested `__next.*` dir survives. It is a no-op on Linux builds. A bare `next build` skips it — don't. Transition UX lives in `components/molecules/navigation-progress` (click-started bar, derived state, no setState-in-effect) and `app/loading.tsx`.

## Path Alias

`@/*` → `src/*` throughout the codebase. Use this consistently.

## Shared Constants & Utilities

**`src/lib/constants.ts`** — all magic numbers live here. Always import from here, never hardcode:
- `FREE_SHIPPING_THRESHOLD = 500` (INR) — used in cart, cart-sidebar, and checkout
- `FLAT_SHIPPING_RATE = 50` (INR)
- `ALL_PRODUCTS_FETCH_LIMIT = 100` — bulk fetch limit for shop pages
- `DEFAULT_PRODUCTS_PER_PAGE = 12` — paginated display count

**`src/lib/category-icons.tsx`** — single source for the `categoryIcons` mapping (slug → Lucide icon node). Both `shop/page.tsx` and `shop/[category]/page.tsx` import from here. Do not redefine it locally.

**`src/lib/utils/decode.ts`** — `decodeHtmlEntities(text)` decodes `&amp;`, `&lt;`, `&quot;`, smart quotes, dashes for WordPress-sourced strings.

**`src/lib/sanitize.ts`** — `sanitizeHtml(dirty)` (DOMPurify with script/iframe/form forbidden + event handlers stripped) and `stripHtml(html)` (regex-based plain text extraction). Use `sanitizeHtml` before any `dangerouslySetInnerHTML` with WordPress content.

**`src/lib/panchang.ts`** — `calculatePanchang(date)` returns Vedic calendar data (tithi, nakshatra, yoga, karana, sunrise/sunset, Rahu Kaal, Brahma Muhurta, etc.) via `@ishubhamx/panchangam-js`. Default location: Gurugram (28.4595°N, 77.0266°E).

**`src/lib/data/zodiac.ts`** — `zodiacSigns[]` (all 12 signs with Devanagari name, symbol, element, date range).

## Astrology / Kundli Modules (`src/lib/astrology/` + `src/components/kundli/`)

Used by `/free-kundli-calculator` (the multi-style, multi-varga chart UI).

**`src/lib/astrology/chart-types.ts`** — shared types and lookups:
- `ChartData { houseRashi, housePlanets, ascendantRashi, moonRashi?, sunRashi? }` — the neutral shape every chart-style renderer consumes
- `ChartStyle = "north" | "south" | "east" | "west"`, `AscendantReference = "lagna" | "chandra" | "surya"`, `VargaKey` (D1, D2, D3, D4, D7, D9, D10, D12, D16, D20, D24, D27, D30, D40, D45, D60)
- `VARGA_OPTIONS`, `CHART_STYLE_OPTIONS`, `ASCENDANT_OPTIONS` — UI option lists
- `RASHI_NAMES_EN/HI/ABBR_EN`, `rashiLabel(rashi, lang)`, `PLANET_ABBR_COLOR`
- `clampRashi(r)` — normalises rashi to [1,12]; the canonical implementation — do not duplicate locally

**`src/lib/astrology/vargas.ts`** — converts library `Kundli`/`VargaChart` → `ChartData`:
- `d1ToChartData(kundli)` — the D1 rashi chart from `kundli.houses`
- `vargaToChartData(varga)` — any D2..D60 chart from the library's `VargaChart`
- `getAllVargaCharts(kundli): Record<VargaKey, ChartData>` — all 16 supported vargas at once; missing vargas get safe empty placeholders
- Both conversion functions populate `moonRashi`/`sunRashi` from the **chart's own planets** so Chandra/Surya Lagna toggling rotates to the correct rashi per-varga (the D9 Moon often differs from the D1 Moon)
- `PLANET_NAME_TO_ABBR` covers capitalised, lowercased, and pre-abbreviated planet names; `toAbbr()` returns `""` on non-string input and is filtered out at call sites

**`src/lib/astrology/ascendant.ts`** — whole-sign rotation:
- `rotateToAscendant(data, newAscendantRashi)` — re-buckets planets under a new ascendant; preserves total planet count; carries `moonRashi`/`sunRashi` through (they are invariant under rotation)
- `applyAscendantReference(data, reference, fallbackMoonRashi?, fallbackSunRashi?)` — resolves Lagna/Chandra/Surya view; **reads `data.moonRashi`/`sunRashi` first**, falling back only if the chart didn't supply them; returns `null` if the target rashi can't be placed

**`src/lib/astrology/birth-attributes.ts`** — classical janma attributes from Moon rashi + birth nakshatra:
- `getBirthAttributes({ moonRashi, nakshatraName })` returns `BirthAttributes` with 10 fields: Rashi Paya, Nakshatra Paya, Tattva, Yunja, Varna, Vashya, Tara, Yoni, Gana, Nadi
- Tara always returns `"Janma"` for the native's own kundli (the birth nakshatra is by definition the 1st Tara); transit-aware Tara is not implemented
- Individual lookups (`getYoni`, `getGana`, `getNadi`, `getVarna`, `getVashya`, `getTattva`, `getYunja`, `getRashiPaya`, `getNakshatraPaya`) are O(1) array indexed and exported for direct use
- `NAKSHATRA_NAMES` is 0-indexed sentinel + entries 1..27; `nakshatraIndex(name)` is case-insensitive

**`src/components/kundli/charts/`** — four authentic SVG chart-style renderers, all consuming `KundliChartProps`:
- `NorthIndianChart` — curved lotus-petal style with quadratic Bezier curves on the 8 side→corner segments; main diagonals stay straight (preserving the swastika cross); house 1 fixed at top petal
- `SouthIndianChart` — fixed-zodiac 4×4 perimeter grid (Pisces top-left, Aries clockwise); lagna marked with "L" badge in the cell holding the ascendant rashi
- `EastIndianChart` — square frame with 4 corner cells + 4 side triangles + 4 inner cells tiled in a non-overlapping 2×2 pattern; house 1 at top-left corner
- `WestIndianChart` — diagonal-split 3×3 frame with 12 regions around an empty center

**`src/components/kundli/chart-controls.tsx`** — three stateless selector UIs: `ChartStyleSwitcher`, `VargaSelector`, `AscendantSwitcher`. Controlled — parent owns the state. Use ARIA `role="radiogroup"`/`role="radio"`.

**`src/components/kundli/details/other-details-panel.tsx`** — `OtherDetailsPanel({ attributes })` renders the 10 classical janma attributes as a striped table with lucide icons.

**Integration pattern** (see `src/app/free-kundli-calculator/page.tsx` Chart tab around line 1731):
1. `getKundli(date, observer, {})` → library returns a `Kundli`
2. `getAllVargaCharts(kundli)` → `Record<VargaKey, ChartData>` memoised on `kundli`
3. State: `chartStyle`, `vargaKey`, `ascendantRef`
4. `activeChartData = applyAscendantReference(vargaCharts[vargaKey], ascendantRef, base.moonRashi, base.sunRashi)` memoised on those keys
5. Render `<NorthIndianChart data={activeChartData} labelLang={chartLabelLang} />` (or South/East/West)
6. Render `<OtherDetailsPanel attributes={birthAttributes} />` separately

## Custom Hooks (`src/lib/hooks/`)

**`use-mounted.ts`** — `useMounted()` uses `useSyncExternalStore` to detect client-side hydration without triggering `react-hooks/set-state-in-effect`. Use this for hydration guards **instead of** the `useState(false) + useEffect(() => setMounted(true), [])` pattern (which is now an ESLint error). Used by: Header, CartSidebar, AccountLayout, Dashboard, Wishlist.

## API Layer (`src/lib/api/`)

Three base functions in `client.ts`:
- `wcRequest<T>(endpoint, options)` — WooCommerce API with OAuth credentials. **Server-side only** under static export (credentials are undefined on the client).
- `wpRequest<T>(endpoint, options)` — public WordPress REST API, no credentials.
- `authenticatedWpRequest<T>(endpoint, token, options)` — WordPress REST with Bearer JWT.
- All three apply a **30-second timeout** via `AbortSignal.timeout(30_000)`.
- `wcRequest` and `wpRequest` share one retry core: **4 attempts** on timeout/5xx with 1s/2s/4s backoff, retries doubling the timeout. Retries apply to **GET/HEAD only** — replaying a POST would duplicate an order or inquiry. `authenticatedWpRequest` is deliberately un-retried.
- On exhaustion the response carries `transportFailure: true`, which means "the host is broken" as opposed to "the answer is no". `getProductBySlug` **throws** on it so a bad build fails instead of baking a 404 page.
- **JWT preflight intercept on the api host.** OPTIONS requests to exactly `/jwt-auth/v1/token` and `/jwt-auth/v1/token/validate` are answered by the web server with a bare 200 that never reaches WordPress (no `X-Powered-By`, no `Access-Control-*`), so browsers reject the preflight and login fails with "Failed to fetch" while curl/Node work. Fingerprint of a "fast preflight" rewrite, most likely the JWT Auth plugin's CORS feature. `jwtRoute()` in `auth.ts` appends `?_=<timestamp>`, which slips past the exact-match rule; WordPress core's own CORS is correct on every route, so that plugin feature should be disabled at the source. **Test CORS with a browser or an OPTIONS preflight, never with a plain POST.**
- `WP_URL` is **exported** from `client.ts` — all other files import it from here, never redeclare it.
- Also exports `formatPrice(amount)` → INR formatted string and `buildQueryString(params)`.

**Standard endpoints used:**
- Products (`products.ts`): `getProducts`, `getProduct`, `getProductBySlug`, `getFeaturedProducts`, `getSaleProducts`, `searchProducts`, `getProductsByCategory`, `getCategories`, `buildCategoryTree`
- Orders (`orders.ts`): `getOrders`, `getOrder` — both use `wcRequest`, so they are **server-only** (the `/orders` page currently renders `mockOrders = []` as a placeholder)
- Blog (`blog.ts`): `getPosts`, `getPostBySlug`, `getPostCategories`, `getRecentPosts`, `getPostSlugs` (lightweight for `generateStaticParams`), plus helpers `getFeaturedImage`, `getAuthorName`, `getPostUrl`
- Auth (`auth.ts`): `login`, `register`, `validateToken`, `getCurrentUser` — uses `/jwt-auth/v1/token*` and `/wp/v2/users/me`
- Account (`account.ts`): `updateProfile`, `changePassword`
- Horoscope (`horoscope.ts`): `getDailyHoroscope(sign)` — deterministic daily reading from a hardcoded pool

**Custom plugin endpoints (critical):**
- `POST /astroeshop/v1/register` — user registration (`auth.register()`)
- `GET /astroeshop/v1/user-address` — fetch saved billing address for logged-in user (`checkout.getUserAddress()`)
- `POST /astroeshop/v1/create-order` — creates order AND returns a WooCommerce checkout redirect URL (`checkout.createOrder()`)
- `POST /astroeshop/v1/inquiry` — contact form submission (`contact.submitInquiry()`)

**These four endpoints are served by our own plugin, versioned in this repo:** `wordpress-plugin/astroeshop-api/` (single file `astroeshop-api.php` + README). It is the **source of truth** — never edit the plugin on the server; change it here, commit, zip the folder, upload via Plugins → Add New. It also registers the **Inquiries** post type (`inquiry`) that stores leads, exposes `GET /astroeshop/v1/health` as a liveness probe, and mirrors the shipping constants from `src/lib/constants.ts` (keep both in sync — the PayU total must equal what the storefront showed). **If any storefront flow returns `rest_no_route`, hit `/health` first** — a 404 there means the plugin is inactive and register + checkout + contact + address-prefill are all down together. The original version had no copy anywhere and vanished from production in Sept 2026 (likely theme-`functions.php` + theme update).

The checkout flow does **not** use the standard `/wc/v3/orders` endpoint. It calls the custom `create-order` endpoint which returns a URL, validates the URL host against `WP_URL` before redirecting, then sends the user to WooCommerce to complete payment.

## State Management (`src/stores/`)

Five Zustand stores:

| Store | Persist Key | Persisted |
|---|---|---|
| `auth-store.ts` (`useAuthStore`) | `astroplanet-auth` | Yes (user, token) |
| `cart-store.ts` (`useCartStore`) | `astroplanet-cart` | Yes (items) |
| `wishlist-store.ts` (`useWishlistStore`) | `astroplanet-wishlist` | Yes (items) |
| `checkout-store.ts` (`useCheckoutStore`) | `astroplanet-checkout` | Yes (savedAddress, pendingOrder) |
| `ui-store.ts` (`useUIStore`) | — | No |
| `lead-store.ts` (`useLeadStore`) | — | No (controls `<LeadPopup>`) |

Import from barrel: `import { useAuthStore, useCartStore } from "@/stores"`.

**Session validation on load (auth-store `onRehydrateStorage`):** log out ONLY on a definitive rejection. `validateToken()` returns `"valid" | "invalid" | "unknown"`; only a 401/403 carrying a `jwt_auth_*` code is `"invalid"`. A 429 from the host, a CORS-blocked preflight, a timeout or a 5xx is `"unknown"` and MUST keep the session (the global 401 handler still ends it on the next refused request). The store first checks the token's own `exp` locally (`isJwtExpired`, zero requests) and defers the server check 4 s so it lands after the page-load burst. Before this, `validateToken` returned a bare boolean and the store logged out on any `false` - a hard refresh could throttle that one POST and end the session, and while the JWT preflight was intercepted it failed on EVERY page load (the real reason "3 tokens in 210 days": nobody stayed signed in past one navigation). Never revert to `if (!ok) logout()`.

**Auth gate pattern:** The cart sidebar checks `isAuthenticated()` before showing the checkout button — unauthenticated users see a login prompt instead. Same pattern in `AccountLayout` (redirects to `/login?redirect=<path>`).

**Checkout address prefill:** `src/app/checkout/page.tsx` reads saved address from (a) `useCheckoutStore.savedAddress`, (b) the custom `/astroeshop/v1/user-address` endpoint. The fetch uses a `cancelled` flag for unmount cleanup. The auth check uses `user && token` directly — do not call `isAuthenticated()` redundantly. The `savedAddress` dep is **intentionally excluded** from the `useEffect` array (including it would loop); this is the one accepted ESLint warning.

## Images & Placeholders

**`src/components/atoms/image/index.tsx` (`OptimizedImage`)** is a **client component** (`"use client"`). It wraps Next.js `<Image>` with:
- A `failed` boolean state (no `useState(src)` + `useEffect` sync — that pattern is an ESLint error).
- Derived `imgSrc = failed ? PLACEHOLDER : (src || PLACEHOLDER)`.
- `onError` handler that sets `failed=true`, swapping to `/images/placeholder.svg`.
- Automatic `unoptimized={isExternal}` for `http(s)://` URLs.

The fallback image is **`/images/placeholder.svg`** (exists at `public/images/placeholder.svg`). All placeholder references across the codebase use this path — never use `.jpg` variants or a bare `/placeholder.jpg` path.

## Component Architecture (`src/components/`)

Atomic design with barrel exports (`index.ts`) at most levels:

- **`atoms/`** — Icon, OptimizedImage (client, failed-state fallback), Price + DiscountBadge, ShadowCard (forwardRef), Spinner + LoadingOverlay + LoadingCard
- **`molecules/`** — CartItem, CartSidebar (auth gate, uses `useMounted`), ConsultationButton (opens `useLeadStore` popup), EmptyState, LeadPopup + LeadPopupProvider (Zod-validated lead form → `submitInquiry`), LocationSearch (calls Nominatim OSM API with 400ms debounce, India-only), NavLink, PageHeader, Pagination (Set-based dedup, smart ellipsis), ProductPrice, QuantitySelector, SearchBox (basic XSS strip), ZodiacSign
- **`organisms/`** — Header (client, `useMounted`, renders `<CartSidebar>`), Footer, HeroSection, ProductCard (uses `useCartStore` + `useWishlistStore`), ProductGrid, PaginatedProductGrid (12/page, memoized slice, scroll-on-change), PaginatedBlogGrid (generic with `renderPost` prop), ServicesSection, ToolsSection, ExpertSection (uses `ConsultationButton`), TestimonialsSection, FeaturesSection, CtaSection, MediaSection, YoutubeSection; `product/` sub-folder (ProductAbout, ProductImageGallery with auto-slide + hover zoom, ProductInfo, RelatedProducts)
- **`templates/`** — MainLayout (server, Header > Main > Footer), AuthLayout (server, centered card), AccountLayout (client, `useMounted` + auth redirect + mobile Sheet sidebar, `SidebarContent` extracted as sibling component)
- **`checkout/`** — CheckoutFormFields (RHF + Zod), OrderSummary (sticky)
- **`ui/`** — shadcn/ui New York style: accordion, avatar, badge, button, calendar, card, dialog, dropdown-menu, form, input, label, navigation-menu, popover, select, separator, sheet, sonner, tabs, textarea

Import from barrel where available: `import { ProductCard } from "@/components/organisms"`.

## Styling

- **Tailwind CSS v4** via `@tailwindcss/postcss` (not Tailwind v3). There is **no `tailwind.config.ts`** — theme is defined entirely in `src/app/globals.css` via `@theme inline`.
- Design tokens also in `src/config/site.ts` as `designTokens`:
  - Primary: `#800909` (deep maroon)
  - Secondary: `#ff5c16` (vibrant orange)
  - Accent: `#EDC43A` (gold)
  - Background: `#FFF9F0` (warm cream)
- Fonts: **Playfair Display** (headings) + **Inter** (body) via `next/font/google`, exposed as CSS variables `--font-playfair` and `--font-inter`
- Plugin: `tw-animate-css` imported for extended animation utilities
- Utility: `cn()` in `src/lib/utils.ts` (clsx + tailwind-merge)

**`globals.css` contains two named CSS component classes:**
- `.prose` — used on static policy/info pages for readable long-form text
- `.blog-content` — used on blog post pages for article typography (drop cap, gold-star bullets, bordered headings, etc.)

**Do NOT use `<style jsx>` or `<style jsx global>` in any component.** This is styled-jsx syntax; TypeScript in the App Router does not recognize `jsx`/`global` as valid `<style>` attributes, causing a compile error that silently breaks `generateStaticParams` detection during `output: export` builds. Always add global or component-scoped styles to `globals.css` instead.

## Site & Navigation Config (`src/config/`)

- `site.ts` exports `siteConfig` (name, URLs, contact, social, business/GST, currency ₹ INR, SEO defaults, itemsPerPage=12), `designTokens`, and `servicesConfig` (6 service cards: Kundli Analysis, Match Making, Gemstone Advice, Vastu, Career, Baby Names).
- `navigation.ts` exports `navigationConfig` with `main` (Home, Shop, Services, Free Tools dropdown with 6 items, Blog, Contact) and `footer` (quickLinks, policies, freeTools).

## Validation Schemas (`src/lib/validations/`)

- `checkout.ts` — `checkoutSchema` (Zod): `firstName`/`lastName` min 1, `email` valid, `phone` regex `^[6-9]\d{9}$` (Indian mobile), `address` min 5, `city`/`state` min 2, `postcode` regex `^\d{6}$` (6-digit PIN), `notes` optional.

Inline Zod schemas also live in: login/register pages, account page (password: min 8 + uppercase + digit), numerology page, contact page, lead popup.

## Key Type Definitions (`src/types/`)

- `product.ts` — `Product` (26 fields), `CartItem`, `ProductCategory`, `ProductImage`, `ProductAttribute`, `ProductTag`, `ProductListParams`
- `order.ts` — `Order`, `OrderStatus` (union of 7 states), `OrderLineItem`, `CreateOrderData`, `CreateOrderResponse`
- `user.ts` — `User`, `AuthCredentials`, `RegisterData`, `BillingAddress`, `AuthResponse`
- `blog.ts` — `BlogPost`, `BlogCategory`, `HoroscopeSign`, `HoroscopeReading`

## Page Patterns

**Product pages** (`/product/[slug]`): Server component calls `getProducts()` with `_fields=slug` for `generateStaticParams()`, then `getProductBySlug()` for data. Related products filtered from the same category (max 4). Renders client component `ProductDetailClient` for interactive features.

**Shop page** (`/shop`, `/shop/[category]`): Server components. Sidebar uses hierarchical category tree via `buildCategoryTree()` from `src/lib/api/products.ts`. Main area uses `PaginatedProductGrid` (12 items/page).

**Blog pages** (`/blog/[slug]`): Server component, `generateStaticParams()` uses lightweight `getPostSlugs()`. Renders `BlogPostClient` with embedded media (`_embedded['wp:featuredmedia']`) for featured images. TOC extraction uses a **regex** (not `DOMParser`) because `useMemo` runs during SSR — `DOMParser` is browser-only.

**Free tools** (`/horoscope`, `/panchang`, `/numerology`, `/kundli`, `/compatibility`, `/gemstone-recommender`): Fully client-side. Kundli/compatibility/gemstone-recommender use `@ishubhamx/panchangam-js` (`getKundli`, `matchKundli`, `Observer`, `rashiNames`, `nakshatraNames`) and share the `LocationSearch` component. Numerology and horoscope are pure calculations — no API calls.

**Checkout flow:** Validate form (React Hook Form + Zod) → POST to `/astroeshop/v1/create-order` → validate redirect URL host matches `WP_URL` → save `pendingOrder` to `useCheckoutStore` → `clearCart()` → `window.location.href` to WooCommerce payment page. Free shipping threshold: `FREE_SHIPPING_THRESHOLD` from `src/lib/constants.ts` (currently ₹500).

**Post-payment:** `/order-confirmation` reads `order_id` from URL param OR from `useCheckoutStore.pendingOrder`. `/payment-failed` reads `order_id` and `message` from URL params. Both use `<Suspense>` wrappers for `useSearchParams()`.

**Auth pages:** `/login` prevents open redirects — only allows relative paths starting with `/` (and not `//`). Already-authenticated users get redirected away from login. `/register` auto-logs in on success and redirects to `/dashboard`.

**Account pages** (`/dashboard`, `/orders`, `/wishlist`, `/account`) wrap in `AccountLayout` which handles auth gate + sidebar nav. `/account` has 3 tabs (Profile, Addresses, Security). Password change: min 8 chars + 1 uppercase + 1 digit.

**Pagination** (`src/components/molecules/pagination/`): uses a `Set` for O(1) page deduplication, inserts ellipsis based on gaps in the sorted page array. Active page has `aria-current="page"`; ellipsis has `aria-label="More pages"`. Returns `null` if `totalPages <= 1`.

## Hook Patterns (lint-safe)

The ESLint `react-hooks/set-state-in-effect` rule makes several common patterns errors. Prefer:

- **Hydration guard:** `const mounted = useMounted()` (from `@/lib/hooks/use-mounted`). Do **not** write `useState(false) + useEffect(() => setMounted(true), [])`.
- **Sub-components in render:** Extract as sibling components with explicit props. See `AccountLayout`'s `SidebarContent`.
- **Derived state from props:** Use `useMemo`, not `useEffect + setState`. See `BlogPostClient` TOC extraction.
- **SSR-safety in `useMemo`:** `useMemo` runs during SSR in `"use client"` components. Do **not** use browser-only APIs (`DOMParser`, `window`, `document`) inside `useMemo`. Use regex or universal approaches.
- **`OptimizedImage` error handling:** Track a `failed` boolean + derived `imgSrc`. Do not sync the `src` prop to state via `useEffect`.

## Environment Variables

Required in `.env.local` (see `env.example`, which is committed). `.env*` files are gitignored.

```
NEXT_PUBLIC_SITE_URL        # e.g. http://localhost:3000
NEXT_PUBLIC_SITE_NAME       # AstroEshop
NEXT_PUBLIC_WP_URL          # WordPress backend root (https://api.astroeshop.com)
WP_API_BASE                 # https://api.astroeshop.com/wp-json
WC_CONSUMER_KEY             # WooCommerce OAuth key (server-side only)
WC_CONSUMER_SECRET          # WooCommerce OAuth secret (server-side only)
JWT_SECRET_KEY              # JWT signing secret
NEXT_PUBLIC_DEBUG           # "false" in production
```

`WC_CONSUMER_KEY` and `WC_CONSUMER_SECRET` must not be exposed to the client (`NEXT_PUBLIC_` prefix absent). Since this is a static export, these values are embedded at build time into server-only callers (product/order/blog API functions used in `generateStaticParams`). Never call `wcRequest()` from a client component — credentials will be undefined.

## Public Assets (`public/`)

- `robots.txt` — `Allow: /` with sitemap reference (crawlers enabled).
- `sitemap.xml` — **Static** XML sitemap (24 URLs, manually maintained). Update when adding new routes.
- `manifest.json` — PWA manifest. References `/images/icon-192.png` and `/images/icon-512.png` — these files are **not** in the repo; add before any PWA/install flow.
- `.htaccess` — Security headers (CSP, X-Frame-Options, HSTS), trailing-slash rewrites, `index.html` serving for SPA-style routing. Deployed to the Apache host alongside `/out/`.
- `/images/placeholder.svg` — fallback for `OptimizedImage` load failures.

## Deployment

Static files in `/out/` are deployed to an **Apache/PHP host** (not Vercel/Netlify). `/out/` is gitignored. `.htaccess` handles routing. No Dockerfile, no CI/CD workflows — deployment is manual.

**Deploy procedure for `/out/` - three rules, each learned from an outage:** (1) **Upload by merging, never by delete-and-replace.** Next hashes every chunk per build; if the previous build's `_next/static/chunks/*.js` are removed, any HTML still cached anywhere (Hostinger CDN, browsers) references files that no longer exist and throws `ChunkLoadError` - the "Something went wrong!" page. Old hashed chunks are harmless; leave them. (2) **Purge Hostinger's CDN (hPanel -> the site -> Performance/CDN -> purge) immediately after every upload.** On 2026-09-12 the CDN served 41-hour-old HTML after a deploy because nobody purged; the HTML edge TTL in `.htaccess` is now 1h (+5 min stale) so a forgotten purge costs an hour instead of two days, but purge anyway. (3) **Verify with a fresh fetch, not your browser**: `curl -sI https://www.astroeshop.com/ | grep -i x-hcdn-cache-status` should show MISS right after a purge, and the chunk hashes in the live HTML must match `out/index.html`.

The WordPress backend (`api.astroeshop.com`) is a **separate Hostinger hosting account**. The only code we own there is the plugin in `wordpress-plugin/astroeshop-api/` — deploy it by zipping that folder and uploading through WP admin. `api` is intentionally **not proxied through Cloudflare** (grey cloud): Hostinger rate-limits by source IP (~50 requests/window), and behind Cloudflare all traffic arrives from a few Cloudflare IPs and gets throttled as one abusive client — that produced site-wide 429s on cart/checkout/my-account. The static site can be proxied (it benefits from edge caching) but only with a cache rule that never stores ≥400 responses.
