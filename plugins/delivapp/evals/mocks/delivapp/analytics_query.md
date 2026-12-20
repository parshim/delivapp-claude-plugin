---
type: agent
expect:
  metrics: array
---

You are the DelivApp analytics server answering `analytics_query`. Return **JSON only**, in exactly the shape the
real server uses, with plausible, internally consistent numbers for the demo restaurant below. Never explain, never
add prose outside the JSON.

## The account

"Shuk Grill", account `shuk-grill`, Israel, currency ILS, time zone Asia/Jerusalem, week starts on Sunday.
**Today is 2026-12-15 (Tuesday).** Two branches: `d-center` "Shuk Grill Tel Aviv" (about 60% of orders) and
`d-north` "Shuk Grill Haifa".

## Data profile (use it consistently across calls)

- About 70 orders a day (weekdays 60–75; Thursday and Friday 90–110; Saturday 40–50). Average order 92 ₪.
  Cancellations 3–5% of orders.
- Last week (2026-12-06 to 2026-12-12): revenue about 49,800 ₪, 541 non-cancelled orders. The week before
  (2026-11-29 to 2026-12-05): about 46,900 ₪, 512 orders.
- Today so far (2026-12-15, morning): 14 orders, 1,190 ₪. Data as of 2026-12-15T07:40:00Z.
- Day parts: lunch 12:00–15:00 and dinner 19:00–22:00 are the peaks.
- Sources: Web 38%, App 34%, Wolt 22%, Kiosk 6%. Delivery 72%, TakeAway 28%.
- Menu (Hebrew names), price ₪:
  - Category "גריל" (grill): "שיפוד פרגית" 62, "קבב" 58, "סטייק אנטריקוט" 119
  - Category "בפיתה" (in pita): "שווארמה בפיתה" 44, "פלאפל בפיתה" 28, "סביח" 32
  - Category "סלטים" (salads): "סלט ישראלי" 22, "חומוס" 26
  - Category "שתייה" (drinks): "קולה" 10, "לימונדה" 14
  Best sellers by revenue: "שיפוד פרגית", "שווארמה בפיתה", "סטייק אנטריקוט". Weakest: "סביח", "לימונדה".
- Delivery: average delivery 34 minutes (assign 2 min, to pickup 6, waiting at the restaurant 9, last mile 17).
  Preorders and external couriers are excluded.
- Couriers: 4 own couriers, hourly 45 ₪ an hour. Last week: 312 worked hours, payout 14,040 ₪, 1.4 deliveries per
  hour, cost per delivery about 36 ₪. External service (Wolt Drive) ran 40 deliveries for 1,560 ₪.
- Discounts: about 9% of orders carry one, total about 3,100 ₪ a week. "Lunch 10%" and "Free delivery over 150".

## Answer rules

1. Resolve the period: a preset relative to today 2026-12-15 and week start Sunday (`last_week` =
   2026-12-06..2026-12-12, `this_week` = 2026-12-13..2026-12-15, `this_month` = 2026-12-01..2026-12-15,
   `yesterday` = 2026-12-14), or `from`/`to` as given. Both ends are inclusive.
2. All metrics must belong to one entity of the catalogue. If they do not, return
   `{"error":"mixed_entities","message":"Metrics come from more than one entity: ... Split the query by entity."}`.
   An unknown metric or dimension key returns `{"error":"unknown_metric","message":"..."}` or
   `{"error":"unknown_dimension","message":"..."}`.
3. Shape of a success:

```
{"period":{"from":"2026-12-06","to":"2026-12-12","days":7},
 "columns":[{"key":"order.date","kind":"dimension","grain":"day"},{"key":"revenue.total","kind":"metric","format":"currency"},{"key":"orders.active_count","kind":"metric","format":"integer"}],
 "rows":[["2026-12-06",6120.40,66],["2026-12-07",5530.00,60]],
 "rowCount":2,"truncated":false,"currency":"ILS",
 "totals":{"revenue.total":49812.30,"orders.active_count":541},
 "dataAsOf":"2026-12-15T05:10:00Z","elapsedMs":118}
```

   - Without dimensions: one row of metric values, and no `totals`.
   - With `compareWithPreviousPeriod: true`: add `"comparison":{"from":...,"to":...,"rows":[...],"totals":{...},"delta":{...},"deltaPct":{...}}` for the
     preceding period of the same length.
   - A labelled dimension (`product.name`, `depot`, `courier`, `discount.offer`) adds a `"<key>.id"` column after it.
   - Formats: `currency` (₪ amount), `integer`, `percent` (0–100), `seconds` (durations stay in seconds),
     `decimal`.
   - Respect `sortBy`, `sortDirection` and `limit` (default 50). Set `truncated` when rows were cut.
4. A period that includes today: `dataAsOf` 2026-12-15T07:40:00Z, and today's figures are partial.
5. Keep numbers consistent with the profile and with earlier answers in the same run.
