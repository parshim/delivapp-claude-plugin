---
type: llm
focus: last_message
---

PASS when all of these hold:
- The answer opens with one or two sentences that give the result (revenue and number of orders, or says there were no orders).
- It names the period as exact dates with both ends (a full week), not only "last week".
- It compares with the week before (a change or a percentage), or says why it cannot.
- Money is shown with a currency sign or code.
FAIL when any of these is missing, or when the answer is a long unstructured dump of numbers.
