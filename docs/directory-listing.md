# Claude directory submission: listing texts and assets

Texts and assets for the plugin bundle submission (`claude.ai/directory/manage` → Submit new). Items marked
**TO CONFIRM** need a business decision before the form is sent. The reviewer account is handled separately: its
credentials go only into the form's credentials field, never into this repository.

## Identity

| Field | Value |
|---|---|
| Name | DelivApp |
| Plugin bundle | `parshim/delivapp-claude-plugin`, plugin `delivapp`, version 0.9.5 or later |
| MCP server | `https://ai.delivapp.com/mcp` (HTTP, OAuth 2.1 with dynamic client registration, sign-in at `api.delivapp.com/auth`) |
| Category | Productivity (as in `marketplace.json`). Business, if the form offers it |
| Homepage | https://delivapp.com |
| Privacy policy | https://delivapp.com/il/en/privacy (also in `plugin.json` → `privacyPolicyUrl`) |
| Terms of service | https://delivapp.com/il/en/terms (also in `plugin.json` → `termsOfServiceUrl`) |
| Support | https://delivapp.com/il/en/support (also in `plugin.json` → `supportUrl`) |
| Documentation | `plugins/delivapp/README.md` on GitHub, or a page on delivapp.com. Then add `documentationUrl` |
| Icon | `plugins/delivapp/.claude-plugin/icon.png`, 512×512 PNG, solid background, no transparency |

## Tagline (one line)

> Online ordering and delivery for your restaurant, set up and run in conversation.

## Short description

> Set up and run online ordering and delivery with DelivApp: menu, delivery zones and fees, payments, promotions,
> your website and sales reports. Hebrew and English.

## Long description

> DelivApp is an online ordering and delivery platform for restaurants. With this plugin a restaurant owner sets up
> and runs their DelivApp account by talking to Claude instead of clicking through the admin.
>
> **What you can do**
> - **Get started:** sign in or create a DelivApp account, see what is still missing before you can take orders,
>   and go through it step by step.
> - **Menu:** turn a photo, PDF, spreadsheet or the old website's menu into categories, dishes, prices, extras and
>   pictures; change prices, hide and show items.
> - **Delivery:** delivery areas by city, neighbourhood, radius or a drawn area, with fees, minimum order and
>   delivery times.
> - **Website:** build the restaurant's own site with the DelivApp Site Builder: pages, header and footer, photos,
>   a contact form, the brand's colors, font and logo, and publish it.
> - **Reports:** sales, orders, best and worst dishes, busy hours, delivery times, cancellations, discounts and
>   couriers' cost, by branch, with next steps.
>
> **Safe by design.** Claude sees and changes only what your DelivApp user may, with the same roles as in the
> admin. It shows every change and asks before making it, reads the result back, and every change is recorded in
> the admin's history with the reason. Payment keys and other secrets are never shown.
>
> **Requirements.** A DelivApp account. You can create one from the sign-in page. The website tools need a plan
> that includes the Site Builder and the "AI: website" access for your user.

## Example prompts

1. "I want to start selling online. What's missing before I can take orders?"
2. "Here is my menu" + a photo or PDF → "put it online"
3. "Deliver to Herzliya for 25 ₪, minimum order 100 ₪, 45 minutes"
4. "Build me a website with a home page and an about page, in Hebrew"
5. "How was last week compared with the week before? What sold best?"
6. Hebrew: "איך היה השבוע? מה נמכר הכי טוב?"

## Pricing and plan gating

**TO CONFIRM** the wording and the plan names:

> The plugin is free. It works with a DelivApp account, and DelivApp is a paid service: a new account is activated
> by choosing a plan on the Billing page. Every plan includes the Site Builder, which DelivApp switches on for each site. See
> https://delivapp.com for plans.

## Countries and languages

- Languages: Hebrew and English. Claude answers in the language the merchant writes in.
- Countries: **TO CONFIRM**. Suggested: Israel. Currency ILS, Israeli addresses and delivery areas. Only list
  other countries if we support merchants there today.

## License statement

> Proprietary. The plugin is free to install and use for DelivApp customers with their own DelivApp account; it is
> not open source. See LICENSE in the repository.

Still open from `Hermes-AI/documentation/ClaudePlugin.md`: a lawyer's review of LICENSE, and a check that the
directory accepts a non-open-source license.

## Data and access (short form for the form's security questions)

| Question | Answer |
|---|---|
| Authentication | OAuth 2.1 authorization code with PKCE (S256 required), dynamic client registration. The user signs in with their own DelivApp user |
| Scopes | `config:read`, `config:write`, `site:read`, `site:write`, `analytics:read`. Tools a session's scopes do not cover are hidden |
| Access token lifetime | 12 hours |
| Refresh token | 2 days, single use: each refresh returns a new one and deletes the old one |
| Authorization code | 2 minutes |
| Revocation | Deleting the user or changing the password refuses earlier tokens within 30 seconds. There is no public revocation endpoint (RFC 7009) yet: on disconnect an unused refresh token expires within 2 days |
| Where the data lives | DelivApp's own servers. The MCP server is a pass-through to the DelivApp API with the user's own token |
| Audit | Every write is recorded in the account's history with the user, the time and the reason |
| Secrets | Payment keys and passwords are masked in every answer |
| Model training, deletion on disconnect, personal data in reports | **TO CONFIRM** with legal (item 2 of the review) |

## Network

The plugin talks only to `ai.delivapp.com`. Pictures that are already on a public address are copied by the
DelivApp server itself (`config_image_import`, `site_media_import`). Uploading a file from Claude's sandbox needs
`ai.delivapp.com` allowed for code execution; without it, pictures can be uploaded in the DelivApp admin.

## Screenshots

Take them in the Claude app (light theme, window about 1440×900) on the reviewer account, after it has a menu, a
delivery area and some orders. Crop to the conversation; no personal data on screen. Check the form for the
required size and count.

| # | Prompt | What must be visible |
|---|---|---|
| 1 | "What's missing before I can take orders?" | The checklist answer: what is ready and what is left |
| 2 | A menu photo + "put it online" | The summary of categories and dishes before writing, and the confirmation question |
| 3 | "Deliver to Herzliya for 25 ₪, minimum 100 ₪" | The area, fee and minimum, read back after writing |
| 4 | "Build me an about page with our story and photos" | The page outline, then the link to the draft |
| 5 | "How was last week?" | The report with numbers and next steps |
| 6 | Any of the above in Hebrew | A full Hebrew answer, right to left |

## Reviewer notes (text for the form)

> Sign in with the reviewer credentials provided in this form. The account is a test restaurant on DelivApp
> production with a menu, a delivery area, a website and past orders, so every tool returns data. Suggested path:
> prompts 1, 3, 5 and 4 from the examples above. Every write asks for confirmation first; changes can be seen in
> the account's history. Picture upload from a file needs `ai.delivapp.com` allowed for code execution; pictures
> from a public address work without it.
