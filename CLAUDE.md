# CLAUDE.md — AI Assistant Guide for Portfolio Codebase

This file helps AI assistants (Claude, Copilot, etc.) understand the codebase structure, conventions, and workflows for the portfolio project.

---

## Project Overview

A **Next.js 15 design portfolio** with a custom component library, database-backed content, and authentication. Built with React 19, TypeScript, Tailwind CSS, and Drizzle ORM on Neon Postgres. Deployed on Vercel.

---

## Key Commands

```bash
npm run dev          # Start dev server (Next.js + Turbopack)
npm run build        # Production build
npm run start        # Run production server
npm run storybook    # Component explorer on port 6006
npm run build-storybook   # Build static Storybook
npx chromatic --project-token=...  # Visual regression tests
```

No test script is configured in `package.json`. Testing uses Vitest + Playwright but no test files exist yet.

---

## Repository Structure

```
/
├── app/                    # Next.js App Router
│   ├── (auth)/             # Protected route group (login, studiocraft admin)
│   ├── (marketing)/        # Public pages
│   ├── api/                # API route handlers
│   │   ├── auth/[...nextauth]/
│   │   ├── pages/
│   │   ├── projects/
│   │   ├── seed/
│   │   └── studiocraft/
│   ├── layout.tsx          # Root layout with providers
│   ├── providers.tsx       # SWR + app providers
│   ├── template.tsx        # Page transitions
│   └── middleware.ts       # Auth middleware
├── ui/                     # Custom component library
│   ├── components/         # 38+ components (see below)
│   ├── shadcn/             # shadcn/ui components
│   ├── styles/             # Global CSS + Tailwind entry
│   ├── layouts/            # Page/Portfolio/Sandbox layouts
│   ├── hooks/              # Custom React hooks
│   ├── colors.ts           # Color palette definitions
│   ├── theme.ts            # Theme/color mapping logic
│   └── utils/              # Utility functions
├── lib/                    # Business logic & data
│   ├── api.ts              # Content API helpers
│   ├── auth.ts             # NextAuth config
│   ├── db.ts               # Drizzle ORM setup
│   ├── constants.ts        # App-wide constants
│   ├── pages.ts            # Static page data
│   ├── projects.ts         # Project data
│   ├── shapes.ts           # SVG shape utilities
│   ├── travel.ts           # Travel data
│   └── unsplash.ts         # Unsplash API wrapper
├── interfaces/             # TypeScript type definitions
├── _posts/                 # Markdown blog content
├── _photographs/           # Markdown photograph metadata
├── public/                 # Static assets
├── stories/                # Storybook story files
└── .storybook/             # Storybook configuration
```

---

## Tech Stack

| Category | Technology |
|---|---|
| Framework | Next.js 15.1.3 (App Router) |
| UI Library | React 19 |
| Language | TypeScript 5.7 (strict mode) |
| Styling | Tailwind CSS 4 + SCSS modules + CSS variables |
| Database | Neon serverless Postgres via Drizzle ORM |
| Auth | NextAuth 5 beta (GitHub + Google OAuth) |
| Content | MDX, gray-matter, react-markdown |
| Forms | react-hook-form + Zod validation |
| Data Fetching | SWR |
| Component Dev | Storybook 9 + Chromatic |
| Animation | anime.js, animate.css |
| Testing | Vitest + Playwright (configured, no tests yet) |
| Deployment | Vercel |

---

## TypeScript Path Aliases

Defined in `tsconfig.json`:

```ts
@/ui/*       → ui/*
@/lib/*      → lib/*
@/hooks/*    → ui/hooks/*
@/types/*    → interfaces/*
```

Always use these aliases — never use relative paths that traverse multiple directories.

---

## Component Conventions

### File Structure

Each component lives in its own directory:

```
ui/components/Button/
├── Button.tsx          # Main component
├── Button.module.scss  # Scoped styles
├── index.ts            # Re-export
└── elements/
    └── UnstyledButton/ # Sub-components
```

### Naming

- **Components**: PascalCase (`AppFrame`, `MediaFigure`)
- **Hooks**: camelCase with `use` prefix (`useToggle`, `useMobile`)
- **Constants**: UPPER_SNAKE_CASE (`APP_NAME`, `COLOR_MODE_KEY`)
- **Files**: Match their default export name

### Props Pattern

```tsx
interface ButtonProps {
  children: React.ReactNode
  variant?: 'primary' | 'secondary'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  onClick?: () => void
}
```

Use `class-variance-authority` (CVA) for component variant management and `clsx` + `tailwind-merge` for dynamic classNames.

### Import Organization

Imports are grouped with emoji comments:

```ts
// 🔌 Vendors
import React from 'react'

// 🔩 Components
import { Button } from '@/ui/components/Button'

// 🎨 Styles
import styles from './Component.module.scss'

// 🤖 Config
import { APP_NAME } from '@/lib/constants'
```

Follow this pattern in all files.

---

## Styling Conventions

### CSS Architecture

- **Global styles**: `ui/styles/` — Tailwind entry, normalize, CSS custom properties
- **Component styles**: `*.module.scss` — scoped BEM-like classes per component
- **Utility classes**: Tailwind for layout and spacing
- **Theming**: CSS custom properties (variables) for colors and design tokens

### Theme System

The project has 10 color themes (red, orange, yellow, green, blue, teal, indigo, violet, black, white) with light/dark mode. Colors are defined in `ui/colors.ts` and mapped in `ui/theme.ts`.

Theme switching is handled by `AppAppearance` component. Always use CSS variables for colors — never hardcode hex values.

### PostCSS Plugins in Use

- `postcss-pxtorem` — automatically converts `px` to `rem` for accessibility
- `postcss-nesting` — native CSS nesting
- `postcss-custom-media` — custom media query variables
- `postcss-mixins` — CSS mixins

Write `px` values freely in SCSS — they will be converted to `rem` automatically.

### Tailwind CSS

Tailwind 4 is configured via `@tailwindcss/postcss`. The entry file is `ui/styles/index.css`. Custom theme tokens are exposed as CSS variables that Tailwind references.

---

## Content Data Sources

| Source | Location | Use |
|---|---|---|
| Markdown files | `_posts/`, `_photographs/` | Blog posts, photo metadata |
| Static data | `lib/pages.ts`, `lib/projects.ts` | Page/project definitions |
| Database | Neon Postgres via Drizzle | Photographs table (price, stock, etc.) |
| External API | `lib/unsplash.ts` | Photo fetching |

Content helpers are in `lib/api.ts`. Use these functions (`getPostBySlug`, `getPhotographs`, etc.) — never read the filesystem directly in components.

---

## Database

Uses **Drizzle ORM** with Neon serverless Postgres.

- Schema and client setup: `lib/db.ts`
- Run migrations: `npx drizzle-kit push` (or `migrate`)
- Seed data: `app/api/seed/route.ts`

Currently the database has a `photographs` table with: `id`, `imageUrl`, `name`, `status`, `price`, `stock`, `availableAt`.

---

## Authentication

NextAuth 5 (`next-auth@beta`) with GitHub and Google OAuth providers.

- Config: `lib/auth.ts`
- API handler: `app/api/auth/[...nextauth]/route.ts`
- Middleware: `middleware.ts` (root)
- Protected routes: `app/(auth)/` route group

The `studiocraft` admin section requires authentication. Do not remove auth guards from `(auth)` routes.

---

## Rendering Patterns

### Server vs Client Components

- Default to **React Server Components** (RSC) — no `'use client'` unless required
- Add `'use client'` only when the component needs: browser APIs, event handlers, hooks like `useState`/`useEffect`, or animations
- Use `dynamic()` with `{ ssr: false }` for browser-only third-party libraries (e.g., Flickity carousel)

### Data Fetching

- Server components: call `lib/api.ts` helpers directly (they use `server-only`)
- Client components: use **SWR** for data fetching
- API routes: in `app/api/` with `route.ts` handlers

---

## Environment Variables

Required variables (see `.env.example`):

```
NEXTAUTH_URL
AUTH_SECRET
AUTH_GITHUB_ID / AUTH_GITHUB_SECRET
DATABASE_URL / DATABASE_URL_UNPOOLED
POSTGRES_* (Vercel Postgres)
UNSPLASH_ACCESS_KEY / UNSPLASH_USER
GOOGLE_MAPS_API_KEY
```

Never commit `.env.local` or any file containing secrets. Never log environment variables.

---

## Storybook

Component stories live in `stories/`. The Storybook setup at `.storybook/` includes:

- Light and dark theme decorators (`ThemeLight.tsx`, `ThemeDark.tsx`)
- A custom addon for theme switching
- `msw-storybook-addon` for API mocking in stories
- Chromatic integration for visual regression testing

When adding a new component, create a corresponding story in `stories/`.

---

## Accessibility

- Use semantic HTML elements
- Always provide `aria-*` attributes on interactive elements that lack visible labels
- Support keyboard navigation — avoid `onClick`-only interactions on non-button/link elements
- Use `react-focus-lock` for modal/drawer focus trapping (already a dependency)
- The `postcss-pxtorem` plugin ensures rem-based font sizing for user font-size preferences

---

## Code Formatting

Prettier is configured in `package.json`:

```json
{
  "arrowParens": "always",
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "none"
}
```

Run `npx prettier --write .` to format. Never disable Prettier for large blocks without a reason.

---

## What Not To Do

- **Do not** use relative cross-directory imports — use `@/ui/*`, `@/lib/*` aliases
- **Do not** hardcode color hex values — use CSS variables from the theme system
- **Do not** add `'use client'` to a file unless it actually needs browser APIs or React hooks
- **Do not** read `_posts/` or `_photographs/` directly — use `lib/api.ts` helpers
- **Do not** commit secrets or `.env.local`
- **Do not** skip auth guards on `(auth)` route group pages
- **Do not** write pixel font sizes expecting them to stay pixels — they'll be converted to rem by PostCSS
