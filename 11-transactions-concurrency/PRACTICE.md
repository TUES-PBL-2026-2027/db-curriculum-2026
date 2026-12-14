# Lesson 11 — Practice

**Module 4 · Concurrency, Isolation, Locks, and Deadlocks**

> **Predict → Run → Explain.** Every task is an interleaving of two sessions. Before **each step**, predict one of three outcomes — **returns** (and with what), **waits** (blocks), or **errors** (and which SQLSTATE) — and predict the final data. Run the steps **strictly in the order given**, one at a time, alternating terminals. Where your prediction was wrong, explain why before moving on. Write the prediction down first — the effort of predicting is what makes the answer stick.

## Setup

Open **two** terminals (a third is useful for Part E). In each:

```bash
psql -d storefront
```

Label them so you never type into the wrong one:

```sql
\set PROMPT1 'A %/%R%x%# '        -- in the first terminal
\set PROMPT1 'B %/%R%x%# '        -- in the second
```

Reset to a clean Stage 11 before **every part** (run in either terminal while the other has no open transaction):

```sql
\i 11-transactions-concurrency/setup.sql
```

*(Or from the shell: `psql -d storefront -f 11-transactions-concurrency/setup.sql`.)* Check the starting state:

```sql
SELECT username, wallet_eur FROM users ORDER BY user_id;
SELECT key_id, key_code, claimed_by FROM game_keys ORDER BY key_id;
```

> **If a step hangs**, that is usually the point — it is *waiting*. Don't press Ctrl-C; do the next step in the other session.

---

## Part A — Snapshots and isolation levels

**A1. Non-repeatable read.**

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` | |
| 2 | `SELECT count(*), round(avg(rating),2) FROM reviews WHERE game_id = 5;` | |
| 3 | | `INSERT INTO reviews (review_id, user_id, game_id, rating, body) VALUES (12, 6, 5, 1, 'Too hard.');` |
| 4 | `SELECT count(*), round(avg(rating),2) FROM reviews WHERE game_id = 5;` | |
| 5 | `COMMIT;` | |

Predict steps 2 and 4. Which anomaly is this?

**A2.** *Reset.* Repeat A1 with step 1 changed to `BEGIN ISOLATION LEVEL REPEATABLE READ;`, and add step 6: run the `SELECT` once more in A after the `COMMIT`. Predict steps 2, 4 and 6. When is A's snapshot taken, and when does it end?

**A3. Readers and writers.** *Reset.*

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` | |
| 2 | `SELECT sum(wallet_eur) FROM users;` | |
| 3 | | `UPDATE users SET wallet_eur = wallet_eur + 1 WHERE user_id = 1;` |
| 4 | `SELECT sum(wallet_eur) FROM users;` | |
| 5 | `COMMIT;` | |
| 6 | `SELECT sum(wallet_eur) FROM users;` | |

Did B wait at step 3 for A's open transaction? Why not? Predict all three sums.

**A4. Peek at MVCC.** *Reset.* Run in A: `BEGIN; UPDATE users SET wallet_eur = wallet_eur + 100 WHERE user_id = 1;` and then in **both** sessions: `SELECT xmin, xmax, wallet_eur FROM users WHERE user_id = 1;` Also run `SELECT pg_current_xact_id();` in A. Explain the `xmin`/`xmax` values each session sees and why they see different wallets. Then `ROLLBACK` in A.

---

## Part B — The lost update

ivan has €50.00. Session A tops up €20.00; session B pays €9.99. The correct final balance is **60.01**.

**B1. Read, compute, write.** *Reset.*

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `SELECT wallet_eur FROM users WHERE user_id = 1;` | |
| 3 | | `SELECT wallet_eur FROM users WHERE user_id = 1;` |
| 4 | `UPDATE users SET wallet_eur = 70.00 WHERE user_id = 1;` | |
| 5 | | `UPDATE users SET wallet_eur = 40.01 WHERE user_id = 1;` |
| 6 | `COMMIT;` | |
| 7 | | `COMMIT;` |

Predict each step (does step 5 wait?) and the final balance. Did anyone get an error? Whose money was lost?

**B2. Atomic update.** *Reset.* Replace steps 2–5 with: A `UPDATE users SET wallet_eur = wallet_eur + 20.00 WHERE user_id = 1;` then B `UPDATE users SET wallet_eur = wallet_eur - 9.99 WHERE user_id = 1;`. Predict whether B waits and the final balance. Explain exactly what B does when it stops waiting.

**B3. Lock before reading.** *Reset.* Repeat B1, but add `FOR UPDATE` to both `SELECT`s (steps 2 and 3). Step 4 stays; after A's `COMMIT`, B writes the value its `SELECT` returned minus 9.99. Predict at which step B waits, what its `SELECT` finally returns, and the final balance.

**B4. Let the database refuse.** *Reset.* Repeat B1 exactly, but start both transactions with `BEGIN ISOLATION LEVEL REPEATABLE READ;`. Predict step 5 after A commits, and what B's `COMMIT` prints. What must B's application do now? Do it by hand: retry B's whole transaction (read, compute, write, commit) and check the final balance.

**B5. Compare-and-set.** *Reset.* No `BEGIN` this time (autocommit). Both sessions read the wallet (50.00). Then A runs `UPDATE users SET wallet_eur = 70.00 WHERE user_id = 1 AND wallet_eur = 50.00;` and B runs `UPDATE users SET wallet_eur = 40.01 WHERE user_id = 1 AND wallet_eur = 50.00;`. Predict both results. What does B's result tell it, and what should B do next?

---

## Part C — The last keys

Keys 3 and 4 are free. dimitar (id 6) buys in A, elena (id 4) in B.

**C1. Find, then claim.** *Reset.*

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `SELECT min(key_id) FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL;` | |
| 3 | | the same `SELECT` |
| 4 | `UPDATE game_keys SET claimed_by = 6, claimed_at = now() WHERE key_id = 3;` | |
| 5 | | `UPDATE game_keys SET claimed_by = 4, claimed_at = now() WHERE key_id = 3;` |
| 6 | `COMMIT;` | |
| 7 | | `COMMIT;` |

Predict each step and the final `game_keys`. Who owns key 3? What do dimitar and elena each *believe* happened?

**C2. Lesson 10's one-statement claim.** *Reset.* Each session runs `BEGIN;` and then this (A with `6`, B with `4`), A first:
```sql
UPDATE game_keys SET claimed_by = 6, claimed_at = now()
WHERE key_id = (SELECT min(key_id) FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL);
```
Then A `COMMIT;`, then B `COMMIT;`. Predict B's result and the final keys. Many people predict this one wrong — explain why it is *not* safe, using what B re-checks after it stops waiting.

**C3. Compare-and-set.** *Reset.* Repeat C1 but add `AND claimed_by IS NULL` to both `UPDATE`s (steps 4 and 5). Predict step 5's result after A commits. What should B's application do with that result?

**C4. Lock while searching.** *Reset.* Repeat C1, but steps 2 and 3 become:
```sql
SELECT key_id FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL
ORDER BY key_id LIMIT 1 FOR UPDATE;
```
Predict at which step B waits and which key B's `SELECT` returns after A commits. Then: *reset*, have petar take key 4 first (`UPDATE game_keys SET claimed_by = 5, claimed_at = now() WHERE key_id = 4;`), and repeat. What does B's `SELECT` return now, and what does that mean for elena?

**C5. Skip the queue.** *Reset.* Use three sessions (open a third, C). Each runs `BEGIN;` and then:
```sql
SELECT key_id FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL
ORDER BY key_id LIMIT 1 FOR UPDATE SKIP LOCKED;
```
in the order A, B, C. Predict each result and whether anyone waits. Then `ROLLBACK` all three. When is `SKIP LOCKED` the right tool, and what is its trade-off?

**C6. Fix the checkout.** Rewrite lesson 10's four-statement checkout (THEORY §1 of lesson 10) so that it is safe when many buyers run it concurrently. Then **prove it**: run your version for dimitar in A and elena in B at the same time (interleave the statements), and then a third time for maria while no key is left. Show the final `game_keys`, wallets, and `purchases`.

---

## Part D — Write skew: one key per user

The rule: *at most one key per user per game.* elena (id 4) clicks *Buy* in two tabs.

**D1.** *Reset.*

| Step | Session A (tab 1) | Session B (tab 2) |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `SELECT count(*) FROM game_keys WHERE game_id = 8 AND claimed_by = 4;` | |
| 3 | | the same `SELECT` |
| 4 | `UPDATE game_keys SET claimed_by = 4, claimed_at = now() WHERE key_id = 3 AND claimed_by IS NULL;` | |
| 5 | | `UPDATE game_keys SET claimed_by = 4, claimed_at = now() WHERE key_id = 4 AND claimed_by IS NULL;` |
| 6 | `COMMIT;` | |
| 7 | | `COMMIT;` |

Predict each step — does anyone wait? — and how many keys elena holds. Why did the compare-and-set from C3 not help?

**D2.** *Reset.* Repeat with `BEGIN ISOLATION LEVEL REPEATABLE READ;`. Predict the outcome before running. Why doesn't a frozen snapshot help?

**D3.** *Reset.* Repeat with `BEGIN ISOLATION LEVEL SERIALIZABLE;`. Predict which step fails, with what SQLSTATE. Then retry B's transaction by hand from `BEGIN` (still `SERIALIZABLE`): what does its check return now, and what should the application tell elena?

**D4. Declare the rule.** *Reset.* Add the constraint:
```sql
ALTER TABLE game_keys ADD CONSTRAINT game_keys_one_per_user UNIQUE (game_id, claimed_by);
```
Why does this not fail on the two free keys, which both have `claimed_by = NULL`? (Lesson 02.) Now repeat D1 at the default `READ COMMITTED`. Predict step 5 (does it wait? why?) and what happens to B after A's `COMMIT`.

**D5.** *Reset*, add the constraint again, and repeat D4 — but at step 6 A runs `ROLLBACK;` instead of `COMMIT;`. Predict B's outcome. What does this tell you about why B had to wait in D4?

---

## Part E — Blocking and deadlocks

**E1. Watch a blocked session.** *Reset.* A: `BEGIN; UPDATE users SET wallet_eur = wallet_eur - 10 WHERE user_id = 1;`. B: `UPDATE users SET wallet_eur = wallet_eur + 1 WHERE user_id = 1;` (it waits). In a third session, run:
```sql
SELECT pid, state, wait_event_type, pg_blocking_pids(pid) AS blocked_by, left(query, 60) AS query
FROM pg_stat_activity
WHERE datname = current_database() AND pid <> pg_backend_pid();
```
Predict the `state` of A's backend and B's `blocked_by`. Then `ROLLBACK` in A and watch B.

**E2. The deadlock.** *Reset.* ivan pays maria €10 (A); maria pays ivan €5 (B).

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` | `BEGIN;` |
| 2 | `UPDATE users SET wallet_eur = wallet_eur - 10 WHERE user_id = 1;` | |
| 3 | | `UPDATE users SET wallet_eur = wallet_eur - 5 WHERE user_id = 2;` |
| 4 | `UPDATE users SET wallet_eur = wallet_eur + 10 WHERE user_id = 2;` | |
| 5 | | `UPDATE users SET wallet_eur = wallet_eur + 5 WHERE user_id = 1;` |
| 6 | `COMMIT;` | `COMMIT;` |

Predict: which steps wait, how long until something happens at step 5, which session gets an error (SQLSTATE?), what each `COMMIT` prints, and the final wallets of ivan and maria. Draw the wait-for graph at step 5.

**E3. Fix it with lock ordering.** *Reset.* Both transfers now start, right after `BEGIN`, with
```sql
SELECT user_id FROM users WHERE user_id IN (1, 2) ORDER BY user_id FOR UPDATE;
```
and then do their two updates. Interleave them as in E2. Predict where B waits and the final wallets once both commit.

---

## Part F — Timeouts and retries

**F1.** *Reset.* A: `BEGIN; UPDATE users SET wallet_eur = wallet_eur + 1 WHERE user_id = 1;`. B: `SET lock_timeout = '2s';` then `UPDATE users SET wallet_eur = wallet_eur - 1 WHERE user_id = 1;`. Predict B's result and SQLSTATE. Then `ROLLBACK` in A. Why do production applications set `lock_timeout`?

**F2.** Classify each error as **retry the transaction** / **don't retry, report to the user** / **depends**, with one sentence each: `40001`, `40P01`, `23505` on `game_keys_one_per_user`, `23514` on `users_wallet_eur_check`, `55P03`, `25P02`.

**F3.** Write (in pseudocode or a language you know) a retry loop around the checkout from C6. Include: what is inside the retried block, which SQLSTATEs trigger a retry, how long it waits, and when it gives up.

---

## Stretch (optional)

**S1. The hot row.** A teammate proposes a `keys_left integer` column on `games`, decremented by every checkout (`UPDATE games SET keys_left = keys_left - 1 WHERE game_id = 8 AND keys_left > 0`). Is it *correct* under concurrency? What happens to throughput on launch day, when 10,000 people press *Buy* in the same second? Explain how a slowdown can turn into an outage once clients retry immediately on timeout, and propose a design without the hot row.

**S2. Optimistic locking with a version column.** Design a `version integer` column for `users` and rewrite B5 so that every wallet change is `… SET wallet_eur = …, version = version + 1 WHERE user_id = 1 AND version = <what I read>`. Why is a version column better than comparing the balance itself? (Hint: what if the balance goes 50 → 70 → 50 in between?)

**S3. The DDL queue.** *Reset.* A: `BEGIN; SELECT count(*) FROM users;` (leave it open). B: `ALTER TABLE users ADD COLUMN nickname text;`. Third session C: `SELECT count(*) FROM users;`. Predict who waits for whom (check with the E1 query), then `COMMIT` A. Why does C — a plain read — wait, even though readers never block readers? What does this mean for running a migration (lesson 13) on a busy database?

**S4.** PostgreSQL runs `READ UNCOMMITTED` as `READ COMMITTED`. Using what you know about MVCC, explain why offering real dirty reads would gain PostgreSQL nothing.
