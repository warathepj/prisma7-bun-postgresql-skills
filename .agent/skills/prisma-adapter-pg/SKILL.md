---
name: prisma-adapter-pg
description: Use the PostgreSQL adapter with the pg driver for Prisma.
---

# Prisma Adapter (pg)

## When to use this skill

- When you need more control over the database connection.
- If you're using a serverless environment or want to use a specific driver.
- For certain performance optimizations.

## How to use it

### 1. Install Dependencies

```bash
bun add pg
bun add -d @types/pg
```

### 2. Configure Prisma Client with Adapter

In your database initialization file (e.g., `db.ts` or `index.ts`):

```ts
import { PrismaClient } from "@prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";
import { Pool } from "pg";

const connectionString = process.env.DATABASE_URL;
const pool = new Pool({ connectionString });
const adapter = new PrismaPg(pool);
const prisma = new PrismaClient({ adapter });

export default prisma;
```

### 3. Update schema.prisma

Ensure your schema doesn't have conflicting preview features unless needed.

### Benefits

- **Connection Pooling**: Use the battle-tested `pg` pool.
- **Customization**: Configure `pg` pool options (timeout, idle time, etc.).
- **Consistency**: Works great in environments where the native Prisma engine might face restrictions.
