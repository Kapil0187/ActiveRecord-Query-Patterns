## Drill 6: Nested `includes`, `preload`, `eager_load` & N+1 Fixes

### 1. Models & Associations
- `Team`: `has_many :users`
- `User` (`id, team_id, email, active`): `belongs_to :team`, `has_many :device_assignments`, `has_many :orders`, `has_many :notifications`
- `DeviceAssignment` (`id, user_id, device_id, returned_at`): `belongs_to :user`, `belongs_to :device`
- `Device` (`id, device_type, status`): `has_many :device_assignments`

### 2. The Simple Analogy: One Grocery Trip vs. 100 Trips
- **N+1 problem:** Driving to the store once for your list, then driving back 100 separate times—once per item.
- **`preload`:** Grabbing each aisle's items in its own clean bag (1 query per table, no duplicate rows).
- **`eager_load`:** Dumping everything into one giant cart with `LEFT OUTER JOIN` (1 query total, which lets you filter—but can multiply rows).

### 3. The Question / Scenario
Fetch `Team` records while eager loading `users` → `device_assignments` → `device` without N+1 queries. Explain `preload` vs. `eager_load` vs. `includes`, and explain why `User.eager_load(:orders, :notifications)` causes a Cartesian product.

### 4. Production-Ready Answer
    # Clean nested eager loading (no N+1, no forced JOIN)
    Team.includes(users: { device_assignments: :device })

    # Only add .references(...) when filtering/sorting on the child table in .where/.order
    Team.includes(:users).where(users: { active: true }).references(:users)

    # Fix for Cartesian product on multiple has_many associations
    User.preload(:orders, :notifications)

### 5. Common Traps & Rules
* **`preload` vs. `eager_load` vs. `includes`:**
  * `preload` = separate queries (`SELECT ... WHERE id IN (...)`); **cannot** filter on child tables in `.where`.
  * `eager_load` = single `LEFT OUTER JOIN` query; **can** filter/sort on child tables.
  * `includes` = defaults to `preload`, switches to `eager_load` when a child table is referenced in `.where`/`.order` (or `.references`).
* **Cartesian product bloat:** `User.eager_load(:orders, :notifications)` multiplies rows for a single user (`50 orders × 50 notifications = 2,500 rows` instead of `100`). Use **`preload`** when you don't need to filter on both child tables at once.
* **Unnecessary `.references`:** Adding `.references(:users)` when you aren't filtering by `users` forces an expensive `LEFT OUTER JOIN` instead of letting Rails use `preload`.
