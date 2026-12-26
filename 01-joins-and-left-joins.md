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
