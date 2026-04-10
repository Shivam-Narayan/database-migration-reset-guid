# Database Migration Reset Guide

This guide walks through safely resetting the database and rebuilding it from scratch using Alembic migrations. Follow the steps in order — each step unblocks the next.

---

## Prerequisites

- Docker Compose is running (`docker compose ps` should show healthy services)
- You have access to the `.env` file at the project root
- `scripts/migration.sh` exists and is executable

---

## Step 1 — Check the Current Migration Revision

Confirm which Alembic revision the database is currently on:

```bash
docker compose exec backend-core alembic current
```

---

## Step 2 — Inspect the Full Migration Chain

Review the complete migration history to understand the upgrade/downgrade path:

```bash
docker compose exec backend-core alembic history --verbose
```

---

## Step 3 — Find Database Credentials

Locate the Postgres connection details in your environment file:

```bash
grep -E "POSTGRES|DATABASE" .env
```

Note the values for `POSTGRES_USER`, `POSTGRES_DB`, and `POSTGRES_PASSWORD` — you'll need them for the `psql` commands below. The examples in this guide use:

| Variable | Example value |
|---|---|
| User | `dbuser` |
| Database | `assistcx` |

Update the commands below if your values differ.

---

## Step 4 — List All Tables Currently in the Database

Get a snapshot of the current schema state:

```bash
docker compose exec postgres psql -U dbuser -d assistcx -t -c \
  "SELECT tablename FROM pg_tables WHERE schemaname='public' ORDER BY tablename;"
```

---

## Step 5 — Drop the Blocking `connections` Table

The `connections` table has foreign-key dependencies that will block the Alembic downgrade. Drop it first:

```bash
docker compose exec postgres psql -U dbuser -d assistcx -c \
  "DROP TABLE IF EXISTS connections CASCADE;"
```

> **Why `CASCADE`?** It automatically drops any dependent views or constraints, preventing errors from referencing objects.

---

## Step 6 — Drop Remaining Orphaned Tables

These tables are no longer tracked by Alembic and must be removed manually before the downgrade can proceed:

```bash
docker compose exec postgres psql -U dbuser -d assistcx -c "
DROP TABLE IF EXISTS event_inbox CASCADE;
DROP TABLE IF EXISTS task_sources CASCADE;
DROP TABLE IF EXISTS tool_bindings CASCADE;
DROP TABLE IF EXISTS checkpoints CASCADE;
DROP TABLE IF EXISTS checkpoint_blobs CASCADE;
DROP TABLE IF EXISTS checkpoint_writes CASCADE;
DROP TABLE IF EXISTS checkpoint_migrations CASCADE;
DROP TABLE IF EXISTS attachments_backup CASCADE;
"
```

---

## Step 7 — Run the Alembic Downgrade

With the blocking tables removed, roll back one revision:

```bash
docker compose exec backend-core alembic downgrade -1
```

To downgrade all the way to an empty schema (before the first migration), use:

```bash
docker compose exec backend-core alembic downgrade base
```

---

## Step 8 — Verify the Database Is Clean

Only `alembic_version` should remain after a full downgrade:

```bash
docker compose exec postgres psql -U dbuser -d assistcx -t -c \
  "SELECT tablename FROM pg_tables WHERE schemaname='public' ORDER BY tablename;"
```

Expected output:

```
 alembic_version
```

If any application tables are still listed, repeat Steps 5–7 for those tables before continuing.

---

## Step 9 — Rebuild the Schema

Run the migration script to apply all migrations from scratch:

```bash
bash scripts/migration.sh
```

This script typically runs `alembic upgrade head` and may also seed initial data. Check the script contents if you need to confirm what it does.

---

## Step 10 — Verify the Database Is at Head

Confirm Alembic is now at the latest revision:

```bash
docker compose exec backend-core alembic current
```

The output should show the latest revision hash with `(head)` next to it, for example:

```
a1b2c3d4e5f6 (head)
```

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `downgrade -1` fails with a dependency error | A table not in the list above has a foreign key | Run `DROP TABLE IF EXISTS <table> CASCADE;` for that table, then retry Step 7 |
| `alembic current` shows nothing after reset | `alembic_version` was dropped | Re-run `bash scripts/migration.sh` — it will recreate the version table |
| `migration.sh` fails on a seeding step | DB already has conflicting data | Verify Step 8 shows a clean DB, then re-run the script |
| `psql` connection refused | Postgres container not healthy | Run `docker compose up -d postgres` and wait for it to become healthy |
