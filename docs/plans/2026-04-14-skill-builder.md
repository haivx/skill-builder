# Skill Builder — Implementation Plan

> **Date:** 2026-04-14
> **Author:** Team Lead
> **Status:** Approved

## Goal

A web app that helps users encode their knowledge and standards into Claude skills through an iteration loop: test output → highlight bad sections → explain why → skill auto-refines exactly where indicated.

## Architecture Decision

Next.js 14 App Router + Anthropic SDK. No database in the initial phase — state managed client-side via useReducer. API routes handle all calls to Claude. Tailwind + shadcn/ui for UI.

## File Map

| Action | File Path | Owner | Description |
|--------|-----------|-------|-------------|
| Create | `src/types/skill.ts` | Teammate types | SkillVersion, TestCase, FeedbackItem, RefineSession types |
| Create | `src/types/api.ts` | Teammate types | Request/response shapes for all API routes |
| Create | `src/schemas/skill.ts` | Teammate types | Zod schemas validating all input/output |
| Create | `src/app/api/test/route.ts` | Teammate api | POST: run test input through current skill |
| Create | `src/app/api/refine/route.ts` | Teammate api | POST: receive feedback + skill → return refined skill |
| Create | `src/app/api/generate/route.ts` | Teammate api | POST: generate initial skill from short description |
| Create | `src/lib/anthropic.ts` | Teammate api | Anthropic client singleton + helper functions |
| Create | `src/components/SkillEditor.tsx` | Teammate ui | Textarea to edit SKILL.md + version history bar |
| Create | `src/components/TestPlayground.tsx` | Teammate ui | Test case input + output display + highlight bad sections |
| Create | `src/components/FeedbackPanel.tsx` | Teammate ui | Capture reason why output is bad + trigger refine |
| Create | `src/components/DiffViewer.tsx` | Teammate ui | Compare skill v1 vs vN, highlight changed lines |
| Create | `src/hooks/useSkillSession.ts` | Teammate ui | useReducer managing entire session state |
| Create | `src/app/page.tsx` | Teammate ui | Main layout: 2-column editor + playground |
| Modify | `src/app/layout.tsx` | Teammate ui | Root layout, font, metadata |

## Dependencies

```
Task 1 (types & schemas) ──→ Task 2 (API routes)     ──→ Task 4 (integration)
                         ──→ Task 3 (UI components)   ──→ Task 4
```

## Tasks

### Task 1: Types & Schemas
- **Assigned to:** Teammate `types`
- **Files to create:** `src/types/skill.ts`, `src/types/api.ts`, `src/schemas/skill.ts`
- **Files off-limits:** everything else
- **Blocks:** Task 2, Task 3
- **Acceptance criteria:**
  - [ ] `SkillVersion` has: id, content (string), createdAt, parentId?
  - [ ] `FeedbackItem` has: selectedText, reason, versionId
  - [ ] `RefineSession` has: versions[], currentVersionId, testCases[], feedbacks[]
  - [ ] Zod schemas cover all API request/response shapes
  - [ ] `pnpm tsc --noEmit` clean

### Task 2: API Routes
- **Assigned to:** Teammate `api`
- **Files to create:** `src/app/api/test/route.ts`, `src/app/api/refine/route.ts`, `src/app/api/generate/route.ts`, `src/lib/anthropic.ts`
- **Files off-limits:** `src/components/`, `src/hooks/`, `src/app/page.tsx`
- **Depends on:** Task 1
- **Acceptance criteria:**
  - [ ] `POST /api/generate` accepts `{ description: string }` → returns skill in SKILL.md format
  - [ ] `POST /api/test` accepts `{ skill: string, input: string }` → returns `{ output: string }`
  - [ ] `POST /api/refine` accepts `{ skill: string, selectedText: string, reason: string }` → returns `{ refinedSkill: string, changes: string[] }`
  - [ ] Full error handling, API key never exposed to client
  - [ ] `pnpm test` passes

### Task 3: UI Components
- **Assigned to:** Teammate `ui`
- **Files to create:** `src/components/SkillEditor.tsx`, `src/components/TestPlayground.tsx`, `src/components/FeedbackPanel.tsx`, `src/components/DiffViewer.tsx`, `src/hooks/useSkillSession.ts`, `src/app/page.tsx`, `src/app/layout.tsx`
- **Files off-limits:** `src/app/api/`, `src/lib/`
- **Depends on:** Task 1
- **Acceptance criteria:**
  - [ ] User can enter a description → click Generate → see skill draft
  - [ ] User can enter a test input → click Run → see output
  - [ ] User can select text in output → FeedbackPanel appears
  - [ ] User enters reason → clicks Refine → DiffViewer shows changes
  - [ ] Version bar shows v1, v2, v3... and allows switching back
  - [ ] Copy skill button works
  - [ ] Uses mock API responses (fetch to `/api/*`) — does not call Anthropic SDK directly from client
  - [ ] `pnpm test` passes

### Task 4: Integration & Wiring
- **Assigned to:** Lead (you)
- **Depends on:** Task 2, Task 3
- **Acceptance criteria:**
  - [ ] Full end-to-end flow works: generate → test → highlight → refine → diff → re-test
  - [ ] `pnpm test && pnpm tsc --noEmit && pnpm lint` passes
  - [ ] Deployed to Vercel

## Rollback Plan

Each task has its own commits. If integration fails, revert to the last commit of Task 3.