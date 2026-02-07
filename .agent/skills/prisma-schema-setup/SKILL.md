---
name: prisma-schema-setup
description: Define data models in Prisma schema for PostgreSQL.
---

# Prisma Schema Setup

## When to use this skill

- Defining database tables and relationships.
- Setting up your data model.

## How to use it

### Schema Location

`prisma/schema.prisma`

### Basic Configuration (Prisma 7+)

> [!IMPORTANT]
> In Prisma 7, the generator uses `prisma-client` (not `prisma-client-js`) and requires an `output` field. The `datasource` block **no longer** includes `url`—that's configured in `prisma.config.ts`.

```prisma
generator client {
  provider = "prisma-client"
  output   = "./generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
}
```

### Defining Models

```prisma
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  authorId  Int
  author    User     @relation(fields: [authorId], references: [id])
}
```

### Common Field Types

| Prisma Type | PostgreSQL Type |
|-------------|-----------------|
| String | TEXT |
| Int | INTEGER |
| Boolean | BOOLEAN |
| DateTime | TIMESTAMP |
| Json | JSONB |

### Validate Schema

```bash
bunx prisma validate
```
