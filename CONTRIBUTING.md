# Contribution Kazren

## Workflow obligatoire (après bootstrap)

1. Créer une **Issue** (feature ou bug) et s’assigner.
2. Créer une branche depuis `main` : `feat/#N-slug` ou `fix/#N-slug`.
3. Implémenter, commits conventionnels (`feat:`, `fix:`, `chore:`).
4. Ouvrir une **PR** liée à l’Issue (`Fixes #N`), s’assigner.
5. Review → merge sur `main` → déployer le repo concerné.

Le bootstrap initial a été poussé directement sur `main`. **Toute modification suivante** suit ce flux Issue + PR.

## Architecture

- Logique métier, auth, paiements, stocks → **uniquement** `api.kazren.com`
- Fronts = UI + appels API
- Données : Supabase (Postgres + Auth)
- Médias : Cloudflare R2
- Edge : Cloudflare Workers (API) + Pages (fronts)

## Secrets

Ne jamais committer `.env`, `.dev.vars`, clés Supabase/Stripe/Cloudflare.
