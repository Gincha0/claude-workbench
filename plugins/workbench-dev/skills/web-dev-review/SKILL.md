---
name: web-dev-review
description: Review web code in Gints's stack (Next.js App Router, TypeScript, Tailwind CSS, Sanity CMS) for correctness, security, architecture, performance and readability, and call out red flags. Use when reviewing a PR, a diff, a component, a page, a GROQ query or a schema in that stack.
---

# Skill: Web Dev Review

> Code review and architecture pattern frameworks for the primary stack.
> Stack: Next.js, TypeScript, Tailwind CSS, Sanity CMS.

---

## Review Priorities (in order)

1. **Correctness** — does it do what it's supposed to?
2. **Security** — any injection vectors, exposed secrets, unsafe inputs?
3. **Architecture** — does it fit the existing patterns, or is it introducing new ones unnecessarily?
4. **Performance** — unnecessary re-renders, blocking operations, unoptimized assets?
5. **Readability** — would the author understand this in 6 months?

Style and formatting are last — handled by tooling, not review.

---

## Architecture Patterns (Next.js / App Router)

- Server Components by default — only use Client Components when interactivity requires it
- Data fetching at the component level where possible — colocate data with usage
- Avoid prop drilling beyond 2 levels — lift state or use context deliberately
- Route handlers for API needs — avoid creating a parallel Express-style backend
- Environment variables: server-side secrets never exposed to client bundle

## TypeScript Standards

- Strict mode, no `any` without documented reason
- Prefer `type` over `interface` for data shapes, `interface` for extendable contracts
- Zod or equivalent for runtime validation at system boundaries (API inputs, form data)
- Avoid type assertions (`as`) — fix the type instead

## Tailwind Conventions

- Utility-first, no custom CSS unless Tailwind genuinely can't do it
- Extract to components, not to `@apply` — `@apply` defeats the purpose
- Responsive: mobile-first always (`sm:`, `md:`, `lg:`)
- Dark mode via `dark:` variants, not JS class toggling

## Sanity CMS Patterns

- Schema first — define types before building queries
- GROQ queries colocated with the component that uses them
- Never expose raw Sanity tokens client-side — server-side fetch only
- Portable Text rendering via `@portabletext/react` with typed components

---

## Red Flags to Call Out Immediately

- `useEffect` for data fetching in App Router (use server components instead)
- Secrets in `.env.local` committed to git
- `any` types in critical paths (auth, payments, data models)
- Unvalidated user input passed to database queries or shell commands
- Client Components wrapping entire pages unnecessarily

---

*Domain: web development / full-stack*
