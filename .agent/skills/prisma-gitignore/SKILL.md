---
name: prisma-gitignore
description: Best practices for .gitignore in Prisma and Bun projects.
---

# Prisma Gitignore

## When to use this skill

- Setting up a new repository.
- Ensuring sensitive credentials (.env) are not committed.
- Cleaning up repository from build artifacts.

## Recommended .gitignore Content

Create a `.gitignore` file in your project root:

```gitignore
# Dependencies
/node_modules
bun.lockb

# Environment Variables (CRITICAL)
.env
.env.*
!.env.example

# Prisma
/prisma/migrations/*.sql
# Uncomment below if you want to ignore all migration SQL files
# /prisma/migrations

# Build and IDE
/dist
.vscode/
.idea/
.DS_Store
```

## Why this is important

1. **Security**: `.env` often contains database passwords. Never commit it.
2. **Performance**: `node_modules` are large and should be installed per environment.
3. **Consistency**: Ignoring IDE-specific folders avoids merge conflicts on settings.
