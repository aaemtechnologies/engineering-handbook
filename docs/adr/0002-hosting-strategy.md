# ADR-0002: Hosting — Firebase Hosting for Firebase apps, Cloudflare Pages for static sites

- **Status:** Accepted
- **Date:** 2026-12-02
- **Decider(s):** Syed
- **Related:** ADR-0003, [Architecture overview](../architecture/overview.md)

## Context

AAEM's apps are Angular frontends with Firebase (Firestore, Auth) backends. The marketing site
aaemtechnologies.com is static and already on Cloudflare (DNS + Pages). Rewards Pilot was deployed
manually from a laptop with `wrangler`, with no test environment, while a live vendor uses it.

Free-tier facts (as of 2026-12-02):
- **Cloudflare Pages Free:** unlimited bandwidth and requests; 500 builds/month (not used when GitHub Actions builds).
- **Firebase Hosting (no-cost):** 10 GB storage, 10 GB/month transfer; over the transfer limit the site is disabled until next month.
  **Blaze:** US$0.026/GB storage, US$0.15/GB transfer beyond the free amounts.

## Options considered

1. **Everything on Firebase Hosting** — one console; native Auth/Firestore integration; preview channels per PR; rewrites to Cloud Functions/Run. Bandwidth-capped on the free plan.
2. **Everything on Cloudflare Pages** — unlimited bandwidth, edge security, Workers. Two consoles for Firebase apps; Auth redirect sign-in needs extra proxy setup.
3. **Split by app type** — Firebase Hosting for Firebase-backed apps, Cloudflare Pages for static/marketing sites.

## Decision

We will **use option 3**:
- **Firebase-backed apps (Rewards Pilot, future client apps):** Firebase Hosting, in the same Firebase project as Firestore/Auth.
- **Static and marketing sites (aaemtechnologies.com):** Cloudflare Pages.

Pilot stage stays on the no-cost plan. **Before real vendors depend on an app, switch its prod project to Blaze with a budget alert (A$10)** so a busy month costs cents instead of taking the app offline.

## Consequences

- **Positive:** one console per app; PR preview URLs; safe path to Cloud Functions; marketing site keeps unlimited bandwidth.
- **Negative:** two hosting providers to know; Firebase bandwidth is metered on Blaze.
- **Follow-ups:** migrate Rewards Pilot from Cloudflare Pages to Firebase Hosting; point a subdomain (e.g. `app.aaemtechnologies.com`) at it.

## Revisit when

A Firebase app's transfer exceeds ~50 GB/month, or an app needs edge logic → consider moving its frontend to Cloudflare Pages and keeping Firebase as backend only.
