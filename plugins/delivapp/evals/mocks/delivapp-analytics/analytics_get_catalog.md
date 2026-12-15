---
type: fixed
---

# DelivApp analytics catalogue

All metrics of one query must belong to one entity. A dimension works only with the entities listed for it.

## MarketplaceOrder

Metrics:
- orders.count — Orders: Total number of orders (including cancelled). (format integer)
- revenue.total — Total Revenue: Sum of net order amounts, excluding cancelled orders. (format currency)
- orders.avg_value — Average Order Value: Average net amount of non-cancelled orders. Null when there are no orders. (format currency)
- orders.cancelled — Cancelled Orders: Number of cancelled orders. (format integer)
- orders.cancel_rate — Cancellation Rate: Share of cancelled orders. Null when there are no orders. (format percent)
- orders.active_count — Successful Orders: Number of non-cancelled orders — the same counting rule as the legacy call-center sales statistics. (format integer)
- orders.items — Items Sold: Total product units across non-cancelled orders. (format integer)
- orders.payment_balance — Payment Balance: Sum of order payment balances (0 = settled, > 0 = customer owes, < 0 = refund owed), excluding cancelled orders. (format currency)
- orders.balance_owed — Due from Customers: Outstanding amount customers still owe (positive payment balances), excluding cancelled orders. (format currency)
- orders.balance_due — Owed to Customers: Refunds we still owe customers (negative payment balances), excluding cancelled orders. (format currency)
- orders.unsettled_count — Unsettled Orders: Orders whose payments are not fully settled (non-zero balance), excluding cancelled orders. (format integer)
- revenue.potential — Potential Revenue: Revenue including cancelled orders — what the period could have earned. (format currency)
- revenue.lost — Lost Revenue: Revenue lost to cancellations. (format currency)
- revenue.rate — Revenue Realisation: Realised share of potential revenue (earned / including cancelled). (format percent)
- orders.avg_items — Avg Items per Order: Average units sold per order, excluding cancelled orders. (format number)
- revenue.per_item — Revenue per Item: Average revenue per unit sold, excluding cancelled orders. (format currency)
- orders.avg_products — Avg Products per Order: Average distinct product lines per order, excluding cancelled orders. (format number)
- discounts.rate — Discount Rate: Discounts as a share of gross revenue, excluding cancelled orders. (format percent)
- discounts.granted_business — Business Discounts: Discount value the BUSINESS funded (offer source Business), excluding cancelled orders — what the depot gave away, not what the marketplace did. (format currency)
- discounts.rate_business — Business Discount Rate: Business-funded discounts as a share of gross revenue, excluding cancelled orders. (format percent)
- discounts.granted — Total Discounts: Discount value granted on non-cancelled orders (order-fact twin of discounts.total, so it can share a KPI card with discounts.rate on the same entity). (format currency)
- discounts.penetration — Discount Penetration: Share of orders that carry a discount, excluding cancelled orders. (format percent)
- discounts.depth — Discount Depth: Average discount amount on discounted orders, excluding cancelled orders. (format currency)
- orders.non_cancelled — Net Orders: Number of orders that were not cancelled, over the selected period. An order counts here regardless of its current fulfilment stage; cancelled orders are excluded no matter when the cancellation happened. Counts MarketplaceOrder records — orders placed directly at the depot as well as those coming through aggregators (e.g. Wolt). (format integer)
- orders.with_complaint — Orders with a Complaint: Orders the complaint classifier found at least one complaint in. (format integer)
- orders.complaint_rate — Complaint Rate: Share of all orders with at least one complaint (cancellations included: a cancellation is a complaint kind of its own). (format percent)
- problems.orders — Problem Orders: Orders with at least one problem signal: cancelled, refunded, reshipped, order or courier rated 1–3, or a complaint written in the review. (format integer)
- problems.order_share — Share of Problem Orders: Problem orders among all orders. (format percent)
- problems.per_1000 — Problem Orders per 1,000: Problem orders per 1,000 orders. (format number)
- problems.customers — Customers Affected: Customers with at least one problem order. (format integer)
- problems.customer_share — Share of Customers Affected: Customers with a problem order among all ordering customers. (format percent)
- problems.named_by_customer_share — Cause Named by Customer: Problem orders whose cause is in the customer's own review. If staff notes name it too, the order counts here. (format percent)
- problems.from_staff_share — Cause from Staff Notes: Problem orders whose cause comes only from refund, reshipment or cancellation notes. (format percent)
- problems.named_by_customer — Cause Named by Customer, Orders: Problem orders whose cause is in the customer's own review — the count behind the share. (format integer)
- problems.named_orders — Problem Orders with a Named Cause: Problem orders whose cause is named — by the customer or in staff notes. (format integer)
- problems.cause_not_written_share — Cause Not Written: Problem orders with no category: text that names no cause, or nothing written at all. (format percent)
- problems.signal_cancelled — Signal: Order Cancelled: Share of problem orders that were cancelled. (format percent)
- problems.signal_refunded — Signal: Refund Paid: Share of problem orders with money returned. (format percent)
- problems.signal_reshipped — Signal: Order Reshipped: Share of problem orders reshipped at least once. (format percent)
- problems.signal_low_rating — Signal: Order Rated 1–3: Share of problem orders rated 1 to 3. (format percent)
- problems.signal_low_courier — Signal: Courier Rated 1–3: Share of problem orders whose courier was rated 1 to 3. (format percent)
- problems.signal_complaint — Signal: Complaint Written, Any Rating: Share of problem orders whose review names a cause, whatever the rating. (format percent)
- problems.unclear_cancel — Cancellation, Reason Not Given: Cancelled problem orders with no reason anywhere. (format percent)
- problems.unclear_refund — Refund, Reason Not Given: Refunded problem orders with no category. (format percent)
- problems.unclear_low_rating — Low Rating, No Review: Problem orders rated 1–3 without a review that says anything. (format percent)
- problems.unclear_reshipment — Reshipment, No Note: Reshipped problem orders without a reshipment note. (format percent)
- problems.needs_response — Needs a Response: Orders where the customer reports a health problem or a foreign object in the food: the business needs to contact the customer. (format integer)
- problems.for_review — Orders Under Review: Orders whose complaint codes are preliminary and will be checked against the menu or the status history. (format integer)
- refunds.total — Refunded: All refunds on the period's orders, with or without cancellation. (format currency)
- refunds.traced_share — Refunds Traced to a Cause: Share of refunded money on orders that have a category. (format percent)
- refunds.traced — Refunded, Traced to a Cause: Refunded money on orders that have a category — the amount behind the share. (format currency)
- refunds.order_share — Share of Orders Refunded: Orders of the day that got a refund, whenever it was paid. The day is the order day; any day can still grow. (format percent)
- refunds.orders — Refunded orders: Orders with a refund. (format integer)
- refunds.median_hours — Median, h: Median time from the order to its last refund, in hours. (format number)
- refunds.under_1h — Under 1h: Refunded less than an hour after the order. (format integer)
- refunds.same_day — Same Day: Refunded on the order's calendar day. (format integer)
- refunds.next_day — Next Day: Refunded on the next calendar day. (format integer)
- refunds.within_3_days — Within 3 Working Days: Refunded within 3 of the branch's working days, by its weekly schedule. (format integer)
- refunds.within_week — Within a Week: Refunded within 7 calendar days. (format integer)
- refunds.over_week — Over a Week: Refunded later than 7 days — the most serious cases. (format integer)

Dimensions:
- order.date — Order Date (time; grains Day/Week/Month)
- order.dayPart — Day Part (filterable)
- order.hour — Hour of Day (filterable)
- order.status — Order Status (filterable)
- order.deliveryType — Delivery Type (filterable)
- order.orderSource — Order Source (filterable)
- order.provider — Order Provider (filterable)
- order.orderSourceId — Order Source Id (filterable)
- order.orderChannel — Order Channel (filterable)
- order.currency — Currency (filterable)
- order.company — Company (filterable)
- order.corporate — Corporate or Private (filterable)
- business — Business (filterable)
- territory — Territory (filterable)
- depot — Depot (filterable)
- problem.cause_source — Where the Cause Comes From (filterable)
- complaint.status — Labeling Status (filterable)
- complaint.tone — Review Tone (filterable)
- refund.channel — Refunded To (filterable)

## OrderProduct

Metrics:
- products.top — Top Products (Quantity Sold): Units sold per product, excluding cancelled orders. (format integer)
- products.revenue — Product Revenue: Net revenue of product lines, excluding cancelled orders. Pair with product.name or product.category. (format currency)
- categories.revenue — Revenue by Category: Product net revenue per category, excluding cancelled orders. (format currency)
- orders.products_distinct — Distinct Products Sold: Number of distinct products sold in the period. (format integer)
- products.items — Items Sold: Total items sold per product across non-cancelled orders. (format integer)
- products.distinct — Products Sold: Number of distinct products sold across non-cancelled orders — counts each menu item once no matter how many units or orders it appeared in. Not additive across breakdowns: a product sold in two branches counts once in the total, not twice. (format integer)

Dimensions:
- order.date — Order Date (time; grains Day/Week/Month)
- order.dayPart — Day Part (filterable)
- order.hour — Hour of Day (filterable)
- order.status — Order Status (filterable)
- order.deliveryType — Delivery Type (filterable)
- order.orderSource — Order Source (filterable)
- order.provider — Order Provider (filterable)
- order.orderSourceId — Order Source Id (filterable)
- order.orderChannel — Order Channel (filterable)
- business — Business (filterable)
- territory — Territory (filterable)
- product.id — Product (filterable)
- product.name — Product (filterable)
- product.category — Category (filterable)
- depot — Depot (filterable)

## ProductPair

Metrics:
- products.bought_together — Frequently Bought Together: Number of orders containing both products of the pair. Served from the precomputed product_pair_metrics table (refreshed by DailyMetricsRecomputeJob). (format integer)

Dimensions:
- order.date — Order Date (time; grains Day/Week/Month)
- business — Business (filterable)
- territory — Territory (filterable)
- product.pairA — Product A
- product.pairB — Product B
- depot — Depot (filterable)

## Discount

Metrics:
- discounts.total — Total Discounts: Sum of applied discount amounts, excluding cancelled orders. (format currency)

Dimensions:
- order.date — Order Date (time; grains Day/Week/Month)
- order.status — Order Status (filterable)
- order.deliveryType — Delivery Type (filterable)
- order.orderSource — Order Source (filterable)
- order.provider — Order Provider (filterable)
- order.orderSourceId — Order Source Id (filterable)
- order.orderChannel — Order Channel (filterable)
- business — Business (filterable)
- territory — Territory (filterable)
- discount.source — Discount Source (filterable)
- discount.offer — Discount (filterable)
- depot — Depot (filterable)

## LogisticsOrder

Metrics:
- logistics.orders — Orders: Total logistics orders. (format integer)
- logistics.delivered — Delivered: Orders handled: closed by the courier or the manager, as the operations report counts them. (format integer)
- logistics.cancelled — Cancelled: Orders cancelled by the customer, the POS or support. (format integer)
- logistics.in_transit — In Transit: Orders still open at read time: neither closed nor cancelled. Delivered + cancelled + open add up to the received total. (format integer)
- logistics.late — Late Deliveries: Delivered after the target time. (format integer)
- logistics.marketplace — Marketplace Orders: Orders from the ordering marketplace. (format integer)
- logistics.active — Active Orders: Orders excluding cancellations. (format integer)
- logistics.on_time — On-Time Deliveries: Completed deliveries within the promised window (not late, not early). (format integer)
- logistics.early — Early Deliveries: Deliveries completed before the promised window start. (format integer)
- logistics.on_time_rate — On-Time %: Share of completed deliveries within the promised window. (format percent)
- logistics.cancel_rate — Cancellation %: Cancelled orders as a share of all received orders. (format percent)
- logistics.active_couriers — Active Couriers: Distinct couriers with at least one completed delivery in the period. (format integer)
- logistics.active_depots — Active Depots: Distinct depots with at least one order in the period. (format integer)
- logistics.orders_per_depot — Avg Orders per Depot: Average orders per active depot over the reporting period. (format integer)
- delivery.assign_seconds — Assignment: Average time from order placed to courier assignment (delivered, non-preorder, own couriers). (format duration_seconds)
- delivery.to_pickup_seconds — Time to Pickup: Average time from courier assignment to arrival at the depot. (format duration_seconds)
- delivery.wait_depot_seconds — Waiting at Depot: Average time from arrival at the depot to picking the order up. (format duration_seconds)
- delivery.last_mile_seconds — Delivery: Average time from pickup to delivery to the customer. (format duration_seconds)
- delivery.on_courier_seconds — On Courier (assigned → delivered): Average assigned → delivered span. A separate metric from the stages: it stays computable for flows that never emit a pickup event (where the last-mile stage is empty). (format duration_seconds)
- delivery.from_depot_seconds — From Depot (arrived → delivered): Average arrived-at-depot → delivered span (waiting + last mile combined; no pickup event needed). Flows that never emit an arrival event fall back to the full assigned → delivered span. (format duration_seconds)
- logistics.in_process — In Process: Pending / cooking / ready-for-delivery. (format integer)
- logistics.on_route — On Route: Dispatched / en route. (format integer)
- logistics.external — External-Driver Orders: Delivered by an external provider. (format integer)
- logistics.preorders — Preorders: Orders scheduled for a future time (preorders). (format integer)
- delivery.avg_seconds — Avg Delivery Time: Average delivery time over delivered orders (excl. preorders and external drivers). (format duration_seconds)
- delivery.avg_seconds_clean — Avg Delivery Time (cleaned): Average delivery time over the cleaned set: completed own-courier ASAP deliveries, >= 2 minutes and <= the 99th percentile of the same filtered range. The bound is global to the request, so hour / control-center / courier splits clean consistently. (format duration_seconds)
- delivery.clean_count — Cleaned Deliveries: Deliveries inside the cleaned window (>= 2 min, <= p99) the cleaned average is computed over. (format integer)
- delivery.excluded_count — Excluded Outliers: Deliveries excluded from the cleaned average: under 2 minutes or above the 99th percentile of the same filtered range. (format integer)
- delivery.count — Measured Deliveries: Completed own-courier ASAP deliveries — the delivery-time measurement base. (format integer)
- delivery.min_seconds — Min Delivery Time: Fastest delivery (excl. preorders and external drivers). (format duration_seconds)
- delivery.max_seconds — Max Delivery Time: Slowest delivery (excl. preorders and external drivers). (format duration_seconds)
- delivery.avg_courier_payment — Avg Courier Payment / Order: Average courier payment per delivered order (delivery price for courier). (format currency)
- external.deliveries — Deliveries: Deliveries a partner service ran for us. (format integer)
- external.paid — Paid to Service: What the service invoiced. A partner bills per cycle, so each delivery carries its share of the cycle's price. (format currency)
- external.cost_per_delivery — Cost per Delivery: What one subcontracted delivery costs. (format currency)
- external.billed_to_depots — Billed to Depots: What depots were billed for those same deliveries — the revenue side of the subcontracted volume. (format currency)

Dimensions:
- territory — Territory (filterable)
- courier.payType — Pay Type (filterable)
- courier.source — Source (filterable)
- logistics.integration — Integration (filterable)
- control_center — Control Center (filterable)
- courier — Courier (filterable)
- depot — Depot (filterable)
- logistics.status — Order Status (filterable)
- logistics.deliveryType — Delivery Type (filterable)
- logistics.hour — Hour of Day (filterable)
- delivery.minute — Total
- stage.minute_assign — Assignment
- stage.minute_to_pickup — Time to pickup
- stage.minute_wait — Waiting
- stage.minute_last_mile — Delivery
- logistics.date — Date (time; grains Day/Week/Month)
- logistics.external_provider — External Service (filterable)

## CourierShift

Metrics:
- shifts.count — Shifts: Number of shifts. (format integer)
- shifts.total_seconds — Total Shift Time: Total shift duration. (format duration_seconds)
- payment.hourly — Hourly Payment: Σ hourly-mode payment (hours × rate). (format currency)
- payment.delivery — Per-Delivery Payment: Σ per-delivery income across shifts. (format currency)
- payment.tips — Tips: Σ driver tips. (format currency)
- payment.total — Total Payment: Σ courier wage cost: hourly wage (hours × rate) for hourly-paid shifts, delivery prices for per-order-paid; tips and compensations excluded. (format currency)
- payment.delivery_per_order — Payment per Delivery: Per-delivery payment ÷ deliveries — cost of one delivery. (format currency)
- payment.hourly_per_order — Hourly Payment per Delivery: Hourly-mode payment ÷ deliveries. (format currency)
- payment.total_per_order — Total per Delivery: Courier wage cost ÷ deliveries — overall cost per delivery (tips and compensations excluded). (format currency)
- score.delivery_fee_per_hour — Delivery Fee per Hour: Average delivery fees earned per shift hour by per-order-paid couriers. (format currency)

Dimensions:
- territory — Territory (filterable)
- control_center — Control Center (filterable)
- courier — Courier (filterable)
- shift.date — Date (time; grains Day/Week/Month)
- shift.type — Shift Type (filterable)
- salary.mode — Salary Mode (filterable)

## LogisticsDaily

Metrics:
- score.delivered_per_hour — Deliveries per Shift Hour: Average orders on a courier per shift hour, counted from dispatch (cancellations excluded), regardless of payment type. (format number)
- score.delivered_per_hour_hourly — Deliveries per Hour (Hourly-paid): Average orders on hourly-paid couriers per shift hour, counted from dispatch (cancellations excluded). (format number)
- score.delivered_per_hour_perorder — Deliveries per Hour (Per-order): Average orders on per-order-paid couriers per shift hour, counted from dispatch (cancellations excluded). (format number)
- score.scored_orders — Scored Orders: Orders behind the per-hour scores: the period's orders less cancelled, external-driver and backup-courier deliveries. (format integer)
- score.shift_hours — Shift Hours: Total hours of normal shifts started in the period — the denominator of the per-hour scores. (format number)
- payment.pay_per_hour_hourly — Pay / Shift Hour (Hourly-paid): Hourly wage cost (hours × rate) ÷ worked hours, hourly-paid couriers. Tips and compensations excluded. (format currency)
- payment.pay_per_hour_perorder — Pay / Shift Hour (Per-order-paid): Courier delivery prices (DeliveryPriceForCourier) ÷ worked hours, per-order-paid couriers. Tips and compensations excluded. (format currency)
- payment.cost_per_delivery_hourly — Cost per Delivery (Hourly-paid): Hourly wage cost (hours × rate) ÷ completed deliveries, hourly-paid couriers. Tips and compensations excluded. (format currency)
- payment.cost_per_delivery_perorder — Cost per Delivery (Per-order-paid): Courier delivery prices (DeliveryPriceForCourier) ÷ completed deliveries, per-order-paid couriers. Tips and compensations excluded. (format currency)
- money.billed_to_depots — Billed to Depots: What depots owe us for the deliveries — the contract fee plus any bid a depot added. Not what the consumer paid. (format currency)
- money.deliveries — Deliveries: Completed deliveries, own couriers and external services together. (format integer)
- money.own_deliveries — Own Deliveries: Completed deliveries run by our own couriers. (format integer)
- money.external_deliveries — External Deliveries: Completed deliveries subcontracted to a partner service. (format integer)
- money.in_house_share — Deliveries Run In-House: Share of deliveries our own couriers ran, of everything delivered. Measured on deliveries, not on money. (format percent)
- money.revenue_per_delivery — Revenue per Delivery: What the depot is billed per delivery, at the contract rate. Not what the consumer paid — a delivery that was free for the consumer is still billed. Tips are not in it. (format currency)
- money.payout — Own Courier Payout: Hourly wage + delivery payment + compensation. Tips sit outside it. (format currency)
- money.payout_hourly — Hourly Payment: Worked hours × the shift's hourly rate, hourly-paid shifts only. (format currency)
- money.payout_delivery — Delivery Payment: Per-delivery payment to couriers, bids included. For hourly-paid couriers these are add-ons for long or difficult deliveries, on top of the hourly rate. (format currency)
- money.payout_compensation — Compensation: Ad-hoc payments on top of regular pay — vehicle damage, goodwill after a bad delivery. Granted case by case, and counted on cancelled orders too. (format currency)
- money.cost_per_delivery — Cost per Delivery: Own courier payout ÷ own deliveries. (format currency)
- money.cost_per_shift_hour — Cost per Shift Hour: Own courier payout ÷ worked hours — also what the courier earns in that hour, so it compares with the local market rate. Tips excluded. (format currency)
- money.deliveries_per_hour — Deliveries per Hour: Own deliveries ÷ worked hours. (format number)
- money.operating_profit — Operating Profit: What depots are billed minus what own couriers and partner services cost. Dispatch, support, insurance and platform costs are not in it — contribution before overheads. (format currency)
- money.profit_per_delivery — Operating Profit per Delivery: Operating profit ÷ deliveries. (format currency)
- money.profit_margin — Operating Margin: Operating profit as a share of what depots are billed. (format percent)
- money.tips_received — Tips from Depots: Money a depot hands over for the courier on top of the delivery fee — typically to get an urgent order moved. It arrives with us, and how much of it reaches the courier is our decision. (format currency)
- money.tips_passed — Tips Passed to Couriers: The part of that money the courier received. (format currency)
- money.tips_retained — Tips Retained: The part of depot tip money we keep. It is real margin, but deliberately NOT in operating profit — that figure stays on contract revenue against courier cost. (format currency)
- money.external_cost — External Service Cost: What partner services invoiced for the deliveries we subcontracted to them. (format currency)
- money.external_cost_per_delivery — External Cost per Delivery: Partner invoices ÷ the deliveries they ran — the figure to compare against our own cost per delivery. (format currency)
- money.shifts — Shifts: Normal shifts started in the period. (format integer)
- money.active_couriers — Active Couriers: Unique couriers with at least one completed delivery — counted on deliveries, not shifts. A courier working in two centers appears in both, so centers sum to more than the total. (format integer)

Dimensions:
- territory — Territory (filterable)
- control_center — Control Center (filterable)
- courier — Courier (filterable)
- score.payType — Pay Type (filterable)
- score.date — Date (time; grains Day/Week/Month)
