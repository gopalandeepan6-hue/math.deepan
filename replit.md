# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Grade 8 Math Learning System

**Artifact**: `artifacts/grade8-math` (React + Vite, frontend-only)
**URL**: Root path `/`

A complete NCERT Grade 8 Math learning platform based on Ganita Prakash (2025-26).

### Features per Chapter (all 7 chapters)
- **Concept Builder**: Expandable sections with Grade 8 language explanations + examples
- **Formula Bank**: Interactive card-hover formula reference
- **NCERT Exercises**: Step-by-step solved problems with show/hide solutions
- **Practice Zone**: MCQ with hints, explanations, score tracking
- **Interactive Games**: MCQ Battle (timer), Drag & Drop (text match), Fill in Blanks, Real-Life Simulator
- **CBQ Generator**: Extreme-difficulty Case Study, Assertion-Reason, HOTS questions with marking schemes
- **Exemplar Questions**: NCERT exemplar with full solutions
- **Chapter Test**: Timed 5-question test with badge reward on pass

### Chapters
1. A Square and A Cube (Square/Cube Numbers & Roots) — Badge: Square Champion
2. Power Play (Exponents & Powers) — Badge: Power Master
3. A Story of Numbers (Number History & Divisibility) — Badge: Number Historian
4. Quadrilaterals (Properties of Quadrilaterals) — Badge: Geometry Expert
5. Number Play (Primes, LCM/HCF, Patterns) — Badge: Pattern Detective
6. We Distribute, Yet Things Multiply (Algebraic Identities) — Badge: Algebra Wizard
7. Proportional Reasoning (Ratios, Proportions, Scale) — Badge: Ratio Ranger

### Key Files
- `src/data/chapters.ts` — all chapter content (types + 7 full chapters)
- `src/App.tsx` — routing
- `src/pages/Home.tsx`, `ChapterList.tsx`, `ChapterPage.tsx`
- `src/components/` — ConceptSection, FormulaBank, ExercisesSection, PracticeZone, GamesSection, CBQSection, ExemplarSection, ChapterTest
