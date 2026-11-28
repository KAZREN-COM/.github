# KAZREN

Maison de prêt-à-porter. Architecture e-commerce headless sur Cloudflare.

**Site** — [kazren.com](https://kazren.com)

## Plateforme

| Domaine | Rôle |
|---------|------|
| [kazren.com](https://github.com/KAZREN-COM/kazren.com) | Vitrine — marque, collections, campagnes |
| [store.kazren.com](https://github.com/KAZREN-COM/store.kazren.com) | Boutique — produits, panier, checkout |
| [customer.kazren.com](https://github.com/KAZREN-COM/customer.kazren.com) | Espace client — compte, commandes, favoris |
| [admin.kazren.com](https://github.com/KAZREN-COM/admin.kazren.com) | Administration — stocks, commandes, stats |
| [api.kazren.com](https://github.com/KAZREN-COM/api.kazren.com) | API centrale — auth, métier, médias |

## Stack

React · Vite · TypeScript · Hono · Cloudflare Workers & Pages · R2 · Supabase (Postgres + Auth)

Une API, quatre fronts indépendants, une seule source de vérité métier.
