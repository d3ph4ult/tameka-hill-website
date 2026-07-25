# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## What this is

A personal-brand marketing site for a public speaker / résumé-writing
consultant: a public landing page (hero, services, booking, portfolio,
testimonials, FAQ, contact) plus an auth-gated `/admin` dashboard, backed by
Supabase. All public content ships with placeholder demo data and degrades
gracefully to that placeholder content when Supabase isn't configured — see
README.md's "Placeholder content to replace" section before treating any
name, bio, testimonial, or social handle as real.

## Commands

```bash
npm install
cp .env.example .env.local   # Supabase keys — see README.md "Supabase setup"
npm run dev                  # Next.js dev server (Turbopack), http://localhost:3000
npm run build                # production build
npm run start                # serve the production build
npm run lint                 # eslint
```

There is no test suite in this repo.

Supabase schema changes live in `supabase/migrations/*.sql`, applied by
pasting them into the Supabase SQL editor in order (no CLI/migration runner
is wired up) — see README.md "Supabase setup" for the full sequence
including creating the first admin user.

## Architecture

**This is a pre-release Next.js version (16.2.10) with API surface that
differs from training data.** Before writing routing/data-fetching/caching
code, check `node_modules/next/dist/docs/` for the current API — most
notably:

- **`src/proxy.ts` is this version's `middleware.ts`** (note the exported
  `proxy` function name, not `middleware`). It does a cookie-presence check
  only, redirecting unauthenticated `/admin/*` requests to `/admin/login`.
  It deliberately does **not** perform the real authorization check.

**Two-layer auth-gate pattern**: `proxy.ts` is an optimistic gate (session
cookie exists or not); the real check — is this user in the `admins` table
— happens in `src/app/admin/(protected)/layout.tsx`, which queries Supabase
server-side and redirects if the user isn't allow-listed. Admin server
actions (`src/app/admin/actions.ts`) each re-check via their own
`requireAdmin()` helper, since RLS is the actual enforcement boundary, not
the UI gate. When adding a new admin action or route, follow this same
"layout redirects, action re-verifies" pattern rather than trusting the
proxy check alone.

**Supabase client split** (`src/lib/supabase/`): `client.ts` for Client
Components (`createBrowserClient`), `server.ts` for Server
Components/Actions (`createServerClient` bound to `next/headers` cookies).
Use whichever matches where the calling code runs. `config.ts` exposes
`isSupabaseConfigured()`, checked throughout the app so the site runs
without a Supabase project (public pages show fallback content; `/admin`
shows a setup notice) instead of crashing — preserve this fallback whenever
touching data-fetching code.

**No generated Database types**: `src/lib/types.ts` hand-defines row
interfaces (`Booking`, `Testimonial`, `SocialLink`, etc.) instead of a
`Database` generic passed to the Supabase clients — see the comment at the
bottom of that file for why. Once a real Supabase project exists, the
intended migration path is `supabase gen types typescript` wired into
`lib/supabase/client.ts`/`server.ts`, at which point these hand-rolled
interfaces should be replaced, not kept alongside.

**Data fetching for public pages** goes through `src/lib/data.ts`
(`getSocialLinks`, `getTestimonials`, `getPortfolioImages`), each of which
returns hardcoded fallback data mirroring `supabase/migrations/0002_seed.sql`
on any error or when Supabase isn't configured. Keep fallback arrays in sync
with the seed migration when either changes.

**Server actions** split by audience:
`src/app/actions/*.ts` (booking, contact, social-click — public, no auth) vs.
`src/app/admin/actions.ts` (all admin mutations, each behind `requireAdmin()`).
Public form actions follow a `useActionState`-compatible signature
(`(prevState, formData) => ActionState`); the `ActionState` shape types live
in `src/lib/action-state.ts` rather than the `"use server"` action files,
because a `"use server"` file may only export async functions.

**Bot mitigation**: booking and contact forms use a honeypot field
(`company`, validated in `src/lib/validation.ts` as `z.string().max(0)`) —
if it's filled in, the action fake-succeeds without writing to the
database. Preserve this when touching those schemas/actions.

**Row Level Security is the real access boundary**, not application code —
public inserts (bookings, contact, social clicks) and public reads
(published testimonials/portfolio, active social links) are allowed
directly by policy; everything else requires a row in `admins`. Full policy
set: `supabase/migrations/0001_init.sql`.

**Transactional email** (`src/lib/email.ts`, used from
`src/app/actions/booking.ts` and `contact.ts`) is optional and silently
no-ops without `RESEND_API_KEY`/`RESEND_FROM_EMAIL` — booking/contact writes
to Supabase always succeed independent of email delivery.

**Site copy as data**: nav links, services, FAQ, stats, and contact info
live in `src/lib/constants.ts` rather than scattered through components —
check there first before hunting for hardcoded strings in section
components.
