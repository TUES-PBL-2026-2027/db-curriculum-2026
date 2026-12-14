# Lesson 11 — Concurrency, Isolation, Locks, and Deadlocks

**Module 4 · Transactions and concurrency**

## Objectives

- Explain why a transaction that is correct alone can be wrong when two run concurrently; write the dangerous **interleaving** as a timeline.
- Describe **MVCC**: row versions, snapshots, and why readers and writers don't block each other while writers of the same row do.
- Name the anomalies (non-repeatable read, phantom, **lost update**, **write skew**) and which **isolation level** allows which.
- **Reproduce** a lost update, a double-sold key and a write skew with two sessions, then fix each one: atomic `UPDATE`, compare-and-set, `SELECT … FOR UPDATE`, `SKIP LOCKED`, a `UNIQUE` constraint, or `SERIALIZABLE`.
- Diagnose **blocking** (`pg_stat_activity`, `pg_blocking_pids`), produce and prevent a **deadlock**, and decide which errors to **retry** (with backoff and jitter) and which not.

## Start here

1. Read **`THEORY.md`**.
2. Load the Stage-11 database: `psql -d storefront -f 11-transactions-concurrency/setup.sql`.
3. Open **two** terminals (three for some tasks) and work through **`PRACTICE.md`**: predict *returns / waits / errors* for every step before you run it.
4. **Verify as you go:** run each query and compare the real output with your prediction; when they differ, work out why (re-read `THEORY.md`). Worked solutions are kept by your teacher.

## Files

| File | For |
|---|---|
| `THEORY.md` | Reading |
| `PRACTICE.md` | Two-session interleaving tasks (predict each step) |
| `setup.sql` | Stage-11 storefront DB: **same schema as Stage 10**. ivan and maria have bought Hades II early access, so keys 3 and 4 are the **last two**; the "one key per user" rule is still undeclared (you add it in Part D) |

## Prerequisites

Lesson 10 (transactions, the aborted state, checking `UPDATE 0`, the checkout operation) is essential. Also: `UNIQUE` and NULLs (02) — it makes the Part D fix work; foreign keys (04). This is the **final lesson of Module 4**; next is Module 5 (databases in applications).
