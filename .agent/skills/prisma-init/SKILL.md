---
name: prisma-init
description: Initialize Prisma in a project to create schema and environment files.
---

# Prisma Initialization

## When to use this skill

- Setting up Prisma for the first time in a project.
- Creating the initial Prisma configuration files.

## How to use it

### Initialize Prisma

```bash
bunx prisma init
```

### What this creates

1. **`prisma/schema.prisma`** - Database schema file
2. **`.env`** - Environment variables file

### Default schema.prisma content

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

### Default .env content

```env
DATABASE_URL="postgresql://johndoe:randompassword@localhost:5432/mydb?schema=public"
```

### Next Steps

1. Configure your database connection in `.env`
2. Define your data models in `schema.prisma`
