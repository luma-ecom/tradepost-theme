# B2B setup for Tradepost

Tradepost reads Shopify's native B2B data. Nothing here needs an app.

## 1. Pricing: markets on non-Plus, catalogs on Plus

- **Basic, Grow, Advanced**: B2B pricing runs through **B2B markets**. Create a market per price tier (Markets → Add market → B2B), set its condition to the company locations in that tier, and give the market a catalog with a price list. Shopify allows **3 active B2B catalogs** on these plans. You cannot assign a catalog straight to a company location.
- **Plus**: assign catalogs directly to company locations, no limit of 3.

The theme does not care which route you use. Volume pricing (quantity price breaks) and quantity rules set on the price list show up on product pages, cards and in the cart.

**Markets and the country selector.** A B2B buyer's prices come from their company location (the B2B market or catalog it belongs to), not from the country picked on the storefront. Switching country on the storefront could move a buyer into a retail market and drop their account prices, so Tradepost never shows the country selector to logged-in B2B buyers. They still get the language selector. Retail visitors see the country selector when the store sells to more than one country (Header and Footer → Show country/region selector). To serve buyers in another country, add that country to the company location's address and market, not to the storefront selector.

Need more than 3 price lists on a non-Plus plan, or price lists pushed from your ERP? That is service work, not theme work: https://luma-e.com

## 2. Payment terms and order review: two metafields

Liquid cannot read a company location's payment terms or its "submit orders for review" setting. Tradepost uses two **company location metafields** so the cart and product page can tell the buyer what happens next.

| Namespace and key | Type | Example | What the buyer sees |
|---|---|---|---|
| `depot.payment_terms` | Single line text | `Net 30` | Cart: "Payment terms on this account: Net 30." |
| `depot.review_orders` | True or false | `true` | Product page and cart explain the order goes for review; the checkout button reads "Submit order for review". |

Set up once: Settings → Custom data → Company locations → Add definition (both keys above, namespace `depot`). Then open each company location and fill them in. Keep them in line with the real terms on the location (Customers → Companies → location → Payment terms / Checkout).

If your terms live in an ERP, LUMA-E can sync these two fields for you.

## 3. Theme settings

Theme settings → B2B & wholesale:

- **Who can see prices**: everyone / logged-in customers / approved B2B accounts.
- **Hide add to cart when prices are hidden**: on by default.
- **Hide compare-at price for B2B buyers**: on by default. A percentage price list makes Shopify show the retail price as compare-at on every trade price; most merchants do not want that.
- **Trade application page**: a page using template `page.trade-account`.

Theme settings → Cart:

- **PO number** and **Order notes** fields, and **Show PO number and notes to B2B buyers only** (on by default).
- **Minimum order amount** (empty = off) and **Show to** (B2B buyers / everyone): the cart and the cart drawer show "Add $X more to reach the $Y minimum." with a thin progress bar, then "Your order meets the $Y minimum." once the subtotal gets there. Enter the amount in your store currency. A buyer shopping in another Markets currency sees it converted at Shopify's rate (`Shopify.currency.rate`), so it can differ by a few cents from a minimum you set per market. **It is a hint, not a block:** buyers can still check out below it. To stop checkout below a minimum you need a Shopify Function (cart and checkout validation), which is a custom app; LUMA-E builds those as a service. The older **Minimum order message** (plain text) still works and shows above it. Quantity rule minimums per product are Shopify's and are not affected.

Theme settings → Layout → **Show breadcrumbs** (on by default): Home / collection / product on product pages (the collection in the URL, otherwise the product's first collection), Home / Search on the search page, plus collection, page and blog pages. Each trail also goes out as `BreadcrumbList` structured data. The collection page keeps its own switch in the section.

Product section → **Show pickup availability**: shows only for locations with local pickup turned on (Settings → Shipping and delivery → Local pickup). The location also needs its address filled in. Without one, Shopify doesn't offer pickup there and the theme shows nothing.

## 4. Customer accounts

B2B needs the new customer accounts. On those stores Shopify hosts the account pages, so Tradepost's `customers/*` templates are not used; the company name, location switcher, payment terms and PO field live in the header, product page and cart instead. The templates stay in the theme for stores on classic accounts.

## 5. Quick order form and quick order list

- **Quick order form (whole catalog):** create a page (Online Store → Pages → Add page, e.g. "Quick order") and pick the template `page.order-form`. Then in the theme editor open the Header section → **Quick order page**: pick that page. B2B buyers get a "Quick order" link in the top bar. Buyers can search by SKU, paste "SKU, qty" lines from a spreadsheet or upload a CSV (columns `sku`, `quantity`).
- **Quick order list (per product):** already on the product template under the main product. It shows to B2B buyers on products with more than one variant (both are section settings).
- Both use the theme setting B2B & wholesale → **Show stock levels in order lists**.
- **Order again** (quick order form section, on by default, last 5 orders): a logged-in customer with past orders sees a small table above the search box: order number, date, PO number (a column that shows when an order has one from the cart's PO field; Shopify doesn't give themes the PO typed at checkout), number of lines, total, and a **Load** button. Load puts that order's lines into the form so the buyer can change quantities and add everything to the cart. Prices, quantity rules and stock are today's, from the buyer's current catalog, not the old order's ("Today's prices apply."). Lines that are no longer sold to this buyer are named under the table and left out. It works with the new customer accounts (Shopify hosts the account pages there, so this is where buyers reorder); on classic accounts the order page also has a Reorder button.

## 6. Collection page: grid or list

The collection section has **Default view** (grid or list). Buyers switch with the two buttons next to the sort menu; the theme remembers their last choice in the browser and opens the next collection the same way. The list view shows one product per row: image, name, SKU (or "3 variants"), price with volume pricing, stock, and the quantity box with Add to cart for single-variant products. The views are the templates `collection.json` (default), `collection.grid.json` (`?view=grid`) and `collection.list.json` (`?view=list`); keep all three if you copy templates between versions.

## Fresh install: the minimum steps

Checked on an empty development store (no demo data, no B2B set up) with the release zip.

1. Upload the zip and publish. Home, collection, product, cart, search, 404, blog and pages render with no setup. The home page shows the theme's default sections; the buyer tour video block is empty until you pick your own video.
2. Create the page **Quick order** with the template `page.order-form` and keep the handle `quick-order` (the header already links to `/pages/quick-order`). The form is set to "B2B buyers" by default: retail visitors see a login prompt. Change "Show to" in the section if you want it open to everyone.
3. Create the page **Trade account** with the template `page.trade-account` (handle `trade-account`), so the footer and trade prompts have somewhere to go. Then check Theme settings → B2B & wholesale → Trade application page.
4. Optional: a page with the template `page.contact` for the contact form.
5. Assign your main menu in the Header section. Menu style is Mega menu in a fresh install; switch to Dropdown there if you prefer.
6. Set up B2B in Shopify admin (sections 1 and 2 above). Without it the theme works as a normal retail theme.

Country selector: it appears once the store sells to more than one country (Settings → Markets). A second currency needs a payment provider that supports it, such as Shopify Payments.
