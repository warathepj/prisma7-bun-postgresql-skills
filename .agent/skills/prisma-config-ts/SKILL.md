---
name: prisma-config-ts
description: Modern Prisma v7+ configuration using prisma.config.ts.
---

# Prisma Config (TS)

## When to use this skill

- **REQUIRED for Prisma v7+** to configure CLI commands.
- Configuring database connections for migrations.
- Type-safe configuration.

## How to use it

### 1. Create prisma.config.ts

Create this file in your project root (same level as `package.json`):

```ts
import 'dotenv/config'
import { defineConfig, env } from 'prisma/config'

export default defineConfig({
    schema: 'prisma/schema.prisma',

    migrations: {
        path: 'prisma/migrations',
    },

    datasource: {
        url: env('DATABASE_URL'),
    },
})
```

### 2. Key Points

- **Import from `prisma/config`**: NOT `@prisma/config`.
- **`env()` helper**: Type-safe way to read environment variables.
- **`datasource.url`**: Required for CLI commands like `migrate` and `studio`.
- **dotenv import**: Add `import 'dotenv/config'` at the top.

### Notes

The `datasource` block is required when running `prisma migrate dev`. Without it, you'll get an error:
> "The datasource property is required in your Prisma config file"
