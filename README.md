# ActiveRecord Query Patterns — Mid-to-Senior Rails Interview Drills

A personal revision repository covering **16 high-frequency ActiveRecord query patterns** tested in mid-to-senior Ruby on Rails interviews, focused on performance, memory safety, concurrency, and PostgreSQL optimization.

> **Goal:** Quick, analogy-first revision of the *why*, the *common trap*, and the *production-ready ActiveRecord code* for each pattern.

---

## Folder Structure

* `README.md` — Roadmap, index, and quick pre-interview cheat sheet
* [`01-joins-and-left-joins.md`](./01-joins-and-left-joins.md) — Drills 1–4
* [`02-subqueries-and-exclusions.md`](./02-subqueries-and-exclusions.md) — Drill 5
* [`03-eager-loading-and-n-plus-one.md`](./03-eager-loading-and-n-plus-one.md) — Drills 6–8
* [`04-batching-and-memory.md`](./04-batching-and-memory.md) — Drill 9
* [`05-locking-and-concurrency.md`](./05-locking-and-concurrency.md) — Drill 10
* [`06-bulk-operations-and-or-queries.md`](./06-bulk-operations-and-or-queries.md) — Drills 11–12
* [`07-pluck-exists-and-counting.md`](./07-pluck-exists-and-counting.md) — Drills 13–14
* [`08-postgres-distinct-on-and-explain.md`](./08-postgres-distinct-on-and-explain.md) — Drills 15–16

---

## Complete 16-Drill Index

| # | Pattern / Topic | Core Question It Solves | Key Methods / SQL | File |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Basic & Nested `joins`** | Filter parent records by columns on associated tables | `joins`, nested hashes | `01-joins-and-left-joins.md` |
| 2 | **`where` Ranges & `HAVING`** | Filter date/number ranges and aggregated groups | `..`, `...`, `group`, `having` | `01-joins-and-left-joins.md` |
| 3 | **`left_joins` + Conditional Aggregation** | Keep parent rows with 0 children while counting filtered children | `left_joins`, `COUNT(*) FILTER (WHERE ...)` | `01-joins-and-left-joins.md` |
| 4 | **`has_many :through`** | Query across many-to-many join models cleanly | `joins(:roles)`, join table conditions | `01-joins-and-left-joins.md` |
| 5 | **`where.not` Subqueries** | Exclude records that match a related condition | `where.not(id: Sub.select(:fk))` | `02-subqueries-and-exclusions.md` |
| 6 | **Nested `includes` (N+1 Fixes)** | Avoid N+1 queries across deeply nested associations | `includes`, `preload`, `eager_load` | `03-eager-loading-and-n-plus-one.md` |
| 7 | **Polymorphic Eager Loading** | Preload `belongs_to :x, polymorphic: true` safely | `includes(:commentable)` | `03-eager-loading-and-n-plus-one.md` |
| 8 | **Self-Joins** | Query hierarchical models (e.g., `Employee` → `manager` / `subordinates`) | `class_name`, `foreign_key`, table aliases | `03-eager-loading-and-n-plus-one.md` |
| 9 | **Batching & Memory Safety** | Iterate millions of rows without crashing RAM (OOM) | `find_each`, `find_in_batches`, keyset on `id` | `04-batching-and-memory.md` |
| 10 | **Concurrency & Locking** | Prevent race conditions / lost updates on shared rows | `with_lock` (`FOR UPDATE`), `lock_version` | `05-locking-and-concurrency.md` |
| 11 | **Bulk Mutations** | Update/upsert thousands of rows fast (and know what gets skipped) | `update_all`, `upsert_all(unique_by:)` | `06-bulk-operations-and-or-queries.md` |
| 12 | **ActiveRecord `or` Queries** | Combine conditions with `OR` while keeping joins compatible | `.where(...).or(...)`, shared `base` relation | `06-bulk-operations-and-or-queries.md` |
| 13 | **`select` vs. `pluck` vs. `ids` & `.from`** | Fetch raw arrays fast & filter on computed SQL aliases | `distinct.pluck`, `ids`, `Model.from(sub)` | `07-pluck-exists-and-counting.md` |
| 14 | **`exists?`/`any?`/`present?` & `count`/`size`/`length`** | Check existence or count safely on huge associations | `any?`, `exists?`, `size`, `counter_cache` | `07-pluck-exists-and-counting.md` |
| 15 | **PostgreSQL `DISTINCT ON`** | Fetch the single latest full record per group in 1 query | `select("DISTINCT ON (col) ...")`, `ORDER BY` | `08-postgres-distinct-on-and-explain.md` |
| 16 | **`EXPLAIN ANALYZE` & Indexes** | Debug slow plans and add composite indexes with zero downtime | `algorithm: :concurrently`, Equality → Sort | `08-postgres-distinct-on-and-explain.md` |

---

## Pre-Interview Quick Cheat Sheet

### Memory & Existence Checks
* **Never** call `.present?`, `.empty?`, or `.length` on a large unloaded association — they instantiate every matching object into RAM.
* Use **`.any?`** to check *"at least one?"* (uses RAM if preloaded, `SELECT 1 ... LIMIT 1` if not).
* Use **`.exists?`** only when you explicitly want a **fresh DB check** even if records are already loaded.
* Use **`.size`** by default to count (checks RAM first → then `counter_cache` → then `SELECT COUNT(*)`).

### Batching & Writes
* Use **`find_each`** (default `batch_size: 1000`) for large tables; never chain custom `.order(...)` onto it because it paginates by `id ASC`.
* Use **`wallet.with_lock`** (pessimistic locking) for high-contention writes like balances or inventory; use **`lock_version`** (optimistic locking) for low-contention edits.
* Bulk methods (`update_all`, `upsert_all`) skip **validations, callbacks, automatic `updated_at`, and counter caches**. Batch huge `update_all` calls with `.in_batches(of: 1000)`.

### PostgreSQL & Indexing
* **`DISTINCT ON (col)`**: `col` **must** appear first in `ORDER BY`.
* **Composite B-Tree index order**: **Equality (high selectivity) → Equality → Sort / Range** (e.g., `[:user_id, :status, :created_at]`).
* **Production-safe index migration**: Always include `disable_ddl_transaction!` and `algorithm: :concurrently`.

---

## Revision Checklist
- [x] Drills 1–8: Associations, Joins, Subqueries & Eager Loading
- [x] Drill 9: Batching (`find_each` / `find_in_batches`)
- [x] Drill 10: Pessimistic vs. Optimistic Locking
- [x] Drill 11: Bulk Mutations (`update_all` / `upsert_all`)
- [x] Drill 12: `or` Queries & Structural Compatibility
- [x] Drill 13: `select` vs. `pluck` vs. `ids` & Subquery `.from`
- [x] Drill 14: `exists?` / `any?` / `present?` & `count` / `size` / `length`
- [x] Drill 15: PostgreSQL `DISTINCT ON`
- [x] Drill 16: `EXPLAIN ANALYZE` & Zero-Downtime Composite Indexes
