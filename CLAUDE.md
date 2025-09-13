# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Saasfly is an enterprise-grade Next.js boilerplate for building SaaS applications. It's a monorepo using Bun as the package manager and Turbo for build orchestration.

## Key Commands

### Development
- `bun run dev:web` - Start the main Next.js app in development mode (excludes stripe app)
- `bun run dev` - Start all apps in development mode
- `bun run build` - Build all packages and apps
- `bun run typecheck` - Run TypeScript type checking across all packages

### Code Quality
- `bun run lint` - Run ESLint on all packages
- `bun run lint:fix` - Run ESLint with auto-fix
- `bun run format` - Check Prettier formatting
- `bun run format:fix` - Auto-fix Prettier formatting issues

### Database
- `bun db:push` - Push database schema changes (requires .env.local with POSTGRES_URL)

### Environment Setup
- Copy `.env.example` to `.env.local` and configure required environment variables
- Required variables include: POSTGRES_URL, Clerk auth keys, Stripe keys, Resend API key

## Architecture

### Monorepo Structure
- **apps/**: Applications
  - `nextjs/`: Main Next.js application (App Router)
  - `auth-proxy/`: Authentication proxy service
- **packages/**: Shared packages
  - `api/`: tRPC API definitions and procedures
  - `auth/`: Authentication utilities (Clerk integration)
  - `common/`: Shared utilities and constants
  - `db/`: Database layer using Kysely + Prisma for schema management
  - `stripe/`: Stripe integration and webhooks
  - `ui/`: Shared UI components (Shadcn/ui based)
- **tooling/**: Development tooling configurations

### Key Technologies
- **Framework**: Next.js 14 with App Router
- **Authentication**: Clerk (default after June 2025)
- **Database**: PostgreSQL with Kysely (type-safe SQL query builder) + Prisma for schema
- **API**: tRPC for end-to-end type-safe APIs
- **State Management**: Zustand for global state
- **UI**: Tailwind CSS + Shadcn/ui components
- **Styling**: Tailwind CSS with custom configuration
- **Package Manager**: Bun (required, not npm/yarn)
- **Monorepo**: Turbo for build orchestration

### Database Layer
The project uses a hybrid approach:
- Prisma for schema management and migrations
- Kysely for type-safe runtime queries
- Database types are generated from Prisma schema and exported for Kysely usage

### Important Patterns
- All packages use workspace dependencies (`workspace:*`)
- Environment variables managed with T3 Env
- Transpiled packages in Next.js config for hot reloading
- MDX support enabled for content
- Standalone output configuration for deployment