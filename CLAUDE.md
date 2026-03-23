# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

- **Dev server**: `npm run dev`
- **Build**: `npm run build`
- **Lint**: `npm run lint` (ESLint 9 flat config)
- No test framework configured yet

## Architecture

**BookSmart** — a PDF-based AI platform where users upload books and interact with them via voice/AI chat.

### Stack

- **Next.js 16.2.1** (App Router) with React 19 and TypeScript
- **Tailwind CSS 4** via `@tailwindcss/postcss` (no tailwind.config — uses CSS-first configuration in `globals.css`)
- **shadcn/ui** (Radix UI + Tailwind) — add components via `npx shadcn@latest add <component>`
- **Fonts**: IBM Plex Serif (serif) + Mona Sans (sans) loaded in `app/layout.tsx`
- **Icons**: lucide-react

### Key Conventions

- **Path alias**: `@/*` maps to project root (e.g., `@/components/ui/button`)
- **Server Components by default** — add `'use client'` only when needed (hooks, browser APIs, interactivity)
- **Styling**: use Tailwind utility classes; design tokens are CSS custom properties defined in `app/globals.css`
- **UI components**: place shadcn primitives in `components/ui/`, app-level components in `components/`
- **Utilities**: `cn()` helper from `@/lib/utils` for conditional class merging (clsx + tailwind-merge)

### Design System (globals.css)

Warm literary palette with extensive CSS variables:
- **Brand colors**: `--brand` (#663820), `--primary` (#212a3b), `--secondary` (#f3e4c7)
- **Shadow utilities**: `shadow-soft-sm`, `shadow-soft`, `shadow-soft-md`, `shadow-soft-lg`, `shadow-book`
- **Typography utilities**: `page-title-xl`, `section-title`, `subtitle`, etc.
- **Layout utilities**: `wrapper`, `container`, `navItem`
- Dark mode support via CSS variables

# currentDate
Today's date is 2026-03-23.
