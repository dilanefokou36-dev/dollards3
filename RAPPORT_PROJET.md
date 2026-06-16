# Rapport de Projet

## BookStore Business Core

**Plateforme d'information sur le métier de libraire au Cameroun**

---

**Projet :** 3GI — Génie Informatique, Semestre 2  
**Année académique :** 2025-2026  
**Étudiant :** [Nom de l'étudiant]  
**Encadrant :** [Nom de l'encadrant]  

---

## Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Objectifs](#2-objectifs)
3. [Technologies utilisées](#3-technologies-utilisées)
4. [Architecture générale](#4-architecture-générale)
5. [Diagrammes UML](#5-diagrammes-uml)
   - 5.1 [Diagramme de cas d'utilisation](#51-diagramme-de-cas-dutilisation)
   - 5.2 [Diagramme de classes](#52-diagramme-de-classes)
   - 5.3 [Diagramme de séquence](#53-diagramme-de-séquence)
   - 5.4 [Diagramme d'activité](#54-diagramme-dactivité)
   - 5.5 [Diagramme de déploiement](#55-diagramme-de-déploiement)
   - 5.6 [Diagramme de composants](#56-diagramme-de-composants)
6. [Structure du projet](#6-structure-du-projet)
7. [Fonctionnalités](#7-fonctionnalités)
8. [Conclusion](#8-conclusion)

---

## 1. Présentation du projet

**BookStore Business Core** est une plateforme web d'information dédiée au métier de libraire, avec un focus particulier sur le contexte camerounais et francophone africain. Elle couvre l'ensemble des aspects de la profession : formation, quotidien, difficultés, économie, outils, espaces d'exercice, et modélisation réseau.

La plateforme sert à la fois de :
- **Ressource documentaire** pour les personnes souhaitant découvrir le métier
- **Support pédagogique** pour le projet académique 3GI
- **Vitrine technologique** démontrant l'utilisation de Next.js 14 avec l'App Router

---

## 2. Objectifs

Les objectifs du projet sont :

1. **Informer** sur les réalités du métier de libraire au Cameroun
2. **Documenter** les différents aspects (formation, outils, économie, etc.)
3. **Interagir** via un chatbot intelligent et un formulaire de contact
4. **Illustrer** à travers une galerie d'images et des témoignages
5. **Modéliser** le réseau d'acteurs et les flux financiers du secteur

---

## 3. Technologies utilisées

| Technologie | Version | Rôle |
|-------------|---------|------|
| **Next.js** | 14.2.18 | Framework React (App Router) |
| **React** | 18.x | Bibliothèque UI |
| **TypeScript** | 5.x | Typage statique |
| **Tailwind CSS** | 3.4.x | Framework CSS utilitaire |
| **Nodemailer** | 8.x | Envoi d'emails |
| **OpenRouter API** | — | API IA pour le chatbot (Gemma 4 31B) |
| **Vercel** | — | Plateforme de déploiement |
| **Node.js** | 20.x | Environnement serveur |

---

## 4. Architecture générale

L'architecture suit le modèle **Client-Serveur** avec rendu côté serveur (SSR) et composants serveur React :

```
┌─────────────────────────────────────────────────────────────────┐
│                      NAVIGATEUR (Client)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │  Pages   │  │ Carrousel│  │ ChatBot  │  │ Formulaire    │  │
│  │  statiques│  │ dynamique│  │ interactif│  │ de contact    │  │
│  └──────────┘  └──────────┘  └──────────┘  └───────────────┘  │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP/HTTPS
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   SERVEUR NEXT.JS (Vercel)                      │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              App Router (Server Components)               │  │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌──────┐ ┌────────┐  │  │
│  │  │ Page   │ │ Page   │ │ Page   │ │Page  │ │ Page   │  │  │
│  │  │ Accueil│ │ Métier │ │ Économie│ │...   │ │ Contact│  │  │
│  │  └────────┘ └────────┘ └────────┘ └──────┘ └────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                           │                                     │
│              ┌────────────┴────────────┐                       │
│              ▼                         ▼                       │
│  ┌──────────────────┐    ┌──────────────────────┐              │
│  │  API Routes      │    │  Content Loader      │              │
│  │  /api/chat       │    │  (fichiers JSON)     │              │
│  │  /api/contact    │    │  public/content-fr/  │              │
│  └──────────────────┘    └──────────────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

### Flux de données

```
Demande de page
       │
       ▼
getPageContent(slug, fallbackFile)
       │
       ├─────► API distante (/api/v1/content/pages/{slug})
       │              │
       │              ├── Succès ? → Retourne les données
       │              │
       │              └── Échec ? → Fallback local
       │                              │
       │                              ▼
       │                     loadJson(filename)
       │                              │
       │                              ▼
       │                   Fichier JSON dans public/content-fr/
       │                   + Cache-busting (_cb=mtime)
       │
       ▼
Page rendue avec PageHero + sections spécifiques
```

---

## 5. Diagrammes UML

### 5.1 Diagramme de cas d'utilisation

```mermaid
graph TD
    subgraph "Plateforme BookStore Business Core"
        UC1("Consulter les informations<br/>sur le métier de libraire")
        UC2("Naviguer entre les pages")
        UC3("Rechercher via le ChatBot")
        UC4("Envoyer un message via<br/>le formulaire de contact")
        UC5("Consulter la galerie d'images")
        UC6("Visualiser le carrousel<br/>de la page d'accueil")
    end

    subgraph "Admin"
        UC7("Modifier le contenu<br/>(fichiers JSON)")
    end

    User("Visiteur") --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6

    Admin("Administrateur") --> UC7
```

**Cas d'utilisation détaillés :**

| ID | Cas d'utilisation | Description | Acteur |
|----|-------------------|-------------|--------|
| UC1 | Consulter les informations | Parcourir les 14 pages thématiques sur le métier de libraire | Visiteur |
| UC2 | Naviguer entre les pages | Utiliser le menu de navigation responsive (desktop/mobile) | Visiteur |
| UC3 | Rechercher via le ChatBot | Poser des questions au chatbot qui répond via FAQ locale ou IA | Visiteur |
| UC4 | Envoyer un message | Remplir et soumettre le formulaire de contact | Visiteur |
| UC5 | Consulter la galerie | Visualiser les images en disposition masonry | Visiteur |
| UC6 | Visualiser le carrousel | Voir les diapositives avec lecture automatique | Visiteur |
| UC7 | Modifier le contenu | Éditer les fichiers JSON pour mettre à jour la plateforme | Admin |

---

### 5.2 Diagramme de classes

```mermaid
classDiagram
    class PageHero {
        +string title
        +string intro
        +ImageMeta image
        +render()
    }

    class ImageMeta {
        +string src
        +string alt
        +string credit
    }

    class GalleryImage {
        +string id
        +string caption
        +string location
    }
    ImageMeta <|-- GalleryImage

    class CarouselSlide {
        +string id
        +string src
        +string alt
        +string title
        +string subtitle
        +string credit
    }

    class ImageCarousel {
        +CarouselSlide[] slides
        +int intervalMs
        -int current
        -bool paused
        +render()
        +nextSlide()
        +prevSlide()
    }

    class Header {
        -bool open
        +render()
    }

    class Footer {
        +render()
    }

    class ChatBot {
        -bool open
        -Message[] messages
        -string input
        +render()
        +sendMessage()
        +askAI()
        +matchFAQ()
    }

    class Message {
        +string role
        +string text
    }

    class ContactezNous {
        -string name
        -string email
        -string message
        -bool sent
        -bool loading
        -string error
        +render()
        +handleSubmit()
    }

    class BookSalesLink {
        +render()
    }

    class FeatureCards {
        +render()
    }

    class GalleryGrid {
        +GalleryImage[] images
        +render()
    }

    class ActorTable {
        +ActorRow[] rows
        +render()
    }

    class ActorRow {
        +string actor
        +string role
        +string networkRole
    }

    class getPageContent {
        +T getPageContent(slug, fallbackFile)
        +T getSiteContent()
        +CarouselSlide[] getCarouselSlides()
    }

    class loadJson {
        +T loadJson(filename)
        -T addCacheBusting(data, mtimeMs)
    }

    class apiFetch {
        +T apiFetch(path, init)
        +string getApiBaseUrl()
    }

    class NAV_ITEMS {
        +NavItem[] NAV_ITEMS
        +NavItem[] QUICK_LINKS
    }

    class cn {
        +string cn(...classes)
    }

    PageHero --> ImageMeta
    PageHero --> getPageContent
    ImageCarousel --> CarouselSlide
    GalleryGrid --> GalleryImage
    ActorTable --> ActorRow
    ChatBot --> Message
    ContactezNous --> cn
    getPageContent --> apiFetch
    getPageContent --> loadJson
    loadJson --> cn
    Header --> NAV_ITEMS
    Footer --> NAV_ITEMS
    FeatureCards --> NAV_ITEMS
```

---

### 5.3 Diagramme de séquence

#### 5.3.1 Navigation et chargement d'une page

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant B as Navigateur
    participant N as Next.js Server
    participant F as File System (JSON)
    participant API as API distante (optionnelle)

    U->>B: Clic sur un lien (ex: "/economie")
    B->>N: Requête HTTP GET /economie
    
    Note over N: Server Component
    
    N->>API: Tentative API fetch
    
    alt API disponible
        API-->>N: Données JSON
    else API indisponible
        N->>F: Lecture fichier economie.json
        F-->>N: Données JSON + mtime
        Note over N: Cache-busting _cb=mtime
    end
    
    N->>N: Rendu du composant PageHero + sections
    N-->>B: HTML + CSS + JS
    B->>U: Affichage de la page
```

#### 5.3.2 Interaction avec le ChatBot

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant B as ChatBot (Client)
    participant S as Serveur Next.js
    participant OR as OpenRouter API

    U->>B: Saisie d'une question
    B->>B: Normalisation du texte
    B->>B: Recherche dans la FAQ locale
    
    alt Correspondance FAQ trouvée
        B-->>U: Réponse immédiate
    else Aucune correspondance
        B->>B: Affiche "Je cherche..."
        B->>S: POST /api/chat { question }
        S->>OR: Appel API OpenRouter (Gemma 4 31B)
        OR-->>S: Réponse IA
        S-->>B: Réponse formatée
        B-->>U: Réponse du chatbot
    end
```

#### 5.3.3 Envoi du formulaire de contact

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant F as ContactezNous (Client)
    participant S as Serveur Next.js
    participant SMTP as Serveur SMTP (Gmail)

    U->>F: Remplit le formulaire
    U->>F: Clic "Envoyer"
    F->>F: Validation des champs
    F->>S: POST /api/contact { name, email, message }
    
    S->>S: Vérifie les variables d'environnement
    
    alt SMTP configuré
        S->>SMTP: Envoi de l'email
        SMTP-->>S: Succès
        S-->>F: { success: true }
    else Mode démo
        S-->>F: { success: true, demo: true }
    end
    
    F-->>U: Message de confirmation
```

---

### 5.4 Diagramme d'activité

#### 5.4.1 Processus de chargement de contenu

```mermaid
flowchart TD
    A("Requête de page") --> B{API distante<br/>disponible ?}
    B -->|Oui| C("Fetch API")
    C --> D{Statut 200 ?}
    D -->|Oui| E("Utiliser les données<br/>de l'API")
    D -->|Non| F("Fallback fichier JSON")
    B -->|Non| F
    
    F --> G(Lire le fichier .json)
    G --> H(Obtenir mtime<br/>du fichier)
    H --> I(Injecter _cb=mtime<br/>dans les URLs d'images)
    I --> J("Rendu du composant<br/>avec les données")
    E --> J
    
    J --> K("Page affichée<br/>au visiteur")
```

#### 5.4.2 Interaction complète du ChatBot

```mermaid
flowchart TD
    A("Utilisateur saisit<br/>une question") --> B("Normaliser le texte<br/>(supprimer accents,<br/>minuscules)")
    B --> C("Parcourir la FAQ locale<br/>(40+ entrées)")
    C --> D{Correspondance<br/>trouvée ?}
    
    D -->|Oui| E("Retourner la réponse<br/>de la FAQ")
    D -->|Non| F("Afficher indicateur<br/>'Je cherche...'")
    
    F --> G("POST /api/chat")
    G --> H{OPENROUTER_API_KEY<br/>configurée ?}
    H -->|Non| I("Retourner<br/>'Service non configuré'")
    H -->|Oui| J("Appel OpenRouter API<br/>(google/gemma-4-31b-it:free)")
    
    J --> K{Réponse valide ?}
    K -->|Oui| L("Parser la réponse IA")
    K -->|Non| M("Retourner message d'erreur")
    
    E --> N("Ajouter le message<br/>à la conversation")
    L --> N
    I --> N
    M --> N
    
    N --> O("Scroll vers le bas")
    O --> P("Utilisateur peut<br/>poser une autre question")
```

---

### 5.5 Diagramme de déploiement

```mermaid
graph TB
    subgraph "Machine Utilisateur"
        NB("Navigateur Web<br/>(Chrome, Firefox, etc.)")
    end

    subgraph "Vercel Cloud Platform"
        CDN("Vercel CDN<br/>(Edge Network)")

        subgraph "Serverless Functions"
            API_CHAT("API Route: /api/chat<br/>Node.js + OpenRouter")
            API_CONTACT("API Route: /api/contact<br/>Node.js + Nodemailer")
        end

        subgraph "Static Assets"
            PAGES("Pages SSR<br/>Next.js App Router")
            STATIC("CSS / JS / Fonts")
        end

        subgraph "Content Layer"
            JSON("Fichiers JSON<br/>public/content-fr/")
        end
    end

    subgraph "Services Externes"
        OR("OpenRouter API<br/>(google/gemma-4-31b-it:free)")
        SMTP("Serveur SMTP Gmail<br/>(smtp.gmail.com:587)")
        UNSPLASH("Unsplash API<br/>(images libres)")
    end

    NB <-->|HTTP/HTTPS| CDN
    CDN --> PAGES
    CDN --> STATIC
    PAGES --> JSON
    PAGES --> API_CHAT
    PAGES --> API_CONTACT
    API_CHAT -->|POST| OR
    API_CONTACT -->|SMTP| SMTP
    PAGES -->|Images directes| UNSPLASH
```

---

### 5.6 Diagramme de composants

```mermaid
graph TB
    subgraph "Couche Présentation (Client)"
        HEADER("Header<br/>Navigation responsive")
        FOOTER("Footer<br/>Liens et infos")
        HERO("PageHero<br/>Bannière + image")
        CARO("ImageCarousel<br/>Diaporama automatique")
        CARDS("FeatureCards<br/>Liens rapides")
        CHAT("ChatBot<br/>Assistant virtuel")
        FORM("ContactezNous<br/>Formulaire de contact")
        GALLERY("GalleryGrid<br/>Galerie masonry")
        TABLE("ActorTable<br/>Tableau acteurs")
    end

    subgraph "Couche Métier (Serveur)"
        CONTENT("Content Loader<br/>getPageContent()")
        LOADER("loadJson()<br/>Lecture JSON + cache-busting")
        CLIENT("apiFetch()<br/>Client API REST")
        ROUTES("Routes Constants<br/>NAV_ITEMS, QUICK_LINKS")
    end

    subgraph "Couche API (Serveur)"
        CHAT_API("POST /api/chat<br/>Réponses IA")
        CONTACT_API("POST /api/contact<br/>Envoi email")
    end

    subgraph "Couche Données"
        FILES("Fichiers JSON<br/>content/fr/*.json")
    end

    HERO --> CONTENT
    CARO --> CONTENT
    CARDS --> ROUTES
    HEADER --> ROUTES
    FOOTER --> ROUTES
    GALLERY --> CONTENT
    TABLE --> CONTENT
    FORM --> CONTACT_API
    CHAT --> CHAT_API
    CONTENT --> CLIENT
    CONTENT --> LOADER
    LOADER --> FILES
```

---

## 6. Structure du projet

```
dollards3/
├── content/fr/              # Fichiers JSON source (15 fichiers)
│   ├── site.json            # Configuration du site
│   ├── carousel.json        # Diapositives du carrousel
│   ├── metier.json          # Page métier
│   ├── quotidien.json       # Page quotidien
│   ├── difficultes.json     # Page difficultés
│   ├── formation.json       # Page formation
│   ├── espaces.json         # Page espaces
│   ├── produits.json        # Page produits & services
│   ├── achats.json          # Page achats & flux
│   ├── economie.json        # Page modèle économique
│   ├── outils.json          # Page outils
│   ├── reseau.json          # Page modélisation réseau
│   ├── protocoles.json      # Page protocoles
│   ├── galerie.json         # Page galerie
│   └── contact.json         # Page contact
│
└── web/                     # Application Next.js
    ├── next.config.mjs      # Configuration Next.js
    ├── vercel.json          # Configuration Vercel
    ├── package.json         # Dépendances
    ├── tailwind.config.ts   # Thème Tailwind
    ├── tsconfig.json        # Configuration TypeScript
    ├── public/
    │   ├── content-fr/      # Copie des JSON (fallback)
    │   └── images/          # Images statiques
    └── src/
        ├── app/             # Pages et API routes
        │   ├── page.tsx              # Accueil
        │   ├── layout.tsx            # Layout racine
        │   ├── globals.css           # Styles globaux
        │   ├── metier/page.tsx
        │   ├── quotidien/page.tsx
        │   ├── economie/page.tsx
        │   ├── (14 pages au total)
        │   └── api/
        │       ├── chat/route.ts     # API chatbot
        │       └── contact/route.ts  # API contact
        ├── components/
        │   ├── layout/      # Header, Footer, PageHero, BookSalesLink
        │   ├── home/        # ImageCarousel, FeatureCards
        │   ├── contact/     # ContactezNous
        │   ├── gallery/     # GalleryGrid
        │   ├── metier/      # ActorTable
        │   └── chatbot/     # ChatBot
        └── lib/
            ├── api/client.ts           # Client HTTP
            ├── content/fetch-content.ts # Gestionnaire contenu
            ├── content/loader.ts        # Lecteur JSON + cache
            ├── constants/routes.ts      # Navigation
            ├── utils/cn.ts              # Utilitaires CSS
            └── types/content.ts         # Types TypeScript
```

---

## 7. Fonctionnalités

### 7.1 Navigation (Header)
- Menu responsive avec 14 liens
- Adaptation mobile (hamburger menu)
- Surlignage de la page active
- Animation de défilement

### 7.2 Pages d'information (14 pages)
Chaque page couvre un aspect spécifique du métier de libraire :
- **Métier** : Définition, types de libraires, conditions d'exercice
- **Quotidien** : Emploi du temps, réalités, témoignages
- **Difficultés** : Défis et solutions
- **Formation** : Diplômes et compétences
- **Espaces** : Lieux d'exercice
- **Produits** : Types de livres et services
- **Achats** : Circuit d'achat et flux financiers
- **Économie** : Modèle économique et répartition du chiffre d'affaires
- **Outils** : Outils du métier
- **Réseau** : Modélisation réseau des acteurs
- **Protocoles** : Règles métier
- **Galerie** : Images commentées
- **Contact** : Formulaire de contact

### 7.3 ChatBot intelligent
- **FAQ locale** : 40+ entrées couvrant tous les aspects du métier
- **IA avancée** : Fallback vers OpenRouter (Gemma 4 31B) pour les questions non couvertes
- **Interface conversationnelle** : Bulles de dialogue, auto-scroll, expérience mobile
- **Thèmes** : Salaire, formation, ouverture de librairie, TVA, marché africain, etc.

### 7.4 Formulaire de contact
- Champ nom, email, message
- Validation côté client
- Envoi via SMTP Gmail (Nodemailer)
- Mode démo si SMTP non configuré

### 7.5 Galerie d'images
- Disposition masonry (CSS columns)
- 3 colonnes responsives
- Effet hover avec zoom
- Crédits et légendes

### 7.6 Gestion de contenu headless
- Contenu dans des fichiers JSON (indépendant du code)
- Double système : API distante + fallback local
- Cache-busting automatique pour les images

---

## 8. Conclusion

Le projet **BookStore Business Core** est une plateforme web moderne et complète qui remplit son objectif d'information sur le métier de libraire au Cameroun. Construit avec les technologies web récentes (Next.js 14, TypeScript, Tailwind CSS), il démontre :

- L'utilisation de l'**App Router** de Next.js 14 avec des composants serveur
- Une **architecture headless** avec gestion de contenu via fichiers JSON
- Un **système de fallback** robuste (API → fichiers locaux)
- Des **interactions avancées** (chatbot IA, formulaire de contact, carrousel)
- Un **déploiement professionnel** sur Vercel avec environnement serverless

La plateforme est facilement maintenable grâce à la séparation stricte entre le contenu (fichiers JSON) et la présentation (composants React/Next.js).

---

*Document généré le 07 juin 2026*
