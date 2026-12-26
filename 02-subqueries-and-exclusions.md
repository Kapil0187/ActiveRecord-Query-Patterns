## Drill 5: `where.not` Subqueries (Anti-Joins)

### 1. Models & Associations
- `User` (`id, name, email`): `has_many :orders`
- `Order` (`id, user_id, status, total_cents` — `user_id` nullable): `belongs_to :user`

### 2. The Simple Analogy: Handing Out a Do-Not-Call List
- **Bad way (`.pluck`):** You print 200,000 paid `user_id`s onto paper, carry them into Ruby RAM, and read all 200,000 numbers back to PostgreSQL inside `WHERE id NOT IN (1, 2, 3, ...)`.
- **Good way (`.select` subquery):** You hand PostgreSQL a note saying *"Find paid orders yourself and exclude those users"*—all inside one SQL query with almost no Ruby RAM usage.

### 3. The Question / Scenario
Fetch all `User` records who have **never placed a `'paid'` order**, without pulling an array of IDs into Ruby RAM. Explain `.select(:user_id)` vs. `.pluck(:user_id)` inside `where.not(id: ...)`, and explain the silent SQL bug if `orders.user_id` contains `NULL`.

### 4. Production-Ready Answer
    paid_user_ids = Order.where(status: "paid")
                         .where.not(user_id: nil)
                         .select(:user_id)

    User.where.not(id: paid_user_ids)

Generated SQL:

    SELECT "users".*
    FROM "users"
    WHERE "users"."id" NOT IN (
      SELECT "orders"."user_id"
      FROM "orders"
      WHERE "orders"."status" = 'paid'
        AND "orders"."user_id" IS NOT NULL
    );

Alternative for users with **zero orders of any status** (Rails 6.1+):

    User.where.missing(:orders)
    # or:
    User.left_joins(:orders).where(orders: { id: nil })

### 5. Common Traps & Rules
* **Using `.pluck(:user_id)` instead of `.select(:user_id)`:** `pluck` executes immediately and pulls all IDs into Ruby RAM; `select` stays lazy and compiles into a single SQL subquery.
* **The `NULL` trap in `NOT IN`:** If the subquery returns even one `NULL`, `id NOT IN (..., NULL)` evaluates to `UNKNOWN` for every row and silently returns **0 rows**. Always filter `.where.not(user_id: nil)` inside the subquery (or enforce `NOT NULL` in the schema).
* **`joins` vs. exclusions:** `User.joins(:orders)` keeps users who *do* have matching orders; use a `where.not(id: subquery)` anti-join or `left_joins` + `WHERE orders.id IS NULL` to exclude them.
