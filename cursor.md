# Text Project — Cursor Guide

This file gives Cursor AI context about this project.

## Project Overview

- **Name:** Text Project
- **Purpose:** _(Describe what this project does)_
- **Status:** In development

## Tech Stack

- **Runtime:** Node.js
- **Language:** TypeScript
- **Framework:** Next.js (App Router)
- **UI:** React
- **Package Manager:** npm
- **Tools:** ESLint, Git

## Project Structure

```
text project/
├── src/
│   ├── app/              # Next.js App Router (pages, layouts, API routes)
│   ├── components/       # Reusable React components
│   └── lib/              # Utilities and shared logic
├── public/               # Static assets
├── cursor.md             # This file — AI project guide
├── next.config.ts
├── tsconfig.json
└── package.json
```

## Coding Conventions

- Keep changes small and focused
- Match existing code style and naming
- Add comments only for non-obvious logic
- Do not commit secrets (`.env`, API keys, credentials)

## Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Lint
npm run lint
```

## Notes for AI

- Read surrounding code before making changes
- Reuse existing patterns instead of introducing new abstractions
- Ask before making large refactors or architectural changes
- Only create git commits when explicitly requested

## Changelog

| Date       | Change              |
|------------|---------------------|
| 2026-06-29 | Initial cursor.md   |
| 2026-06-29 | Tech stack set to Node.js, TypeScript, Next.js |
