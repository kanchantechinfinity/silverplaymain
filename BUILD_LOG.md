# Build Log — silverplaymain

## 2026-09-21 — Tiered free-silver-coin offer, India GST removed at checkout

### Free silver coin offer (new feature)
Replaces the old static "buy ₹15,000+ get a coin" marketing line with an
actual tiered calculation: 1 free 5g 99.9%-purity coin per ₹15,000 in the
cart (₹15,000+ = 1, ₹30,000+ = 2, uncapped). `snippets/coin-offer.liquid`
computes the tier from `cart.total_price` and renders a gilt progress
banner (in the cart drawer and cart page) showing how much more unlocks
the next coin. `theme.js`'s `checkCoinCelebration()` compares the current
tier against the last one stored in `localStorage` and fires a starburst
"Congratulations" modal (`snippets/modals.liquid`'s `.coin-modal`) the
moment the shopper crosses into a new tier — on add-to-cart (drawer
refresh) and on cart-page load.

### India GST removed at checkout (Shopify Admin, not theme code)
Silver Play's Shopify Admin → Taxes and duties → India had a 3% federal
rate **plus a separate override on every one of the ~36 states/UTs**
("X% instead of federal tax" — some at 18%, Karnataka at 9% SGST "added
to" federal). Zeroing only the top-level India rate does nothing, since
every state's override replaces that calculation independently — had to
zero all ~36 rows individually, then Save. Verified live at
silverplay.in checkout for two different states (Maharashtra, Karnataka)
that total now equals subtotal exactly, no tax line added.

## 2026-09-17 — Mega nav hover-gap fix, deck card tint, header/marquee sizing, sitewide type bump, search price bug, occasion crop

### Mega nav: hover now sticky like click
`.header__navitem:hover` alone has no grace period — it unmatches the instant the
cursor leaves the item's own box crossing the gap to the panel below, closing the
menu before the pointer arrives. Fixed by having `mouseenter` (not just `click`) also
add `is-open`, so hover is covered by the same 200ms `mouseleave` grace timer as a
click-open. `assets/theme.js:166-201`.

### Scroll-deck ("Her Royal Simplicity") cards: uniform tint
`.deck__wash` only darkened the bottom ~45% of each card for label legibility, leaving
each product photo's own backdrop (branch, cloth, bright green leaf) fully exposed at
the top — inconsistent against the section's dark mandala background. Added a flat
`rgba(36,26,16,.4)` layer under the existing bottom gradient. `assets/theme.css:761-765`.

### Header bar padding reduced
Desktop `10px 37px` → `6px 28px`; mobile `12px` → `8px`, to shrink the pill height.
`assets/theme.css:295`, `:464`.

### Marquee now fits in the first viewport on load
`.assurance` (trust-claim marquee) rendered *after* the 100vh cinehero, so it was
always below the fold until scrolled to. Gave it an explicit height via a new
`--assurance-h: 1.75rem` token and subtracted that from `.cinehero__stage`'s height
(`calc(100vh - var(--assurance-h))`), so hero + marquee together exactly fill one
screen. Coupling is safe — `cinematic-hero` is only used on `templates/index.json`.

### Sitewide typography bump
Every `font-size` in `theme.css` increased by exactly 2px (converted to rem, root
assumed 16px) and every explicit numeric `font-weight` stepped up by 100 (capped at
900), done via a one-off regex pass over the whole file (not hand-edited per rule).
`body` also gained an explicit `font-weight: 500` since it previously had none.

### Critical bug: predictive search showed prices ~100x too low
`suggest.json`'s `price` field is a **decimal rupee string** (e.g. `"24999.00"`), not
paise/cents — but `money()` unconditionally divides its input by 100. The old code did
`money(parseInt(p.price, 10))`, i.e. divided an already-whole-rupee price by 100 again
(₹24,999 rendered as ₹250). Fixed to `money(Math.round(parseFloat(p.price) * 100))`.
`assets/theme.js:1060-1069`. **Any other place that reads `suggest.json` prices needs
the same ×100 treatment — `money()` itself still expects cents everywhere else.**

### Occasion tile ("Party Wear") earring crop
`occasion-party-wear.jpg`'s subject (earring hook loops) sits in the upper third of the
square source photo; default `object-position: 50% 50%` cover-cropped into the hooks on
the wide/short bento tile. Added a per-collection `object-position` override
(`50% 28%` for `party-wear`) in `snippets/occasion-card.liquid`. Only that one tile was
reported broken — the other three (`bali-collection`, `office-muse`,
`everyday-elegance`) were left at default centering.

### ⚠ Known unresolved — GitHub → Shopify auto-deploy stalled
Confirmed via direct CDN fetch of the live `theme.js`/`theme.css` that pushes to `main`
were **not** reaching the storefront for an extended stretch this session (byte length
frozen across multiple commits, `closeTimer` — a brand-new string literal — absent from
the live file long after it was pushed). Shopify → GitHub sync (admin "Edit code" edits
auto-committing back) was independently confirmed still working. Root cause not
identified from this side; likely the GitHub→Shopify webhook silently failing. Next
person hitting "I pushed a fix but nothing changed" should first rule this out — check
GitHub repo Settings → Webhooks for failed deliveries, or disconnect/reconnect the
theme's GitHub connection in Shopify Admin — **before** re-debugging the CSS/JS itself.
Also: CDN fetches of the *unversioned* asset URL
(`/cdn/shop/t/<n>/assets/theme.css` with no `?v=` fingerprint) can themselves serve a
stale cached copy even with a `?cb=` cache-buster — treat that verification method as
unreliable; a live user screenshot is the ground truth.

---

## 2026-09-16 (c) — Hero banner option, new Banner section, tab pills reworked

### 1. Hero: banner image instead of video
`cinematic-hero` gains a **Hero media** select (Video / Banner image) plus separate
**Banner — desktop** and **Banner — mobile** pickers. Choosing "Banner image" skips the
`<video>` entirely, so a merchant using a still doesn't pay for the film.

The swap is done with `<picture>` + `media="(max-width: 767px)"`, not JS or CSS
background images: the phone only ever downloads the mobile crop, there is no flash of
the wrong art, and no layout shift. Mobile falls back to the desktop image when left
empty, so a single upload still works.

### 2. New `banner` section, placed after The Fresh Edit
`sections/banner.liquid` — same desktop/mobile `<picture>` treatment, plus eyebrow,
heading, text, CTA, copy position (left/centre/right), adjustable darkening, separate
desktop and mobile heights, optional full-bleed, and an option to make the whole banner
one link. Added to `templates/index.json` directly after `fresh_edit`, and carries a
`presets` entry so it can be added anywhere else from the theme editor.

With no image chosen it renders a packaged fallback rather than an empty box.

### 3. Fresh Edit tab pills
Last round's fix made the pill rail scroll horizontally, which hid half the tabs. The
round before, `flex-wrap: wrap` inside a single `border-radius: 999px` capsule turned two
rows into a blob. Neither is right, so the capsule itself is now conditional: **below
640px the pills wrap and each carries its own outline** (no outer capsule, nothing
hidden, nothing clipped); **at ≥640px the single capsule returns** exactly as before.

### Verification (real theme.css)
| | 375px | 1280px |
|---|---|---|
| hero art served | mobile crop | desktop crop |
| banner art served | mobile crop | desktop crop |
| banner height | 320px | 420px |
| tab rows / scrollable | 2 rows, not scrollable, all 3 visible | 1 row |
| tab capsule | none, per-pill borders | restored, pill borders off |

`templates/index.json` re-validated as JSON; both section schemas parse and their
if/endif and for/endfor counts balance.

---

## 2026-09-16 (b) — Uniform product cards, smaller corner discount seal

### Cards were not uniform
`.card` was `display: block`, so each tile was only as tall as its own content. A tile
with a compare-at price carries an extra strikethrough line, and one with a rating
carries another — so neighbours in the same row ended at different heights and their
Buy buttons sat at different y positions.

Fixed by making the card stretch to its grid row and pushing the button to the bottom:
`.card` → flex column, `height: 100%`; `.card__frame` and `.card__body` →
`flex: 1 1 auto`; `.card__buy` → `margin-top: auto`, with `.card__price` carrying a
`margin-bottom` so there is always a gap above the button whether the card is full or
sparse.

`.card--heritage .card__buy` had its own fixed `margin-top: 1rem`, which overrode the
auto and left the heritage variant's buttons 8px out of line — caught in testing and
also switched to `auto`.

### Discount seal
`.seal__inner` is 2.75rem, sized for the product page. On a tile that is a medallion
competing with the photograph. The badge is now scoped down to **2rem (2.25rem ≥1024px)**
with proportionally smaller type, a lighter shadow, and tucked to `.5rem` from the
corner. Scoped to `.card__badge`, so the product page and quick-view seals keep their
original size.

### Verification (real theme.css)
| | 375px | 1280px |
|---|---|---|
| gilt cards, same width | yes (166) | yes (294) |
| gilt cards, same height | yes (353) | yes (491) |
| Buy buttons aligned | yes | yes |
| heritage same height / aligned | — | yes (507) / yes |

Tested with a deliberately mixed grid — sale + strikethrough, no-sale, sold-out, rating
row, long and short titles — which is what produced the ragged heights originally.
Badge measures 35px (27% of the image) at 375px and 40px (15%) at 1280px, against 44px
before.

---

## 2026-09-16 — Responsive pass: 7 mobile fixes

### 1. Mobile menu was invisible — a selector that never matched
The markup is `nav.mobile-nav__list > ul > li > a`, but the CSS targeted
`.mobile-nav__list > li > a`. `li` is a **grandchild**, so the rule never applied and
every link fell back to browser defaults — 16px dark-blue text on a near-black panel.
Nothing was broken in the JS; the links were simply unreadable. Selectors now match the
real nesting, the `ul` carries the flex column, and the list is padded clear of the
close button. Verified: 9 links, 27.2px display type, `rgb(242,232,208)`.

### 2. Filter pills wrapped inside a pill-shaped container
`.tabs__inner` had `flex-wrap: wrap` plus `border-radius: 999px`, so a second row turned
the capsule into a blob with "Pendants" stranded underneath. Now a single non-wrapping
row that scrolls horizontally, with tighter padding on small screens and centring
restored at ≥640px. Snap alignment is `start`, not `center` — `center` made the browser
snap on load and clip "New Arrivals" (caught in testing).

### 3. Rope ran out when the notes scrolled
`.line__rope` was `inset-inline: 0` inside the scroll container, so it spanned the
**visible** width while `.line__row` is `width: max-content` and scrolls — past the first
screen the notes hung from nothing. Added `.line__track` (`width: max-content;
min-width: 100%`) wrapping rope and row together. Verified at 375px: rope 944px = full
track width, content genuinely wider than the 375px viewport.

### 4. FAQ number and arrow floated mid-answer
`.faq__btn` was `align-items: center`, so opening a row re-centred the number and the
toggle against the **whole expanded answer** instead of the question. Now
`align-items: flex-start` with a small top offset on the number and a slightly smaller
toggle. Verified: number top 902px vs question top 902px, toggle 900px.

### 5–7. Mobile action bar + header reflow
New `.mbar` — a sticky bottom bar below 1024px: **Offers / Wishlist / Search / Bag**.
It reuses the existing `data-search-open` and `data-cart-open` hooks rather than
duplicating behaviour, and its badge carries `data-cart-count`, which `theme.js` already
updates via `$$(...).forEach`, so both badges stay in sync with no JS change.
`env(safe-area-inset-bottom)` keeps it clear of the iOS home indicator, and `body` gains
matching bottom padding so the bar never covers the end of the page or the drawers.

With the icon cluster hidden below 1024px, the top bar is now **logo left, menu toggle
right**. That needed more than `order`: the base rule positions the logo
`absolute; left: 50%`, so it sat outside flex flow and `order` did nothing — the mobile
block returns it to `position: static` first.

### Verification (375×812, real theme.css/theme.js)
Menu 9 links visible · pills one row, first fully visible · rope spans full track · FAQ
number/arrow aligned to question · bar pinned to viewport bottom with badge · logo at
35px, burger right at 341px.

**Desktop regression at 1280px:** bottom bar hidden, header actions visible, logo static,
body padding 0, tabs centred, burger and mobile nav hidden. No desktop change.

---

## 2026-09-15 (b) — Stone guide: 3840px images for 400px slots

Rebased onto seven incoming commits from `kanchan12285` (cinematic hero, scroll deck,
and `snippets/stone-image.liquid`). Conflicts in `scroll-deck.liquid` and
`stone-explorer.liquid` were theirs-substantive vs mine-mechanical, so their versions
were taken and the asset renames + `decoding="async"` re-applied on top. Both sides
verified intact afterwards.

### The stone guide problem
`snippets/stone-image.liquid` hardcodes 24 stone photos as raw Shopify CDN URLs, all
ending **`_3840x`** — 3840-pixel-wide masters. The same URL feeds both the **400px
thumbnail grid** and the **920px detail panel**. Because these are raw URL strings, they
bypass the `image_url: width:` resizing that the theme-editor images beside them get.

### Measured, including a trap
Shopify honours the `_NNNx` suffix on these URLs but **ignores `?width=`** — tested both:
`&width=400` returned the full 2388 KB, the suffix returned 268 KB. Using the documented
`width` param would have silently done nothing.

Also measured with a real browser `Accept` header, which changes the picture: the CDN
auto-converts to WebP, so raw PNG byte counts overstate delivery by ~10×.

| variant | as PNG | what a browser gets |
|---|---|---|
| `_3840x` (was) | 2388 KB | 228 KB |
| `_920x` (panel) | 1355 KB | 159 KB |
| `_400x` (thumb) | 268 KB | **44 KB** |

All 24 URLs verified to return 200 at both new sizes.

### Fix
`stone-explorer.liquid` now rewrites the suffix per use — `_400x` for the thumbnail grid,
`_920x` for the detail panel — via `replace`, covering both `_3840x` and the one
`_1080x` URL.

Inactive panels are `display: none`, so only the active panel's image loads. Real page
cost: **24 thumbs + 1 panel ≈ 5.7 MB → ≈ 1.2 MB (−79%)**.

---

## 2026-09-15 — Site speed: 82% off image weight

**Reported:** stone guide images, and the whole site, load slowly.

### Root cause
`assets/` was **36.65 MB**, of which **31.64 MB was images** — and every one of the
heavy files was a **photograph saved as PNG**. PNG is lossless and has no business
holding photography: `meganav-rakhi.png` was 1.78 MB for a 600×600 tile.

Checked all 23 PNGs for real transparency: only the two logos had any. The other 21
were fully opaque, so nothing was gained by the format — only weight.

Worse, `heritage-mandala-corner.png` (2.23 MB) is the `heritage-bg` fallback for four
homepage sections, and **10 sections** render `heritage-bg` in total, so the heaviest
files were on the most-visited pages.

### What was done
1. **Re-encoded 20 opaque PNGs as progressive JPEG.** Dimensions unchanged, so there is
   no loss of sharpness from downscaling — only the format changed.
2. **Deleted `heritage-peacock-garden.png` (2.75 MB)** — orphaned, zero references
   anywhere in the repo since `b5afb9e` reverted the Shop By Occasion background. It is
   still in git history if it is ever wanted back.
3. **Deferred two autoplaying videos.** `.meganav` is hidden with `opacity: 0`, not
   `display: none`, so its promo video sat in the render tree and pulled **1.29 MB on
   every page load** for a panel most visitors never open. Both bundled videos now carry
   `preload="none"`, and the Effortless Elegance video gained a `poster` (it had none).
4. **`decoding="async"` on all 56 lazy images** across 27 files, so image decode stops
   competing with the main thread.

### Results
| | before | after | |
|---|---|---|---|
| `assets/` total | 36.65 MB | **10.69 MB** | −71% |
| images only | 31.64 MB | **5.68 MB** | −**82%** |
| video (unchanged, now deferred) | 4.87 MB | 4.87 MB | — |

Worst offenders: `meganav-rakhi` 1.78 MB → 104 KB, `heritage-mandala-corner`
2.23 MB → 284 KB, `about-craft-karigars` 2.03 MB → 195 KB.

### Quality verified, not assumed
Measured PSNR of every converted file against the original PNG from git. Seven came in
under 37 dB, so those were **re-encoded at q92** rather than shipped: all now sit at
37.6–45.2 dB (>40 dB is visually indistinguishable; >35 dB is good). The most
aggressively compressed file, `meganav-rakhi`, was also inspected by eye — gradients
smooth, engraved logo crisp, no artefacts.

All 32 asset references across `.liquid` and `.json` were rewritten and then verified to
resolve to a file that exists on disk.

### Not done — deliberately
Theme-asset images are still served through `asset_url`, which returns the **original
file at full size with no resizing** — 22 references do this and none use a resizing
filter. (Correction to an earlier draft of this entry: Shopify's CDN *does* negotiate
WebP by `Accept` header, verified below, so raw byte counts overstate what browsers
actually download. Dimension is still un-negotiated, which is the part that matters.) Routing them through Shopify's image CDN
(`image_url: width:` / `asset_img_url`) plus `srcset` would cut delivered bytes again,
especially on mobile. I did not ship it because the exact filter behaviour for theme
assets cannot be verified without a store, and getting it wrong breaks every image on
the site. Worth doing as a follow-up against a live preview.

---

## 2026-09-13 (f) — Product gallery: swipe / drag / keyboard ("image scroll")

### What the reference actually does
Read the DOM of the reference PDP. Its gallery is **structurally identical to the
theme's already**: `flex flex-col gap-4 sm:flex-row-reverse sm:gap-5` →
`aspect-square w-full … p-[3px] sm:flex-1` → stage → `absolute inset-0` slides. It is a
crossfade stage with a thumbnail rail, not a scrolling column of images. Its media
column sits in a `md:sticky md:top-32` wrapper.

### Sticky was already correct — measured, not assumed
`theme.css` already had `.pdp__grid { align-items: start }` and
`.pdp__media { position: sticky; top: 8rem }` at ≥768px, i.e. the same as `md:top-32`.
Reproduced the real PDP structure against the real `theme.css` / `theme.js`: the media
column sits at 173px at scroll 0 then **pins at exactly 128px** through every scroll
position. No change was needed and none was made.

Two traps hit while measuring, both worth remembering:
- `html { scroll-behavior: smooth }` means `window.scrollTo()` does **not** apply
  synchronously — a first run reported the column "never moving" because all six
  samples were actually taken at scroll 0. Set `scrollBehavior='auto'` and wait two
  animation frames before measuring.
- `body { overflow-x: hidden }` looks like the classic sticky killer, but `html` here has
  no `overflow` of its own, so the value propagates to the viewport and body does not
  become a scroll container. It is **not** a problem in this theme.

### The real gap: no way to scroll through the images
`initGallery()` bound **thumbnail clicks only** — no swipe, no drag, no keyboard. On a
phone the sole way to change image was tapping a 4rem thumbnail. Added to
`initGallery()`, following the existing `initDragRails()` pointer convention:
- horizontal pointer drag past 40px steps one slide, clamped at both ends;
- the gesture is ignored unless it is **more horizontal than vertical**, so vertical page
  scrolling and the sticky column are never hijacked;
- `touch-action: pan-y` on the stage keeps native vertical scrolling on touch;
- stage is focusable with Left/Right arrow support and a `:focus-visible` ring;
- images get `user-drag: none` so a drag doesn't start a native image drag.

### Verification
| Case | Result |
|---|---|
| swipe left ×2 from slide 0 | 0 → 1 → 2 |
| swipe left at last slide | clamped at 2 |
| swipe right | 2 → 1 |
| vertical swipe | no slide change |
| 20px drag (under threshold) | no slide change |
| ArrowRight / ArrowLeft | 1 → 2 → 1 |
| thumbnail click | slide and thumb both land on index 2 |
| sticky after the change | still pins at 128px |

**Ambiguity flagged:** "image scroll" could have meant the sticky pin instead. That was
measured as already working, so the swipe gap is the only real defect found. The live
store could not be checked — it is password protected.

---

## 2026-09-13 (e) — Search as a drawer, plus centring the search page

### Asked for
Search page content was left-aligned; then: make search a pop-up like the cart.

### Search drawer
New `snippets/search-drawer.liquid`, mounted in `layout/theme.liquid` next to the cart
drawer. Deliberately reuses the cart drawer's shell and mechanics so it feels like the
same component: fixed overlay, blurred scrim, right-hand panel sliding in on `.is-open`,
`cart-drawer__head` / `cart-drawer__foot` reused verbatim for the header and CTA.

- `initSearchDrawer()` in `theme.js`, registered in `boot()` right after `initCart()`.
- Live results from Shopify's `/search/suggest.json`, grouped Products / Collections /
  Journal / Pages, 5 each. Empty groups are omitted.
- 220ms debounce, queries under 2 characters reset to the hint, and in-flight requests
  are cancelled via `AbortController` so slow responses cannot overwrite newer ones.
- Prices run through the theme's existing `money()` helper, so they follow
  `shop.money_format` (verified: ₹2,899 with Indian digit grouping).
- Added to the existing global Escape handler alongside the cart drawer.
- All interpolated result fields are escaped before being written as HTML.

**Progressive enhancement:** the header trigger keeps `href="{{ routes.search_url }}"`
and only calls `preventDefault()` once the drawer takes over, and the form still posts to
`/search`. If `theme.js` fails, search degrades to the full page rather than breaking —
the same lesson as entry (d).

### Search page centring
`main-search.liquid` gained a `.search-page__head` wrapper; the heading block and the
form are now centred. Results stay left-aligned in their grid. The page remains the
no-JS fallback and a valid destination for `/search?q=`.

### Verification
Harness with the real `theme.css` / `theme.js` and a stubbed `/search/suggest.json`:
- Trigger click → panel slides 1280 → 840 (440px wide), `aria-hidden` false, body scroll
  locked, input focused, and no navigation (preventDefault held).
- Typing `gan` → correct suggest URL, three groups rendered, prices formatted ₹2,899 /
  ₹1,999, "see all" link updated to `/search?q=gan`, footer CTA shown.
- Single character → results reset to the hint, footer hidden again.
- Escape → drawer closes and body overflow is restored.

**Fixed during verification:** `.sresult__title` and `.sresult__meta` were inline spans,
so `margin-top` did nothing and the title ran into the price on one line. Both are now
`display: block`.

**Not verified:** the real `/search/suggest.json` response from the live store — the
endpoint was stubbed locally. Shape follows Shopify's documented
`resources.results.{products,collections,articles,pages}`.

---

## 2026-09-13 (d) — Fix content stuck invisible (scroll-reveal never firing)

**Symptom:** article page scrolled to full height but rendered almost nothing — content
present in the DOM, stuck at `opacity: 0`.

### Root cause class
`theme.css:221` hides every `[data-reveal]` / `[data-stagger]` / `[data-split]` at
`opacity: 0` and depends entirely on JS adding `.is-in`. Anything that stops that from
happening leaves a page with correct scroll height and no visible content. Two distinct
failures were found and fixed.

**1. Tall elements could never reveal (real bug, confirmed).**
`IntersectionObserver`'s `intersectionRatio` is *visible area ÷ the element's own area*,
so an element taller than ~6.7 viewports can never reach the `threshold: 0.15` the engine
used. Measured: a 7684px body in a 900px viewport has a **maximum possible ratio of
0.117** — mathematically unable to trigger. A long-form article is exactly this shape.
Fixed by observing at `threshold: [0, 0.15]` and revealing an element as soon as it
enters when it is taller than ~90% of the viewport, keeping the 15% trigger for
normal-sized elements.

**2. No failsafe if `theme.js` never boots.**
404, parse error, or a blocking app script and the whole page stays blank. Added a
watchdog to the inline script in `layout/theme.liquid`, which runs independently of
`theme.js`: on `load`, after 1.2s, if `window.__spRevealReady` is not set, add `.is-in`
to every reveal target. `initReveal()` sets that flag, so when the engine works the
watchdog does nothing and scroll-reveal is untouched.

### Verification
- **theme.js deliberately 404'd** → `revealEngineBooted: false`, and title, excerpt and
  body all reach `opacity: 1`. Previously all three stayed invisible.
- **7684px element, real theme.js** → `couldEverHit015: false`, now `is-in`, opacity 1.
- **Regression** — same element below the fold at scroll 0 stays `opacity: 0`: no
  premature reveal, scroll-reveal still behaves as designed.

### Corrected earlier in this session
I first proposed the threshold as the cause of the reported blank page, then my own test
(a 1759px body, max ratio 0.512) disproved it for normal-length articles and I said so.
The bug is real but only bites past ~6000px; whether it is *this* store's cause depends
on the article's rendered height, which I cannot measure — the store is password
protected. The failsafe covers the remaining possibilities either way.

### Also confirmed (store-side, no code change)
Two blogs exist. The nav's JOURNAL item points at `/blogs/news`, which is empty, while
articles live in `/blogs/journal`. Fix in Content → Menus → Main menu.

---

## 2026-09-13 (c) — Journal: diagnosed empty page, extracted the five real articles

**Status:** content pack committed. **Articles are NOT yet in the store** — that step
needs a store-side import (see `journal-content/README.md`).

### Finding: not a theme bug
`sections/main-blog.liquid` and `sections/main-article.liquid` are already complete and
already match the reference design — 3-column `.journal__grid`, `.jcard` with tag badge,
date, title, clamped excerpt and read-more, tag chips built from `blog.all_tags`,
pagination, and an article template with hero, standfirst, RTE body and related posts.
All the CSS exists. **No theme change was needed and none was made.**

The page is empty because the dev store's blog contains **zero articles**. Shopify blog
posts are store data, not theme files — the repo only syncs assets/config/layout/
locales/sections/snippets/templates — so a `git push` cannot create them.

Also found: the store's blog is still titled **News** (Shopify's default), which is why
the header reads "News". `main-blog.liquid` prints `blog.title`, so renaming the blog to
`Journal` in admin fixes the heading with no code change.

### Extracted from the reference
Five articles from `silverplayproject.vercel.app/journal`. Their images are served from
`silverplay.in/cdn/shop/articles/…`, so these exist as real articles on the production
store — only the dev store lacks them.

| Date | Tag | Title |
|---|---|---|
| 2026-08-10 | 925 Silver | Raksha Bandhan Silver Gifts 2026: Rakhis, Pendants & More |
| 2026-06-13 | Gifting | How to Wear Meaning: Choosing Stones for Love, Calm & Courage |
| 2026-06-13 | Behind-the-Scenes | Inside the Jaipur Atelier: A Day With Our Karigars |
| 2026-06-13 | Origins | A Map of Stones: Where Your Jewellery Was Born |
| 2026-06-13 | Care | The Quiet Power of 925 Silver: Why Our Grandmothers Were Right |

### Added — `journal-content/` (ignored by Shopify theme sync)
- `articles.json` — handle, title, tag, date, author, excerpt, body HTML
- `html/<handle>.html` — paste-ready body HTML per article
- `images/<handle>.png` — five hero images at full resolution (14 MB total)
- `matrixify-blog-posts.csv` — bulk import sheet, `Command: MERGE` keyed on handle
- `README.md` — three import routes (Matrixify / Admin API / manual) plus the blog rename

Body text was captured verbatim from the rendered article pages; typographic quotes and
dashes were normalised to HTML entities for the Shopify editor.

### Not done
Creating the articles in the store — needs either the Matrixify app, an Admin API token,
or manual entry. Awaiting the user's choice of route.

---

## 2026-09-13 (b) — About images: portable assets, founder-style height match, face-safe framing

**Repo:** `kanchantechinfinity/silverplaymain` — follows on from entry (a) below.

### Asked for
1. Keep images in the theme so it can be reused in another store.
2. Image height should match the container beside it — the way the founder section does.
3. Place every image so the face stays visible.
4. No other theme changes.

### 1. Portability — already satisfied
All four images are bundled under `assets/` and referenced with `asset_url`. Nothing
points at a Shopify CDN URL or a store-specific uploaded file, so the theme carries its
own About imagery into any store. Founder's photo was already a local asset.

### 2. Height matching — copied the founder mechanism verbatim
The founder section (commit `bf1f7b5`) fixed this with an **absolute-fill img**:
an `<img>` in normal flow with `height:100%` has an intrinsic ratio, so its height and
its container's height define each other — the feedback loop that collapsed the box.
`position:absolute; inset:0` removes the img from flow, so the container height comes
only from the flex/grid row.

`assets/theme.css`, 2 lines changed, scoped to `.split-row` (used **only** by
`text-with-image`, used **only** by the About page):
- `.split-row > [data-reveal]` → `align-self:stretch; display:flex` (≥768px)
- `.split-row__media` → `height:auto` instead of `height:100%`
- `.split-row__media img` → `position:absolute; inset:0`

Measured: media height − text height = **0px** on all three rows, matching founder.

### 3. Face-safe framing — new `image_focus` setting
Added an `image_focus` string setting to `about-hero.liquid` and `text-with-image.liquid`,
emitted as `style="object-position:…"`. Set per section in `templates/page.about.json`:

| Section | Focus | Subject kept in frame |
|---|---|---|
| hero | `50% 8%` | both faces |
| craft | `70% 36%` | hands + engraved piece — **this image contains no face** |
| values | `28% 10%` | model's face (top-left) |
| closing | `50% 26%` | man's and woman's faces |

### Verification
Served the repo and rendered a harness with the real `theme.css`, founder section
included as the reference, at 1280×900:
- Media/text height delta **0px** on craft, values, closing — identical to founder.
- Computed the exact source-pixel crop window from box size + `object-position` and
  asserted each face box falls inside it, across 6 box shapes (desktop actual, very
  short, short, long text, mobile 4:5, tablet): **23/24 pass**.
- The 1 miss is `craft` at a 4:1 box where the subject region is taller than the crop
  window — geometrically impossible, and the real copy is far too long to produce it.
- Visually confirmed all four images; harness and temp launch entry removed.

**Not verified:** live Liquid rendering in a real Shopify store.

### ⚠ Flagged, not changed
`about-hero-soul-of-silver.png` is a **screenshot of a British Library archival photo**
(original name `Screenshot_2026-05-20_at_1.11.35_PM`) and still carries the red
*British Library* badge plus two browser UI buttons bottom-right. `50% 8%` crops them
out at typical desktop sizes but they reappear on tall/narrow viewports. Left as-is
because the brief was to use the reference images exactly — recommend cropping the
asset and confirming reuse rights before this goes live in another store.

---

## 2026-09-13 (a) — About page: use the exact Vercel reference images

**Repo:** `kanchantechinfinity/silverplaymain` @ `bf1f7b5` (main)
**Status:** working tree only — **not committed, not pushed**

### Problem
All three `text-with-image` rows on the About page (craft / values / closing)
shared one hardcoded fallback, `stock-lifestyle-1.jpg`, so they rendered the same
photo. The hero fell back to `manuscript-panels.jpg`, also not the reference image.

### Source
`https://silverplayproject.vercel.app/about` — read the DOM and matched each `<img>`
to its slot by `alt` text. Images are served from `silverplay.in/cdn/shop/files/...`;
pulled each master with the `_3840x` size suffix.

| Slot | alt | Asset added |
|---|---|---|
| hero | The Soul of Indian Silver | `about-hero-soul-of-silver.png` (1370×1092, 1.9 MB) |
| founder | Dalljiet Kaur | — already byte-identical (md5 `4c482632…`), untouched |
| craft | The Karigars of India | `about-craft-karigars.png` (1448×1086, 2.1 MB) |
| values | Slow Making, Honest Materials | `about-values-slow-making.png` (1080×1600, 1.9 MB) |
| closing | Wear Your Story | `about-closing-wear-your-story.png` (1080×1600, 2.0 MB) |

### Changes
- `assets/` — 4 new PNGs (exact bytes from the CDN, no re-encoding).
- `sections/text-with-image.liquid` — new `image_asset` text setting; media resolves
  `image_picker` → `image_asset` → `stock-lifestyle-1.jpg`. Existing behaviour is
  unchanged when `image_asset` is empty.
- `sections/about-hero.liquid` — same `image_asset` setting, defaulting to the new
  hero asset; declared intrinsic size corrected to 1370×1092.
- `templates/page.about.json` — `image_asset` set on hero, craft, values, closing.

Follows the existing `occasion-card` / `heritage-bg` convention of naming a local
asset in a string setting. No piped filter inside an `if` condition (known Liquid trap).

### Verification
No Shopify CLI installed, so the Liquid can't be rendered locally. Instead served the
repo over HTTP and rendered a throwaway harness using the real `assets/theme.css`
class names, at a 1280×900 viewport:
- All 4 images load at their true natural resolution (`naturalWidth > 0`).
- `object-fit: cover` crops the landscape masters (hero, craft) into their boxes
  cleanly — no squash, no letterbox.
- Each row shows a **distinct** photo; `split-row--reverse` correctly puts the
  values image on the left, craft and closing on the right.
- Harness, temp downloads and the temporary launch.json entry were removed afterwards.

**Not verified:** live Liquid rendering in a real Shopify store.

### Notes / follow-ups
- `manuscript-panels.jpg` (213 KB) is now unreferenced — left in place, safe to delete.
- `assets/` is now ~37 MB against Shopify's 50 MB theme-zip limit. If more full-res
  PNGs get added, consider JPEG for the non-transparent photographic ones.

---

## 2026-09-13 — Connect repo + read full history

**Repo:** `kanchantechinfinity/silverplaymain` @ `bf1f7b5` (main)
**Status:** clone only — no code changes, nothing committed or pushed

### Done
- Resolved the repo URL. `kanchantechinfinity/silverplay` does not exist; probing
  the account found `silverplaymain`, `silverplaycollectionpage`, `silverplayproject`.
  Target confirmed as **silverplaymain**.
- Cloned to `C:\Users\kanch\OneDrive\Desktop\silverplay\silverplaymain`.
  Clean tree, `main` tracking `origin/main`, up to date.
- Read all 47 commits (2026-09-09 → 2026-09-11) with per-commit file stats.
- Surveyed structure: 37 sections, 18 snippets, JSON templates, `theme.css`
  (1305 lines), `theme.js` (839 lines), ~30 assets + 3 MP4s.
- Extracted the homepage section order from `templates/index.json`.
- Wrote `memory.md` — architecture map plus the recurring Liquid/CSS gotchas
  the commit history documents (sticky vs overflow:hidden, grid height chains,
  filter-in-if, intrinsic-ratio image loop, Journal Arc track height formula).

### Notes
- Working directory for this project is now `…\silverplay\silverplaymain`.
- `gh` CLI is not installed; git HTTPS credentials for `kanchantechinfinity` work.
- `memory.md` / `BUILD_LOG.md` are untracked and not in `.gitignore` — they will
  show up in `git status` until committed or ignored.

### Next
Awaiting change requests from the user.

### 2026-10-30 — Hamper photo set replaced
- 13 new 1:1 photos → `assets/hamper-photo-23..35.jpg` (uncropped); `data-hb-gallery` in `sections/hamper-builder.liquid` repointed per hamper.
- `.hb__ph` and `.hb__hero` frames changed to `aspect-ratio: 1/1`.
- Charan Blessings I and II share photo 35; Shree Samriddhi has 26 + 27. Commits 6b9db1a, 54fc9cb.
- Zoho Inventory ↔ Shopify: blocked on "Store Contact Email must match a Zoho user with Manage Integration".

### 2026-10-30 — Dhanteras offer: free 2g coins only
- Offer is now only "2 free 2g silver coins above ₹12,000" + delivery promise (10% removed from offer page; deactivate the 10% discount in Shopify).
- Gift coin = hidden product `free-gift-2g-silver-coin` (tag `gift-only`, SKU SPGF1026-001, ₹740). Hidden by tag in product-card, product page (redirect + noindex), search drawer. Shopify discount "Buy X get Y" (min ₹12,000.01, free qty 2) uses a collection that excludes the gift (tag not gift-only).
- theme.js: gift coins auto-added on qualifying add-to-bag, removed again if cart drops below threshold.
- SKU shown on product + hamper pages; 60 blank SKUs filled via import (type+MMYY+serial, e.g. SPSP1026-001).
- Festive offer page hero: Diwali image (Pexels, free licence) on the right.

## 2026-11-02 — Price sheet comparison (client Google Sheet vs live)
- Compared client sheet to live by SKU: no price changes in the 219 catalog rows. Changes only in coins: Ganesha 5g 1485→1850; Lakshmi 5g 1850→1475, 10g 3300→2725; Kuber 5g 1850→1475, 10g 3300→2725; Guru Nanak 20g 6135→5550.
- New (not live): Sphere of Balance, Celestial Grove Green Onyx, Infinite Wealth Koi Fish & Pyrite pendants; Lakshmi-Ganesha coin 5g/10g; Bansuri Radha Krishna Mangalsutra. Proposed SKUs SPPD1026-020..022, SPCN1026-007/008, SPMS1026-006.
- Files in ~/Desktop/diwali offer: price_update_coins.csv, new_products_import.csv (draft, qty 0, no images).
- Zoho: org trial expired → free plan; care@silverplay.in added as Zoho Admin; connect pending (rate-limit block).

### 2026-11-02 — Site changes
- Hamper search: `snippets/hamper-search.liquid` + search drawer (`assets/theme.js`) + `sections/main-search.liquid`; hampers listed first, each links to `/pages/diwali-hamper?h=N`. `/products/diwali-hamper` redirects to the builder (main-product.liquid).
- Home "Find your pick" tabs: `sections/fresh-edit.liquid` skips `gift-only` products so each tab shows 4 cards (a957ffc).
- Contact page: "Call Us" card +91 72042 42651 (`sections/contact-form.liquid`, 25120d3). Live, verified.
- Hamper Kuber Ji coin image replaced: `assets/hamper-coin-kuber.jpg` 700x700, same filename, no code change (f035965). Live, verified on `/pages/diwali-hamper?h=1`.
- Coin prices live: Ganesha 5g 1850; Lakshmi/Kuber 5g 1475, 10g 2725; Guru Nanak 20g 5550. Bansuri Radha Krishna Mangalsutra (SPMS1026-006, ₹5,999) live.
- Diya stock (stone pool: RQ13 BA27 AM6 GA3 YH35 LL2 CQ12 TE14) loaded per pair variant so total can never exceed the pool: file `~/Desktop/diwali offer/diya_inventory_safe_no_oversell.csv`, total 56 pairs, 33 of 64 variants >0. GA/LL as Diya 1 are 0 (rebalance pending).

### 2026-11-02 — Zoho Inventory ↔ Shopify
- Connected (shop ctirqe-1i). Zoho org: Silver Play, ID 60071526785, plan FREE (must upgrade to paid with Shopify integration). Users: accounts@, care@ (shows Invited), admin@, marketing@ — all Admin.
- Configure saved: Map Items = SKU Only, Sync Stock OFF, Fetch Stock Counts OFF, Orders Import From 02/11/2026, customer map Custom/Email, shipment emails + archive orders off, Invoice/Sales Return modules off.
- Findings (Item.csv export): 448 Zoho items; 189 tracked/259 untracked; 79 items without SKU (old copies); 77 Shopify SKUs missing in Zoho. Shopify inventory export: 389 rows, 27 variants without SKU.
- Zoho cannot bulk-enable tracking; used Import Items (Overwrite) + Import Opening Stock. 5-item test (SPER0526-001/002/004/005/006) step 1 worked (Inventory type).
- Full import files in `~/Desktop/zoho_import/`: 1 overwrite/make inventory (151), 2 new items (81), 3 opening stock (244, location "Shop location"), 4 manual adjustments (20).
- Sync rules: Zoho→Shopify stock only (hourly, Available for Sale); orders Shopify→Zoho; prices/photos/descriptions stay in Shopify; native integration is not two-way.
- Pending: run imports, verify 15 SKUs, tick Sync Stock, test ±1 on DIYA-RQ-RQ, real order test, upgrade Zoho plan, SKUs for 27 variants, mark 79 old Zoho items inactive, accountant to confirm HSN/tax exemption.

## Sequel pincode check (Cloudflare Worker)
- Worker `sequel-bridge` at https://sequel-bridge.care-c4c.workers.dev/?pin=XXXXXX (source: ~/Desktop/sequel-bridge/worker.js, not in repo). Calls Sequel checkServiceability + calculateEDD, 1h cache, CORS only silverplay.in / www.
- Settings live in Cloudflare (SEQUEL_TOKEN, SEQUEL_BASE=https://sequel247.com, ORIGIN_PINCODE=400011 unconfirmed, ALLOWED_ORIGINS). Token was shown in a screenshot in chat: set as Secret and ask Sequel to rotate.
- Theme: assets/theme.js initPin() now calls the Worker (falls back to the old static text); same pin box added to sections/main-cart.liquid (renders only when cart has items). Commit 5bf9b56. Product page verified live (395002 -> Surat, 12 Nov).
- Worker still returns a temporary `sequel` debug field on non-serviceable pins; remove later.
- Next: shipment creation, tracking, COD handling; confirm pickup pincode.

## Track Your Order page
- sections/track-order.liquid + templates/page.track-order.json (commit 10a7319). Customer enters docket number, opens Sequel's page https://sequel247.com/track/<docket> in a new tab (URL found in sequelglobal.com site JS; may ask for OTP, untested with a real docket).
- Shopify page created via admin: /pages/track-your-order (template track-order, published). Footer menu link not added yet.
- SKUs added in Shopify (drafts + 4 pendants incl. one active) for Zoho mapping: SPRK0726-016..018, SPSP1026-018/019, SPCN1026-007..011, SPPD1026-020..035. Only "Silver Ganesha Coin (Copy)" left without SKU.

## 2026-11-04 — Zoho SKUs complete, shipping email
- Zoho: all items have SKUs (imports in ~/Desktop/zoho_import; duplicates got LEGACY-* placeholders, to be zeroed + inactivated).
- Shipping confirmation template edited in Shopify by user (Sequel track link when carrier = "Sequel"). Not yet tested with a real fulfilment.
- Sequel open: SEQUEL_TOKEN as Secret + rotate, confirm pickup pincode 400011, remove debug field in worker, booking/COD not built.

## 2026-11-12 — Shipping, OOS drafts, perf audit
- Shopify: "International shipping" rate (General profile) set inactive. International market (50 countries) still ACTIVE (offered to set Draft).
- 23 out-of-stock active products set to DRAFT (all inventoryPolicy DENY). Re-activate manually when restocked; Zoho stock sync does NOT republish.
- Perf audit (no code changed): TTFB ~0.5s, 147 imgs/138 lazy, only Shopify scripts (no app bloat). Heavy: 5 autoplay videos in /assets (1.3-1.9MB each), large raw JPGs in /assets (about-closing 3.3MB), 4 Google font families.

## 2026-11-12 (later) — Diwali removal, site check
- Removed from home: Diwali hero slide, dandiya bgs (Find Your Pick, Royal Simplicity, Archive Treasure, Journal, offer band), All Collections hero dandiya; header strip now plain trust-claims marquee (haiku setting).
- Diwali Hamper product kept Active; hidden from Find Your Pick tabs + Best Seller grids via theme (smart collections can't be edited via API). "Customise Your Diwali Hamper" button kept.
- Fixed mega-nav link /collections/moonlight-sparkle -> moonlit-sparkle.
- Smoke test: 22 key URLs 200 (drafted product 404 expected); cart add/clear + cart pincode box OK; Sequel worker OK; no console errors on Best Seller page.

## 2026-11-12 — Sequel booking worker (draft)
- Mobile legibility fix: faded bg art on light-wash photo sections (c920bc8).
- Read Sequel API docs; verified pickup address MUMSPLY on test server.
- Wrote booking worker (approval via order tag). Not deployed, not tested; live test call was blocked by tool permissions.

## 2026-11-13 — Sequel booking automation (UAT passed)
- Built/deployed Cloudflare worker `sequel-booking`; Dev Dashboard app + orders/update webhook; order tag `sequel-book` = approval.
- Fixed Sequel quirks (pickUpTime required, docket_number key). Test order #1063 booked, fulfilled with tracking, email received.
- Turned off Shopify auto-fulfilment. Pending: production token switch, phone-required checkout, rotate tokens pasted in chat.

## 2026-11-20 Diya stock + Sequel pickup
- Diya pair product (64 variants, SKU DIYA-XX-YY) stock set in Shopify = 94 packs from piece counts (BA26 CQ30 AM31 GA3 TE11 YH31 RQ25 LL31 = 188 pieces; 1 pack = 1 piece of each stone, same-stone pack = 2). Allocation: `diya_stock_allocation.csv`.
- Zoho (stock master): 85/94 entered via one Stock Adjustment ("Stocktaking results"). Pending 9 packs: DIYA-AM-AM 5, RQ-AM 1, RQ-RQ 2, RQ-TE 1 (items have transactions, cannot become Inventory). Fix: rename old SKU to -OLD, inactive, create new Inventory item, adjust.
- Opening-stock import failed (needs positive rate); Item Type change fails for items with transactions.
- Sequel pickup: store code MUMSPLY edited by client in Sequel Address Book to 3507 Piramal Mahalaxmi South Tower, Mumbai 400011. Verified on production test docket 0744856745 (label + Pending Pickups). Worker label links expire in 40 min. Sequel bills min 400 g.

## 2026-11-23 Mobile menu: Mangalsutra + Necklace under Women
- Mobile drawer uses Shopify menu `responsive-mobile-menu` (set in header section settings). Added under Women: Mangalsutra -> /collections/mangalsutra-collection (existing, 6 products), Necklace -> /collections/necklace.
- Created collection "Necklace" (handle `necklace`), EMPTY, published to Online Store only. Add products to it (no necklace products exist yet; only mangalsutras).
- Desktop mega nav (snippets/mega-nav.liquid link groups) not changed.

## 2026-11-24 Christmas draft theme
- Duplicated the live theme (silverplaymain/main, id 186673463405, untouched) into unpublished "Christmas 2026 (DRAFT)" id 189450551405. NOT connected to GitHub; do not push this to main.
- Added only: assets/christmas.css, snippets/christmas.liquid; edited layout/theme.liquid (css link, `render 'christmas'`, theme-color #143a29). Backup copies in `christmas-theme-backup/` (untracked).
- Look: red/green marquee with greeting + snowflake separators, string of lights under header, falling snow (off for reduced motion), hero glow + "Merry Christmas" pill, gold snowflake pattern on sections, pine-green footer, Diwali hamper button hidden.
- Preview: https://silverplay.in/?preview_theme_id=189450551405 . Publish only on user's go-ahead (Online Store > Themes > Publish). Live theme layout checksum verified unchanged.
- 2026-11-24 (later): added home-page section decor to the draft only: pine-and-bauble garland across the top and pine sprigs with berries in the bottom corners of the content sections (not the pinned carousels or Popular Searches), plus the gold snowflake pattern already on `.heritage-sec`. Checked at 1280 and 375 widths: text starts 90px+ below the garland. Live theme untouched.
- 2026-11-24: fixed red section labels on dark sections (red eyebrow now only on light sections; dark ones gold).
- 2026-11-24: Christmas photo backgrounds (draft theme only). Free Pexels photos 704218 (felt snowman on pine tree) and 753500 (three snowmen, warm lights), saved as theme assets xm-snowman-pine.jpg (118 KB) / xm-snowman-trio.jpg (193 KB), shown faded under a cream/brown veil on Find Your Pick, Shop By Occasion, Instagram and Celebs sections. New snippet `christmas-bg.liquid` rendered in <head> on the home page only (layout edit). Not used: Pexels 6102578 (blue/silver) and 263875 (purple bokeh), off-palette. Copies in `christmas-theme-backup/`.
- 2026-11-24: removed the header string of lights (it overlapped the hero heading on small screens).

## 2026-11-26 Christmas draft: pop-up, tree, realistic snow
- Draft theme 189450551405 only (live theme untouched). Files: snippets/christmas.liquid (rewritten), assets/xm-tree.svg (new). Backups in christmas-theme-backup/.
- Pop-up: "Merry Christmas" greeting with animated tree + gift CTA, home page only, once per browser session (sessionStorage `xm-pop-2026`), opens after 1.8 s, closes on x / Maybe later / backdrop / Esc. Force it with `?xmpopup=1`.
- Snow: 120 flakes desktop / 55 mobile in 3 depths (far, mid, near blurred), soft glow so visible on cream sections; layer raised above header (z-index 60).
- Footer: snow cap on top edge + a lit tree on each side (desktop). Footer now `overflow-x: clip; overflow-y: visible; z-index: 5`; theme's `.footer.grain::after` grain (opacity .05) replaced by the trees.

## 2026-11-30 Necklace back in mobile menu
- `necklace` collection now has 19 products. Added "Necklace" to `responsive-mobile-menu` under Women, after Mangalsutra (menuUpdate, full tree resent, no other items changed). Desktop `silver-play-menu` Women mega-nav (theme mega-nav.liquid) still has no Mangalsutra/Necklace.

## 2026-11-30 Desktop mega-nav: Festive tile -> Necklace
- Women mega panel 4th tile changed from Festive to Necklace: `config/settings_data.json` mega_featured (festive-wedding-collection -> necklace) and fallbacks in `snippets/mega-nav.liquid`. "Festive" link column below the tiles unchanged. Edited locally, not yet pushed.

## 2026-11-30 Diwali Hamper -> Festive Hamper
- Theme text: 25 replacements in 10 files (fresh-edit, hamper-builder, hamper-search, main-product, featured-collection, coin-offer, campaign-data, index.json, theme.css, theme.js). Pushed as 7fd4661.
- Shopify: product + page title "Festive Hamper"; variant names "Raajsi Festive Hamper", "Shree Samriddhi Festive Hamper" (theme data matches by name, so keep in sync).
- Handles/URLs unchanged: product `diwali-hamper`, page `/pages/diwali-hamper` (template suffix diwali-hampers).

## 2026-11-30 Two products set to draft
- Cut-Out Leaf Pendant (₹3,999, cut-out-leaf-pendant) and Black Thread Leaf Necklace (₹3,900, black-thread-leaf-necklace) set to DRAFT (hidden from storefront and Necklace collection). Re-activate in Products to restore.
- Pending (blocked by auto-mode, awaiting user approval): hamper URL rename diwali-hamper -> festive-hamper (theme edits uncommitted in repo; Shopify handle rename not run).

## 2026-11-30 Christmas go-live + international shipping
- International shipping method (INR 4,500 flat) activated in General profile; International market already active (incl. GB).
- 3 products set ACTIVE: Thewa Raindrop, Twin Line Minimalist, Crystal Butterfly Wing earrings.
- Discount: automatic "Christmas - 10% off earrings & necklaces" (collections earrings + necklace), 1 Dec 2026 00:00 IST to 3 Jan 2027 23:59 IST.
- Pushed 88351c1: hero slide (assets xm-banner-desktop/mobile.jpg, cinematic-hero asset_desktop setting), page /pages/christmas-offer (section christmas-offer, template page.christmas-offer.json), christmas.css/snippets (snow, trees), offer-popup now shows Christmas discount (always:true). Page published.
- To remove after 3 Jan: delete hero slide_xmas26, remove christmas.css link + `render 'christmas'` in layout/theme.liquid, restore popup settings.
- Still local/uncommitted: hamper URL rename diwali-hamper -> festive-hamper (awaiting approval).

## 2026-12-03 — Online-payment 5% offer, 7-day claim window, price display
- Shopify automatic discount "Extra 5% off - online payment" (order class, combines with product + shipping discounts; stacks after Christmas 10%).
- Marquee item, PDP note. Price display: Earrings/Necklace collections show struck price + 10% price until 3 Jan 2027 (matches Christmas checkout discount); compare-at ignored elsewhere (PDP JSON feeds variant JS).
- Claim window 24h/48h -> 7 days across theme text + schema (merchantReturnDays 7). Shopify Refund policy + /pages/returns must be edited by hand (no write_legal_policies scope).
- Necklaces (type Necklace/Back Necklace) set to qty 1, tracking on.
- Root cause of stuck sections/main-product.liquid sync: Liquid syntax error (`default: '{}'` inside {{ }}) — fixed in 3e8c076.

## 2026-12-04 — SEO meta from "Silver Play SEO Worksheet" (tab: All Pages Meta)
- Source: Google Drive file 1-2Fnb7FMehhvdEj1s7wIrpnMm-MP54tN. 357 rows; 223 products, 87 collections, 34 pages, 12 blogs, home.
- Collections/pages/blogs/home were already in `snippets/seo-overrides.liquid` (theme wins on-page). Only `/collections/bali-earring` title differed ("Buy " prefix) — edited locally, not yet pushed.
- Products: 223 SEO titles+descriptions written via `productUpdate(identifier:{handle}, product:{seo})`, 0 userErrors. Verified live on one PDP.
- Claim window changed 7 -> 5 days (pushed 8a1ccd2). Store-data (Refund policy, /pages/returns, /pages/faqs) still manual.

## 2026-12-07 — SEO meta round 2 (Merchant center product tab)
- Source: Silver Play SEO Worksheet, tab gid 1046442069 ("Merchant center product URL"): 102 products, new title + description.
- Applied via productUpdate(handle) seo fields; 102/102, 0 userErrors. Overwrites round-1 values for those handles.
- Theme: bali-earring collection title in snippets/seo-overrides.liquid aligned to sheet.

## 2026-12-07 — PDP "What's Inside The Box" legibility
- theme.css: .boxcontents__c now solid bone (#f2e8d0) instead of 60% alpha; text-shadow on title + copy.
- product-box-contents.liquid: photo wash 0.8 -> 0.9. Nothing else touched.
- Note: ~38 active products have no SEO title/description (not in sheet), e.g. green-aventurine-drop-pendant-on-silver-chain.

## 2026-12-07 — SEO meta round 3 (Sheet128, gid 1046442069)
- Tab is "Sheet128": 60 rows = 46 products + 14 collection/page/blog URLs. (Earlier I wrongly applied the "Merchant center product URL" tab's 102 products for this request; those values were already in the theme's /products/ overrides, so they match what the theme shows.)
- 46 products written via productUpdate(handle), 0 userErrors (incl. green-aventurine-drop-pendant-on-silver-chain, which had empty SEO).
- 14 non-product rows added to snippets/seo-overrides.liquid (/collections, /search, necklace, bali-collection, diwali-product, mangalsutra-collection, ratna-virasat, semi-precious-gemstone-earings, 99-9-coin-shagun, christmas-collection, pages/christmas-offer, diwali-hamper, wishlist, 1 blog).
- Sheet note: /collections/necklace title is 61 chars (limit 60); applied as written.

## 2026-12-07 — Christmas collection popup
- New sections/christmas-collection-popup.liquid + one include line in layout/theme.liquid.
- Shows 1 Dec 2026 – 3 Jan 2027 IST, after 6s, once per day; skips cart, checkout-adjacent pages, /collections/christmas-collection, /pages/christmas-offer; waits for other popups (offer/greeting/hamper).
- Desktop: split card (green copy panel + 3 product tiles). Mobile: centred floating card, CTA docked at bottom.
- Test anytime: append ?xmaspopup to any URL. Settings (collection, text, delay, frequency) editable in theme editor.

## 2026-12-23
- Fixed footer links "Shipping Policy" and "Returns & Refunds" (were "#"): Shopify "Footer menu" now points to /pages/shipping and /pages/returns. Admin change, no code.

## 2026-12-23
- Product reviews card: empty-state text now "We’d Love to Hear From You." (CSS override of Judge.me text in sections/product-reviews.liquid). Pushed 3d00d1b.

## 2026-12-23
- Product page: India delivery timeline under Add to Cart (sections/main-product.liquid): Mon-Sat business days, dispatch 2-4, delivery 3-7, holidays editable in theme editor.

## 2026-12-23
- Delivery timeline moved below both product columns (full width).

## 2026-12-23
- Lord Kuber Silver Coin set to draft (image shows Lakshmi). Redirect /products/lord-kuber-silver-coin -> / (delete when relisting).

## 2026-12-23
- Trust strip moved below "What's Inside The Box" (sections/product-box-contents.liquid).
