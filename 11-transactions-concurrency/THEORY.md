# Lesson 11 — Concurrency, Isolation, Locks, and Deadlocks

**Module 4 · Transactions and concurrency**

> **By the end of this lesson you should be able to:** explain why a transaction that is correct when run alone can be wrong when two run **at the same time**; describe how PostgreSQL's **MVCC** lets readers and writers proceed without waiting for each other; name the classic **anomalies** (non-repeatable read, phantom, lost update, write skew) and say which **isolation level** permits which; **reproduce** a lost update, a double-sold key, and a write skew with two sessions; fix each with the right tool (an atomic `UPDATE`, a compare-and-set condition, `SELECT … FOR UPDATE`, `SKIP LOCKED`, a constraint, or `SERIALIZABLE`); explain **blocking** and **deadlocks** and how to avoid them; and say which errors an application should **retry**, and how to retry without causing a retry storm.

---

## 0. Where we are

Lesson 10 ended with two warning signs:

- In Part F, session B's `UPDATE` **waited** until session A committed. Something was holding it back.
- Lesson 10's checkout claimed a key with `WHERE key_id = (SELECT min(key_id) … WHERE claimed_by IS NULL)`. We promised it was not safe yet.

Lesson 01 started the year with *"two people buy the last copy at the same instant"*. Today we make that happen.

Stage 11 (`setup.sql`) has the **same schema** as Stage 10. The data has moved on: ivan and maria have each bought a Hades II early-access key (purchases 8 and 9), so **keys 3 and 4 are the last two**. Total revenue is now 345.88. Every task in this lesson uses **two psql sessions**, called **A** and **B**.

---

## 1. Why concurrency is hard

A transaction is a sequence of steps. When two run at once, the database **interleaves** their steps, and the result can depend on the order. Two transactions of two steps each already have six possible interleavings; real systems have thousands of transactions of dozens of steps. You cannot test every order. You have to **reason** about them, and then **demonstrate** the dangerous one.

We write interleavings as timelines, with time going down:

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` | |
| 2 | | `BEGIN;` |
| 3 | read ivan's wallet: 50.00 | |
| 4 | | read ivan's wallet: 50.00 |
| … | … | … |

A **race condition** is a bug that appears only for some interleavings. Races are dangerous because they pass every single-user test and then appear in production under load — on launch day, when the drop opens.

---

## 2. MVCC: how PostgreSQL lets everyone work at once

PostgreSQL uses **multi-version concurrency control (MVCC)**. An `UPDATE` does not overwrite a row in place. It writes a **new version** of the row and marks the old version as replaced. Each version carries two hidden system columns:

- `xmin` — the id of the transaction that **created** this version;
- `xmax` — the id of the transaction that **deleted or replaced** it, or that holds a lock on it (0 if none).

When a statement runs, it takes a **snapshot**: a record of which transactions had committed at that moment. It then sees exactly the row versions created by committed transactions and not yet replaced by committed transactions, *as of its snapshot*.

You can look at the hidden columns (the numbers on your machine will differ):

```sql
SELECT user_id, xmin, xmax, wallet_eur FROM users WHERE user_id IN (1, 6);
--  user_id | xmin | xmax | wallet_eur
--        1 | 4036 | 4043 |      50.00
--        6 | 4036 |    0 |      30.00
```

Surprised that ivan's `xmax` is already set? `xmax` also records **row locks**. When the seed inserted ivan's purchases, each foreign-key check briefly locked ivan's row (so he could not be deleted halfway through — lesson 04's FKs at work). That locker has long finished, so it no longer matters. Only a **committed** update or delete hides a version. dimitar's row, which nothing references, still shows `xmax = 0`.

While session A has updated ivan's wallet to 150.00 and not committed, session B still reads `50.00`, the old version. Its `xmax` now names A's transaction. A sees its own new version:

```
             row versions of user 1                   who sees which
  ┌──────────────────────────────────────┐
  │ v1  xmin=4036  xmax=4051  wallet 50  │ ◄── B (xid 4051 is not committed in B's snapshot)
  │ v2  xmin=4051  xmax=0     wallet 150 │ ◄── A (its own write; A is transaction 4051)
  └──────────────────────────────────────┘
```

Two consequences shape this whole lesson:

1. **Readers never block writers, and writers never block readers.** A plain `SELECT` never waits for a lock and never makes anyone else wait. Each reader just picks the right version.
2. **Writers do block writers — on the same row.** Two transactions cannot both create the next version of one row. The second one waits for the first to finish (lesson 10's Part F). This is a **row lock**.

Old versions do not disappear by themselves; cleaning them up is the job of `VACUUM`, which lesson 19 covers.

---

## 3. Isolation levels and anomalies

The **I** in ACID comes in degrees. A weaker level lets more interleavings through, and in return makes fewer transactions wait or fail. The SQL standard defines the levels by the **anomalies** they forbid:

| Anomaly | What happens | Storefront example |
|---|---|---|
| **Dirty read** | You read data another transaction has not committed (and may roll back). | Seeing ivan's +100 before A commits. |
| **Non-repeatable read** | You read a row twice and get different values, because someone committed in between. | Hades' average rating changes inside your report. |
| **Phantom** | You run the same `WHERE` twice and get a different *set* of rows. | A new review appears in the second count. |
| **Lost update** | Two transactions read a value, both write a new value based on it; one write silently overwrites the other. | A wallet top-up disappears. (§4) |
| **Write skew** | Two transactions each read an overlapping state, each make a write that is fine alone, and together they break a rule. Neither touched the other's row. | elena gets two "one per user" keys. (§6) |

What PostgreSQL actually allows at each level:

| Level | Dirty read | Non-repeatable read | Phantom | Lost update | Write skew |
|---|---|---|---|---|---|
| `READ UNCOMMITTED` ³ | no | possible | possible | possible | possible |
| **`READ COMMITTED`** *(default)* | no | **possible** | **possible** | **possible** ¹ | **possible** |
| `REPEATABLE READ` | no | no | no ² | no — error `40001` | **possible** |
| `SERIALIZABLE` | no | no | no | no — error `40001` | no — error `40001` |

¹ Only for *read-then-write-a-computed-value* patterns; see §4.
² The standard allows phantoms at `REPEATABLE READ`; PostgreSQL's snapshot implementation prevents them.
³ PostgreSQL accepts the name but runs it as `READ COMMITTED`. With MVCC there is always a committed version to read, so offering dirty reads would gain nothing.

The key difference is **when the snapshot is taken**:

- **`READ COMMITTED`**: a new snapshot for **every statement**. Each statement sees everything committed before it started.
- **`REPEATABLE READ`** and **`SERIALIZABLE`**: one snapshot for the **whole transaction**, taken at its first statement. The transaction sees a frozen picture of the database.

Choose the level per transaction:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
-- or, as the first statement after BEGIN:
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

### The non-repeatable read, live

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` (read committed) | |
| 2 | `SELECT count(*), round(avg(rating),2) FROM reviews WHERE game_id = 5;` → **3, 4.67** | |
| 3 | | dimitar posts a 1-star review of Hades (autocommit) |
| 4 | the same `SELECT` → **4, 3.75** | |

A's "report" now contains two different truths. With `BEGIN ISOLATION LEVEL REPEATABLE READ` at step 1, step 4 still returns **3, 4.67**; A sees dimitar's review only after it ends its transaction. Use `REPEATABLE READ` when several queries in one transaction must agree with one another — a report, an export, a consistency check.

---

## 4. Race 1 — the lost update

ivan has €50.00. At the same moment he tops up €20.00 (session A) and buys Half-Life 2 for €9.99 (session B). Both are written the way most beginners write them: **read, compute in the application, write the result.**

| Step | Session A (top-up +20.00) | Session B (purchase −9.99) |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `SELECT wallet_eur … WHERE user_id = 1;` → 50.00 | |
| 3 | | `SELECT wallet_eur … WHERE user_id = 1;` → 50.00 |
| 4 | `UPDATE users SET wallet_eur = 70.00 WHERE user_id = 1;` | |
| 5 | | `UPDATE users SET wallet_eur = 40.01 WHERE user_id = 1;` **→ waits** |
| 6 | `COMMIT;` | → `UPDATE 1` |
| 7 | | `COMMIT;` |

Final balance: **40.01**. The correct answer is 50.00 + 20.00 − 9.99 = **60.01**. A's top-up has vanished — and nobody received an error. B *did* wait for A's row lock at step 5, but then it wrote the value it had computed from a stale read.

Three correct fixes, in order of preference:

**Fix 1 — let the database do the arithmetic (atomic update).**

```sql
UPDATE users SET wallet_eur = wallet_eur + 20.00 WHERE user_id = 1;   -- A
UPDATE users SET wallet_eur = wallet_eur - 9.99  WHERE user_id = 1;   -- B (waits, then applies to 70.00)
```

Result: **60.01**. In `READ COMMITTED`, when an `UPDATE` has waited for a row lock, it re-reads the **latest committed version** of that row and re-evaluates its `WHERE` and its `SET` expressions on it. `wallet_eur - 9.99` is therefore computed from 70.00, not from 50.00. Combined with the `CHECK (wallet_eur >= 0)`, this is a complete, race-free wallet debit in one statement.

**Fix 2 — lock the row before you read it (pessimistic locking).** When the application genuinely must look at the value before deciding:

```sql
SELECT wallet_eur FROM users WHERE user_id = 1 FOR UPDATE;
```

`FOR UPDATE` takes the same row lock an `UPDATE` would. B's `SELECT … FOR UPDATE` now waits at step 3 and, once A commits, returns **70.00**: B decides on fresh data. The lock is held until B's transaction ends.

**Fix 3 — detect the conflict and retry.** Either run both transactions at `REPEATABLE READ` — B's step 5 then fails with:

```
ERROR:  could not serialize access due to concurrent update        (SQLSTATE 40001)
```

and the application retries B from `BEGIN` (§9) — or, at `READ COMMITTED`, use an **optimistic** compare-and-set: write only if the value is still what you read.

```sql
UPDATE users SET wallet_eur = 40.01 WHERE user_id = 1 AND wallet_eur = 50.00;   -- UPDATE 0: someone changed it
```

`UPDATE 0` tells B it lost the race; B re-reads (70.00) and tries again. (Real systems usually compare an explicit `version` column rather than the value itself.)

---

## 5. Race 2 — the last keys

dimitar (session A) and elena (session B) both press *Buy* for Hades II. The application finds the first free key, then claims it:

| Step | Session A (dimitar) | Session B (elena) |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `SELECT min(key_id) FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL;` → **3** | |
| 3 | | the same query → **3** |
| 4 | `UPDATE game_keys SET claimed_by = 6, claimed_at = now() WHERE key_id = 3;` | |
| 5 | | `UPDATE game_keys SET claimed_by = 4, claimed_at = now() WHERE key_id = 3;` **→ waits** |
| 6 | `COMMIT;` | → `UPDATE 1` |
| 7 | | `COMMIT;` |

Both transactions committed. Both customers were charged. **Key 3 now belongs to elena**; dimitar's claim was overwritten, and key 4 is still free. This is the lost update again, on a key instead of a wallet.

### "But lesson 10's claim was a single statement"

```sql
UPDATE game_keys SET claimed_by = :u, claimed_at = now()
WHERE key_id = (SELECT min(key_id) FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL);
```

Run that in A and B at the same time and **the same thing happens**: key 3 ends up with elena, dimitar's claim is overwritten. A single statement is atomic, but it is not automatically *isolated*. The subquery is evaluated once, from B's snapshot, and returns 3. B then waits for A's lock on key 3. When A commits, B re-checks **only its outer `WHERE`** (`key_id = 3`) against the new version of the row — which still matches — and overwrites it. It does not re-run the subquery, and nothing in the `WHERE` says the key must still be free.

That last sentence is the key to the first fix.

**Fix 1 — compare-and-set: put the condition in the `WHERE`.**

```sql
UPDATE game_keys SET claimed_by = 4, claimed_at = now()
WHERE key_id = 3 AND claimed_by IS NULL;
```

After waiting, B re-checks `claimed_by IS NULL` on the committed version, finds it false, and reports **`UPDATE 0`**. B now *knows* it lost; it can try the next key or report "sold out" (lesson 10, Part C: check the row count).

**Fix 2 — lock while you search: `FOR UPDATE`.**

```sql
SELECT key_id FROM game_keys
WHERE game_id = 8 AND claimed_by IS NULL
ORDER BY key_id LIMIT 1
FOR UPDATE;
```

B's search waits on key 3. When A commits, B re-checks key 3, sees it is no longer free, and **moves on to key 4**. If only one key had been left, B would receive **zero rows**: sold out, decided correctly.

**Fix 3 — don't queue at all: `FOR UPDATE SKIP LOCKED`.**

```sql
SELECT key_id FROM game_keys
WHERE game_id = 8 AND claimed_by IS NULL
ORDER BY key_id LIMIT 1
FOR UPDATE SKIP LOCKED;
```

`SKIP LOCKED` ignores rows another transaction has locked. A gets key 3; B, at the same moment, gets **key 4 without waiting**; a third buyer gets **no row**. This is the standard pattern for handing out one of many interchangeable items — stock, tickets, jobs in a work queue. The trade-off: a key locked by a checkout that later rolls back is invisible for that moment, so a buyer might be told "sold out" a fraction of a second too early. For a key drop that is acceptable; for a report it would not be.

The fixed claim, as one statement:

```sql
UPDATE game_keys SET claimed_by = :u, claimed_at = now()
WHERE key_id = (SELECT key_id FROM game_keys
                WHERE game_id = 8 AND claimed_by IS NULL
                ORDER BY key_id LIMIT 1
                FOR UPDATE SKIP LOCKED)
RETURNING key_id;                 -- no row returned ⇒ sold out ⇒ ROLLBACK
```

---

## 6. Race 3 — write skew

The early-access rules say: **at most one key per user**. The application enforces this the obvious way — check, then claim. elena opens the store in two browser tabs and clicks *Buy* in both:

| Step | Session A (tab 1) | Session B (tab 2) |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `SELECT count(*) FROM game_keys WHERE game_id = 8 AND claimed_by = 4;` → 0 ✓ | |
| 3 | | the same check → 0 ✓ |
| 4 | claim **key 3** (`… WHERE key_id = 3 AND claimed_by IS NULL`) → `UPDATE 1` | |
| 5 | | claim **key 4** (`… WHERE key_id = 4 AND claimed_by IS NULL`) → `UPDATE 1` |
| 6 | `COMMIT;` | `COMMIT;` |

elena now holds **both** remaining keys. Nobody waited: A and B wrote **different rows**, so there was no row lock to conflict on, and the compare-and-set conditions were both true. Each transaction was correct given what it saw; together they broke a rule that spans rows. This is **write skew**, and it happens at `READ COMMITTED` **and** at `REPEATABLE READ` — a frozen snapshot does not help, because each snapshot honestly showed zero keys.

### Fix A — `SERIALIZABLE`

Run both tabs with `BEGIN ISOLATION LEVEL SERIALIZABLE`. Steps 1–5 behave the same, but the second `COMMIT` fails:

```
ERROR:  could not serialize access due to read/write dependencies among transactions   (40001)
```

PostgreSQL's `SERIALIZABLE` (*Serializable Snapshot Isolation*) tracks what each transaction **read** as well as what it wrote. A read rows that B then changed, and B read rows that A then changed — a cycle no serial order could produce — so it aborts one of them (the first to commit wins). The retry starts from `BEGIN`, runs the check again, sees **1**, and refuses. `SERIALIZABLE` guarantees that the committed result equals *some* one-at-a-time order of the transactions. The price: more transactions fail and must be retried (sometimes even when no real conflict happened), and there is some tracking overhead.

### Fix B — declare the rule

Lesson 10, Part C asked which unwritten rules a constraint could enforce. This is one:

```sql
ALTER TABLE game_keys
  ADD CONSTRAINT game_keys_one_per_user UNIQUE (game_id, claimed_by);
```

Unclaimed keys all have `claimed_by = NULL`, and `UNIQUE` treats NULLs as distinct (lesson 02), so the free keys do not collide. Now repeat the race at plain `READ COMMITTED`: at step 5, B's claim **waits** — the index already holds A's uncommitted `(8, 4)` entry, and whether B's entry is a duplicate depends on whether A commits. When A commits, B fails with:

```
ERROR:  duplicate key value violates unique constraint "game_keys_one_per_user"   (23505)
```

If A had rolled back instead, B's claim would have succeeded. The constraint is correct at **every** isolation level, needs no retry logic, and protects every application that will ever touch the table. **When a rule can be declared, declare it**; use `SERIALIZABLE` for the rules that cannot.

---

## 7. Locks

You have now met PostgreSQL's row locks. The facts to know:

- `UPDATE` and `DELETE` lock the rows they change. `SELECT … FOR UPDATE` locks the rows it returns. A plain `SELECT` locks nothing.
- **Locks are held until the transaction ends** — not until the statement ends. A lock taken by the first statement of a checkout is held through the last.
- Row lock strengths, weakest to strongest: `FOR KEY SHARE`, `FOR SHARE`, `FOR NO KEY UPDATE` (what an ordinary `UPDATE` takes), `FOR UPDATE`. Shared modes let other sharers in; `FOR UPDATE` excludes everyone who wants a row lock.
- DDL takes **table** locks. `ALTER TABLE` needs an exclusive lock on the whole table, so it waits for every open transaction that has touched the table — and every *new* query on that table queues behind the waiting `ALTER` (Stretch S3). This is why lesson 13's migrations must be planned with care.

**Watching blocking.** From a third session:

```sql
SELECT pid, state, wait_event_type, pg_blocking_pids(pid) AS blocked_by, left(query, 60) AS query
FROM pg_stat_activity
WHERE datname = current_database() AND pid <> pg_backend_pid();
```

A blocked session shows `wait_event_type = Lock` and the pid of the session it is waiting for. The blocker often shows `state = idle in transaction`: a transaction that is open, holding locks, and doing nothing — usually because a person or a program has not sent `COMMIT` yet (lesson 10, §7).

**Not waiting forever.** `SET lock_timeout = '2s';` makes a statement give up with `ERROR: canceling statement due to lock timeout` (`55P03`) instead of waiting indefinitely; `statement_timeout` caps a statement's total run time. Production applications set both.

---

## 8. Deadlocks

ivan owes maria €10 and maria owes ivan €5. They pay each other back at the same moment. A transfer is two updates — debit the sender, credit the receiver:

| Step | Session A (ivan → maria, 10.00) | Session B (maria → ivan, 5.00) |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | debit ivan (`user_id = 1`) — locks ivan | |
| 3 | | debit maria (`user_id = 2`) — locks maria |
| 4 | credit maria — **waits for B** | |
| 5 | | credit ivan — **waits for A** |

```
      A ──── waits for maria's row (held by) ───► B
      ▲                                          │
      └──── waits for ivan's row (held by) ──────┘
```

Neither can ever proceed. This is a **deadlock**. PostgreSQL checks for cycles when a lock wait exceeds `deadlock_timeout` (1 s by default), and aborts one of the transactions:

```
ERROR:  deadlock detected                          (SQLSTATE 40P01)
DETAIL: Process … waits for ShareLock on transaction …; blocked by process ….
```

The other transaction continues as if nothing happened. When you type the steps by hand, the victim is normally the session whose wait **closed the cycle** (B at step 5): A's transfer commits (ivan 40.00, maria 30.00) and B's transfer must be retried.

Deadlocks are not database bugs; they are a consequence of locking, and the application's design decides how often they occur. The main cure is a **consistent lock order**: every transaction that locks several rows locks them in the same order — for example, by ascending `user_id`:

```sql
BEGIN;
SELECT user_id FROM users WHERE user_id IN (1, 2) ORDER BY user_id FOR UPDATE;  -- lock both, in id order
UPDATE users SET wallet_eur = wallet_eur - 10 WHERE user_id = 1;
UPDATE users SET wallet_eur = wallet_eur + 10 WHERE user_id = 2;
COMMIT;
```

Now B's first `SELECT … FOR UPDATE` simply waits behind A; when A commits, B goes ahead. Both transfers succeed (ivan 45.00, maria 25.00). Short transactions help too: the shorter locks are held, the smaller the window for a cycle.

---

## 9. Retries — and retry storms

Some errors mean "**this interleaving failed; the same transaction might succeed if you run it again**":

| SQLSTATE | Meaning | Retry? |
|---|---|---|
| `40001` | serialization failure (`REPEATABLE READ` / `SERIALIZABLE` conflict) | **Yes** — the whole transaction |
| `40P01` | deadlock detected | **Yes** — the whole transaction |
| `55P03` | lock timeout | Maybe, after a pause |
| `23505`, `23514`, … | unique / check violation | **No** — this is the business answer ("you already have a key", "insufficient funds") |

Retrying means **re-running the whole transaction from `BEGIN`**, including its reads: the old reads are exactly what went stale. Because the failed attempt was rolled back completely (lesson 10), re-running it is safe. In outline:

```
for attempt in 1 .. 5:
    try:
        BEGIN … all reads and writes … COMMIT
        return success
    on SQLSTATE 40001 or 40P01:
        ROLLBACK
        wait a random time between 0 and (50 ms × 2^attempt)     -- exponential backoff with jitter
give up: tell the user "busy, please try again"
```

Two details matter as much as the loop itself:

- **Backoff with jitter.** If a hundred clients fail at the same moment and all retry immediately, they collide again at the same moment. Waiting a *random*, growing time spreads them out.
- **A cap.** Unlimited retries turn a slowdown into an outage.

**Hot rows and retry storms.** Imagine the storefront kept a `keys_left` counter on the `games` row and every checkout did `UPDATE games SET keys_left = keys_left - 1`. Correct — but every checkout in the world now queues for **one row lock**, so the transactions execute strictly one at a time. Under launch-day load the queue grows, waits exceed timeouts, clients retry instantly, the extra load makes the queue grow faster, and the system collapses even though no single query is slow. This failure mode has taken down large production systems. The defences are design decisions: avoid a single hot row (count the free rows in `game_keys` instead of maintaining a counter; split a counter across several rows), keep transactions short, retry with backoff and jitter, and limit retries.

---

## 10. Choosing a strategy

| Situation | First choice | Alternatives |
|---|---|---|
| Change a number relative to its current value (wallet, stock) | **Atomic `UPDATE … SET x = x ± n`** plus a `CHECK` | — |
| Read a row, decide, write the same row | **Compare-and-set** (`WHERE … AND <still as read>`) and check the row count | `SELECT … FOR UPDATE`; `REPEATABLE READ` + retry |
| Take one of many interchangeable items | **`FOR UPDATE SKIP LOCKED`** | `FOR UPDATE` (queues) |
| A rule spanning several rows | **Declare it** (`UNIQUE`, FK, `CHECK`) | `SERIALIZABLE` + retry |
| Lock several rows | **Lock in a consistent order** | keep transactions short; retry on `40P01` |
| A multi-query report that must be self-consistent | **`REPEATABLE READ`** | — |

Whatever you choose, the evidence of competence is the same: write down the dangerous interleaving, **reproduce** it with two sessions, apply the fix, and **reproduce the same interleaving again** to show it is now harmless.

---

## Key terms

- **Race condition / interleaving** — a bug that depends on the order in which concurrent steps happen.
- **MVCC** — every update creates a new row version (`xmin`/`xmax`); readers see the versions in their snapshot; readers and writers don't block each other.
- **Snapshot** — the set of committed transactions a statement (RC) or transaction (RR/SER) can see.
- **Isolation level** — `READ COMMITTED` (default) / `REPEATABLE READ` / `SERIALIZABLE`: how many anomalies are excluded.
- **Lost update / write skew** — an overwritten concurrent change / a rule broken by two individually correct writes to different rows.
- **Row lock, `FOR UPDATE`, `SKIP LOCKED`** — held until transaction end; take it explicitly when reading; skip rows others hold.
- **Compare-and-set (optimistic concurrency)** — write only if the row is still as you read it; `UPDATE 0` means you lost.
- **Deadlock** — a cycle of lock waits; PostgreSQL aborts one transaction (`40P01`).
- **Serialization failure** — `40001`; the transaction must be retried from the start.
- **Backoff with jitter** — retry after a random, growing delay to avoid retry storms.

## Common misconceptions this lesson targets

1. *"It's in a transaction, so it's safe."* — Atomic is not the same as isolated. Every race in this lesson ran inside transactions.
2. *"A single SQL statement can't race."* — Lesson 10's one-statement key claim double-sold key 3.
3. *"`SELECT` locks the rows it reads."* — Under MVCC a plain `SELECT` locks nothing and waits for nothing; only `FOR UPDATE`/`FOR SHARE` lock.
4. *"Inside a transaction, the data stays still."* — Only from `REPEATABLE READ` up. The default, `READ COMMITTED`, takes a new snapshot per statement.
5. *"`REPEATABLE READ` prevents every anomaly."* — Write skew passes straight through it.
6. *"`SERIALIZABLE` makes transactions wait in line."* — They still run concurrently; conflicts are detected and one transaction **fails**. The application must retry.
7. *"A deadlock hangs forever / is a database bug."* — It is detected within about a second and one side gets `40P01`. Lock ordering is the application's job.
8. *"On failure, just retry immediately until it works."* — Synchronised instant retries cause retry storms. Back off, add jitter, cap the attempts, and never retry a business-rule violation.

---

**Next:** Module 5 — *Databases in applications*, starting with lesson 12: drivers and parameterized SQL. Everything in Module 4 was typed by hand into psql. Next, application code runs these transactions: it reads `RETURNING` values and affected-row counts, recognises SQLSTATEs such as `40001` and `23505`, implements the retry loop, and builds queries in a way that rules out SQL injection.
