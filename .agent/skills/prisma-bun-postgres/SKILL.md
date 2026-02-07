---
name: prisma-bun-postgres
description: Helps set up Prisma v7.0.1+ with Bun, PostgreSQL, and Prisma Studio. Use for new projects or adding Prisma to existing Bun projects.
---

# Prisma Bun Postgres Setup

Complete setup guide for Prisma ORM (v7+) with Bun and PostgreSQL, utilizing the modern adapter pattern.

## When to use this skill

- Full Prisma + Bun + PostgreSQL setup.
- Quick reference for the entire workflow.
- Designing production-ready database layers.

## Basic Subtopics

| Skill | Purpose |
|-------|---------|
| [prisma-prerequisites](../prisma-prerequisites/SKILL.md) | Check/install required tools |
| [prisma-project-init](../prisma-project-init/SKILL.md) | Initialize Bun project |
| [prisma-install](../prisma-install/SKILL.md) | Install Prisma v7 & Adapters |
| [prisma-init](../prisma-init/SKILL.md) | Initialize Prisma configs |
| [prisma-config-ts](../prisma-config-ts/SKILL.md) | **REQUIRED** Config for Migrations |
| [prisma-db-connection](../prisma-db-connection/SKILL.md) | Configure PostgreSQL connection |
| [prisma-schema-setup](../prisma-schema-setup/SKILL.md) | Define data models |
| [prisma-migrations](../prisma-migrations/SKILL.md) | Manage database migrations |
| [prisma-client-generate](../prisma-client-generate/SKILL.md) | Generate Prisma Client |
| [prisma-bun-testing](../prisma-bun-testing/SKILL.md) | Test with Bun runtime |
| [prisma-studio](../prisma-studio/SKILL.md) | Visual database editor |
| [prisma-gitignore](../prisma-gitignore/SKILL.md) | Gitignore best practices |

## Advanced (PRO) Subtopics

| Skill | Purpose |
|-------|---------|
| [prisma-advanced-setup](../prisma-advanced-setup/SKILL.md) | Overview of PRO features |
| [prisma-adapter-pg](../prisma-adapter-pg/SKILL.md) | Using the `pg` driver adapter |
| [prisma-dev-setup](../prisma-dev-setup/SKILL.md) | Hot reload & Workflow |
| [prisma-production-structure](../prisma-production-structure/SKILL.md) | Clean architecture patterns |

## Quick Setup

```bash
# 1. Create project
mkdir bun-prisma && cd bun-prisma && bun init -y

# 2. Install Prisma & Adapters
bun add -d prisma@7.0.1 @prisma/config@7.0.1 dotenv
bun add @prisma/client@7.0.1 @prisma/adapter-pg@7.0.1 pg

# 3. Initialize Prisma
bunx prisma init

# 4. Create prisma.config.ts (see prisma-config-ts skill)

# 5. Update schema.prisma generator:
#    (remove url from datasource block)

# 6. Add scripts to package.json:
#    "dev": "bun --watch index.ts"
#    "studio": "bunx prisma studio"

# 7. Generate Client
bunx prisma generate

# 7. Run Migrations
bunx prisma migrate dev --name init
```

## Final Structure

```
bun-prisma/
 ├─ prisma/
 │   ├─ generated/prisma/   <-- Generated client
 │   ├─ migrations/
 │   └─ schema.prisma
 ├─ .env
 ├─ prisma.config.ts        <-- Required for CLI
 ├─ index.ts
 ├─ package.json
 └─ README.md
```
