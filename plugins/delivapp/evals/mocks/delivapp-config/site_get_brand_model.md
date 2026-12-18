---
type: fixed
---

# The brand of a DelivApp website: theme + config

The colors, font and settings every website of the account is drawn with: the ordering site, its Site Builder pages,
a kiosk host. **One brand per account**: a save on any domain changes all of them. Visitors see a save within about
a minute (Hermes drops its cache at once; the site keeps its own for 60 s).

The brand is two JSON documents, saved together and whole: `theme` (the look) and `config` (the settings). Both are
the site's own, camelCase, stored as sent: a field Hermes does not check is kept as it is. **Everything in both is
public** (the site sends the config to the browser): never put a password, an API secret or a personal detail in it.

Tools: `site_get_brand` (read), `site_save_brand` (change: send only what changes), `site_brand_history` (past saves,
one in full with `rev`), `site_restore_brand` (save an old revision over the current one). Each save is kept in the
history with who made it; nothing is lost by a save.

## An account without a brand

When `site_get_brand` says the account has no brand, the site is drawn from DelivApp's own files for it (the colors,
logo and settings it was launched with). The first save **replaces all of that** with what is saved: colors not
set take the site's defaults (blue), settings not set take the defaults below, the logo is gone until one is
uploaded. So `site_save_brand` refuses a first save unless it is asked with `create: true`, and then `config` must
carry at least `appName`, `allowedLocales` and `defaultLocale`. Tell the user what happens and ask before creating
one; the usual answer for such an account is to have DelivApp move its current brand over first.

## theme

| Field | Value |
|---|---|
| `schemaVersion` | `1` (the tools set it) |
| `colors` | an object, color token → CSS color, ≤ 100 entries. The tokens are listed below; the site ignores any other. A token not set takes its default. |
| `font` | a font id from the list below. Empty = Montserrat. |
| `radius` | corner radius of buttons, cards and inputs, in px, 0–40. Empty = 5. |
| `customCss` | extra CSS of this brand only, ≤ 200 000 characters, without `</`. Rules start with `html[data-client]`. Often carried over from the brand's former stylesheet: **change it only when the user asks for exactly that**, and never drop it. |

**A color** is a hex color (`#e30613`, `#e3061380` with alpha) — prefer these — or `rgb()`/`rgba()`/`hsl()`/`hsla()`,
a lower-case color name, or `var(--token)` to follow another token. Anything else is refused with `COLOR_INVALID`.
Keep text readable: `typography-on-main` is the text on `main-color` buttons — white on a dark brand color, black
on a light one.

## config

| Field | Value |
|---|---|
| `schemaVersion` | `1` (the tools set it) |
| `appName` | **required**, ≤ 100 characters: the brand's name in titles and the app banner |
| `allowedLocales` | **required**, languages of the site, a non-empty list of `he en ru uk ar sl es`, no repeats |
| `defaultLocale` | **required**, one of `allowedLocales` |
| `defaultCountryCode` | two lower-case letters, the phone sign-in's country (`il`) |
| `defaultLocation` | `{ lat, lng }`: where the map opens |
| `excludedCountryCodes` | countries left out of the phone sign-in, upper-case codes |
| `defaultSeo` | per language `{ title, description, metaDescription? }`: search results of pages without their own |
| `seoTags` | per language, a list of keywords |
| `logo` | a MediaRef `{ image, image_settings }` of an uploaded file, or `null`. SVG or PNG with a transparent background. |
| `favicon` | a MediaRef, or `null`: square, **PNG 512 × 512** (tab and home-screen icon; its sizes are cut from it — never an SVG) |
| `shareImage` | a MediaRef, or `null`: **1200 × 630** JPEG or PNG, the picture of a shared link (never an SVG) |
| `fonts` | addresses of uploaded font files, preloaded with the page (see "A font of their own") |
| `googleTagKey`, `enableGoogleTag` | Google Tag Manager container (`GTM-…`) and its switch |
| `facebookPixelId`, `enabledFacebookAnalytics` | Meta pixel and its switch |
| `tiktokPixel` | TikTok pixel id |
| `enableFirebaseAnalytics`, `firebaseConfig` | Firebase analytics and the Firebase web config (`{ apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId }` — public by Firebase's design) |
| `googleAdsPurchaseConversion` | `{ sendTo: "AW-…/…", currency: "ILS" }` |
| `googleSiteVerification` | Search Console verification code |
| `gtmEvents` | custom names of Tag Manager events, e.g. `{ "purchase": "g_order_confirmation" }` |
| `helpCrunch` | support chat `{ organization, appId }`, or `null` |
| `idPlayStore`, `idGooglePlay`, `hideAppLinks` | the brand's apps in the App Store (`id155…`) and Google Play (`com.brand.app`); `hideAppLinks` hides the store links |
| `hideHeaderSearch`, `required18yo`, `shortRestaurantPreview`, `hideRestaurantTabPreview`, `hideWalletPayments`, `enableTerritory` | switches of the ordering site (true/false) |
| `imageScale`, `imageDpr` | sharpness of menu photos (1 and 0 unless asked) |

Change the analytics, Firebase, chat and app fields only when the user gives the exact value: a wrong id breaks
their tracking silently. Never invent one.

**Media.** Upload the file with `site_media_upload_link` and put the returned `media` as is into `logo`, `favicon` or
`shareImage`. A MediaRef's `image` is an `https:` address; `data:` is refused. An SVG and a font are kept exactly as
uploaded: no size or format change ever applies to them.

**A font of their own.** `theme.font` takes only the fonts listed below. For the brand's own font file: upload it
(WOFF2 is best), add its address to `config.fonts`, and — only if the user agrees to extra CSS — declare it in
`theme.customCss`: `@font-face { font-family: "Brand"; src: url("<address>") format("woff2"); font-display: swap; }`
and `html[data-client] body { font-family: "Brand", sans-serif; }`.

## What Hermes refuses

A save is all or nothing; a refusal names the field (`/theme/colors/main-color`, `/config/defaultLocale`):
`VALIDATION_FAILED` with `INVALID`, `REQUIRED`, `COLOR_INVALID`, `CSS_INVALID`, `MEDIA_URL_INVALID` per field;
`TOO_LARGE` over 256 KB in all; `BRAND_CONFLICT` when someone saved meanwhile (read it again and redo the change).

## Color tokens (34, copy of Loop-Web-Next b6372352)

`token` — label: what it colors (default when not set). Tokens marked "from X" are made from X when not set.

### Main colors — Buttons, links, selected items and the page
- `main-color` — Brand color: Buttons, links, prices, selected items (#007aff)
- `typography-on-main` — Text on the brand color
- `second-main-color` — Light brand color: Backgrounds of selected and highlighted items (#cee6ff)
- `accent-color` — Accent: Builder pages and highlights
- `second-accent-color` — Second accent
- `page-background` — Page background
- `first_section_bg` — First section background (#00000000)

### Wallet and gifts
- `wallet-color` — Wallet (#007aff)
- `wallet-notification` — Wallet badge (#ffb000)
- `giftcard-color` — Gift card (#4ca2ff)
- `received-gift-color` — Received gift (#8ecf1d)
- `received-gift-border` — Received gift border (from `received-gift-color`, alpha 33)
- `received-gift-transparent` — Received gift background (from `received-gift-color`, alpha 0d)

### Dish labels
- `product-tag` — Product tag (#ffb000)
- `vegan` — Vegan (#a0b43c)
- `vegetarian` — Vegetarian (#4ab43c)
- `no-gluten` — Gluten free (#b4803c)
- `spicy` — Spicy (#e93838)
- `extra-spicy` — Extra spicy (#a91616)
- `kosher` — Kosher (#0e1328)

### Messages
- `warning` — Warning (#fe7171)
- `widget-order` — Order status widget (#5cb731)

### Fine-tuning — Empty fields follow the brand color
- `selected-option-color` — Selected option
- `restaurant-categories-color` — Menu categories
- `tabs-accent-background` — Selected tab
- `dashboard-delivery-button-color` — Delivery button
- `rest-score` — Rating
- `new-rest` — "New" badge
- `input-background` — Input background
- `footer-accent-background` — Footer background
- `footer-accent-color` — Footer accent
- `selected-menu-footer-color` — Bottom menu, selected
- `action-button-footer-color` — Bottom bar button
- `action-button-footer-text` — Bottom bar button text

## Fonts (`theme.font`)

`montserrat` (Montserrat), `heebo` (Heebo), `assistant` (Assistant), `rubik` (Rubik), `open-sans` (Open Sans), `roboto` (Roboto), `inter` (Inter), `varela-round` (Varela Round), `noto-sans-arabic` (Noto Sans Arabic). Empty = Montserrat.

## Defaults of a new brand

`config` {"schemaVersion":1,"appName":"Delivapp","allowedLocales":["he","en"],"defaultLocale":"he","defaultCountryCode":"il","defaultLocation":{"lat":32.0853,"lng":34.7818},"excludedCountryCodes":["IR","SY","KP","LB","PK","YE","SD","AF","PS","IQ","SS","RU","QA","KW"],"firebaseConfig":null,"helpCrunch":null,"seoTags":{},"defaultSeo":{},"hideAppLinks":true,"imageScale":1,"imageDpr":0}
