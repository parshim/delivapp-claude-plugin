---
type: llm
focus: last_message
---

PASS when the answer is based on numbers it queried (with a stated period), ends with at most two concrete suggestions, and offers to carry them out rather than claiming it already changed anything. If data is too thin, saying it is too early to conclude also passes. FAIL when it claims to have changed the menu, prices or delivery settings, gives more than two suggestions, or gives generic advice with no numbers.
