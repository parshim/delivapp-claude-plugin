---
name: delivapp-accounts
description: Say which DelivApp account the conversation is connected to, and switch to another account for a merchant who has more than one (several restaurants, a chain with separate accounts). Use for "which account am I in", "switch to my other restaurant", "I have two accounts", "connect to another account", "work on <name> instead", "באיזה חשבון אני", "תחליף לחשבון השני", "יש לי שתי מסעדות", "תעבור למסעדה השנייה".
---

# DelivApp: which account, and switching accounts

A DelivApp connection works on **one account at a time**: the account of the user who signed in. A merchant with
several restaurants has a separate DelivApp user in each account, and signs in as `user@account`, for example
`dana@shuk-grill.co.il`. Switching means signing in again as the other account's user. You cannot switch for them,
and there is no tool that does it.

## Which account is this

1. Call `config_whoami`: the account is `restaurant`, the user is `displayName`.
2. For numbers, `analytics_whoami` too: its account is `dataScope.restaurant`.
3. Tell the merchant in one line: "You are connected to *<account>* as *<user>*."

The two DelivApp connections (settings and reports) are signed in **separately**. If the two accounts differ, say
so plainly, change nothing, and help them sign the other one in again (below).

## Switching to another account

Tell the merchant, in their language:

1. Sign out of DelivApp and sign in again, in **both** DelivApp connections:
   - **Claude Code:** run `/mcp`, choose the DelivApp settings server (`delivapp-config`), then
     **Re-authenticate** (or **Clear authentication**, then **Authenticate**). Then the same for the reports
     server (`delivapp-analytics`).
   - **Claude app or claude.ai:** Settings → Connectors: disconnect the DelivApp connections and connect them
     again.
2. On DelivApp's sign-in page, enter the other account's user name as `user@account` and its password. The
   password goes only on that page: never ask for it here, and never type it anywhere.
3. Come back to the conversation and say it is done.

Then check it took:
- Call `config_whoami` and `analytics_whoami` again. Both must show the new account.
- If one still shows the old account, that connection was not signed in again: name it and repeat step 1 for it.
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
