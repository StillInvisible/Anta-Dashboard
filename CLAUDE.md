# Anta Dashboard — CLAUDE.md

## Ce qu'est ce projet
Dashboard web basé sur les données du mini-jeu Hypixel Skyblock.
Il extrait les données brutes via Hypixel API et Coflnet API,
les nettoie, les structure, puis les analyse via algorithmes et IA
pour les afficher sous forme de charts et outils interactifs.

## Stack technique
- Backend  : Node.js + Express
- Database : Supabase (PostgreSQL)
- Frontend : React + Vite + Tailwind CSS
- Charts   : TradingView Lightweight Charts
- Déploiement : VPS Hostinger KVM1 via GitHub Actions
- Repo     : https://github.com/StillInvisible/Anta-Dashboard

## Arborescence du projet
```
anta-dashboard/
├── CLAUDE.md
├── docs/
│   ├── ARCHITECTURE.md     ← schéma des couches, flux de données
│   ├── CONVENTIONS.md      ← règles de nommage et de code
│   ├── API_CONTRACTS.md    ← endpoints, rate limits, structure des réponses
│   └── DATA_SCHEMA.md      ← structure des données nettoyées (contrat sacré)
├── backend/
│   ├── CLAUDE.md           ← contexte backend, ce qui existe déjà
│   └── src/
├── frontend/
│   ├── CLAUDE.md           ← contexte frontend, composants existants
│   └── src/
└── shared/
    └── types/              ← TypeScript types partagés backend/frontend
```
## Règles absolues — ne jamais déroger
1. Ne jamais coder directement sur `main`
2. Toujours créer une branche `feat/nom-feature` depuis `dev`
3. Ne jamais modifier `docs/DATA_SCHEMA.md` sans validation explicite
4. Lire le `CLAUDE.md` du sous-dossier concerné avant chaque session
5. Respecter les rate limits API — aucun appel non throttlé

## Contexte détaillé — lire avant de toucher à une couche
- Architecture et flux de données  → docs/ARCHITECTURE.md
- Conventions de code              → docs/CONVENTIONS.md
- Contrats APIs externes           → docs/API_CONTRACTS.md
- Schéma des données nettoyées     → docs/DATA_SCHEMA.md
- Ce qui existe côté backend       → backend/CLAUDE.md
- Ce qui existe côté frontend      → frontend/CLAUDE.md

## APIs externes — points critiques
- Hypixel API : rate limit strict, données 100% brutes non filtrées
- Coflnet API : rate limit plus souple, données pré-filtrées
- Toujours passer par le rate limiter interne avant tout appel
- Doc Coflnet : https://sky.coflnet.com/api/index.html

## Règle sur la documentation (obligatoire après chaque feature)
À la fin de chaque session de code, tu dois :
1. Mettre à jour le `CLAUDE.md` du sous-dossier concerné avec
   ce que tu viens de créer (fichiers, fonctions, routes)
2. Mettre à jour `DATA_SCHEMA.md` si tu as touché à la structure des données
3. Mettre à jour `API_CONTRACTS.md` si tu as ajouté ou modifié un endpoint
4. Mettre à jour `docs/ARCHITECTURE.md` si le flux de données a changé

## Ce qui ne doit jamais être réécrit sans demande explicite
(Ce bloc sera rempli au fur et à mesure du projet)