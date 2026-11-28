# Kazren — guide agents (Cursor / Claude / Codex)

## Contexte

Kazren est une plateforme e-commerce multi-domaines (org GitHub `KAZREN-COM`).

| Domaine | Rôle |
|---------|------|
| kazren.com | Vitrine marque |
| store.kazren.com | Boutique |
| customer.kazren.com | Espace client |
| admin.kazren.com | Administration |
| api.kazren.com | API Hono / Cloudflare Workers |

Backend : Supabase (Postgres + Auth) + Cloudflare R2.

## Règles non négociables

1. Toute logique métier / auth / paiement / stock vit dans `api.kazren.com`.
2. Les fronts ne font que UI + appels HTTP à l’API (et Auth Supabase côté client si besoin).
3. Après le bootstrap : **chaque modification = Issue + PR assignée**.
4. Pas de secrets dans git.
5. Conventional commits. PR body contient `Fixes #N`.
6. Design fronts : typographie expressive, pas de thème purple/cream générique, hero plein cadre sur la vitrine.

## Workflow agent

1. Lire l’Issue / le brief.
2. Travailler uniquement dans le repo concerné.
3. Brancher `feat/#N-slug` depuis `main`.
4. Implémenter + tester (`pnpm check` / `pnpm build` / `pnpm dev`).
5. Ouvrir PR liée à l’Issue, s’assigner.

## Stack

- Fronts : React + Vite + TypeScript + Cloudflare Pages
- API : Hono + Workers + Wrangler
- Auth : Supabase Auth (JWT Bearer vers l’API)
- Paiements : Stripe (stub au bootstrap)
