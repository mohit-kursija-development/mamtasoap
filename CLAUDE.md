# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static single-page marketing site for **Mamta Soap Works**, served by GitHub Pages at `mamtasoapworks.com` (see [CNAME](CNAME)). There is no build system, package manager, test suite, or linter — the deployed artifact *is* the source.

## Commands

There is nothing to build or install. To develop:

```bash
# Preview locally (any static server works; needed because relative asset paths
# and the Google Fonts <link> behave best over http:// rather than file://)
python3 -m http.server 8000
```

Deploy = commit and push to the `single_page` branch. GitHub Pages picks it up directly; there is no CI step.

## Branch layout — important

The two long-lived branches are **different applications**, not versions of each other:

- **`single_page`** (deployed): the static site. Everything is [index.html](index.html) + [css/common.css](css/common.css) + [images/](images/).
- **`main`** (legacy, not deployed): the original Flask app — `main.py` with a `/` route rendering `templates/index.html` from a Python `cards` list, plus an `/api/submit-form` SMTP endpoint. Assets live under `static/`.

Do not merge or rebase between these branches; a diff between them is ~100 files of unrelated restructuring. Note that `origin/HEAD` points at `main`, so PRs default to the wrong base — target `single_page` explicitly.

## Architecture

Two files carry the whole site: `index.html` (markup + one inline `<script>`) and `css/common.css` (design system + every component).

**No JS libraries and no third-party CSS.** Site behaviour is vanilla JS in a single IIFE at the bottom of `index.html`. Bootstrap, jQuery and animate.css were removed in the 2026 redesign, and the bootstrap-icons CDN font went with it in the UI refresh — do not reintroduce any of them. Remote assets are Google Fonts and the asynchronous Google tag (`GTM-WVCNZXGP`) in the page head. Analytics destinations and settings are managed in Google Tag Manager.

**Icons are an inline SVG sprite.** Near the top of `<body>` there is a `<svg class="sprite">` holding one `<symbol id="i-*" viewBox="0 0 24 24">` per icon; they are drawn with `<svg class="ico"><use href="#i-name"></use></svg>`. The `viewBox` must live on the `<symbol>` — a bare `<g>` gives `<use>` no coordinate system and the icon renders cropped. `.ico` sets `fill: none; stroke: currentColor`, both inherited properties, so glyphs pick up the surrounding text colour. Add an icon by adding a `<symbol>`; there is nothing to download.

**Section order is deliberate: products come second, right under the hero.** Showing the range is the commercial point of the page, so the order is `#home` → marquee → `#fabric-cleaner` → `#products` → `#why` → `#about` → `#faq` → `#contact`. The nav lists Products first for the same reason. Do not push the catalogue back down the page.

**Fabric Cleaner spotlight (`#fabric-cleaner`).** A single-product feature between the marquee and the catalogue, built from the two supplied pack creatives (`images/RK_BG_new.jpeg`, `images/RK_FAB_HOW_TO.jpeg`). Three things about it are load-bearing:

- Both photographs are **finished creatives with their own soft-pink background**, not white-seamless pack shots. They must *not* get `.product__media`'s `mix-blend-mode: multiply` — blending eats the artwork. `.gallery__slide` deliberately does not blend; it holds each photo `object-fit: contain` in a fixed 3/4 box over a pale tint that matches the creatives' own backgrounds.
- The two photos are a **manually scrollable strip**, not a slideshow: `.gallery__track` is a real `overflow-x` scroll-snap container, so swipe, trackpad and arrow keys work with no JS at all. The arrows and dots (`.gallery__ctrl`) are enhancement and are shown only under `.js`; the script reads position back from `scrollLeft` rather than tracking it, so a manual scroll and a button press can never disagree. There is deliberately **no autoplay**.
- Inside a slide the `<img>` is `position: absolute`. Left in flow, the taller creative would stretch the grid row and the slide's `aspect-ratio` would be silently ignored, giving the two slides different heights.
- `RK_BG_new.jpeg` has "Unbeatable Brightness, Unmatched Freshness" printed across the top, so the `<h2>` beside it deliberately says something else ("Machine or bucket. One bottle does both."). If you change that photo, re-check the pairing.
- The dosage figures (40 ml / 60 ml / 30 minutes) now live **only in the second slide's artwork and its `alt` text**. The transcribed `.spot__use` list was removed at the owner's request; the `alt` on `RK_FAB_HOW_TO.jpeg` is therefore the only crawlable/screen-readable copy of the directions — keep it in sync if the pack changes.

The band is tinted from `--red-600` (the RK wordmark red) via `color-mix`, which is how the pink creatives sit inside the blue/sun palette without introducing a new hue.

**Progressive-enhancement guard — read before touching animations.** The script's first statement is `document.documentElement.classList.add("js")`. Every "hidden until animated" start state in the CSS is scoped to `.js` (`.js [data-reveal]`, `.js .product.is-entering`, `.js .hero__title .line > span`, `.js .faq__item[open] .faq__answer > *`). This is deliberate: if the script never runs or throws, the page renders fully visible instead of leaving whole sections stuck at `opacity: 0`. **Any new reveal-style animation must follow the same pattern** — put the hidden state under `.js`, never bare.

For the same reason the hero stat figures (`48+`, `9`, `4`, `100%`) are the real values in the markup; JS zeroes them at startup and counts back up when they scroll into view.

**Scroll reveal.** Add `data-reveal` to any element (`data-reveal="left" | "right" | "scale" | "fade"`, default is up) and `style="--d:120ms"` to stagger it. One shared `IntersectionObserver` adds `.is-visible` and unobserves.

**Product catalogue — markup is the source of truth.** The 9 products are real `<article class="product">` elements in `#productsGrid`, *not* generated by JS. This is deliberate and load-bearing for SEO: they are the page's primary commercial content and must be indexable without a crawler executing JS. (They used to live in a `cards` array; "RK Washing Soap" then appeared zero times in crawlable text.)

The script reads that DOM once into a `cards` array (`node`, `image`, `alt`, `title`, `desc`, `category`, `items`) and uses it for filtering and the lightbox. To add, remove or reorder products, **edit the HTML** — then run `tools/seo-sync.py` (below). Filter chips and their counts are static markup too; update them by hand when a category's product count changes. Filtering toggles the `hidden` attribute and replays a staggered fade-in; the lightbox cycles through the currently *filtered* set.

Product photos are shot on white or light-grey seamless backgrounds, so `.product__media img` uses `mix-blend-mode: multiply` over a near-white gradient to drop the backdrop out and make the pack appear to float. The media box is a fixed `aspect-ratio: 1 / 1` with `object-fit: contain`, which is what lets landscape (1200×857) and portrait (1066×1600) shots sit in one tidy grid. `isolation: isolate` on `.product__media` keeps the blend from reaching the page background.

**FAQ** is plain `<details class="faq__item">`/`<summary>`, so the answers are in the DOM, crawlable and keyboard-accessible with no JS. Two constraints, both easy to break:

- Each `<summary>` wraps its text in `<span class="faq__q">` — required, because `summary` is a flex container and any bare inline `<span>` would otherwise become a gap-separated flex item ("Is RK ⎵ sabun ⎵ a Jain soap?").
- A `<details>` body is not rendered while closed, so a height *transition* has nothing to animate from. Open/close is a keyframe animation instead (`faqIn` / `faqOut`), which does run the moment the box appears. The script holds `.is-closing` on the element for the length of `faqOut` before dropping the `open` attribute, so closing animates too.

**Marquee.** The first `.marquee__group` is real markup (so it reads correctly with JS off and is indexable); the script clones it once to make the `-50%` scroll loop seamless, and marks the clone `aria-hidden`. Edit the items in the HTML, not the JS.

**Contact form.** `#callbackForm` POSTs natively to `https://formsubmit.co/<email>` with hidden `_subject` / `_captcha` / `_template` / `_next` fields plus a `_honey` honeypot. The submit handler validates name (`/^[A-Za-z ]+$/`), phone (`/^\d{10}$/`) and a non-empty query, and only calls `event.preventDefault()` on failure — on success it deliberately falls through to the browser's native submission. Errors render inline via `.field.is-invalid` + the `data-error` attribute. `_next` sends the visitor back to `/?sent=1`, which the script turns into a success toast before cleaning the URL.

## SEO — what must stay true

The site ranks on being a crawlable, richly-marked-up single page. Three things have to agree, and they will silently drift if edited by hand:

| Source of truth in `index.html` | Derived artefact |
| --- | --- |
| `<article class="product">` cards | `ItemList` / `Product` JSON-LD |
| `<details class="faq__item">` entries | `FAQPage` JSON-LD |
| every `<img>` with a real `alt` | `<image:image>` entries in `sitemap.xml` |

**After editing products, FAQ entries or image alt text, run:**

```bash
python3 tools/seo-sync.py
```

It rewrites the `<script type="application/ld+json">` block in `index.html` and regenerates `sitemap.xml` from the markup. It is idempotent and touches nothing else. The site deploys fine without ever running it — it is a consistency tool, not a build step.

`seo-sync.py` parses the page with regexes, so a few markup shapes are effectively part of its contract:

- `<article class="product" data-cat="…">` — that exact attribute order, and no nested `</article>`.
- Inside a product card, `src` must be the **first** attribute of the `<img>` (`<img src="…" alt="…" …>`).
- `<summary>` inside a FAQ item must carry **no attributes**.
- `<div class="faq__answer">` must contain exactly **one** child element and no nested `</div>` — which is also what the open/close animation needs.

Other things not to regress:

- **One `<h1>`**, and it carries the primary keywords. The display lines ("Tough on stains. / Gentle on fabric.") are followed by `<span class="hero__sub">` inside the same `<h1>`, which is where "RK washing soap", "sabun" and "Ulhasnagar" live. Styled as body copy so the design still reads as a display headline.
- **Target keywords** are English *and* Hinglish: `RK sabun`, `RK washing soap`, `kapde`, `bartan`, `Jain soap`, `washing soap manufacturer Ulhasnagar`, `dishwash gel`, `fabric cleaner`, `multipurpose gel`, `wholesale`/`bulk`. Hinglish words are marked `<span lang="hi-Latn">` so they are not read as misspelt English.
- `robots.txt` and `sitemap.xml` sit at the repo root and are served from the domain root by GitHub Pages. The `Sitemap:` line in robots.txt must stay absolute.
- `<link rel="preload" as="image" href="images/rk_soap.jpeg" fetchpriority="high">` targets the LCP element — keep it pointed at whatever the hero image actually is.
- Product `alt` text is keyword-bearing and unique per SKU; `.brand__mark` and the footer logo are decorative and correctly `alt=""`.

## Conventions

- **Design tokens live in `:root`** at the top of common.css. The palette was rebuilt in the UI refresh and is now taken from the products themselves: `--blue-600 #1657c4` (the RK wrapper blue), `--sun-500 #ffc42b` (the MSW logo yellow), `--red-600 #d8161f` (the RK wordmark red) and an ink/porcelain neutral ramp. Derive new colours from those rather than introducing another hue. The pre-2026 brand hexes (`#44548c`, `#fbf1e9`, `#FF885B`) are no longer used anywhere.
- **Semantic tokens over raw ones.** Components read `--text`, `--text-soft`, `--surface`, `--line`, `--brand`. `.on-dark` re-declares that set, which is how the same card/button markup works on the dark bands (marquee, about, footer) without variant classes.
- **Fonts** are Bricolage Grotesque (display/headings, `--font-display`) and Manrope (body/UI, `--font-body`), both variable, both from Google Fonts. **Neither ships an italic**, so never rely on `<em>`/`<i>` for emphasis in display type — the browser will synthesise a slant and it looks wrong. The hero instead marks `<em>` with the variable `wdth` axis (`font-variation-settings: "wdth" 78`), a colour change and a drawn underline.
- **Class naming is BEM-ish** (`.product__media`, `.mainnav__link`, `.ccard__label`) with a few shared primitives: `.container`, `.section`, `.sec-head`, `.btn` (+ `--ghost`, `--accent`, `--quiet`, `--sm`, `--lg`, `--block`), `.eyebrow`, `.lede`, `.chip`, `.spec`, `.ico`. Prefer extending these over inline styles.
- **Spacing is CSS, not `<br/>`.** Use the section/grid gap system.
- **`img { height: auto }` in the base reset is load-bearing.** Several images carry `width`/`height` attributes, and without `height: auto` that attribute beats any `aspect-ratio` you set — this previously rendered the hero image at 1280px tall. If you give an image an `aspect-ratio`, make sure nothing re-fixes its height.
- **`display` beats `[hidden]`.** `.product` and `.lightbox` set `display: flex`/`grid`, so each needs an explicit `[hidden] { display: none }` rule. Any new component toggled via the `hidden` attribute needs the same.
- **Image filenames contain literal spaces and inconsistent dashes** — e.g. `images/3 -  - 5X7.jpg` (space-dash-two spaces-dash-space) versus the outlier `images/1--5X7.jpg`. Copy paths verbatim from the directory listing rather than typing them; the `main` branch uses a different `----` convention for the same files.
- **Images are already optimised — do not re-add print-resolution files.** The referenced images were downscaled from up to 5668x4049 to a 1200px long edge (9.6 MB → 1.3 MB). If you add a new photo, run `python3 tools/optimise-images.py` rather than committing the camera original. It only touches images `index.html` actually references, never upscales, never writes a larger file, applies EXIF orientation before resizing, and refreshes the `width`/`height` attributes in the markup afterwards so CLS stays at 0. `--dry-run` reports without writing.
- **`images/` still holds ~27 unreferenced product photos (~17 MB).** They cost nothing at runtime (never fetched) and are left alone deliberately — they are the owner's photo library. `tools/optimise-images.py` skips them by design.
- Below-the-fold `<img>`s carry `loading="lazy" decoding="async"`; keep that on anything new. The hero image must *not* be lazy — it is the LCP element and is preloaded.
- **`width`/`height` attributes must match the file's real pixels.** A stale value is worse than none because it reserves the wrong space. `tools/optimise-images.py` resyncs them; do not hand-edit.
- Responsive overrides sit in `@media` blocks at the end of common.css (1080px, 940px, 760px, 560px, 420px); a new sizing rule usually needs a companion entry. A `prefers-reduced-motion` block at the very end disables all animation and force-shows every revealed element — leave it last so its `!important` rules win.

## Known content issue

`images/17 -  - 5X7.jpg` and `images/38 -  - 5X7.jpg` both photograph **5 litre** multipurpose gel cans, but the first is captioned "800 ml per bottle" in the markup (it was "1 ltr per bottle" until the Sept 2026 spec update). The pairing was inherited and left as-is rather than silently changing catalogue data. There is no 800 ml multipurpose photo in `images/`; either shoot one or correct the spec.

The RK Dishwash Gel 1 ltr card still uses `images/31 -  - 5X7.jpg` (yellow bottle) pending a replacement photo the owner intends to supply.
