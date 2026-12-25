# 01 — Joins, Ranges, `left_joins`, and `has_many :through` (Drills 1–4)

Focus: Filtering parent records using associated tables, keeping parent rows even when child rows are missing, and navigating many-to-many relationships cleanly.

---

## Drill 1: Basic & Nested `joins` (`INNER JOIN`)

### The Simple Analogy: The Strict VIP Guest List
Imagine checking guests into a club. An **`INNER JOIN` (`joins`)** only lets in people whose name appears on **both** lists. If a `User` has zero `orders`, they are quietly left outside—not included in the result at all.

### Production-Ready Code
```ruby
# Basic single-level join
User.joins(:orders).where(orders: { status: "paid" }).distinct

# Nested join (User -> Orders -> LineItems)
User.joins(orders: :line_items)
    .where(orders: { status: "paid" }, line_items: { product_id: 10 })
    .distinct
