---
name: prisma-studio
description: Use Prisma Studio to view and edit database data.
---

# Prisma Studio

## When to use this skill

- Viewing database contents visually.
- Editing data without writing code.
- Debugging and exploring database.

## How to use it

### Launch Prisma Studio

```bash
bunx prisma studio
```

### Or using script (if configured)

```bash
bun run studio
```

### Access URL

Open in browser:

```
http://localhost:5555
```

### Features

- **View Data**: Browse all tables and records
- **Add Records**: Create new entries
- **Edit Records**: Modify existing data
- **Delete Records**: Remove entries
- **Filter**: Search and filter data
- **Relations**: Navigate between related records

### Custom Port

```bash
bunx prisma studio --port 5556
```

### Browser Mode

```bash
bunx prisma studio --browser none
```

(Opens without auto-launching browser)

### Stop Studio

Press `Ctrl + C` in terminal

### Notes

- Prisma Studio runs locally
- Changes are made directly to the database
- Useful for development and debugging
- Not recommended for production use
