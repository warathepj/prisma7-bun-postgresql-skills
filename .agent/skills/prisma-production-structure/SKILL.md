---
name: prisma-production-structure
description: Clean architecture and project structure for production-ready Prisma applications.
---

# Prisma Production Structure

## When to use this skill

- Scaling a small project into a medium/large application.
- Organising database code to be maintainable and testable.

## Recommended Folder Layout

```
src/
 ├─ db/
 │   ├─ client.ts         # Singleton Prisma Client export
 │   ├─ repositories/      # Data access logic per model
 │   │   ├─ user.repo.ts
 │   │   └─ post.repo.ts
 │   └─ seeds/             # Seed data scripts
 ├─ services/              # Business logic (calls repos)
 ├─ api/                   # Controllers/Routes (calls services)
 └─ index.ts               # Entry point
prisma/
 ├─ schema.prisma
 └─ migrations/
```

### 1. Singleton Client (`client.ts`)

Prevent "too many open connections" by ensuring a single instance:

```ts
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();
export default prisma;
```

### 2. Repository Pattern (`user.repo.ts`)

Encapsulate Prisma calls:

```ts
import prisma from "../client";

export class UserRepository {
  static async findByEmail(email: string) {
    return prisma.user.findUnique({ where: { email } });
  }

  static async create(data: { email: string; name: string }) {
    return prisma.user.create({ data });
  }
}
```

### Benefits

- **Decoupling**: Business logic doesn't care about Prisma specific queries.
- **Testing**: Easier to mock repositories in service tests.
- **Maintainability**: Centralized changes to database logic.
