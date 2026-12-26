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

## Drill 7: Polymorphic Eager Loading

### 1. Models & Associations
- `Comment` (`id, body, commentable_id, commentable_type`): `belongs_to :commentable, polymorphic: true`
- `Post`: `has_many :comments, as: :commentable`
- `Video`: `has_many :comments, as: :commentable`
- `Task`: `has_many :comments, as: :commentable`

### 2. The Simple Analogy: One Mailbox, Different Package Types
A polymorphic `Comment` can point to a `Post`, a `Video`, or a `Task`. Because SQL cannot `JOIN` multiple different tables using one single `commentable_id` column, Rails cannot do a single `JOIN`. Instead, `includes` (via `preload`) sorts the IDs by `commentable_type` and makes one separate trip per table.

### 3. The Question / Scenario
Fetch the latest **50 `Comment` records** and eager load their parent `commentable` (`Post`, `Video`, or `Task`) without N+1 queries. Explain the exact error when calling `joins(:commentable)` or `eager_load(:commentable)`, and how many SQL queries the working query runs.

### 4. Production-Ready Answer
    Comment.includes(:commentable).order(created_at: :desc).limit(50)

Generated SQL (4 queries total when Posts, Videos, and Tasks are all present):

    SELECT "comments".* FROM "comments" ORDER BY "comments"."created_at" DESC LIMIT 50;
    SELECT "posts".* FROM "posts" WHERE "posts"."id" IN (1, 4, 9);
    SELECT "videos".* FROM "videos" WHERE "videos"."id" IN (2, 7);
    SELECT "tasks".* FROM "tasks" WHERE "tasks"."id" IN (3, 5, 8);

### 5. Common Traps & Rules
* **`ActiveRecord::EagerLoadPolymorphicError`:** Both `Comment.joins(:commentable)` and `Comment.eager_load(:commentable)` raise this error because there is no single `commentables` table in PostgreSQL for a SQL `JOIN`.
* **Query count:** `includes(:commentable)` (or `preload(:commentable)`) runs `1` query for comments + `1` query per distinct `commentable_type` present in the result set.
* **Filtering by a polymorphic type:** You can still filter on `commentable_type` cleanly (e.g., `Comment.includes(:commentable).where(commentable_type: "Post")`).

## Drill 8: Self-Joins

### 1. Models & Associations
- `Employee` (`id, name, salary, manager_id`):
  - `belongs_to :manager, class_name: "Employee", optional: true`
  - `has_many :subordinates, class_name: "Employee", foreign_key: :manager_id`

### 2. The Simple Analogy: Two Copies of the Same Org Chart
Imagine printing two copies of the same company directory so you can compare an employee side-by-side with their manager. Because SQL can't call both copies `employees`, ActiveRecord stamps a nickname (alias) on the second copy: **`managers_employees`**.

### 3. The Question / Scenario
Fetch all `Employee` records who **earn more than their own manager**. Explain why `where(employees: { active: true })` filters the wrong row when targeting the manager, what alias ActiveRecord generates, and how to find top-level employees (CEO) with no manager.

### 4. Production-Ready Answer
    # Employees earning more than their manager
    Employee.joins(:manager)
            .where("employees.salary > managers_employees.salary")

    # Filtering on the manager's column using the generated alias
    Employee.joins(:manager)
            .where(managers_employees: { active: true })

    # Top-level employees (no manager)
    Employee.where(manager_id: nil)

Generated SQL:

    SELECT "employees".*
    FROM "employees"
    INNER JOIN "employees" "managers_employees"
      ON "managers_employees"."id" = "employees"."manager_id"
    WHERE (employees.salary > managers_employees.salary);

### 5. Common Traps & Rules
* **Alias naming rule:** When joining a table to itself, ActiveRecord aliases the second copy as `<plural_association>_<table_name>` (here `managers_employees`). Always double-check with `.to_sql` if unsure.
* **Filtering the wrong copy:** `where(employees: { ... })` targets the **base table** (the subordinate). To filter the manager, target `where(managers_employees: { ... })`.
* **Finding root nodes (CEO):** Use `Employee.where(manager_id: nil)`—no `JOIN` required.
* **Clean SQL with explicit aliases:** In complex self-joins, you can also pass a raw SQL string to `.joins("INNER JOIN employees managers ON managers.id = employees.manager_id")` for readability.
