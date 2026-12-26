## Drill 9: `find_each` & Batching

### 1. Models & Associations
- `User` (`id, email, active, last_login_at, created_at` — 500,000 rows)

### 2. The Simple Analogy: Carrying Bricks One Bucket at a Time
- **`.each` (Bad):** Trying to carry all 500,000 bricks in one trip—your Ruby process runs out of RAM (OOM crash).
- **`find_each`:** Loading 1,000 bricks into a bucket, handing them to you **one by one** (`|user|`).
- **`in_batches`:** Handing you the **whole bucket** (`|relation|`) so you can run one bulk SQL operation on all 1,000 rows at once.

### 3. The Question / Scenario
Iterate over 500,000 **active** users and enqueue a newsletter email without loading them all into Ruby RAM. Explain what happens when chaining `.order(created_at: :desc)` onto `find_each`, and when to choose `in_batches` over `find_each`.

### 4. Production-Ready Answer
    # Yield 1 User object at a time (batches of 1,000 in the background)
    User.where(active: true).find_each(batch_size: 1000) do |user|
      UserMailer.newsletter(user).deliver_later
    end

    # Yield an ActiveRecord::Relation of 1,000 rows for bulk SQL ops
    User.where("last_login_at < ?", 2.years.ago).in_batches(of: 1000) do |relation|
      relation.update_all(active: false)
    end

Generated SQL (under the hood of `find_each`):

    SELECT "users".* FROM "users" WHERE "users"."active" = TRUE ORDER BY "users"."id" ASC LIMIT 1000;
    SELECT "users".* FROM "users" WHERE "users"."active" = TRUE AND "users"."id" > 1000 ORDER BY "users"."id" ASC LIMIT 1000;

### 5. Common Traps & Rules
* **Parameter name:** It is `find_each(batch_size: 1000)` (default is `1000`), not `batch: 1000`.
* **Custom `.order` is ignored:** `find_each` forces `ORDER BY id ASC` (or `order: :desc` for `id DESC`) and logs a warning: *"Scoped order is ignored, it's forced to be batch order."*
* **`find_each` vs. `in_batches`:**
  * `find_each` yields individual `ActiveRecord` objects (`|user|`) — best for per-record Ruby logic or mailing jobs.
  * `in_batches` yields an `ActiveRecord::Relation` (`|relation|`) — best for chunked bulk SQL (`update_all`, `delete_all`) without locking the entire table at once.
