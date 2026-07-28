# Farine — SaaS de gestion de boulangerie (PWA)

Application multi-boulangeries (multi-tenant) : ventes, production, stock,
recettes, revendeurs/ardoise, employes, depenses, finances — avec tableau de
bord temps reel. Batie en React + Tailwind CSS v4, backend Supabase (Postgres
+ Auth + RLS).

## Deja configure pour vous
Le backend Supabase est deja cree et connecte dans `src/lib/supabaseClient.js`
(projet "Boulangerie SaaS"). Vous n'avez rien a configurer cote base de
donnees pour demarrer.

## Lancer en local
```bash
npm install
npm run dev
```
Ouvrez http://localhost:5173

## Mettre en ligne (Vercel — gratuit, ~2 minutes)
```bash
npm install -g vercel
vercel
```
Suivez les instructions (connexion, puis `vercel --prod` pour la mise en ligne
definitive). Vercel detecte automatiquement Vite/React, aucune configuration
necessaire.

Alternative : Netlify (glisser-deposer le dossier apres `npm run build`,
qui genere `dist/`).

## Premiere utilisation
1. Ouvrez l'app → **Creer ma boulangerie**.
2. Selon la configuration de votre projet Supabase, un email de confirmation
   peut etre envoye — cliquez le lien puis reconnectez-vous.
3. Renseignez le nom de votre boulangerie → vous arrivez sur le tableau de
   bord, vide et pret a recevoir vos donnees.
4. Chaque nouvelle boulangerie qui s'inscrit obtient ses propres donnees,
   totalement isolees des autres (securite au niveau base de donnees, via
   Row Level Security).

## Structure
- `src/pages/` — un fichier par ecran (Dashboard, Ventes, Stock...)
- `src/components/ResourcePage.jsx` — page CRUD generique reutilisee par la
  plupart des modules (config par tableau de colonnes)
- `src/context/AuthContext.jsx` — session, profil, boulangerie (tenant) actifs
- `src/lib/supabaseClient.js` — connexion Supabase

## Base de donnees (Supabase)
Projet : `Boulangerie SaaS` (region eu-west-1). Tables principales : tenants,
profiles, products, raw_materials, recipes, purchases, productions, sales,
resellers, employees, expenses. Vues calculees : v_stock_raw_materials,
v_stock_products, v_receivables, v_finances_summary. Toutes les tables
metier sont protegees par Row Level Security (isolation stricte par
boulangerie).

## Pour aller plus loin
- Plans tarifaires / facturation (Stripe) pour la mise en location du SaaS
- Export PDF des factures de vente
- Notifications (SMS/WhatsApp) sur alertes de stock
- Mode hors-ligne PWA (cache local + synchronisation)
