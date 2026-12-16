---
name: delivapp-reports
description: Answer a DelivApp restaurant owner's questions about their business numbers (sales, orders, best and worst dishes, busy hours, delivery times, cancellations, discounts, couriers' hours and cost, by branch or territory) and turn them into a clear report with next steps. Use for "how was last week", "what sells best", "why are sales down", "how long do deliveries take", "how much do couriers cost us", "איך היה השבוע", "מה נמכר הכי טוב", "כמה זמן לוקחים המשלוחים", "כמה עולים לנו השליחים".
---

# DelivApp: business reports

The DelivApp analytics tools are read-only and limited to the merchant's own data. The server's instructions
explain the mechanics: `analytics_whoami` first, the catalogue, one entity per query, the account's local days.
This skill is about asking the right question and answering it usefully.

## Before the first query

1. `analytics_whoami`: today's date, time zone and week start for this account. Its account is
   `dataScope.restaurant`: say which account the numbers are for. Numbers of another account need
   **delivapp-accounts** first.
2. Read the catalogue once. The keys below are a starting point. If one is not in this account's catalogue, use the
   closest one that is, and never invent a key.
3. Turn vague periods into exact ones: "last week" means the account's last full week, and "this month" means
   month to date. Always state the period back with both ends.

## Recipes

| The merchant asks | Query (entity: metrics × dimensions) |
|---|---|
| How was the week / day / month | MarketplaceOrder: `revenue.total`, `orders.active_count`, `orders.avg_value`, `orders.cancel_rate`, with `compareWithPreviousPeriod: true` |
| Sales by day | the same metrics × `order.date`, `timeGrain: day` |
| What sells best / worst | OrderProduct: `products.revenue`, `products.items` × `product.name` (or `product.category`), sorted, top 10 / bottom 10 |
| What is ordered together | ProductPair: `products.bought_together` × `product.pairA`, `product.pairB` |
| Busy hours and days | MarketplaceOrder: `orders.active_count` × `order.hour`, or × `order.dayPart` |
| Where orders come from | MarketplaceOrder: `orders.active_count`, `revenue.total` × `order.orderSource` (or `order.orderChannel`) |
| Delivery or pickup | the same × `order.deliveryType` |
| How long deliveries take | LogisticsOrder: `delivery.avg_seconds`, `delivery.count`, `logistics.cancel_rate`; stages `delivery.assign_seconds`, `delivery.to_pickup_seconds`, `delivery.wait_depot_seconds`, `delivery.last_mile_seconds` |
| Cancellations | MarketplaceOrder: `orders.cancelled`, `orders.cancel_rate`, `revenue.lost` |
| Do discounts work | MarketplaceOrder: `discounts.granted`, `discounts.rate`, `discounts.penetration`, `discounts.depth` × `discount.offer` |
| Couriers: hours and cost | LogisticsDaily: `score.shift_hours`, `money.payout_hourly`, `money.cost_per_delivery`, `money.cost_per_shift_hour`, `money.deliveries_per_hour`; outsourced: `money.external_cost`, `money.external_cost_per_delivery` |
| Per branch / territory | add `depot` or `territory` to any of the above (`control_center` for logistics) |

Before writing a new query from scratch, check whether a ready dashboard covers the question
(`delivapp://analytics/dashboards`). Its widgets are tested queries.

## How to answer

- Start with one or two sentences: the answer itself, for example "Last week: 412 orders, 38,250 ₪, up 6% on
  the week before."
- Then a small table, at most 5–10 rows. Money in the account's currency (₪), with thousands separators. Times in
  minutes, not seconds. Percentages rounded.
- Name the period in full ("1–7 December, both days included") and, for today or yesterday, how fresh the data is
  (`dataAsOf`).
- In the merchant's language: Hebrew or English. Plain business words, never metric keys.
- For anything with trends or several series, offer a chart.

## Be honest about the data

- **Today is not final.** Sales update within minutes, and delivery figures every few minutes during the day. The
  night's recalculation (06:00) closes yesterday. Say this when the question is about today, or about yesterday
  before 07:00.
- **Little data, no conclusions.** A new restaurant with a handful of orders gets the numbers, not trends: "too
  early to tell, let's look again in two weeks."
- **Not the same as another report.** Cancelled orders are excluded from revenue. Courier cost excludes tips and
  compensations. Delivery times exclude preorders and external couriers. When the merchant compares with another
  report, check these first.
- **Empty or null** means no data for that slice, not zero sales. Say so.

## From numbers to action

End with at most two concrete suggestions, and offer to do them:
- a dish that barely sells, or sells at a loss → hide it, change the price, or add a picture (**delivapp-menu**);
- an area with slow or costly deliveries, or few orders → adjust its fee, minimum order or delivery time
  (**delivapp-delivery**);
- quiet hours or days → a promotion for those hours;
- many cancellations → look at their reasons and times together.

Suggest. Do not change anything from a report without the merchant's yes.
