---
name: prisma-dev-setup
description: Optimization of developer workflow with Bun and Prisma.
---

# Prisma Dev Setup (Hot Reload)

## When to use this skill

- Developing locally and wanting instant feedback.
- Automating migrations and generation during development.

## How to use it

### 1. Hot Reload with Bun

Run your app with Bun's watcher:

```bash
bun --watch index.ts
```

### 2. Dev Scripts in package.json

```json
{
  "scripts": {
    "dev": "bun --watch index.ts",
    "studio": "bunx prisma studio"
  }
}
```

### 3. Optimized Workflow

1. Change `schema.prisma`.
2. Run `bun run db:migrate`.
3. Bun will automatically reload the app with the new client.

### Best Practices

- Keep Prisma Studio open in a separate tab.
- Use `bunx prisma validate` frequently.
