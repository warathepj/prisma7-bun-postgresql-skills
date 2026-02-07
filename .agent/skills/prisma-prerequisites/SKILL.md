---
name: prisma-prerequisites
description: Prerequisites for setting up Prisma with Bun and PostgreSQL. Ensure all required tools are installed.
---

# Prisma Prerequisites

## When to use this skill

- Before starting a new Prisma + Bun project.
- Checking if your environment is ready for Prisma development.

## How to use it

### Required Tools

1. **Bun** - JavaScript runtime
   - Install: https://bun.sh
   - Verify: `bun --version`

2. **PostgreSQL** - Database server
   - Install: https://www.postgresql.org/download/
   - Verify: `psql --version`

3. **npm** - Package manager (required for some Prisma CLI commands)
   - Usually comes with Node.js
   - Verify: `npm --version`

### Why npm is needed

Prisma CLI on Bun may require npm for certain commands. This is a known compatibility requirement.

### Verification Checklist

```bash
# Check Bun
bun --version

# Check PostgreSQL
psql --version

# Check npm
npm --version
```

All three commands should return version numbers without errors.
