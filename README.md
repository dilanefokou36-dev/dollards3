# BookStore Business Core

Plateforme d'information sur le **métier de libraire** — Projet 3GI, Semestre 2, 2025-2026.

Stack : **Next.js 14** (App Router) + **TypeScript** + **Tailwind CSS 3**.

## Démarrage rapide

```bash
cd web
npm install      # déjà fait
npm run dev      → http://localhost:3000
```

```bash
npm run build    # build production
npm run start    # lancer en production
npm run lint     # vérifier le code
```

## Structure

```
dollards3/
├── content/fr/          # Contenu source (JSON)
├── web/                 # Application Next.js
│   ├── src/app/         # Pages (14 routes)
│   ├── src/components/  # Composants React (11)
│   ├── src/lib/         # Utilitaires (API, chargement, routes)
│   └── src/types/       # Types TypeScript
├── DOCUMENTATION.pdf    # Documentation complète
└── README.md
```

## Pages

| Route | Contenu |
|-------|---------|
| `/` | Accueil + carrousel d'images |
| `/metier` | Définition du métier |
| `/quotidien` | Le quotidien du libraire |
| `/difficultes` | Difficultés du métier |
| `/formation` | Diplômes et compétences |
| `/espaces` | Types de librairies |
| `/produits` | Livres et services |
| `/achats` | Circuit d'achat et flux financiers |
| `/economie` | Modèle économique |
| `/outils` | Logiciels professionnels |
| `/reseau` | Modélisation réseau |
| `/protocoles` | Règles métier |
| `/galerie` | Galerie photos (Unsplash) |
| `/contact` | Formulaire de contact |

## Images

Photos libres de droits via [Unsplash](https://unsplash.com) — crédits affichés sur chaque page.

## Documentation

Voir `DOCUMENTATION.pdf` pour la documentation complète du code.
