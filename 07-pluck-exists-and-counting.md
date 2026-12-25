# 07 — `pluck`, `exists?`, and Counting Strategies (Drills 13–14)

Focus: Avoiding unnecessary ActiveRecord object creation and RAM spikes when fetching raw values, checking existence, or counting large associations.

---

## Drill 13: `select` vs. `pluck` vs. `ids` & Subquery `.from`

### The Problem
Given `Order (id, user_id, total_cents, status, created_at)`:
1. Fetch a **plain Ruby Array of all unique `user_id`s** from `'paid'` orders without instantiating `Order` objects in RAM.
2. Explain the difference between `Order.select(:id)`, `Order.pluck(:id)`, and `Order.ids`.
3. Explain why `.where("total_cents_with_tax > 1000")` fails on an alias created in `.select("*, total_cents * 1.1 AS total_cents_with_tax")`, and how to fix it.

### Production-Ready Code
```ruby
# 1. Plain Ruby Array of unique user_ids (0 Order objects created)
Order.where(status: "paid").distinct.pluck(:user_id)
# SQL: SELECT DISTINCT "orders"."user_id" FROM "orders" WHERE "orders"."status" = 'paid'

# 2. Filtering on a computed SELECT alias — Option A (repeat expression in WHERE)
Order.where("total_cents * 1.1 > ?", 1000)

# 2. Filtering on a computed SELECT alias — Option B (wrap in subquery with .from)
subquery = Order.select("orders.*, (total_cents * 1.1) AS total_cents_with_tax")
Order.from(subquery, :orders).where("total_cents_with_tax > ?", 1000)
