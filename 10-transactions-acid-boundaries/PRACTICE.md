# Lesson 10 — Practice

**Module 4 · ACID and Transaction Boundaries**

> **Predict → Run → Explain.** For every task, write down what you expect **before** you run it: which statements succeed, what the psql prompt shows, and what the data looks like afterwards. Then run, compare, and explain any difference. Write the prediction down first — the effort of predicting is what makes the answer stick.

## Setup

```bash
psql -d storefront -f 10-transactions-acid-boundaries/setup.sql     # loads Stage 10 (re-run to reset at any time)
psql -d storefront
```

Stage 10 is Stage 9 plus `users.wallet_eur`, the `game_keys` table (4 unclaimed Hades II early-access keys), and an identity on `purchases.purchase_id`. Look before you start:

```sql
SELECT username, wallet_eur FROM users ORDER BY user_id;
SELECT * FROM game_keys;
\d purchases
```

Throughout, the **audit query** below shows what a checkout did to one user. Keep it handy (replace `3` with the user you are checking):

```sql
SELECT u.username, u.wallet_eur,
       (SELECT count(*) FROM purchases p WHERE p.user_id = u.user_id)  AS purchases,
       (SELECT count(*) FROM game_keys k WHERE k.claimed_by = u.user_id) AS keys
FROM users u WHERE u.user_id = 3;
```

---

## Part A — The undo button

**A1.** Predict the result of each `SELECT` and what the prompt looks like on each line, then run:
```sql
BEGIN;
DELETE FROM reviews;
SELECT count(*) FROM reviews;
SELECT title, n_reviews FROM game_ratings WHERE title = 'Hades';
ROLLBACK;
SELECT count(*) FROM reviews;
```
Why does the view `game_ratings` show the deletion while the transaction is still open? What did `ROLLBACK` restore?

**A2.** Lesson 01's other nightmare: `UPDATE games SET price_eur = 0;`. Run it inside a transaction, check `SELECT title, price_eur FROM games;`, then undo it. Write down the *exact* sequence of commands you used. Then rewrite lesson 02's select-first habit as a four-step transactional habit.

---

## Part B — Atomicity: the checkout

The four-statement checkout from THEORY §1 is below for user **georgi (id 3)**, who has €5.00. Hades II costs €29.99.

```sql
INSERT INTO purchases (user_id) VALUES (3) RETURNING purchase_id \gset
INSERT INTO purchase_items (purchase_id, game_id, price_paid_eur)
SELECT :purchase_id, game_id, price_eur FROM games WHERE game_id = 8;
UPDATE game_keys SET claimed_by = 3, claimed_at = now()
WHERE key_id = (SELECT min(key_id) FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL);
UPDATE users SET wallet_eur = wallet_eur - (SELECT price_eur FROM games WHERE game_id = 8)
WHERE user_id = 3;
```

**B1. Without a transaction.** Predict which of the four statements succeed. Then predict the audit query's output (wallet, purchases, keys) and `SELECT * FROM game_revenue WHERE game_id = 8;`. Run all four statements (no `BEGIN`), then both queries. Describe in one sentence what the business has just lost.

*Reset:* `psql -d storefront -f 10-transactions-acid-boundaries/setup.sql`

**B2. With a transaction.** Run the same four statements between `BEGIN;` and `COMMIT;`, but add one extra line after the failing `UPDATE`:
```sql
SELECT wallet_eur FROM users WHERE user_id = 3;
```
Predict: (a) what that `SELECT` does, (b) what the prompt looks like, (c) what psql prints for `COMMIT`, and (d) the audit query afterwards. Run and explain each one.

**B3. The happy path.** *Without resetting*, run the checkout for **dimitar (id 6, €30.00)** inside `BEGIN … COMMIT`. Before running, predict: the `purchase_id` dimitar receives (careful — think about what B2 did), dimitar's wallet afterwards, which `key_id` he receives, and the total revenue `SELECT sum(price_paid_eur) FROM purchase_items;` (it was 285.90).

---

## Part C — Consistency is a partnership

*Reset first.*

**C1. Sold out.** The publisher pulls the drop: `DELETE FROM game_keys WHERE claimed_by IS NULL;`. Now **elena (id 4, €100.00)** runs the checkout inside `BEGIN … COMMIT` (change every `3` to `4`). Predict the output line of *each* statement — especially the key claim — and whether `COMMIT` succeeds. Run it, then run the audit query for elena. Is the database "consistent"? Is the business?

**C2.** *Reset*, pull the drop again, and redo C1 — but this time act like a careful program: read each statement's result, and as soon as one is not what the operation needs, end the transaction the right way. Which line did you react to, and what did you type? Audit elena afterwards.

**C3.** List three rules the storefront obviously has but the Stage-10 schema does **not** enforce (hint: one is about keys and purchases, one about keys per user). For each, say whether a constraint could enforce it and, if so, roughly what kind (`CHECK`, `UNIQUE`, `FOREIGN KEY`).

---

## Part D — Savepoints

*Reset first.*

**D1. The double-click cart.** Run the cart from THEORY §5 for **elena**: a header, then Hades II, then Hades II again, then Minecraft, with a savepoint before each line. Finish it with the key claim and this charge:
```sql
UPDATE users SET wallet_eur = wallet_eur -
       (SELECT sum(price_paid_eur) FROM purchase_items WHERE purchase_id = :purchase_id)
WHERE user_id = 4;
COMMIT;
```
Predict the error, what you must type to continue, the lines that end up in `purchase_items` for this purchase, and elena's final wallet. Run and verify.

**D2.** Same cart for **ivan (id 1)**, with Minecraft, Minecraft, Half-Life 2 — and **no savepoints**. Predict what happens to the Half-Life 2 line and what `COMMIT` prints. What is saved in the end?

**D3.** Predict petar's wallet after this, then run it:
```sql
BEGIN;
SAVEPOINT s;
UPDATE users SET wallet_eur = 999 WHERE user_id = 5;
RELEASE SAVEPOINT s;
ROLLBACK;
SELECT wallet_eur FROM users WHERE user_id = 5;
```
What does this show about whether a released savepoint "saves" anything?

**D4. psql's safety net.** Run `\set ON_ERROR_ROLLBACK interactive`, then:
```sql
BEGIN;
UPDATE users SET wallet_eur = wallet_eur + 10 WHERE user_id = 5;
UPDATE usres SET wallet_eur = 0;          -- typo
SELECT wallet_eur FROM users WHERE user_id = 5;
COMMIT;
```
Predict each result. Then run `\set ON_ERROR_ROLLBACK off` and repeat. Explain the difference using the word *savepoint*.

---

## Part E — Outside the transaction

*Reset first.*

**E1. Identity gaps.** Predict both ids:
```sql
SELECT max(purchase_id) FROM purchases;
BEGIN;
INSERT INTO purchases (user_id) VALUES (5) RETURNING purchase_id;
ROLLBACK;
INSERT INTO purchases (user_id) VALUES (5) RETURNING purchase_id;
```
Why does PostgreSQL not give the rolled-back id back? Is a gap in `purchase_id` a bug?

**E2. Frozen time.** Predict whether `now()` and `clock_timestamp()` differ in the second `SELECT`:
```sql
BEGIN;
SELECT now(), clock_timestamp();
SELECT pg_sleep(2);
SELECT now(), clock_timestamp();
COMMIT;
```
For a checkout that writes `purchased_at` and `claimed_at`, which one do you want, and why?

**E3. Transactional DDL.** Predict the last two results:
```sql
BEGIN;
ALTER TABLE users DROP COLUMN email;
\d users
DROP VIEW game_revenue;
ROLLBACK;
\d users
SELECT count(*) FROM game_revenue;
```

---

## Part F — A first look at isolation (two sessions)

Open a **second** terminal with `storefront`. Call the first one **A** and the second **B**. Run the steps strictly in order; predict each result before running it.

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN;` | |
| 2 | `UPDATE users SET wallet_eur = wallet_eur + 100 WHERE user_id = 1;` | |
| 3 | `SELECT wallet_eur FROM users WHERE user_id = 1;` | |
| 4 | | `SELECT wallet_eur FROM users WHERE user_id = 1;` |
| 5 | | `UPDATE users SET wallet_eur = wallet_eur - 1 WHERE user_id = 1;` |
| 6 | `COMMIT;` | *(watch B)* |
| 7 | | `SELECT wallet_eur FROM users WHERE user_id = 1;` |

**F1.** Why do A and B disagree at steps 3 and 4? Which ACID letter is this?

**F2.** What happened to B at step 5, and what released it? Final balance at step 7?

---

## Stretch (optional)

**S1. Boundary review.** A teammate writes this checkout handler. Find at least three problems with *where* the transaction starts and ends, and rewrite the order of steps:
```
BEGIN
  show "Confirm purchase?" dialog and wait for the user's click
  INSERT purchase, INSERT line
  call the payment provider's HTTP API (takes 0.5–30 s)
  UPDATE game_keys ... claim
  send "thanks for your order" e-mail
  UPDATE users ... charge wallet
COMMIT
```

**S2. One statement, one transaction.** Data-modifying CTEs let the whole checkout be a single statement, which is atomic even in autocommit:
```sql
WITH k AS (
    UPDATE game_keys SET claimed_by = 4, claimed_at = now()
    WHERE key_id = (SELECT min(key_id) FROM game_keys WHERE game_id = 8 AND claimed_by IS NULL)
    RETURNING key_id
), p AS (
    INSERT INTO purchases (user_id) SELECT 4 FROM k RETURNING purchase_id
), i AS (
    INSERT INTO purchase_items (purchase_id, game_id, price_paid_eur)
    SELECT p.purchase_id, g.game_id, g.price_eur FROM p, games g WHERE g.game_id = 8
    RETURNING price_paid_eur
)
UPDATE users SET wallet_eur = wallet_eur - (SELECT price_paid_eur FROM i)
WHERE user_id = 4 AND EXISTS (SELECT 1 FROM i)
RETURNING wallet_eur;
```
Run it once (predict elena's new balance). Then pull the drop (`DELETE FROM game_keys WHERE claimed_by IS NULL;`) and run it for **maria** (change both `4`s to `2`). Predict what is inserted and charged. Why does this version fail safely when C1's version did not?

**S3. Pull the plug.** In session A: `BEGIN; UPDATE users SET wallet_eur = 0;` — then close the terminal window (or kill `psql`). In session B, check the wallets. What happened to A's transaction, and which ACID letter guaranteed it?

**S4.** Run `SHOW synchronous_commit;` and read THEORY §8. Describe a storefront table where `synchronous_commit = off` for its writes would be an acceptable trade, and one where it would not.
