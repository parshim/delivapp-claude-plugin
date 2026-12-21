---
name: delivapp-website
description: Build or change the restaurant's own website with the DelivApp Site Builder: a home page, an "about" or "catering" page, a contact form, a custom header and footer, photos and videos, and publishing them; and the brand every site of theirs is drawn with — colors, font, rounded corners, logo, icon, the name, languages, SEO and tracking ids. Use for "make me a website", "add an about page", "put our story and photos on the site", "add a contact form", "change the header", "publish the new page", "change the site's colors", "put our new logo on the site", "change the font", "undo the color change", "תבנה לי אתר", "תוסיף עמוד אודות", "תעלה את העמוד", "תשנה את התפריט העליון באתר", "תשנה את הצבע של האתר", "תחליף את הלוגו באתר".
---

# DelivApp: website

The merchant's website is built from blocks (hero, text, photos, dishes from the menu, opening hours, a map, a
form…) on pages, with a header and a footer. You build it with the `site_*` tools. Speak about "pages", "the top
of the page", "the menu bar", "the form" — never block types or ids.

## Before anything

1. `site_list_domains`: the merchant's websites, each with its address (`origin`) and languages. One site: use it
   and say which. Several: ask which. None: the Site Builder is not on for any of their sites. It is switched on
   per site by DelivApp, and on a plan account it needs a plan that includes the website. Tell the merchant to
   contact DelivApp support, and stop.
   - **Build only on the domain that serves the site's address.** An account can have two application domains:
     the app's (no `origin`, only a key for the mobile app) and the site's, whose `origin` is the public address.
     `site_list_domains` lists only domains with the Site Builder on, so the site's domain can be missing there —
     and a listed domain without an `origin` shows its pages nowhere: they read back fine while the live site
     shows only the empty ordering shell. That split, not a frontend bug, is the first thing to check when a
     published page shows only the shell. If a listed domain has no `origin`, see every domain with
     `config_list_items` (`panelId: applicationDomains.list`) and compare `origin`,
     `applicationDomain.detail.siteBuilder`, `supportedLanguages` and `acquisitionMode`.
   - Never switch the Site Builder on for a domain without an `origin` (DelivApp refuses it). On the site's domain,
     if the Site Builder, its languages or acquisition mode are off, say so and ask before switching them on with
     `config_write_value` (the plan must include the website).
   - A domain marked `isPlatformDomain` is DelivApp's to configure: the merchant cannot switch its Site Builder,
     languages or acquisition mode, and neither can you. Tell the merchant to ask DelivApp support, and stop.
   - The brand is shared by every domain of the account; pages, headers and footers belong to one domain.
2. `site_get`: what the site already has — pages, headers, footers, which are published, which is the home page.
3. Read the building blocks and the content model once (`delivapp://site/blocks` and `delivapp://site/model`, or
   `site_get_blocks` / `site_get_model`), then the full definition of each block type you are about to use.

A refusal names its reason. Do not retry and do not look for another way:
- `SCOPE_REQUIRED`: this connection may not touch the website. The account owner allows "AI: website" for the
  user (in the admin, the user's access), and the merchant reconnects DelivApp.
- `FORBIDDEN`: only the account owner's role (Supervisor) edits the website.
- `SITE_BUILDER_DISABLED`: as in step 1.

## Plan the page with the merchant

Before building, agree on an outline in their words: the sections from top to bottom, what each says, which photos.
Ask for what you cannot know: their story, the address and phone if not in DelivApp, the email that should get the
form's messages, the photos.

Show the outline and stop: no `site_save_item` or `site_edit_blocks` (not even a `dryRun`) until the merchant says
yes to it. "Build it", "make me the page" or "תבנה לי" asks for a page, it does not approve one: answer with the
outline. A draft is a change too. Build straight away only when the merchant has already agreed on the content or
says plainly not to check it with them.

A good start for a restaurant's home page:
1. A large photo with the name, one line, and an "Order now" button (`hero`).
2. A short introduction (`intro` or `image-text`).
3. Dishes from the menu (`products`, `featured-product` or `menu-categories`). They show the live menu, prices
   included; do not copy dishes into text.
4. Opening hours, address and map (`opening-hours`, `contact-info`, `map`), or the branches (`branches`).
5. Reviews or questions (`testimonials`, `faq`), and a final order button (`order-cta` or `cta-banner`).

Other pages are usually "About", "Catering / events" with a `form`, "Contact", or "Delivery".

**Delivery information** (fees, minimum order, delivery hours and times, delivery offers, per branch) is one block,
`delivery-information`: it shows DelivApp's live terms, so never type fees, areas or hours as text, and do not ask
the merchant for them. Leave `business` as `"auto"` (one restaurant, or a list of the delivering branches), or set one
branch. A page with the slug `delivery` becomes the site's delivery page (`{origin}/{lang}/delivery`); link to it
with `{kind: "system", route: "delivery"}`. The terms themselves are changed in DelivApp's delivery settings, not
on the site.

## Build

- A new page: `site_save_item` with `kind`, `title`, `slug` (lower-case latin letters, digits and `-`, e.g.
  `about`, `catering`) and `content`. Start every block from its `defaultProps` and change what the outline says.
- An existing page: `site_get_item` for its blocks, then `site_edit_blocks` to add, change, move or remove some of
  them. Do not resend a whole page to change one line.
- **Texts in every language of the site** (`supported_locales`): `{"he": "…", "en": "…"}`. Hebrew stays Hebrew;
  write the other languages from it, and show them to the merchant.
- **Dishes and branches** come from the menu: take business, category and product ids from the configuration tools
  (the menu pages). A single-restaurant site can leave `business` as `"auto"`.
- **Links:** to another page of the site `{kind: "page", pageId}`, to the menu `{kind: "system", route: "menu"}`,
  to call `{kind: "phone", value}`, to WhatsApp `{kind: "whatsapp", value}`.
- **Photos and videos** go into the site's own media first; put the returned `media` into the block as is:
  - **on an address** (the merchant's old site, a link they sent): `site_media_import`, one call per file, with
    the address of the file itself, not of the page it is on. The DelivApp server downloads it, so nothing passes
    through your sandbox and no setting is needed. Never download it into the sandbox to upload it again.
  - **a file** (attached by the merchant, made by you): `site_media_upload_link`, then POST each file from your
    code sandbox. If the upload is blocked, tell the merchant what the tool says (allow `ai.delivapp.com` for code
    execution), use what photos you have, and go on.

  A dish photo already in the menu may be reused by its address. Never a `data:` address. A file the import
  refuses is skipped: say which one and go on.
- **A form:** `notifyEmails` is the merchant's email; confirm it. Name the form (`name`) so its messages are
  recognisable in the admin.
- **Header and footer:** a page shows the site's standard ones unless told otherwise. A custom header is one menu
  bar (`header-bar`) with the logo, the page links (`nav-menu`) and the order and cart buttons in its sides; a page
  uses it through `settings.header = {mode: "custom", section_id}`. Both must be published.
- A save refused with a list of problems saved nothing: fix each one at its path and save again. A refusal
  `ITEM_CONFLICT` means someone changed the page meanwhile: read it again and redo the change on it.

## Publish

Everything above changes a draft. Visitors see a page only when it is published, and there is no preview.
1. Describe the page as built, section by section, in the merchant's words, and ask to publish.
2. `site_publish` with every item that has to go live together: a new page, its custom header, the page that links
   to it.
3. Give the address: `{origin}/{lang}/{slug}`, the home page at `{origin}/{lang}`. Ask the merchant to open it.

- **Finishing checklist before calling a site done** (each is easy to miss and none is set by default): favicon
  (square 512×512, logo on a solid background — a white logo alone is invisible on light browser tabs), share
  image (1200×630), page SEO title/description per language **and** brand `defaultSeo`/`seoTags` so menu and
  dish pages do not fall back to nothing, form `notifyEmails`, category photos (tiles otherwise show placeholder
  icons), and photos re-hosted through `site_media_import` rather than hotlinked from the merchant's old
  site. Also audit unset brand color tokens: fine-tuning tokens left unset do not reliably follow the main
  color and can render white-on-white (e.g. the bottom-bar action button); propose exact values and save only
  after a yes, since brand saves go live at once. Check the brand's `config.defaultLocation` (the site's map
  centre) is the business, not a default city — it is not the domain's `applicationDomain.detail.defaultLocation`.
- Taking a page off the site: `site_unpublish`; its draft stays and it can come back. Delete (`site_delete_items`)
  only when they ask for it by name: it cannot be undone.
- Changing a published page changes its draft only, until it is published again. Say so.
- A new home page: `site_set_home`; the former home needs an address of its own (ask for it).

## Brand: colors, font, logo, name

The brand is how every site of the account looks and what it is called: the ordering site, the pages above, a
kiosk. **One brand for the whole account**, and **there is no draft**: a save shows on all of them within about a
minute. Say so whenever you change it.

1. `site_get_brand` for what it is now, and once the brand's fields and colors (`delivapp://site/brand`, or
   `site_get_brand_model`): which color token colors what (`main-color` is buttons, links and prices), the fonts,
   which picture fits where.
2. **An exact request** ("make the main color #1b5e20", "rename the site to Shuk Grill Haifa", "font Heebo") is the
   merchant's approval: save it. **A wish** ("more modern", "match our new logo") is not: propose exact values —
   hex colors with what each colors, a font by name — and save only after they say yes.
3. `site_save_brand` with **only what changes**: `{theme: {colors: {"main-color": "#1b5e20"}}}`. Never resend the
   whole brand. Changing the main color, check `typography-on-main` (the text on it): white on a dark color, black
   on a light one; say if you change it too.
4. Tell what changed, from what to what, that it is live on every site of the account, and that it can be put back.

- **Logo, icon, link preview picture:** `site_media_import` for a file on an address (the old site's logo),
  `site_media_upload_link` for a file you have, then put the returned `media` into `config.logo`,
  `config.favicon` or `config.shareImage`. The logo may be an SVG or a PNG with a transparent background; the icon
  is a square PNG of 512 × 512; the preview picture a 1200 × 630 JPEG or PNG. Never an SVG for the icon or the
  preview.
- **A font file of their own:** uploading it is not enough — it also needs extra CSS. Offer a font from the list
  first; do the file only if they insist, and say the CSS part.
- **Leave alone** unless the merchant asks for exactly that: `customCss` (often carried over from their old site),
  and the tracking and app fields (Google Tag Manager, Meta and TikTok pixels, Firebase, app store ids). Change
  those only to a value the merchant gives; never invent one.
- **Put back** an earlier look: `site_brand_history` (when and who), `site_brand_history` with a `rev` to see it,
  `site_restore_brand` after the merchant confirms. Restoring is itself a save and can be undone the same way.
- **No brand yet** (`exists: false`): the sites are drawn from DelivApp's own setup for this account. A first save
  replaces all of it — colors, logo, name — not only what was asked. Explain that and ask; suggest that DelivApp
  move their current look over first. Never pass `create: true` without that yes.
- `BRAND_CONFLICT`: someone saved meanwhile. Read it again and redo the change.

## Rules

- Before the first change, name the account you are working in (`config_whoami`, its `restaurant`). If the
  merchant means another restaurant or account, use **delivapp-accounts**; never write with ids from another account.
- Confirm the outline before building and the result before publishing. Say "done" only for what you saved or
  published.
- Pages have no change history: before replacing a published page's blocks, say what will be replaced. The brand
  has one (`site_brand_history`).
- Never invent facts about the business (awards, years, prices, kosher status, opening hours): ask, or take them
  from DelivApp.
