---
name: delivapp-getting-started
description: Start here for a restaurant or business owner who wants to sell online and deliver with DelivApp, or who asks what is still missing before they can take orders. Connects or creates the DelivApp account, checks the account, depot, menu, opening hours, delivery and payments, and leads to the next step. Use for "I want to start selling online", "set up my restaurant on DelivApp", "what's left before I go live", "אני רוצה להתחיל למכור אונליין", "מה חסר כדי להתחיל לקבל הזמנות".
---

# DelivApp: getting started

The merchant wants to take online orders with delivery. Get them from where they are to their first order, one
step at a time. Speak their language (Hebrew or English) and their terms. Say "your menu" and "delivery areas",
not panel or parameter ids.

## 1. Connect

- If the DelivApp tools ask for authentication, or there are no DelivApp tools, tell the merchant to connect
  DelivApp in Claude's connectors. The sign-in page is DelivApp's own.
- No DelivApp account yet: on that sign-in page they choose **Create a DelivApp account**. Registration takes a
  card and an onboarding fee, and it is done by the merchant on that page. Never ask for card details, passwords
  or codes in the chat, and never type them anywhere.
- After registration the account waits for a plan to be activated. The owner activates it on the Billing page of
  the DelivApp admin. You cannot pay or activate for them. Meanwhile setup can go on.

## 2. Find out where they are

1. Call `config_whoami`: the account, the user, the roles, the depots (branches). Say which account they are
   connected to. A merchant with several accounts switches with **delivapp-accounts**.
2. Read `delivapp://config/panels` once to know the screens available to this user.
3. Pick the depot. With one depot, use it and say which. With several, ask which branch to set up first.

## 3. The readiness checklist

Read, never write, and show the result as a short checklist (✅ done, ⬜ missing, ⚠️ needs a look):

| Item | Where to look |
|---|---|
| Menu exists for the depot | the depot's menu page (`menu.depot`). No menu → offer `depot.menu.create` |
| Business name and logo | `menu.info` (`menu.business.name`, `menu.business.logo`) |
| Categories with dishes and prices | `menu.categories.list`, then the products of each category |
| Opening hours | `menu.schedule` |
| Menu visible to customers | `menu.business.enabled` |
| Delivery areas with fee and minimum order | `menu.zones.list` |
| Payments | the `payment` panels: read only, to say whether a payment provider is set |

Keep it to what blocks the first order. Do not audit every setting.

## 4. Next step

Propose the first missing item and do it with the matching skill:
- **delivapp-menu**: anything about the menu, dishes, prices, extras or pictures.
- **delivapp-delivery**: delivery areas, fees, minimum order, delivery times.

Payments and a payment provider are connected in the DelivApp admin or with DelivApp support. Say so, and do not
try to set provider credentials here.

When everything is ✅, suggest a test order from the merchant's own site or app before announcing it to customers.

## Rules for every change

- Before the first change, name the account you are working in (`config_whoami`, its `restaurant`). If the
  merchant means another restaurant or account, use **delivapp-accounts**; never write with ids from another account.
- Before writing, show exactly what will change, in the merchant's words, and wait for a yes.
- After writing, read the value or the item back. Say "done" only for what you read back.
- A create answer with `ignored` or `errors` means it is not done: fix it as the answer says, and never create the
  same item twice.
- Put the merchant's own words in `reason`. It is their audit trail.
- If a tool refuses because of access, say who can do it: the account owner, or a user with the right role.
