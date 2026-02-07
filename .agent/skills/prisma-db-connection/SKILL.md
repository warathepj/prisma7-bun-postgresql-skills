---
name: prisma-db-connection
description: Configure PostgreSQL database connection for Prisma via .env and prisma.config.ts.
---

# Prisma Database Connection

## When to use this skill

- Setting up PostgreSQL connection string.
- Configuring database credentials.
- Connecting Prisma Migrate to the database.

## How to use it

### 1. Configure .env

Edit `.env` file with your connection string:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/mydb?schema=public"
```

### 2. Connect via prisma.config.ts (Prisma 7+)

In Prisma 7, the `schema.prisma` file no longer contains the `url`. Instead, `prisma.config.ts` reads the `.env` file for Migrations.

```ts
// prisma.config.ts
export default defineConfig({
  // ...
  migrate: {
    async url() {
      return process.env.DATABASE_URL!;
    },
  },
});
```

### 3. Connect via Client (Runtime)

In your application code (e.g., `index.ts`), you pass the connection string to the adapter:

```ts
const connectionString = process.env.DATABASE_URL!;
const pool = new pg.Pool({ connectionString });
const adapter = new PrismaPg(pool);
const prisma = new PrismaClient({ adapter });
```

### Connection String Components

| Component | Description | Example |
|-----------|-------------|---------|
| USER | Database username | `postgres` |
| PASSWORD | Database password | `secret123` |
| HOST | Database server | `localhost` |
| PORT | PostgreSQL port | `5432` |
| DATABASE | Database name | `mydb` |
