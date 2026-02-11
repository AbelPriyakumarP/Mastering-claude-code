# Claude Code Masterclass — Project Memory

> This is the CLAUDE.md file for our teaching demo project.
> Students: THIS is the most important file in any Claude Code project.
> It loads automatically every session and tells Claude about your project.

## Tech Stack

- Frontend: React 18 + TypeScript + Tailwind CSS v3
- Backend: Node.js 20 + Express 4 + PostgreSQL 16
- ORM: Prisma 5
- Testing: Vitest (unit), Playwright (E2E)
- Package Manager: pnpm
- Deployment: Vercel (frontend) + Railway (backend)

## Key Commands

- Install: `pnpm install`
- Dev: `pnpm dev` (starts both frontend and backend)
- Build: `pnpm build`
- Test: `pnpm test` (runs Vitest)
- Test E2E: `pnpm test:e2e` (runs Playwright)
- Lint: `pnpm lint`
- Format: `pnpm format` (runs Prettier)
- DB Migrate: `pnpm prisma migrate dev`
- DB Seed: `pnpm prisma db seed`

## Project Structure

```
src/
├── app/              # Next.js app router pages
├── components/       # React components (PascalCase)
│   ├── ui/           # Reusable UI primitives
│   └── features/     # Feature-specific components
├── lib/              # Shared utilities and helpers
├── server/           # API routes and server logic
│   ├── api/          # REST endpoints
│   └── services/     # Business logic
├── types/            # TypeScript type definitions
└── tests/            # Test files mirror src/ structure
```

## Coding Conventions

- Use functional components with hooks only (no class components)
- All components must have TypeScript props interface defined
- API responses always follow: `{ data: T, error: string | null, meta: {} }`
- Use named exports (not default exports) for components
- File naming: `kebab-case.ts` for files, `PascalCase` for components
- All new features MUST have tests before merging
- Commit messages follow Conventional Commits: `type(scope): description`
- Maximum function length: 30 lines. Extract helpers if longer.
- Always handle errors with try/catch — never silent failures

## Environment Variables

- `DATABASE_URL` — PostgreSQL connection string
- `GOOGLE_AI_API_KEY` — Google AI Studio / Gemini API key
- `NEXTAUTH_SECRET` — Auth session secret
- `NEXTAUTH_URL` — App base URL

## Current Sprint

- [ ] User authentication (OAuth + email/password)
- [ ] Task CRUD operations
- [ ] AI-powered task suggestions (Gemini API)
- [ ] Drag-and-drop task reordering
- [ ] Dashboard analytics

## Important Notes

- Never commit .env files
- Run `pnpm lint` before every commit
- PR reviews are required — use `/review` before pushing
- Database migrations must be backwards-compatible
