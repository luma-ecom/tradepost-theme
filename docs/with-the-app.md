# Tradepost theme and the Tradepost B2B app

The Tradepost B2B app (Shopify App Store) brings quick order, a quote button and a quote request page to stores that use **another theme**. If your store runs the Tradepost theme, you already have quick order, the order form, CSV upload and volume pricing in the theme, and you don't need the app for them.

## When you need the app

- Your store runs a different theme and you want B2B quick ordering without switching themes.
- You run Tradepost and want something the theme doesn't do on its own (for example, quote requests that become draft orders in your admin). Check the app listing for what it does today.

## When you don't

- You run Tradepost and want quick order by SKU, a per-product order list, CSV upload, stock in the list, account prices and volume pricing. All of that is in the theme, free.

## Running both

If you run Tradepost **and** install the app, turn this on so buyers don't see two quick order lists:

1. Theme settings → B2B & wholesale → **Using the Tradepost B2B app**: on.
   - The theme's own quick order list on product pages is hidden.
   - The header's **Quick order** link (B2B buyers only) goes to **App's quick order page** if you fill that in. Leave it empty to keep the link to the theme's own quick order page.
2. Add the app's blocks in the theme editor where you want them:

| App block | Where | In Tradepost |
|---|---|---|
| Quick order list | Product template | Add it inside **Product information** (Add block → Apps), or as its own section (Add section → Apps). |
| Request a quote button | Product template | Inside **Product information**, under the buy buttons. |
| Order form | A page template | On the page you use for quick order: Add section → Apps → Order form (full width). The theme's **Quick order form** section also accepts app blocks. |
| Quote request | A page template | On your quote page: Add section → Apps → Quote request, or inside the **Page** section. |
| Quote lock | App embeds | Theme settings → App embeds. |

Sections that take app blocks: Product information, Quick order list, Quick order form, Cart, Page, Trade application.

The theme never checks whether the app is installed. Nothing changes until you turn the setting on, and turning it off brings the theme's list back.

## Pick one quick order page

Both the theme's **Quick order form** and the app's **Order form** read the same Shopify data (your catalog prices, quantity rules, stock). Show one of them to buyers: either keep the theme page and don't add the app block, or put the app block on the page and remove the theme section from that page.
