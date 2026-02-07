---
name: prisma-migrations
description: Create and manage database migrations with Prisma.
---

# Prisma Migrations

## When to use this skill

- Creating database tables from schema.
- Updating database structure.
- Managing schema changes over time.

## How to use it

### Create Migration (Development)

```bash
bunx prisma migrate dev --name init
```

This command:
1. Creates a new migration file
2. Applies the migration to the database
3. Regenerates Prisma Client

### Migration Commands

| Command | Description |
|---------|-------------|
| `migrate dev` | Create and apply migration (dev) |
| `migrate deploy` | Apply pending migrations (prod) |
| `migrate reset` | Reset database and apply all migrations |
| `migrate status` | Show migration status |

### Migration Files

Created in `prisma/migrations/`:

```
prisma/migrations/
├── 20240101000000_init/
│   └── migration.sql
└── migration_lock.toml
```

### Production Deployment

```bash
bunx prisma migrate deploy
```

### Reset Database (Dev Only)

```bash
bunx prisma migrate reset
```

⚠️ **Warning**: This deletes all data!

### View Migration Status

```bash
bunx prisma migrate status
```
