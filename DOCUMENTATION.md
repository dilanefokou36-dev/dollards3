# Documentation complète — BookStore Business Core

**Plateforme d'information sur le métier de libraire**
Projet 3GI — Semestre 2 — 2025-2026

---

## Table des matières

1. [Présentation générale](#1-présentation-générale)
2. [Structure du projet](#2-structure-du-projet)
3. [Le dossier `content/` — Les données](#3-le-dossier-content--les-données)
4. [Le dossier `web/` — L'application](#4-le-dossier-web--lapplication)
5. [Les pages (`src/app/`)](#5-les-pages-srcapp)
6. [Les composants (`src/components/`)](#6-les-composants-srccomponents)
7. [Les utilitaires (`src/lib/`)](#7-les-utilitaires-srclib)
8. [Les types TypeScript (`src/types/`)](#8-les-types-typescript-srctypes)
9. [Les fichiers de configuration](#9-les-fichiers-de-configuration)
10. [Comment modifier le projet](#10-comment-modifier-le-projet)
11. [Glossaire](#11-glossaire)

---

## 1. Présentation générale

BookStore Business Core est une **plateforme web statique** qui présente le métier de libraire : formation, espaces d'exercice, produits, économie, outils, etc.

### Stack technique

| Technologie | Rôle |
|-------------|------|
| **Next.js 14** (App Router) | Framework React pour le rendu des pages |
| **React 18** | Bibliothèque UI |
| **TypeScript** | Typage statique |
| **Tailwind CSS 3** | Framework CSS utilitaire |
| **Node.js** | Environnement d'exécution |

### Fonctionnement

```
Page web (Next.js SSR)
    │
    ├── Appelle l'API REST (Spring Boot) ── si disponible
    │
    └── Sinon, lit directement les fichiers JSON
        dans content/fr/ (Node.js fs)
```

Le site fonctionne **sans backend** : il lit directement les fichiers JSON stockés dans `content/fr/`. Un backend Spring Boot est optionnel (non utilisé, non présent dans le projet nettoyé).

---

## 2. Structure du projet

```
dollards3/
├── README.md              ← Documentation d'installation
├── content/               ← Données du site (fichiers JSON)
│   └── fr/                ←   Version française
└── web/                   ← Application Next.js
    ├── public/images/     ← Images statiques locales
    ├── src/
    │   ├── app/           ← Pages (routes du site)
    │   ├── components/    ← Composants React réutilisables
    │   ├── lib/           ← Utilitaires (API, contenu, constantes)
    │   └── types/         ← Types TypeScript
    ├── package.json       ← Dépendances npm
    ├── next.config.mjs    ← Configuration Next.js
    ├── tailwind.config.ts ← Thème Tailwind
    ├── tsconfig.json      ← Configuration TypeScript
    └── ...                ← Autres fichiers de config
```

---

## 3. Le dossier `content/` — Les données

Le dossier `content/fr/` contient **16 fichiers JSON**. Chaque fichier correspond au contenu textuel d'une page du site.

### Liste des fichiers

| Fichier | Page associée | Contenu |
|---------|---------------|---------|
| `site.json` | Toutes les pages | Nom du site, description, auteur |
| `carousel.json` | Accueil | Diapositives du carrousel (5 slides) |
| `metier.json` | `/metier` | Définition, catégories, conditions |
| `quotidien.json` | `/quotidien` | Journée type, facettes, témoignage, vidéo |
| `difficultes.json` | `/difficultes` | Défis, impacts, solutions |
| `formation.json` | `/formation` | Diplômes, compétences |
| `espaces.json` | `/espaces` | Types de librairies |
| `produits.json` | `/produits` | Types de livres, services |
| `achats.json` | `/achats` | Circuit d'achat, flux financiers |
| `economie.json` | `/economie` | Leviers économiques, répartition CA |
| `outils.json` | `/outils` | Logiciels et outils |
| `reseau.json` | `/reseau` | Transposition réseau ↔ métier |
| `protocoles.json` | `/protocoles` | Règles métier |
| `galerie.json` | `/galerie` | Photos (Unsplash) |
| `contact.json` | `/contact` | Email, coordonnées |

### Comment modifier un contenu textuel ?

1. Ouvre le fichier JSON correspondant dans `content/fr/`
2. Modifie la valeur du champ souhaité
3. Sauvegarde le fichier
4. Redémarre le serveur (`npm run dev`) ou actualise la page

**Exemple** — Modifier l'accroche du site :

```json
// content/fr/site.json
{
  "name": "BookStore Business Core",
  "tagline": "Votre nouvelle accroche ici",   ← Modifie cette ligne
  "description": "...",
  "author": "..."
}
```

**Structure type d'un fichier JSON de page :**

```json
{
  "title": "Titre de la page",
  "intro": "Introduction",
  "heroImage": {
    "src": "https://images.unsplash.com/...",
    "alt": "Description",
    "credit": "Photographe — Unsplash"
  },
  // Données spécifiques à la page...
}
```

---

## 4. Le dossier `web/` — L'application

### 4.1 Fichiers de configuration racine

| Fichier | Rôle |
|---------|------|
| `package.json` | Liste des dépendances et scripts npm |
| `next.config.mjs` | Configuration Next.js (domaines d'images autorisés) |
| `tailwind.config.ts` | Thème Tailwind (couleurs, polices, animations) |
| `tsconfig.json` | Configuration TypeScript |
| `postcss.config.mjs` | Configuration PostCSS (pour Tailwind) |
| `.eslintrc.json` | Règles de linting |
| `.env.local` | Variables d'environnement locales |
| `.gitignore` | Fichiers ignorés par Git |

### 4.2 `next.config.mjs` — Configuration Next.js

Ce fichier configure les domaines d'images autorisés (Unsplash, YouTube) :

```javascript
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.unsplash.com",
        pathname: "/**",
      },
      {
        protocol: "https",
        hostname: "img.youtube.com",
        pathname: "/**",
      },
    ],
  },
};
```

Pour ajouter un nouveau domaine d'images, il suffit d'ajouter une entrée à `remotePatterns`.

### 4.3 `tailwind.config.ts` — Thème Tailwind

Définit les couleurs, polices, ombres et animations du site :

| Couleur | Usage |
|---------|-------|
| `accent` (#ff6944) | Liens, boutons, éléments interactifs |
| `ink` (#343434) | Texte principal |
| `heading` (#000000) | Titres |
| `canvas` (#f3f3f3) | Fond de page |
| `bordeaux` (#6b2c3e) | Header du ChatBot, sections spéciales |
| `forest` (#2d4a3e) | Messages de confirmation |
| `cream` (#faf8f5) | Fond alternatif des tableaux |

Polices :
- **Poppins** (sans-serif) — texte général
- **Literata** (serif) — titres

---

## 5. Les pages (`src/app/`)

Next.js App Router crée automatiquement une route pour chaque dossier dans `src/app/`. Le fichier `page.tsx` dans chaque dossier devient la page accessible à l'URL correspondante.

### Liste des pages et routes

| Route | Dossier | Contenu |
|-------|---------|---------|
| `/` | `src/app/page.tsx` | Accueil : carrousel, cartes rapides, section livreur, commentaires |
| `/metier` | `src/app/metier/page.tsx` | Définition, catégories, conditions d'exercice |
| `/quotidien` | `src/app/quotidien/page.tsx` | Journée type, facettes, témoignage, vidéo YouTube |
| `/difficultes` | `src/app/difficultes/page.tsx` | Défis, impacts, pistes de solutions |
| `/formation` | `src/app/formation/page.tsx` | Diplômes, compétences transversales |
| `/espaces` | `src/app/espaces/page.tsx` | Types de librairies avec photos |
| `/produits` | `src/app/produits/page.tsx` | Types de livres, services |
| `/achats` | `src/app/achats/page.tsx` | Circuit d'achat, flux financiers, moyens de paiement |
| `/economie` | `src/app/economie/page.tsx` | Leviers économiques, répartition CA |
| `/outils` | `src/app/outils/page.tsx` | Logiciels et outils du libraire |
| `/reseau` | `src/app/reseau/page.tsx` | Concepts réseau appliqués au métier |
| `/protocoles` | `src/app/protocoles/page.tsx` | Règles métier |
| `/galerie` | `src/app/galerie/page.tsx` | Galerie photos en masonry |
| `/contact` | `src/app/contact/page.tsx` | Formulaire de contact, coordonnées |

### Structure d'une page type

Chaque page suit le même patron :

```tsx
// Exemple : src/app/formation/page.tsx
import { PageHero } from "@/components/layout/PageHero";
import { getPageContent } from "@/lib/content/fetch-content";

export const metadata = { title: "Titre de l'onglet" };

export default async function MaPage() {
  const data = await getPageContent<{ ... }>("slug", "fichier.json");

  return (
    <>
      <PageHero title={data.title} intro={data.intro} image={data.heroImage} />
      {/* Contenu spécifique */}
    </>
  );
}
```

**Explication :**
1. `getPageContent<T>()` charge les données JSON typées
2. `PageHero` affiche l'en-tête avec titre, introduction et image optionnelle
3. Le JSX après `PageHero` est le contenu spécifique de la page

### Layout racine (`src/app/layout.tsx`)

C'est le squelette commun à toutes les pages :

```tsx
<html lang="fr">
  <body>
    <Header />                    ← Barre de navigation
    <main>{children}</main>       ← Contenu de la page
    <Footer />                    ← Pied de page
    <ChatBot />                   ← Assistant virtuel (flottant)
  </body>
</html>
```

Il définit aussi :
- Les polices Google (Literata + Poppins)
- Les métadonnées (titre, description)

---

## 6. Les composants (`src/components/`)

Les composants sont organisés par fonctionnalité dans des sous-dossiers :

### Layout

| Composant | Fichier | Rôle |
|-----------|---------|------|
| **Header** | `layout/Header.tsx` | Barre de navigation responsive avec menu hamburger mobile. Affiche le logo "B" et tous les liens de navigation. |
| **Footer** | `layout/Footer.tsx` | Pied de page avec liens vers les rubriques et description du site. |
| **PageHero** | `layout/PageHero.tsx` | Bannière de page réutilisable : titre + introduction + image optionnelle à droite. |
| **BookSalesLink** | `layout/BookSalesLink.tsx` | Bannière "Plateforme de vente — bientôt disponible" affichée sur l'accueil et la page achats. |

### Accueil

| Composant | Fichier | Rôle |
|-----------|---------|------|
| **ImageCarousel** | `home/ImageCarousel.tsx` | Carrousel plein écran avec 5 slides, navigation par points et flèches, lecture automatique. |
| **FeatureCards** | `home/FeatureCards.tsx` | 4 cartes d'accès rapide aux rubriques (Découvrir le métier, Le quotidien, Achats & flux, Modélisation réseau). |

### Pages spécifiques

| Composant | Fichier | Rôle |
|-----------|---------|------|
| **ActorTable** | `metier/ActorTable.tsx` | Tableau des acteurs réseau (utilisé dans `/reseau`). Affiche acteur, rôle métier, rôle réseau. |
| **GalleryGrid** | `gallery/GalleryGrid.tsx` | Grille masonry responsive (colonnes CSS) pour la galerie photos. |
| **ContactForm** | `contact/ContactForm.tsx` | Formulaire de contact avec nom, email, message. Envoie à l'API `/api/v1/contact`. |

### Fonctionnalités globales

| Composant | Fichier | Rôle |
|-----------|---------|------|
| **ChatBot** | `chatbot/ChatBot.tsx` | Assistant virtuel flottant (coin bas-droit). 14 FAQ intégrées. Fonctionne sans backend. |
| **CommentSection** | `comments/CommentSection.tsx` | Champ de saisie "Vos impressions" sur l'accueil. Stocke le message dans localStorage. |

### Comment ajouter un nouveau composant ?

1. Crée un dossier dans `src/components/` (ex: `src/components/ma-fonctionnalite/`)
2. Crée le fichier du composant (ex: `MonComposant.tsx`)
3. Exporte la fonction :
   ```tsx
   export function MonComposant() {
     return <div>...</div>;
   }
   ```
4. Importe-le dans la page où tu veux l'utiliser :
   ```tsx
   import { MonComposant } from "@/components/ma-fonctionnalite/MonComposant";
   ```

---

## 7. Les utilitaires (`src/lib/`)

### `lib/api/client.ts` — Client API

```typescript
apiFetch<T>(path, init?)
```

Fonction générique pour appeler l'API REST Spring Boot. Si l'API n'est pas disponible, les pages utilisent le fallback JSON.

**Configuration :** L'URL de base est définie par `NEXT_PUBLIC_API_URL` dans `.env.local`.

### `lib/content/fetch-content.ts` — Chargeur de contenu

```typescript
getPageContent<T>(slug, fallbackFile)   // Charge une page
getSiteContent<T>()                     // Charge les métadonnées du site
getCarouselSlides()                     // Charge les slides du carrousel
```

**Stratégie :**
1. Tente d'appeler l'API REST
2. Si l'API échoue, lit le fichier JSON local dans `content/fr/`
3. Le temps de revalidation est de 60 secondes

### `lib/content/loader.ts` — Lecteur JSON

```typescript
loadJson<T>(filename)  // Lit et parse un fichier JSON
```

Lit un fichier JSON depuis le dossier `content/fr/` (défini par `CONTENT_DIR`).

### `lib/constants/routes.ts` — Navigation

```typescript
NAV_ITEMS      // Tableau des 14 routes du site
QUICK_LINKS    // 5 liens rapides pour les FeatureCards
```

### `lib/utils/cn.ts` — Classes CSS

```typescript
cn(...classes)  // Concatène les classes CSS non vides
```

Utilitaire simple (remplace `clsx` + `tailwind-merge`) pour fusionner des classes conditionnelles.

---

## 8. Les types TypeScript (`src/types/`)

### `types/content.ts`

```typescript
interface CarouselSlide {
  id: string;         // Identifiant unique
  src: string;        // URL de l'image
  alt: string;        // Texte alternatif
  title: string;      // Titre affiché
  subtitle: string;   // Sous-titre
  credit: string;     // Crédit photo
}

interface ImageMeta {
  src: string;        // URL de l'image
  alt: string;        // Texte alternatif
  credit: string;     // Crédit photo
}

interface GalleryImage extends ImageMeta {
  id: string;         // Identifiant
  caption: string;    // Légende
  location: string;   // Catégorie/Lieu
}
```

---

## 9. Les fichiers de configuration

### `package.json` — Dépendances

```json
{
  "scripts": {
    "dev": "next dev",          // Lancement en développement (localhost:3000)
    "build": "next build",      // Build pour production
    "start": "next start",      // Lancement en production
    "lint": "next lint"         // Vérification du code
  }
}
```

**Dépendances :**
- `next` — Framework
- `react` / `react-dom` — UI
- `typescript` — Typage
- `tailwindcss` — CSS
- `eslint` — Qualité du code

### `next.config.mjs`

Autorise les images depuis `images.unsplash.com` et `img.youtube.com`.

### `tailwind.config.ts`

Couleurs, polices (Poppins + Literata), ombres, animations.

---

## 10. Comment modifier le projet

### 10.1 Modifier un texte

1. Trouve le fichier JSON correspondant dans `content/fr/`
2. Modifie la valeur souhaitée
3. Redémarre le serveur

### 10.2 Modifier une image du carrousel

1. Ouvre `content/fr/carousel.json`
2. Modifie `src` (URL de l'image), `alt`, `title`, `subtitle`, `credit`
3. Sauvegarde

### 10.3 Ajouter une nouvelle page

1. Crée un dossier dans `src/app/` (ex: `src/app/nouvelle-page/`)
2. Crée `page.tsx` :
   ```tsx
   import { PageHero } from "@/components/layout/PageHero";
   import { getPageContent } from "@/lib/content/fetch-content";

   export const metadata = { title: "Ma nouvelle page" };

   export default async function NouvellePage() {
     const data = await getPageContent<{ title: string; intro: string }>(
       "nouvelle-page", "nouvelle-page.json"
     );
     return (
       <>
         <PageHero title={data.title} intro={data.intro} />
         <section className="page-container py-12">
           {/* Ton contenu */}
         </section>
       </>
     );
   }
   ```
3. Crée le fichier JSON `content/fr/nouvelle-page.json`
4. Ajoute la route dans `src/lib/constants/routes.ts`

### 10.4 Ajouter une image

1. Choisis une image libre de droits sur [Unsplash](https://unsplash.com)
2. Copie l'URL de l'image (format : `https://images.unsplash.com/photo-XXXXX?w=1200&q=80`)
3. Ajoute-la dans le fichier JSON concerné (objet avec `src`, `alt`, `credit`)

### 10.5 Modifier le style

- **Couleurs globales :** `tailwind.config.ts` (section `colors`)
- **Styles réutilisables :** `src/app/globals.css` (classes `.page-container`, `.btn-primary`, etc.)
- **Style d'un composant :** directement dans le fichier `.tsx` avec Tailwind

### 10.6 Commandes essentielles

```bash
# Lancer le serveur de développement
npm run dev

# Build pour production
npm run build

# Lancer en production
npm run start

# Vérifier le code
npm run lint
```

### 10.7 Modifier la navigation

Ouvre `src/lib/constants/routes.ts` :

```typescript
export const NAV_ITEMS = [
  { href: "/", label: "Accueil" },
  { href: "/metier", label: "Le métier" },
  // Ajoute ou retire des entrées ici...
  { href: "/contact", label: "Contact" },
] as const;
```

### 10.8 Ajouter une question au ChatBot

Ouvre `src/components/chatbot/ChatBot.tsx`, cherche le tableau `FAQ` et ajoute une entrée :

```typescript
{
  keywords: ["mot-clé1", "mot-clé2"],
  answer: "Votre réponse ici..."
},
```

---

## 11. Glossaire

| Terme | Définition |
|-------|------------|
| **Next.js** | Framework React pour le rendu côté serveur (SSR) et la génération statique |
| **App Router** | Système de routage de Next.js 13+ basé sur les dossiers |
| **PageHero** | Composant de bannière réutilisable (titre + intro + image) |
| **Tailwind CSS** | Framework CSS utilitaire (classes dans le HTML) |
| **SSR** | Server-Side Rendering — rendu côté serveur |
| **Unsplash** | Banque d'images libres de droits |
| **Fallback JSON** | Mécanisme de repli : si l'API est indisponible, lit les fichiers JSON locaux |
| **localStorage** | Stockage local dans le navigateur (utilisé pour les commentaires) |
| **Masonry** | Disposition en grille à hauteurs variables (type Pinterest) |

---

*Document générée le 28 mai 2026 — Projet BookStore Business Core*
