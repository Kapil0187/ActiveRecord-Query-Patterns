## Drill 13: Pessimistic Locking (`with_lock`)

### 1. Models & Associations
- `Wallet` (`id, user_id, balance_cents, updated_at`)

### 2. The Simple Analogy: Bathroom Lock vs. Version Stamp
- **Pessimistic locking (`with_lock`):** Locking the door before you step in. The second person has to wait outside until you finish and unlock it.
- **Optimistic locking (`lock_version`):** Two editors open Google Doc `v1`. The first saves `v2`. When the second tries to save `v1`, the system rejects it (`StaleObjectError`) because the version changed.

### 3. The Question / Scenario
Two concurrent requests try to withdraw `$50` (`5000` cents) from the same `Wallet` containing `$60` (`6000` cents). Write production-safe ActiveRecord code using `with_lock` to prevent a negative balance (double-spend). State the exact SQL run by `with_lock`, and compare pessimistic vs. optimistic locking.

### 4. Production-Ready Answer
    wallet = Wallet.find(wallet_id)

    wallet.with_lock do
      raise "Insufficient balance" if wallet.balance_cents < withdraw_cents

      wallet.update!(balance_cents: wallet.balance_cents - withdraw_cents)
    end

Generated SQL:

    BEGIN;
    SELECT "wallets".* FROM "wallets" WHERE "wallets"."id" = 1 LIMIT 1 FOR UPDATE;
    UPDATE "wallets" SET "balance_cents" = 1000, "updated_at" = '2026-12-27 ...' WHERE "wallets"."id" = 1;
    COMMIT;

### 5. Common Traps & Rules
* **`SELECT ... FOR UPDATE` blocks other writers, not plain reads:** In PostgreSQL, regular `SELECT` queries can still read the last committed snapshot; only other `UPDATE`/`DELETE`/`FOR UPDATE` queries wait for the lock to release.
* **Use `update!` inside `with_lock`:** Ensures validation errors raise and trigger a transaction `ROLLBACK` instead of silently returning `false`.
* **Check `>=` (or `<`):** Guarding with `balance_cents < withdraw_cents` allows withdrawing the exact remaining balance (`5000` from `5000`).
* **Pessimistic vs. Optimistic:**
  * **Pessimistic (`with_lock`):** Best for high-contention financial/inventory writes (`SELECT ... FOR UPDATE`).
  * **Optimistic (`lock_version`):** Adds an integer `lock_version` column; no DB lock is held, and conflicting updates raise `ActiveRecord::StaleObjectError`.
