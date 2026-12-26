## Drill 11: `delete_all` vs. `destroy_all`

### 1. Models & Associations
- `User` (`id, email, status`): `has_many :comments, dependent: :destroy`, `has_many :audit_logs`
- `Comment` (`id, user_id, body`): `belongs_to :user` (`after_destroy` removes from Elasticsearch)
- `AuditLog` (`id, user_id, action`): `belongs_to :user` (DB foreign key constraint on `user_id`)

### 2. The Simple Analogy: Shredder vs. Proper Offboarding
- **`delete_all`:** Drops a single `DELETE` command straight on the database—blazing fast, but skips every safety check, callback, and child record.
- **`destroy_all`:** Offboards each user one by one—deletes their dependent comments, cleans up Elasticsearch, and runs every callback.

### 3. The Question / Scenario
Remove all `User` records where `status = 'spam'` so that their **`comments` are also destroyed** and **Elasticsearch callbacks run**. Explain `delete_all` vs. `destroy_all` (SQL queries, callbacks, `dependent: :destroy`), and the error raised by `User.where(status: "spam").delete_all` when `audit_logs` has a foreign key constraint.

### 4. Production-Ready Answer
    # Runs dependent: :destroy and all model callbacks (including Elasticsearch cleanup)
    User.where(status: "spam").destroy_all

    # Safer for very large datasets (avoids loading all spam users into RAM at once)
    User.where(status: "spam").find_each(&:destroy)

Generated SQL comparison:

    -- delete_all (1 query, skips callbacks & dependent: :destroy)
    DELETE FROM "users" WHERE "users"."status" = 'spam';

    -- destroy_all (loads records, destroys children & runs callbacks one by one)
    SELECT "users".* FROM "users" WHERE "users"."status" = 'spam';
    SELECT "comments".* FROM "comments" WHERE "comments"."user_id" = 1;
    DELETE FROM "comments" WHERE "comments"."id" = 10;
    DELETE FROM "users" WHERE "users"."id" = 1;

### 5. Common Traps & Rules
* **`ActiveRecord::InvalidForeignKey`:** Running `User.where(status: "spam").delete_all` while `audit_logs` has a foreign key pointing to `users.id` raises `PG::ForeignKeyViolation` / `ActiveRecord::InvalidForeignKey` unless `ON DELETE CASCADE` or `SET NULL` is configured in PostgreSQL.
* **Callbacks & Elasticsearch:** `delete_all` silently skips `after_destroy` callbacks, leaving stale documents in Elasticsearch and orphaned rows in dependent tables.
* **Memory caution:** `destroy_all` loads every matching record into Ruby RAM at once. For thousands/millions of rows, prefer **`find_each(&:destroy)`**.
