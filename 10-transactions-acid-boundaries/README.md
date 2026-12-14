# Lesson 10 — ACID and Transaction Boundaries

**Module 4 · Transactions and concurrency**

## Objectives

- Explain why a business operation ("buy a game") is several statements that must succeed or fail **together**, and what autocommit does to them.
- Use `BEGIN` / `COMMIT` / `ROLLBACK`, and recognise an **aborted** transaction (after an error, `COMMIT` rolls back).
- State what each letter of **ACID** promises and what it does not; see why **consistency** only covers declared rules.
- Check results, not just errors: `UPDATE 0` is a success that can still break the business.
- Recover from an expected failure with **savepoints**; know what a rollback does *not* undo (identity values, `now()`, the outside world) and that PostgreSQL DDL *is* transactional.
- Choose a **transaction boundary**: one business operation, no waiting inside.

## Start here

1. Read **`THEORY.md`**.
2. Load the Stage-10 database: `psql -d storefront -f 10-transactions-acid-boundaries/setup.sql`.
3. Work through **`PRACTICE.md`** — predict what each statement prints *and* what the psql prompt looks like (`=#`, `=*#`, `=!#`). Part F needs a second terminal.
4. **Verify as you go:** run each query and compare the real output with your prediction; when they differ, work out why (re-read `THEORY.md`). Worked solutions are kept by your teacher.

## Files

| File | For |
|---|---|
| `THEORY.md` | Reading |
| `PRACTICE.md` | Hands-on tasks (one session, plus two sessions in Part F) |
| `setup.sql` | Stage-10 storefront DB: adds `users.wallet_eur` (with `CHECK >= 0`), the `game_keys` table (a limited Hades II early-access drop of 4 keys), and an identity on `purchases.purchase_id` |

## Prerequisites

Lessons 01–09, especially: the "no undo button" warning (01) and the select-first habit (02), which transactions replace; constraints (02, 04), which are what make a failing step fail; capturing the price paid (05), which the checkout does. This is the **first lesson of Module 4**; lesson 11 runs these transactions concurrently.
