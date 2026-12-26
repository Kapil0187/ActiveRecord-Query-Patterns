## Drill 1: Basic & Nested `joins` (`INNER JOIN`)

### 1. Models & Associations
- `Team`: `has_many :users`
- `User` (`id, team_id, email, active`): `belongs_to :team`, `has_many :device_assignments`
- `DeviceAssignment` (`id, user_id, device_id, returned_at`): `belongs_to :user`, `belongs_to :device`
- `Device` (`id, device_type, status`): `has_many :device_assignments`

### 2. The Simple Analogy: The Strict VIP Guest List
An **`INNER JOIN` (`joins`)** only lets in records whose match exists on **both** lists. If a `Team` has zero active users with an unreturned laptop, that team is left outside and does not appear in the result.

### 3. The Question / Scenario
Fetch all **unique `Team` records** that have at least one **active user** currently assigned a **`'laptop'`** (`returned_at` is `nil`). Also explain what key to use in `.where(...)` when joining a renamed association like `belongs_to :owner, class_name: "User"`.

### 4. Production-Ready Answer
    Team.joins(users: { device_assignments: :device })
        .where(
          users: { active: true },
          device_assignments: { returned_at: nil },
          devices: { device_type: "laptop" }
        )
        .distinct

Generated SQL:

    SELECT DISTINCT "teams".*
    FROM "teams"
    INNER JOIN "users" ON "users"."team_id" = "teams"."id"
    INNER JOIN "device_assignments" ON "device_assignments"."user_id" = "users"."id"
    INNER JOIN "devices" ON "devices"."id" = "device_assignments"."device_id"
    WHERE "users"."active" = TRUE
      AND "device_assignments"."returned_at" IS NULL
      AND "devices"."device_type" = 'laptop';

Renamed association rule (`belongs_to :owner, class_name: "User"`):

    Project.joins(:owner).where(users: { active: true })
    #       ^^^^^^^^^^^^       ^^^^^^
    #   association name    SQL table name

### 5. Common Traps & Rules
* **Duplicate parent rows:** An `INNER JOIN` returns one row per matching child combination (e.g., 4 laptops on 1 team = 4 rows for that team). Add **`.distinct`** to return unique parent records.
* **Association name vs. table name:** Use the **association name** (lowercase symbol) inside `joins(...)`, and the **plural SQL table name** inside `.where(...)` (PostgreSQL has a `users` table, not an `owners` table).
* **Scope columns to the table that owns them:** Write `users: { active: true }` and `device_assignments: { returned_at: nil }`—not bare `active: true` (which queries `teams.active`).
* **`.where` vs. `.having`:** Use `.where` for individual row filters. Save `.having` for aggregate totals (`COUNT`, `SUM`, `AVG`).


## Drill 2: `where` Ranges & `HAVING`

### 1. Models & Associations
- `User` (`id, email, name`): `has_many :orders`
- `Order` (`id, user_id, total_cents, status, created_at`): `belongs_to :user`

### 2. The Simple Analogy: Security Gate vs. Headcount Check
- **`WHERE` (Security Gate):** Checks each individual row *before* grouping (e.g., "Was this order paid and placed in the last 30 days?").
- **`HAVING` (Headcount Check):** Checks the *group total* *after* rows are grouped (e.g., "Did this user place at least 3 paid orders?").

### 3. The Question / Scenario
Fetch all `User` records who placed **at least 3 `'paid'` orders** within the **last 30 days** (inclusive). Also explain why `COUNT(orders.id) >= 3` cannot go inside `.where(...)`, and the difference between `..` and `...` ranges.

### 4. Production-Ready Answer
    User.joins(:orders)
        .where(orders: { status: "paid", created_at: 30.days.ago..Time.current })
        .group("users.id")
        .having("COUNT(orders.id) >= ?", 3)

Generated SQL:

    SELECT "users".*
    FROM "users"
    INNER JOIN "orders" ON "orders"."user_id" = "users"."id"
    WHERE "orders"."status" = 'paid'
      AND "orders"."created_at" BETWEEN '2026-11-26 ...' AND '2026-12-26 ...'
    GROUP BY "users"."id"
    HAVING (COUNT(orders.id) >= 3);

Other useful Ruby ranges in `.where`:

    # Endless range (created_at >= 7.days.ago)
    Order.where(created_at: 7.days.ago..)

    # Beginless range (created_at <= 7.days.ago)
    Order.where(created_at: ..7.days.ago)

    # Exclusive range (total_cents >= 1000 AND total_cents < 5000)
    Order.where(total_cents: 1000...5000)

### 5. Common Traps & Rules
* **Putting aggregates in `WHERE`:** SQL runs `WHERE` before `GROUP BY`, so row-level filtering goes in `.where` and aggregate checks (`COUNT`, `SUM`, `AVG`) go in `.having`.
* **Method name typo:** It is `joins(:orders)` (plural), not `join(:orders)`.
* **Forgetting `.group("users.id")`:** PostgreSQL requires non-aggregated selected columns to be covered by `GROUP BY`.
* **Two dots vs. three dots:** `1000..5000` is inclusive (`BETWEEN 1000 AND 5000`); `1000...5000` is exclusive (`>= 1000 AND < 5000`).
* **Parameterized queries:** Use `having("COUNT(orders.id) >= ?", 3)` rather than string interpolation.

## Drill 3: `left_joins` + Conditional Aggregation

### 1. Models & Associations
- `User` (`id, name, email`): `has_many :orders`
- `Order` (`id, user_id, total_cents, status, created_at`): `belongs_to :user`

### 2. The Simple Analogy: Taking Attendance for Everyone
- **`joins` (`INNER JOIN`):** Only calls out students who handed in their homework—everyone else is erased from the list.
- **`left_joins` (`LEFT OUTER JOIN`):** Keeps **every** student on the attendance sheet. Students with 0 paid orders still appear, with `0` (or `NULL` for child columns).

### 3. The Question / Scenario
Fetch **every `User` record** (including users with **0** orders or **0** paid orders) along with a column called `paid_orders_count` counting only their orders where `status = 'paid'`. Also explain the bug caused by putting `.where(orders: { status: "paid" })` directly onto `.left_joins(:orders)`.

### 4. Production-Ready Answer
    User.left_joins(:orders)
        .select(
          "users.*, COUNT(orders.id) FILTER (WHERE orders.status = 'paid') AS paid_orders_count"
        )
        .group("users.id")

Generated SQL:

    SELECT users.*,
           COUNT(orders.id) FILTER (WHERE orders.status = 'paid') AS paid_orders_count
    FROM "users"
    LEFT OUTER JOIN "orders" ON "orders"."user_id" = "users"."id"
    GROUP BY "users"."id";

### 5. Common Traps & Rules
* **Accidentally turning `LEFT JOIN` into `INNER JOIN`:** Putting `.where(orders: { status: "paid" })` on a `left_joins` query filters out every user whose `orders.status` is `NULL` (0 orders), silently dropping them.
* **Use `FILTER (WHERE ...)` or `CASE WHEN`:** Keep the condition inside the aggregate (`COUNT(orders.id) FILTER (WHERE ...)` in PostgreSQL, or `COUNT(CASE WHEN orders.status = 'paid' THEN 1 END)` for standard SQL) so unmatched parent rows stay with a count of `0`.
* **`COUNT(orders.id)` vs. `COUNT(*)`:** `COUNT(*)` counts the `NULL`-padded row from a `LEFT JOIN` as `1`. Always count the child's primary key (`COUNT(orders.id)`) so 0-order users return `0`, not `1`.
* **Forgetting `.group("users.id")`:** PostgreSQL requires non-aggregated selected columns to be covered by `GROUP BY`.

## Drill 4: `has_many :through`

### 1. Models & Associations
- `User` (`id, email, name`): `has_many :memberships`, `has_many :roles, through: :memberships`
- `Membership` (`id, user_id, role_id, active, assigned_at`): `belongs_to :user`, `belongs_to :role`
- `Role` (`id, name`): `has_many :memberships`, `has_many :users, through: :memberships`

### 2. The Simple Analogy: The Bridge Table
When `User` and `Role` have a many-to-many relationship, the `Membership` join model acts as a **bridge** between them (`User` → `Membership` → `Role`). Because the bridge is its own real model, you can stamp metadata on it (like `active` or `assigned_at`).

### 3. The Question / Scenario
Fetch all **unique `User` records** who have an **active** membership (`memberships.active = true`) with the role name **`'admin'`**. Also explain why `has_many :through` is preferred over `has_and_belongs_to_many` (`HABTM`) in production Rails apps.

### 4. Production-Ready Answer
    User.joins(:roles)
        .where(memberships: { active: true }, roles: { name: "admin" })
        .distinct

Generated SQL:

    SELECT DISTINCT "users".*
    FROM "users"
    INNER JOIN "memberships" ON "memberships"."user_id" = "users"."id"
    INNER JOIN "roles" ON "roles"."id" = "memberships"."role_id"
    WHERE "memberships"."active" = TRUE
      AND "roles"."name" = 'admin';

### 5. Common Traps & Rules
* **`joins(:roles)` joins the join table too:** Because `roles` is defined `through: :memberships`, ActiveRecord automatically joins `memberships`, allowing you to filter on `memberships: { active: true }` directly.
* **Use `.distinct`:** Prevents duplicate `User` rows when a user matches multiple join records.
* **`has_many :through` vs. `HABTM`:**
  * `has_many :through` uses a real join model (`Membership`), so you can add extra columns (`active`, `assigned_at`), validations, callbacks, scopes, and query the join model directly.
  * `has_and_belongs_to_many` (`HABTM`) has no join model—it only connects a bare join table with two foreign keys (`roles_users`), making it painful to evolve later.
