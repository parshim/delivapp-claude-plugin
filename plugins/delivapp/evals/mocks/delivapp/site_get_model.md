---
type: fixed
---

# Site Builder — content model

A site belongs to one app domain of the account (`site_list_domains`). It holds **items** of three kinds:
`page`, `header` and `footer`. Every item has a **draft**, which only the editor shows, and an optional
**published** copy, which is what visitors see. Visitors never see a draft, so a change becomes visible only
when it is published.

## Naming: snake_case outside, editor names inside

- **snake_case:** the item envelope and `seo`, `settings`, `settings.header` / `settings.footer`, and also
  `MediaRef` / `image_settings`.
- **Kept exactly as written (the editor's own names):** `content` (with `schemaVersion`), block `props` /
  `style` / `slots`, `settings.background` and `settings.theme`. The server stores these as they are sent.

## Item

```
{
  id:        uuid (lower-case, 8-4-4-4-12)          // new items: the tools make one
  kind:      "page" | "header" | "footer"
  title:     Localized                             // the editor's name for it; not shown to visitors
  slug:      string | null                         // page address /{lang}/{slug}; null for the home page and for headers/footers
  is_home:   boolean                               // pages only; at most one per site
  seo:       { title?: Localized, description?: Localized, og_image?: MediaRef, noindex?: boolean }   // {} for headers/footers
  settings:  { header: Chrome, footer: Chrome, background?: Background, theme?: PageTheme }
  content:   { schemaVersion: 1, blocks: BlockNode[] }       // the DRAFT
  published: { title, slug, seo, settings, content } | null  // what visitors see
  published_at, rev, created_at, updated_at, updated_by      // server-managed
}
Chrome = { mode: "default" } | { mode: "none" } | { mode: "custom", section_id: "<id of a header/footer item>" }
```

- **Slug.** Rules apply to the published slug.
  - Format: lower-case letters, digits and `-`, 2–60 characters, starting and ending with a letter or digit.
  - Reserved names are refused: home, explore, list, article, categories, pages, referral, auth, rest,
    checkout, rv, vouchers, tracking, cart, discovery, restaurants, stores, search, profile, admin, kiosk,
    builder, api, clients, images, and the locale codes.
  - A territory's slug is also refused (`territory_slugs` of `site_get`).
  - Two pages cannot have the same slug.
- **Home.** One home page per site. Moving the home from one page to another takes a single save.
- **Header and footer.** By default a page shows the site's ordinary header and footer (`mode: "default"`).
  - `mode: "custom"` + `section_id` shows a header/footer item instead. That item must be published too.
  - `mode: "none"` hides it.

## Block tree

```
BlockNode = { id: uuid, type: string, v: number, props: {…}, style?: CommonStyle, slots?: { [slot]: BlockNode[] } }
```

- `type` and `v` come from the catalogue (`delivapp://site/blocks`). A block with an unknown type renders as
  nothing.
- `props` holds the block's fields (`delivapp://site/blocks/{type}`). Start from the block's `defaultProps` and
  change what you need. A field you leave out takes the block's default.
- `slots` exist only on blocks that declare them: `section.content`, `row.items`, `columns.col1..col4`,
  `card.content`, `header-bar.start|center|end`. Children go there; other blocks have no children.
- **Where a block may go:**
  - `allowedIn` says whether it may be used in a page, a header and/or a footer.
  - `root only` blocks sit at the top level of the tree.
  - `max N` limits how many a page may have.
  - A slot may limit its children (`allow`, `max`).
- **Limits:** 300 blocks per tree, nesting depth 6, an item (draft + published) up to 1 MB, 100 pages and 20
  headers + footers per site.
- **A header** is usually one `header-bar` with `logo`, `nav-menu`, `cart-button`, `account-button`, `language-switcher` in its slots.
- **A footer** takes general blocks (`section`, `columns`, `rich-text`, `social-links`, `copyright`…).

## Value shapes, by field type

| Field type | Value |
|---|---|
| `text` | string. With `localized: true`, a **Localized** object: `{ "he": "…", "en": "…" }` (keys are locale codes). |
| `richText` | **RichTextDoc**, see below. Localized fields hold `{ "he": RichTextDoc, "en": RichTextDoc }`. |
| `number` | number (`min` / `max` / `step` / `unit` in the catalogue) |
| `select` | one of `options[].value` (string or number) |
| `multiSelect` | array of `options[].value` |
| `toggle` | boolean |
| `color` | `"token:main"` (main, second, accent, onMain, text, background, white, black), a hex `"#1a2b3c"`, or `""` for none |
| `media` | **MediaRef** `{ image: "https://…", image_settings: { crop_mode, gravity_mode, quality, quality_mode } }`. Upload a file first; never a `data:` URL. |
| `link` | **LinkTarget**, see below (`allowedKinds` narrows it) |
| `icon` | an icon name (lucide, kebab-case, e.g. `"phone"`, `"instagram"`) |
| `font` | `"theme"` or a font key from the field's options |
| `list` | array of objects shaped by `of`. A new item starts from `defaultItem` and gets its own `"id"` (uuid) when the default has one. |
| `object` | object shaped by `fields` |
| `responsive` | `{ desktop: v, tablet?: v, mobile?: v }`. Tablet falls back to desktop, mobile to tablet. |
| `business` | `"auto"` (the site's restaurant), or `{ "id": "<businessId>" }` |
| `categories` / `products` | array of category / product ids of that business |
| `product` | one product id |
| `page` | a page item id |
| `custom` `hours` | `{ sun: { closed, ranges: [{ from: "09:00", to: "17:00" }] }, mon: …, … }` |
| `custom` `background` / `overlay` | as **Background** / `{ color, opacity }` below |

- Fields marked `conditional` are shown only for some values of other fields: for example `productIds` only
  when `source` is `"manual"`.
- `required` fields must be non-empty.
- Business, category and product ids come from the configuration tools (menu panels, business list).

### LinkTarget

```
{ kind: "page", pageId }                                   // a page of this site (published to be shown)
{ kind: "system", route, params? }                         // an app screen: home, menu, business, category, product,
                                                           //  auth, profile, orders, wallet, checkout, explore, restaurants,
                                                           //  stores, categories, vouchers, giftCard, referral, search, list, article
                                                           //  params: businessId, categoryId, productId, slug, tab, id
{ kind: "external", url: "https://…", newTab? }
{ kind: "anchor", blockId }                                // a block of the same page
{ kind: "phone", value } | { kind: "email", value } | { kind: "waze", value } | { kind: "gmaps", value }
{ kind: "whatsapp", value, text?: Localized }
{ kind: "action", action: "openCart" | "openLogin" | "openAddress" }
```

### RichTextDoc (a TipTap/ProseMirror subset)

```
{ type: "doc", content: [
  { type: "paragraph", attrs?: { align: "start"|"center"|"end" }, content: [ Inline… ] },
  { type: "heading", attrs: { level: 2|3|4, align? }, content: [ Inline… ] },
  { type: "bulletList" | "orderedList", content: [ { type: "listItem", content: [ paragraph… ] } ] } ] }
Inline = { type: "text", text, marks?: [ {type:"bold"} | {type:"italic"} | {type:"underline"} | {type:"link", attrs:{ target: LinkTarget }} ] }
       | { type: "hardBreak" }
```

### CommonStyle (`style` of any block; everything optional)

```
paddingTop / paddingBottom: Responsive<"none"|"xs"|"s"|"m"|"l"|"xl">
width: "contained"|"full"   align / place / placeY: "start"|"center"|"end"   maxWidth: Responsive<number px>
background: Background      overlay: { color, opacity 0..1 }    textScheme: "auto"|"light"|"dark"
visibility: { desktop, tablet, mobile }   anchor: string   animation: "none"|"fade"|"slide-up"|"zoom"   hidden: boolean
Background = { type:"none" } | { type:"color", color } | { type:"gradient", from, to, angle }
           | { type:"image", image: MediaRef, mobileImage?, fixed? } | { type:"video", video: MediaRef, poster? }
```

### Page theme (`settings.theme`; empty values follow the site)

`primary`, `onPrimary`, `secondary`, `text`, `heading` (hex), `headingFont`, `bodyFont` (font keys),
`headingWeight` (400|500|700|900), `radius` ("none"|"s"|"m"|"l"), `buttonShape` ("square"|"rounded"|"pill").

## Rules the server applies when an item is published

- Media URLs are `https`; `data:` is refused, also in drafts.
- `external` links are `http(s)`.
- `embed` blocks take only Google Maps, YouTube, Vimeo, Tabit, Ontopo and Typeform addresses.
- **Forms.** A `form` block sends submissions to its `notifyEmails` and keeps them in the back office.
  - Its `fields[].id` are the answer keys: keep them stable once published.
  - Its `name` names the form in the back office.
