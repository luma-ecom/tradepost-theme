# Changelog

## 1.1.2 — 2026-11-30
One fix. No setting changes. **Already on 1.1.x?** Upload this version or copy `assets/theme.js`.
- The quick order list logged a script error in the browser console (`Cannot read properties of undefined (reading 'value')`) when its HTML was added to a page that had already loaded, which is what the theme editor does when it reloads a section. On a normal page load there was no error, and nothing on the page went wrong. The error is gone.
- **Checked:** on an empty development store, product page with the quick order list shown to everyone: reloading the section the way the theme editor does gave the error on 1.1.1 and none on 1.1.2; typing a quantity after the reload still updates lines and subtotal (stock limits still apply).

## 1.1.1 — 2026-11-30
A fix for stores that sell to more than one country. No setting changes. **Already on 1.1.0?** Upload this version or copy `assets/base.css` and `assets/theme.js`.
- The country selector in the header showed part of the name ("United States (USD") with an **Update** button next to it. The button now hides once the page loads, as intended (the store switches country as soon as you pick one), and the header selector is as wide as the chosen country, up to 240 px. The Update button is also gone from the footer and the mobile menu.
- Any theme button that scripts hide with `hidden` now really hides (`.btn[hidden]`).
- Header between 990 and 1199 px wide: Log in no longer breaks onto two lines when the country selector is on; spacing and the search box are a little tighter there.
- **Checked** on an empty development store with five countries, from the release zip (home and collection pages): the header selector shows the whole name at 1000, 1200 and 1600 px wide, picking another country still switches the store, and no Update button shows in the header, footer or mobile menu.

## 1.1.0 — 2026-11-30
For buyers who order every week from a big catalog, and for stores that also run the Tradepost B2B app. Everything from 1.1.0-rc.1 (below), plus the app setting. **Already installed 1.0.5 or earlier?** Nothing changes on your live theme until you upload this version. After that, Order again and breadcrumbs show (turn them off in the settings if you don't want them); the minimum order bar and the app setting stay off until you set them. If you copy templates over, also copy `collection.grid.json`.
- **Order again** on the quick order page: the buyer's last orders with a Load button; today's prices, minimums and stock. The block shows only when the storefront gets orders to list for that customer.
- **Collection list view** with "3 variants" and stock; the buyer's grid or list choice is remembered.
- **Breadcrumbs** on product and search pages, with `BreadcrumbList` structured data.
- **"Add $X more to reach the $Y minimum"** in the cart and drawer (Theme settings → Cart). It does not block checkout.
- **Using the Tradepost B2B app** (Theme settings → B2B & wholesale, off): if you also install the app, this hides the theme's quick order list on product pages so buyers don't see two, and can point the header's Quick order link to the app's page. The Cart and Page sections now take app blocks. See `docs/with-the-app.md`.
- Footer column titles are `h2` (were `h3` right after the page's `h1`), so headings go in order. Same look.
- **Checked on an empty development store** with the release zip: home, collection grid and list, product, cart, search, quick order and 404 render with no Liquid errors and no sideways scroll. Quick order form with 5,129 SKUs: catalog ready in 6.6 s, page LCP 0.44 s, SKU search about 1 ms, 500 pasted lines in under 0.1 s. Lighthouse (home, collection, product; median of 3, through `shopify theme dev`): performance mobile 85 / 83 / 91, desktop 99 / 99 / 100, average 93; accessibility 100 / 100 / 100 after the footer fix.

## 1.1.0-rc.1 — 2026-11-29
Four things for buyers who order every week from a big catalog. New settings are off or keep today's behaviour unless you turn them on; nothing changes by itself on your store. Details in `docs/b2b-setup.md`.
- **Order again on the quick order page.** Logged-in buyers see their last orders (number, date, PO number, lines, total) with a **Load** button that puts the order's lines into the form. Prices, minimums and stock are today's; lines that are no longer sold to the buyer are named and left out. This works on the new customer accounts, where Shopify hosts the account pages and the theme can't show its own Reorder button. Quick order form section → Order again (on, last 5 orders).
- **Collection list view, finished.** Each row now shows "3 variants" in place of the SKU when a product has several, and a stock line. The buyer's grid or list choice is remembered in the browser. New template `collection.grid.json` (`?view=grid`).
- **Breadcrumbs on product and search pages**, with `BreadcrumbList` structured data on every trail. Theme settings → Layout → Show breadcrumbs (on).
- **"Add $X more to reach the $Y minimum"** in the cart and cart drawer, with a thin progress bar and a short confirmation once the cart gets there. Theme settings → Cart → Minimum order amount (empty = off) and Show to (B2B buyers by default). It does not block checkout; that needs a Shopify Function. The old Minimum order message still shows if you have one.
- **Already installed 1.0.5 or earlier?** Order again and breadcrumbs show once you upload this version (turn them off in the settings above if you don't want them). The minimum bar stays off until you enter an amount. If you copy templates over, also copy `collection.grid.json`.

## 1.0.5 — 2026-11-21
Default text, round three. No setting changes.
- **The trade account page in the zip was our demo store's** ("Request a B2B demo login", "We set up a buyer login on a demo company…", button "Request demo login"). If you used it for your trade page, your wholesale buyers saw a demo login request. The zip now ships a neutral trade application: "Apply for a trade account", "You will need a registered business and a tax ID.", general business types, and the section's own "Submit application" button. Installed 1.0.4 or earlier? Open the page in the theme editor and change the title, the text, the business types and the button label (or clear it), or upload this zip and use its trade account template.
- **Defaults when you add a section** (theme editor → Add section) no longer make promises for you: FAQ answers about minimum order, shipping times and payment terms now say "Replace this with…", the "Why buy from us" columns describe what the theme does (no "Net 30", no "answers within a business day"), the trade banner's facts read "Your minimum", "Your terms", "Your lead time", and the contact and trade application texts drop "within one business day".
- **Messages after a form is sent** no longer promise a reply time: "Thanks. We'll review your application and email you.", "Thanks. We got your message and will reply by email."
- **Contact page** default text: "Questions about an order, pricing or your account? Send us a message."
- **Already installed an earlier version?** Your live theme doesn't change by itself. If you copy your page templates into the new version, check the Trade account and Contact pages for any reply time you don't want to promise. The form messages above come with the new version.
- `scripts/build-release.py` also replaces the trade account page in the zip, and the check for demo copy now covers section defaults and the storefront messages, and catches "demo login" and "business day".

## 1.0.4 — 2026-11-20
Home page defaults. No setting changes, no code changes to sections.
- **A fresh install's home page was our demo store's** ("Clinical supplies for dental practices and labs", "Why practices order here", Net 30 terms, a $250 minimum, same-day shipping before 2 pm, real brand names and our demo's collections), and the Video section said "…a real B2B login on this demo store". Those are promises and names that belong to someone else's store. The zip now ships its own neutral home page: a "Wholesale ordering for your trade customers" banner, four columns about what the theme does (account prices, order by SKU, volume pricing, reorder), category and featured product blocks with no collection picked, an empty Brands section (it shows once you add a logo), and three FAQ questions whose answers say "Replace this with your own terms". The Video section is no longer on the default home page; add it from the theme editor when you have a video.
- **Footer:** the text block said "Mon–Fri, 8:00–17:00. Orders placed before 14:00 ship the same day." It now asks you to add your own hours and cut-off time.
- **Already installed 1.0.3 or earlier?** Your home page does not change by itself when you upload this zip. Open the theme editor and replace the banner, the "Why" columns, the FAQ answers, the brand names and the footer hours with your own, or remove those sections.
- `scripts/build-release.py` puts `release/index.default.json` and `release/footer-group.default.json` in the zip in place of the demo store's home page and footer, and stops the build if demo copy shows up in any template or section group.

## 1.0.3 — 2026-11-19
Security fix and one wording fix. No setting changes. If you installed 1.0.0-beta to 1.0.2, update, or delete `templates/search.bss.b2b.liquid` from your theme (Online Store → Themes → Edit code).
- **Removed `templates/search.bss.b2b.liquid`.** It isn't Tradepost code: the BSS B2B app wrote it into our demo store's theme on 2026-11-04 and it slipped into this repo (commit `e736c28`, by shopify[bot]) and every zip since 1.0.0-beta. On any store with that file, `/search?view=bss.b2b&q=<word>` returned product data as JSON, prices included, to visitors who aren't logged in. That covers wholesale-only products too. In 1.0.3 the same URL just shows the normal search page.
- Release zip: `scripts/build-release.py` skips files an app wrote into the theme (`*.bss.*`). After building it reads the zip back and stops with an error if "bss" is in any file name or file.
- Local pickup on the product page said "Usually ready in Usually ready in 1 hour". Shopify's pickup time is already a full sentence, so the theme now prints it as is. The `products.pickup.ready_in` string is gone.
- `docs/b2b-setup.md`: pickup only shows for a location that has its address filled in.

## 1.0.2 — 2026-11-18
Fixes found while closing Tradepost Pro 1.6.0. No setting changes.
- Quick order form: a line copied from Excel whose first cell is empty (a leading tab) no longer shifts its columns, so the SKU and quantity land in the right place.
- Accessibility: product card titles are `h2` on the collection and search grids, so headings go in order. The video section's fallback image has an empty `alt`. Lighthouse accessibility on home, collection and product: 100 / 100 / 99.
- The "View all" link next to a section heading stays on one line on phones.
- Release zip: `scripts/build-release.py` also leaves out the demo store's app embeds (the 1.0.0 and 1.0.1 zips carried the demo's B2B app embed; Shopify ignores an embed for an app you don't have, but it shouldn't be there).

## 1.0.1 — 2026-11-18
Wording fix. No setting changes.
- Quick order form and quick order list: adding one line now says "Added 1 line to your cart." instead of "Added 1 lines". New strings `products.quick_order.added_one` / `added_other`; the old `added` key stays for custom code that still reads it.
- Quick order form: a catalog with a single SKU says "1 SKU ready to order." (`order_form.loaded_one`).

## 1.0.0 — 2026-11-17
First stable release. No breaking changes from 1.0.0-beta; settings carry over. It gathers 1.0.0-rc.1 to rc.3 (below) plus the quality checks here.
- **Fresh install fixed.** The rc.3 zip carried the demo store's home page, which points at a video file only that store has; Shopify rejected the whole home template on any other store. Release zips are now built with `scripts/build-release.py`, which drops store-only file references. Checked on an empty development store: home, collection, product, cart, search, 404, blog, pages and the quick order page render with no Liquid errors and no sideways scroll, desktop and mobile. Minimum steps are in `docs/b2b-setup.md` → Fresh install.
- Header → Menu style now defaults to **Dropdown**. In rc.3 the default was Mega menu, which turns each top link with children into a button (no longer a link to its page): a store updating from the beta would get that change without choosing it. The theme's own header (`sections/header-group.json`), and so fresh installs and the demo store, keep Mega menu.
- **Speed:** the first two collection-list images near the top of the home page and the first four product cards on a collection page load right away instead of lazily. Collection page on mobile: LCP 5.3 s → 3.2 s.
- **Lighthouse** (home, collection, product; median of 3 runs; measured through `shopify theme dev` on the demo store, so performance is indicative, not a CDN number): performance mobile 90 / 82 / 91, desktop 99 / 94 / 100, average 92. Accessibility 95 / 98 / 99 on both, average 97. Layout shift 0.002 or less.
- **Large catalog:** quick order form with 1,259 products / 5,000 variants on the empty store: the full catalog loads in 3.7 s (13 requests of 100 products), page LCP 0.95 s, SKU search answers in about 1 ms, pasting 500 "SKU, qty" lines renders in 0.2 s (420 valid lines, 80 out of stock and left out). Adding the 420 lines to the cart took 30 s: that is Shopify's cart, called in groups of 100. `docs/make-large-catalog.py` generates the test catalog.
- **Markets:** with a second market (4 EU countries) the country selector shows in the header, mobile menu and footer. Not checked end to end: the test store's payment provider does not allow a second currency, and the local preview cannot post the country form. A second language was enabled but not attached to a market, so the language selector did not show.
- Country and language options no longer carry stray whitespace.

## 1.0.0-rc.3 — 2026-11-17
Standard Shopify features the theme was missing. No breaking changes from 1.0.0-rc.2; settings carry over.
- **Country and language selector** (`snippets/localization-form.liquid`, native localization form): in the header (desktop and mobile menu) and the footer, each with its own on/off settings. Country shows with its currency. Renders nothing when the store sells to one country in one language. Changes apply on select; a plain Update button stays for visitors without JavaScript. B2B buyers never see the country selector (their prices follow their company location; switching market could drop their catalog prices). They still get the language selector.
- **Mega menu** (Header → Menu style, default Mega menu; Dropdown keeps the old behaviour). Top links with children open a full-width panel: second-level links are columns, third-level links are listed under each. Opens on hover with a mouse, on click, and on Enter or Space; Esc closes and returns focus to the trigger; Tab moves through the panel and closes it on the way out; `aria-expanded` on each trigger. Each panel starts with an "All <menu item>" link, since the top item is now a button. Optional collection images per column (off by default).
- Mobile menu: second and third levels open as nested accordions, each with an "All <item>" link.
- **Pickup availability** on the product page (`snippets/pickup-availability.liquid`, Product section → Show pickup availability): "Pickup available at <location>, usually ready in …" under the buy buttons, and a list of every pickup location with its address. Re-rendered on variant change. Nothing shows unless a location offers local pickup. Also a Section Rendering endpoint, `sections/pickup-availability.liquid`, for quick views. Not yet tried with real pickup data: the demo store has no location with local pickup turned on.
- **Selling plans (subscriptions)**: when a product has selling plan groups, the product page shows One-time purchase / each plan group with a frequency select and sends `selling_plan` with the add to cart. The price follows the chosen plan (with per-delivery price for prepaid plans). Cart lines show the plan name. Hidden for B2B buyers (native B2B does not support subscriptions). Not yet tried with real data: the demo store has no subscription app; checked by code review and theme check only.
- Trade account application: new setting "Submit button label" (empty = "Submit application"). Demo store: "Request demo login".
- Docs: `docs/b2b-setup.md` explains why B2B buyers do not get a country selector.

## 1.0.0-rc.2 — 2026-11-17
Content sections, batch 2. No breaking changes from 1.0.0-rc.1; settings carry over.
- New section **Logo list** (`sections/logo-list.liquid`): heading, 3–6 logos per row, up to 24. Each logo: image, brand name (shown as text when there is no image), alt text, link. Logos in grey that turn to color on hover (can be turned off).
- New section **FAQ** (`sections/faq.liquid`): heading, intro text, up to 30 questions with rich-text answers. Built on `<details>`/`<summary>`: no JavaScript, opens and closes with Enter or Space. Adds `FAQPage` structured data (JSON-LD) by default. Default questions cover trade accounts, minimum order, shipping, net terms and delivery to several locations.
- New section **Contact form** (`sections/contact-form.liquid`): name, email, message, plus company, phone and account number (each can be turned off). Logged-in customers get name, email and company filled in. Email subject and layout (text beside the form, or narrow with text above to match page content) are settings. Success and error messages at the top of the form.
- New section **Newsletter** (`sections/newsletter.liquid`) and a **Newsletter** block in the footer, both using `snippets/newsletter-form.liquid`. Sign-ups become customers tagged `newsletter` with email marketing on.
- New template `page.contact` (page content + contact form).
- Footer: columns follow the number of blocks (up to 4).
- All four sections have the "Show to" setting (everyone / B2B buyers / retail visitors). Styles at the end of `assets/base.css`, one block per section.
- Demo store: home gains a brand list (names as text, no brand logos) and an FAQ at the end; Contact page uses the new template; footer has the newsletter block and a link to the Contact page.

## 1.0.0-rc.1 — 2026-11-17
Content sections, batch 1. No breaking changes from 1.0.0-beta; settings carry over.
- New section **Image banner** (`sections/image-banner.liquid`): main image plus an optional mobile image (below 750px), height small / medium / large / adapt to image, text left or centered, dark overlay 0–80%, light or dark text. Blocks: heading, text, buttons (up to 2, each with label, link and style). As the first section on the page the image loads with `fetchpriority="high"` and the heading is the page `h1`. With no image, the theme editor shows a placeholder and the live store shows the plain surface color with dark text.
- New section **Image with text** (`sections/image-with-text.liquid`): image left or right, ratio square / 4:3 / 16:9 / adapt, text aligned top / middle / bottom. Blocks: heading, text, button. Stacks on mobile with the image first.
- New section **Multicolumn** (`sections/multicolumn.liquid`): heading, 2–4 columns on desktop, up to 8 columns. Each column: image, title, text, link. Small icon or large image. On mobile: one column, or a sideways swipe row (CSS scroll-snap, no JavaScript). Default content is written for distributors (Net 30 terms, Order by SKU, Volume pricing, Dedicated rep).
- New section **Collection list** (`sections/collection-list.liquid`): heading, 2–5 columns, image ratio square / portrait / landscape, "View all" link, up to 12 collections. A collection with no image uses its first product's image. Product count can be turned off. Empty blocks show placeholders.
- All four have the "Show to" setting (everyone / B2B buyers / retail visitors), responsive images with `srcset` and fixed ratios (no layout shift), and styles at the end of `assets/base.css`, one block per section.
- Theme info: documentation and support links point to the renamed repo (`tradepost-theme`).
- Demo store home: image banner (text only, the demo has no wide photo yet), multicolumn with four B2B strengths, collection list of six categories. Retail visitors still see the trade CTA and the buyer tour video; B2B buyers skip both.

## 1.0.0-beta — 2026-11-04
WP6: public beta candidate. No breaking changes from 0.4.0; settings carry over.
- Product page: the main product image loads with `fetchpriority="high"` (faster LCP on first visit).
- Docs: new `docs/updating-and-rollback.md` (update as an unpublished theme, preview as a B2B buyer, publish; rollback = publish the previous version). `docs/b2b-setup.md` gains a section on the quick order form and quick order list. README: quick order page install step and an Updating section.
- Checked before tagging: 5 screens on desktop and mobile (390px) as a retail visitor and as a B2B buyer (Key Account, 2 locations); quick order list and quick order form with account prices, volume tiers, quantity rules and stock; cart prices match the form. CLS 0 on home, collection and product pages. An app embed (BSS B2B Wholesale Pricing, free plan) turned on: product page, cart drawer and collection keep working, no console errors.
- Demo store: product illustrations on all 79 demo products; duplicate demo SKUs fixed.

## 0.4.0 — 2026-11-03
WP4: quick order form for the whole catalog (backlog B14, B15). Free core.
- New section **Quick order form** (`sections/order-form.liquid`) and template `page.order-form`. Buyers find items by SKU or name, paste "SKU, qty" lines, or upload a CSV, then add every line to the cart with one button. Line count and subtotal at the bottom.
- Catalog loads in pages of 100 products from a Section Rendering endpoint (`sections/order-form-data.liquid`) with the buyer's own price (B2B catalog applied), volume tiers, quantity rules and stock. 310 SKUs load in about 0.25 s; a 500-line list renders and recalculates without lag (no per-keystroke re-render).
- Search: SKU first (exact, starts with, contains), then product and variant name; arrow keys + Enter pick a SKU, Enter in the quantity jumps back to search.
- Paste / CSV: comma, semicolon, tab (Excel) or space separated; header row optional (columns named sku / qty / quantity are found in any order); quoted CSV cells; SKUs with spaces; duplicate SKUs merged; no quantity means the minimum. Unknown SKUs are listed by name. "Download a CSV template".
- Every line is brought inside min / increment / max / stock, counting what is already in the cart (same rules as the quick order list). Out-of-stock lines stay in the list, greyed, and are never sent to the cart; a variant whose stock is all in the cart says so.
- Unit price shows the volume tier that will apply ("Tier 120+") counting the cart; subtotal is the buyer's account price.
- Right before adding, stock and the cart are read again for the affected catalog pages. If anything moved, lines are adjusted with the reason at the line and nothing is added until the buyer confirms. Lines are added in groups of 100; if Shopify refuses a group (422), the theme keeps what went in and splits the rest until each refused line shows Shopify's message.
- The list is kept in the browser (localStorage) so a page reload does not lose it.
- Settings: heading, text, show to B2B buyers only (default) or everyone, products from a collection (default: all the buyer can see), paste box, CSV upload, panel open by default. Price visibility follows `snippets/price.liquid`. Accepts app blocks. JS lives in `assets/order-form.js`, loaded only on this page.
- Header: new setting **Quick order page** — B2B buyers get a "Quick order" link in the top bar.
- Mobile (<750px): each line is a 3-row card (name · remove / SKU · stock / price · qty · total); the paste / CSV panel starts closed.

## 0.3.0 — 2026-11-03
WP3: quick order list with live stock (backlog B10).
- New section **Quick order list** (`sections/quick-order-list.liquid`), on the product template under the main product. One table for every variant: variant, SKU, stock, unit price, quantity, line total; one "Add to cart" for all lines, line count and subtotal at the bottom.
- Stock: column shows "N in stock" / "Only N left" (low-stock threshold) / "Out of stock" / "On backorder". Quantity is capped at stock minus what is already in the cart; a variant with no room left shows "All available stock is in your cart" instead of an input.
- Stock is checked again on the server right before adding. If it moved, the line is adjusted and the reason shows at the line; nothing is added until the buyer confirms.
- If Shopify still refuses (422), the theme works out which lines went in, retries the rest one by one and shows Shopify's message at each refused line.
- Quantity rules and volume pricing count what is already in the cart: the row minimum drops once the rule minimum is in the cart, and the unit price shows the tier that will apply ("Tier 120+").
- Settings: heading, text, show to B2B buyers only (default) or everyone, hide on single-variant products (default on), variant images. Uses the existing theme setting B2B › "Show stock levels in order lists". Price visibility follows `snippets/price.liquid` (gated visitors see the login / trade prompt, no table). Accepts app blocks.
- `depot-quantity` / `snippets/quantity-input.liquid`: new optional params `allow_zero`, `min_qty`, `max_qty`, `available` (existing uses unchanged).
- Mobile (<750px): each variant is a 3-line row (variant · price / SKU · stock / quantity · total).

## 0.2.0 — 2026-11-02
WP2: P2 fixes from the WP1 pass, design v1.1 locked.
- Cart: PO number and notes show to B2B buyers only by default (new setting Cart › "Show PO number and notes to B2B buyers only").
- Cart line shows the next volume tier ("Add 12 more for $4.10/ea") when the line has price breaks.
- Cart line shows Shopify's error at the line when a quantity change is refused (422) instead of failing silently.
- Cart count badge counts lines, not units (a B2B cart of 3 SKUs × 120 reads 3). Drawer title "Cart (3)". Badge hidden when empty.
- Predictive search: when the query matches a variant SKU, the result shows that SKU and variant and links to it.
- Product card without image: quiet image icon instead of underlined "No image" text.
- List view: "Choose options" is a text link, not a heavy button.
- Mobile collection: Filter button sits on the same row as Sort.
- Trade application form: no grey card; hairline top rule like the rest of the theme.
- Docs: `docs/b2b-setup.md` (B2B markets on non-Plus, 2 company-location metafields `depot.payment_terms` / `depot.review_orders`, settings). README and demo-companies updated.
- PDP: the volume tier that applies to the chosen quantity is highlighted (updates on quantity and variant change); the table starts at the quantity-rule minimum (12–23, not 1–23); empty gallery shows the same quiet image icon.
- Design v1.1 locked: tabular numerals for prices, tier tables, quantities and totals; SKUs in a mono stack (`--font-mono`), as set in Design Direction v1.0. Mobile list view and cart line media sized to their column.
- Removed temporary `sections/zz-debug.liquid`.

## 0.1.5 — 2026-11-02
- New setting B2B › "Hide compare-at price for B2B buyers" (`b2b_hide_compare_at`, on by default). B2B price lists make Shopify show the retail price as compare-at on every trade price.
- Kept `customers/*` templates for stores on classic customer accounts (decision 02/11).

## 0.1.4 — 2026-11-02
- WP1 B2B pass (buyer logged in on depot-demo).
- Volume pricing table and card tier hint now render: check `variant.quantity_price_breaks.size` (`quantity_price_breaks_configured?` returns nil in this context). Quantity rule line (min / multiples) shows even without tiers.
- Location switcher no longer shows "Translation missing" for the location name.
- Payment terms and submit-for-review messages read company-location metafields `depot.payment_terms` (text) and `depot.review_orders` (boolean). Liquid does not expose a location's payment terms or checkout-to-draft setting.
- Cart line under the B2B minimum (added before login) is corrected in the cart once, so the shown quantity matches the subtotal (waits for the cart controller; theme.js is deferred).

## 0.1.3 — 2026-11-02
- WP1 fixes from first run on depot-demo: PDP accordion title no longer shows "Translation missing"; search count no longer double-escapes quotes, singular/plural; product count singular/plural.
- Collection grid/list now uses an alternate template (`collection.list.json`, `?view=list`); the old query-param check never worked.
- Footer ships with default blocks (menu, trade, contact) instead of rendering empty.
- Mobile: header icons back on the first row; filters collapse behind a Filter button (section-level `{% stylesheet %}` / `{% javascript %}`).

## 0.1.2 — 2026-11-01
- Font-face declarations moved inside the `<style>` tag (synced from the store copy).

## 0.1.1 — 2026-11-01
- Repo: CLAUDE.md (rules for Claude Code), docs/DEPOT-STATE.md, docs/demo-companies.md, docs/make-demo-catalog.py + demo-catalog.csv (79 products · 314 SKU dental-supply demo). No theme code changes.

## 0.1.0 — 2026-10-30
- Foundation: layout, settings (B2B, colors, typography, layout, cart), all required templates, section groups.
- Group A: price snippet with gating, compare-at fix, unit label, lowest-tier hint; volume tiers table; quantity input with native rules + stock cap; variant picker with section re-render.
- Group C: location switcher; audience-targeted sections; trade application page; account page with terms, PO and reorder; login/register trade prompts.
- Cart: PO number, notes, net-terms / submit-for-review messaging, drawer and page.
- Original code only. No Dawn/Horizon/Skeleton files.
