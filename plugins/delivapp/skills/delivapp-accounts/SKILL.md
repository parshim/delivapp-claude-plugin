---
name: delivapp-accounts
description: Say which DelivApp account the conversation is connected to, and switch to another account for a merchant who has more than one (several restaurants, a chain with separate accounts). Use for "which account am I in", "switch to my other restaurant", "I have two accounts", "connect to another account", "work on the other restaurant instead", "באיזה חשבון אני", "תחליף לחשבון השני", "יש לי שתי מסעדות", "תעבור למסעדה השנייה".
---

# DelivApp: which account, and switching accounts

A DelivApp connection works on **one account at a time**: the account of the user who signed in. A merchant with
several restaurants has a separate DelivApp user in each account, and signs in as `user@account`, for example
`dana@shuk-grill.co.il`. Switching means signing in again as the other account's user. You cannot switch for them,
and there is no tool that does it.

## Which account is this

1. Call `config_whoami`: the account is `restaurant`, the user is `displayName`.
2. Tell the merchant in one line: "You are connected to *<account>* as *<user>*."

Settings, the website and reports share one DelivApp connection and one sign-in, so they are always the same
account. If `config_whoami` is refused (the user has no access to settings), `analytics_whoami` names the account
too: `dataScope.restaurant`.

## Switching to another account

Tell the merchant, in their language:

1. Sign out of DelivApp and sign in again:
   - **Claude Code:** run `/mcp`, choose the DelivApp server (`delivapp`), then **Re-authenticate** (or
     **Clear authentication**, then **Authenticate**).
   - **Claude app or claude.ai:** Settings → Connectors: disconnect DelivApp and connect it again.
2. On DelivApp's sign-in page, enter the other account's user name as `user@account` and its password. The
   password goes only on that page: never ask for it here, and never type it anywhere.
3. Come back to the conversation and say it is done.

Then check it took:
- Call `config_whoami` again. It must show the new account; if it still shows the old one, the sign-in did not
  happen: repeat step 1.
- Say which account you are now working in before doing anything else.

## After a switch

- Nothing read before the switch is valid any more: branch (depot) ids, menu and business ids, zones, numbers.
  Read them again in the new account. Never write with an id taken from the other account.
- The same person may have different roles in each account. A tool that worked in one account may refuse in the
  other; say who can grant access in this account (its owner).
- To compare two accounts, read one, switch, read the other, and say clearly which numbers belong to which.

## Another restaurant mentioned

If the merchant asks about a restaurant, brand or branch that is not in this account (no such depot, no such
business), do not guess and do not pick the closest name. Ask whether it is another DelivApp account, and offer to
switch as above.
