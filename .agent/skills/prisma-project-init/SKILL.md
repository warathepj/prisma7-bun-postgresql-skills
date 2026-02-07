---
name: prisma-project-init
description: Initialize a new Bun project for Prisma development.
---

# Prisma Project Initialization

## When to use this skill

- Starting a new Bun project that will use Prisma.
- Setting up a fresh project directory.

## How to use it

### Create New Project

```bash
mkdir bun-prisma
cd bun-prisma
bun init -y
```

### What this creates

- `package.json` - Project configuration
- `tsconfig.json` - TypeScript configuration
- `index.ts` - Entry point file
- `.gitignore` - Best practice exclusion file
- `README.md` - Project documentation

### For Existing Projects

If you already have a Bun project, skip this step and proceed to installing Prisma.
