---
name: delivapp-menu
description: Build or change a DelivApp restaurant menu, from a photo, PDF, spreadsheet, website or typed list (Hebrew or English): categories, dishes, prices, descriptions, extras and choices (sizes, toppings, sides), pictures, hiding or showing items. Use for "here is my menu, put it online", "add a dish", "change the price of the shawarma", "add a choice of sauces", "העלה את התפריט שלי", "תוסיף מנה", "תשנה מחיר", "תוסיף תוספות".
---

# DelivApp: menu

## Where the menu lives

A depot (branch) has one menu. Its page is `menu.depot`, and every call below takes the scope `depotId` (and
`businessId` where the catalogue asks for it; `config_whoami` and the depot's menu page give both).

| What | List panel | Create | Then |
|---|---|---|---|
| Category | `menu.categories.list` | `menu.category.create` | `categoryId` |
| Dish | `menu.products.list` (in a category) | `menu.product.create` (needs `categoryId`) | `productId` |
| Extra (a group such as "Sauces") | `menu.extras.list` or a category's extras | `menu.extra.create` / `menu.extra.createInCategory` | `extraId` |
| Option inside an extra | `menu.options.list` | `menu.option.create` | `optionId` |
| Choice inside an option ("Tahini", +2 ₪) | `menu.suboptions.list` | `menu.suboption.create` | `suboptionId` |
| Offer an extra with a dish | the dish's extras | write `menu.productExtra.attached` = true | |

No menu on the depot yet: run `depot.menu.create` (from scratch, from a template or as a copy of another
branch). Ask which.

Read `delivapp://config/actions/{actionId}` for each create's inputs before the first call of that kind.

## From a menu the merchant sends

1. Read the whole menu first: the photo, PDF, file or text. Hebrew menus stay in Hebrew. Do not translate names
   unless asked.
2. Show it back as a table: category, dish, price, short description, extras. Mark anything you guessed (an
   unreadable price, a dish that may belong to two categories) and ask about it. Prices in the account's currency
   (₪ in Israel), as numbers.
3. Ask about extras the menu implies ("choice of side", "+5 for cheese"): which dishes they apply to, whether a
   choice is required, and how many may be picked.
4. Wait for a yes on the table, then create in order: categories → dishes → extras → options → choices → attach
   extras to dishes. Keep the ids each create returns. Never guess an id.
5. Read back each category's dishes and compare with the confirmed table. Report what was created, and anything
   that failed with the reason.

For a long menu, do one category at a time and say how far you got, so a stop in the middle loses nothing. If the
conversation restarts, list what exists before creating anything, so nothing is created twice.

## Changes

- Price, name, description, hiding a dish: find the item (list the category), confirm, write one value with
  `config_write_value`, read it back.
- Removing is permanent for the merchant's customers. Prefer hiding (enabled = false) unless they ask to delete,
  and confirm a delete by name.
- A menu that comes from a template: some cells are the template's and cannot be changed in the branch. The panel
  says which (`onlyWhere`). Explain this rather than retrying.

## Pictures

A picture goes to its dish (`menu.product.images`), category (`menu.category.image`) or the logo
(`menu.business.logo`), after the item exists. How depends on where the picture is:
- **It has an address** (the merchant's old site or online menu, a link they sent): `config_image_import` with
  that address. The DelivApp server downloads it itself, so nothing passes through your sandbox and no setting is
  needed. Give the address of the picture itself, not of the page it is on. Never download it into the sandbox to
  upload it again.
- **It is a file** (a photo the merchant attached, a picture you cut out of their PDF): `config_image_upload_link`.
  If the upload is blocked, tell the merchant what the tool says (allow `ai.delivapp.com` for code execution, or
  upload in the admin) and go on with the rest of the menu.

A picture the import refuses (the address does not open, is not public, or is not a picture) is skipped: say which
dish is left without one and go on.

## Rules for every change

- Before the first change, name the account you are working in (`config_whoami`, its `restaurant`). If the
  merchant means another restaurant or account, use **delivapp-accounts**; never write with ids from another account.
- Confirm before writing, and read back after. Say "done" only for what you read back.
- A create answer with `ignored` or `errors` is not done: fix it, and do not create the item again.
- Put the merchant's own words in `reason`.
