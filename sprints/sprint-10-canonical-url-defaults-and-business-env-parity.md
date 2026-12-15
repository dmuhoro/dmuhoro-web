# Sprint 10 — Canonical URL defaults & business env parity

**Date:** 2026-12-15
**Status:** Done

## Goal

Make the live deployments emit correct canonical/OG/sitemap/JSON-LD URLs for the actual `*.vercel.app` production hosts, and align the `business` Vercel project's production env with the portfolio project.

## What changed

- **Canonical/metadata defaults (code)** — `portfolio/app/config.ts` and `business/app/config.ts` now default `SITE_URL` to the live deployment hosts (`https://dmuhoro-portfolio.vercel.app`, `https://dmuhoro-business.vercel.app`) instead of the not-yet-live custom domains. This keeps metadata correct when `NEXT_PUBLIC_SITE_URL` is unset (fail-safe default matches the real host).
- **Business Vercel env (prod)** — set `NEXT_PUBLIC_SITE_URL=https://dmuhoro-business.vercel.app` on the `business` Vercel project (Production) so the built metadata/robots/sitemap/JSON-LD resolve to the live host. (Email/WhatsApp contact values remain code-defaulted and were also applied for parity where accepted.)
- **Redeploy** — both projects rebuilt from the pushed commit so the live builds reflect the corrected defaults.

## Verification

- `npm --prefix portfolio run lint` — clean
- `npm --prefix business run lint` — clean
- `npm --prefix portfolio run build` — clean (static/edge OG)
- `npm --prefix business run build` — clean (static/edge OG)
- Live fetch (Vercel edge) confirms served HTML carries the corrected `og:url`/JSON-LD `url` for the deployed host.
