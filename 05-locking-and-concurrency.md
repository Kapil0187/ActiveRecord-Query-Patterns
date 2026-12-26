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
