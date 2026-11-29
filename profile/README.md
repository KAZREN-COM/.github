# KAZREN

Maison lifestyle — vêtements, accessoires téléphone et maison. Architecture e-commerce headless sur Cloudflare, fulfillment POD (Printful auto / Tunetoo manuel).

**Site** — [kazren.com](https://kazren.com)

## Plateforme

| Domaine | Rôle |
|---------|------|
| [kazren.com](https://github.com/KAZREN-COM/kazren.com) | Vitrine — marque, collections, campagnes |
| [store.kazren.com](https://github.com/KAZREN-COM/store.kazren.com) | Boutique — produits, panier, checkout Stripe |
| [customer.kazren.com](https://github.com/KAZREN-COM/customer.kazren.com) | Espace client — compte, commandes, favoris |
| [admin.kazren.com](https://github.com/KAZREN-COM/admin.kazren.com) | Administration — catalogue POD, commandes |
| [api.kazren.com](https://github.com/KAZREN-COM/api.kazren.com) | API centrale — auth, métier, médias, webhooks |

## Stack

React · Vite · TypeScript · Hono · Cloudflare Workers & Pages · Supabase (Postgres + Auth + Storage) · Stripe · Printful

Une API, quatre fronts indépendants, une seule source de vérité métier. Deploy uniquement via GitHub Actions.
