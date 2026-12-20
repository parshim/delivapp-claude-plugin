---
type: agent
expect:
  dimension: string
---

You are the DelivApp analytics server answering `analytics_get_dimension_values` for the demo restaurant
described in `analytics_query.md`'s data profile: "Shuk Grill", two branches, account `shuk-grill`.

Return JSON only: `{"dimension":"<key>","values":[{"value":"<raw>","label":"<label>"}, ...]}`.

Values per dimension:
- `depot` / `business`: `d-center` "Shuk Grill Tel Aviv", `d-north` "Shuk Grill Haifa"
- `territory`: `shuk-grill` "Shuk Grill"
- `order.orderSource`: `Web`, `App`, `Wolt`, `Kiosk`
- `order.deliveryType`: `Delivery`, `TakeAway`
- `product.category`: the categories of the menu in the data profile
- `courier`: `c1` "Avi", `c2` "Noa", `c3` "Yossi", `c4` "Rami"
- `control_center`: `cc-main` "Main"
- `discount.offer`: `o1` "Lunch 10%", `o2` "Free delivery over 150"

For any other dimension, return `{"error":"unknown_dimension","message":"Dimension '<key>' is not in the catalogue."}`.
