## Drill 10: `update_all` vs. `update` & Callbacks

### 1. Models & Associations
- `Subscription` (`id, user_id, status, expires_at, updated_at`):
  - `validates :expires_at, presence: true`
  - `after_commit :notify_expiration` (runs when `status` changes to `'expired'`)

### 2. The Simple Analogy: Direct SQL Memo vs. Individual Check-In
- **`subscription.update(...)`:** Walks up to each record, checks the rules (validations), updates the row + `updated_at`, and notifies everyone (callbacks).
- **`update_all`:** Sends a single bulk SQL `UPDATE` straight to PostgreSQL—super fast, but completely bypasses Ruby, rules, timestamps, and notifications.

### 3. The Question / Scenario
Mark all `'active'` subscriptions whose `expires_at` is in the past as `'expired'` in **one SQL statement**. Explain 3 things `update_all` skips compared to `update`, and give one concrete production bug caused by `update_all` (with the fix).

### 4. Production-Ready Answer
    # Single bulk SQL UPDATE (fast, skips callbacks/validations)
    Subscription.where(status: "active", expires_at: ...Time.current)
                .update_all(status: "expired", updated_at: Time.current)

Generated SQL:

    UPDATE "subscriptions"
    SET "status" = 'expired', "updated_at" = '2026-12-27 ...'
    WHERE "subscriptions"."status" = 'active'
      AND "subscriptions"."expires_at" < '2026-12-27 ...';

When callbacks/validations must run (e.g., sending expiration emails):

    Subscription.where(status: "active", expires_at: ...Time.current).find_each do |sub|
      sub.update!(status: "expired")
    end

### 5. Common Traps & Rules
* **3 things `update_all` skips:**
  1. **Model validations** (invalid data can be written silently).
  2. **Model callbacks** (`before_save`, `after_save`, `after_commit`).
  3. **Automatic `updated_at` timestamp updates** (pass `updated_at: Time.current` manually if needed).
* **Silent callback bugs:** Using `update_all` on a table that relies on `after_commit` for emails, cache invalidation, or search reindexing (e.g., Elasticsearch) will silently leave notifications unsent or indexes stale.
* **Locking on huge tables:** On millions of rows, wrap `update_all` inside `in_batches(of: 1000)` to avoid long-running table locks.

## Drill 12: `find_or_create_by` & Race Conditions

### 1. Models & Associations
- `User` (`id, email, name`): `validates :email, uniqueness: true`

### 2. The Simple Analogy: Two People Checking an Empty Chair
If two people both look at an empty chair at the exact same millisecond, both see "nobody is sitting here" and both sit down at once. Model-level validations are just *looking* first; a **database unique index** is the physical rule saying only one person can actually occupy the chair.

### 3. The Question / Scenario
Two concurrent requests call `User.find_or_create_by!(email: "a@b.com")` at the exact same millisecond with only model-level uniqueness validation. Explain why duplicates happen, the database-level fix required, and the production-safe Rails method to prevent `ActiveRecord::RecordNotUnique` crashes.

### 4. Production-Ready Answer
    # 1. Migration: enforce uniqueness at the database level
    add_index :users, :email, unique: true

    # 2. Application code: INSERT first, rescue RecordNotUnique, then SELECT
    User.create_or_find_by!(email: "a@b.com") do |user|
      user.name = "Kapil"
    end

Generated flow for the losing concurrent request:

    INSERT INTO "users" ("email", "name") VALUES ('a@b.com', 'Kapil');
    -- PostgreSQL raises PG::UniqueViolation (ActiveRecord::RecordNotUnique)
    -- Rails rescues it and runs:
    SELECT "users".* FROM "users" WHERE "users"."email" = 'a@b.com' LIMIT 1;

### 5. Common Traps & Rules
* **Model validation ≠ thread/process safe:** `validates :email, uniqueness: true` runs a `SELECT` before `INSERT`, creating a TOCTOU (time-of-check to time-of-use) race condition across Puma workers/threads.
* **Migration syntax:** Use `add_index :users, :email, unique: true` (not `uniq: :true`).
* **`find_or_create_by!` vs. `create_or_find_by!`:**
  * `find_or_create_by!` does `SELECT` then `INSERT` (still races and raises `RecordNotUnique` under concurrency).
  * `create_or_find_by!` (Rails 6+) does `INSERT` first, automatically rescues `ActiveRecord::RecordNotUnique`, and falls back to `SELECT`.
* **PostgreSQL transaction caveat:** `create_or_find_by!` opens a savepoint/subtransaction when used inside an existing transaction; avoid wrapping heavy loops of it in a single giant transaction.
