---
name: prisma-install
description: Install Prisma v7.0.1 and Prisma Client in a Bun project.
---

# Prisma Installation

## When to use this skill

- Adding Prisma to a Bun project.
- Upgrading or installing a specific Prisma version.
- Setting up the PostgreSQL adapter.

## How to use it

### 1. Install Prisma CLI, Config & dotenv (Dev Dependencies)

```bash
bun add -d prisma@7.0.1 @prisma/config@7.0.1 dotenv
```

### 2. Install Prisma Client & Adapter

Prisma 7 requires driver adapters for all databases.

```bash
bun add @prisma/client@7.0.1 @prisma/adapter-pg@7.0.1 pg
```

### Combined Command

```bash
bun add -d prisma@7.0.1 @prisma/config@7.0.1 dotenv && bun add @prisma/client@7.0.1 @prisma/adapter-pg@7.0.1 pg
```

### Verify Installation

Check `package.json` for:

```json
{
  "devDependencies": {
    "prisma": "7.0.1",
    "@prisma/config": "7.0.1",
    "dotenv": "^17.0.0"
  },
  "dependencies": {
    "@prisma/client": "7.0.1",
    "@prisma/adapter-pg": "7.0.1",
    "pg": "^8.13.1"
  }
}
```

### Notes

- **`@prisma/config`**: Required for `prisma.config.ts` to work.
- **`dotenv`**: Loads `.env` file for the config file.
- **`@prisma/adapter-pg`**: Required driver adapter for PostgreSQL in v7.
