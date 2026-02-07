---
name: prisma-client-generate
description: Generate Prisma Client for database operations.
---

# Prisma Client Generation

## When to use this skill

- After modifying `schema.prisma`.
- Setting up Prisma Client for the first time.
- Regenerating client after schema changes.

## How to use it

### Generate Client

```bash
bunx prisma generate
```

### Where is the Client Generated?

In Prisma 7, you **must** specify the `output` field in your generator:

```prisma
generator client {
  provider = "prisma-client"
  output   = "./generated/prisma"
}
```

This generates the client at `prisma/generated/prisma/`.

### Importing the Client

> [!IMPORTANT]
> Import from the generated path, NOT from `@prisma/client`:

```ts
// Correct (Prisma 7)
import { PrismaClient } from "./prisma/generated/prisma/client";

// Incorrect (old style)
// import { PrismaClient } from "@prisma/client";
```

### When to Regenerate

Run `prisma generate` after:
- Adding/modifying models in schema
- Changing field types or attributes
- Updating relations
