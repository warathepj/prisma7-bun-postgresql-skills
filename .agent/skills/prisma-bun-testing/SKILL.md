---
name: prisma-bun-testing
description: Test Prisma setup with Bun runtime using the Adapter pattern.
---

# Prisma Bun Testing

## When to use this skill

- Verifying Prisma setup works with Bun.
- Creating test scripts for database operations.
- **Example code for Prisma 7 Adapter Pattern.**

## How to use it

### Create Test File

Create `index.ts` using the `PrismaPg` adapter:

```ts
import { PrismaClient } from "./prisma/generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const adapter = new PrismaPg({ connectionString: process.env.DATABASE_URL! });
const prisma = new PrismaClient({ adapter });

const run = async () => {
  try {
    // Create a user
    const user = await prisma.user.create({
      data: { 
        email: `test-${Date.now()}@test.com`, 
        name: "Bun Prisma" 
      }
    });
    console.log("Created user:", user);

    // Read all users
    const users = await prisma.user.findMany();
    console.log("All users:", users);
  } catch (e) {
    console.error(e);
  } finally {
    await prisma.$disconnect();
  }
};

run();
```

### Run with Bun

```bash
bun run index.ts
```

### Import Path Notes

> [!IMPORTANT]
> Import `PrismaClient` from the **generated path**, not `@prisma/client`:
> ```ts
> // Correct for Prisma 7
> import { PrismaClient } from "./prisma/generated/prisma/client";
> 
> // Wrong (old Prisma 6 style)
> // import { PrismaClient } from "@prisma/client";
> ```
