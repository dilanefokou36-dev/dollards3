# Comment changer une image — Guide pas à pas

Toutes les images de la plateforme viennent de **Unsplash** (site d'images gratuites). Elles ne sont pas stockées dans le projet, mais chargées depuis Internet via une URL.

---

## Étape 1 : Trouver une image sur Unsplash

1. Ouvre ton navigateur et va sur **https://unsplash.com**
2. Tape un mot-clé dans la barre de recherche (ex: "bookstore", "library", "books")
3. Clique sur une image qui te plaît
4. Clique sur la flèche **↓** en bas à droite → **"Free download"**
5. Choisis une taille (ex: **1920x1280**)
6. **Copie l'URL** qui s'affiche dans la barre d'adresse du navigateur

**Exemple d'URL Unsplash :**
```
https://images.unsplash.com/photo-1524995997942-9b7c6a23849b?w=1920&q=80
```

> Tu peux aussi utiliser n'importe quelle autre image du web (Google Images, etc.), tant que tu as le droit de l'utiliser.

---

## Étape 2 : Déterminer quelle image tu veux changer

Le projet a 3 types d'images :

**A. Les images du carrousel (page d'accueil)**
→ Fichier : `content/fr/carousel.json`

**B. Les images hero des pages (bannière en haut)**
→ Fichiers dans `content/fr/` (ex: `espaces.json`, `contact.json`, etc.)

**C. Les images dans les cartes de contenu**
→ Fichiers dans `content/fr/` (ex: `outils.json`, `espaces.json`, etc.)

**D. Les images de la galerie**
→ Fichier : `content/fr/galerie.json`

---

## Étape 3 : Modifier l'URL dans le fichier JSON

### Exemple 1 — Changer une image du carrousel

1. Ouvre le fichier **`content/fr/carousel.json`**
2. Repère le slide que tu veux modifier (slide-1 à slide-5)
3. Remplace l'URL dans le champ `"src"` :

```json
{
  "id": "slide-1",
  "src": "https://images.unsplash.com/photo-NOUVELLE-IMAGE?w=1920&q=80",   ← CHANGE ICI
  "alt": "Description de l'image",                                            ← CHANGE LA DESCRIPTION
  "title": "Titre affiché",
  "subtitle": "Sous-titre",
  "credit": "Nom du photographe — Unsplash"                                   ← CHANGE LE CREDIT
}
```

### Exemple 2 — Changer l'image hero d'une page

1. Ouvre le fichier concerné (ex: **`content/fr/espaces.json`**)
2. Cherche la section `"heroImage"` :

```json
{
  "heroImage": {
    "src": "https://images.unsplash.com/photo-NOUVELLE-IMAGE?w=1200&q=80",
    "alt": "Nouvelle description",
    "credit": "Nouveau photographe — Unsplash"
  }
}
```

### Exemple 3 — Changer l'image dans une carte (outils)

1. Ouvre **`content/fr/outils.json`**
2. Repère l'outil à modifier :
```json
{
  "name": "Biblys",
  "image": "https://images.unsplash.com/photo-NOUVELLE-IMAGE?w=400&q=80"   ← CHANGE ICI
}
```

---

## Étape 4 : Sauvegarder et vérifier

1. **Sauvegarde** le fichier JSON (Ctrl+S)
2. Si le serveur de développement tourne (`npm run dev`), **actualise la page** (F5)
3. Si le serveur ne tourne pas, relance-le :
   ```bash
   cd /home/dilane-fokou/dollards3/web
   npm run dev
   ```

---

## Résumé visuel

```
1. Unsplash.com                   2. Copier l'URL
   ┌─────────┐                      ┌──────────────────────────┐
   │ Trouver │────→ Image ────→     │ images.unsplash.com/...  │
   │ une     │                      └──────────────────────────┘
   │ image   │                              │
   └─────────┘                              ▼
                                   3. Coller dans le JSON
                                   ┌──────────────────────┐
                                   │ content/fr/XXX.json  │
                                   │ "src": "URL"         │
                                   └──────────────────────┘
                                           │
                                           ▼
                                   4. Sauvegarder + F5
                                   ┌──────────────────────┐
                                   │ Navigateur actualisé │
                                   └──────────────────────┘
```

---

## Liste des fichiers JSON qui contiennent des images

| Fichier | Type d'image | Champ à modifier |
|---------|-------------|-----------------|
| `carousel.json` | Carrousel accueil (5 slides) | `slides[].src` |
| `metier.json` | Hero + cartes catégories | `heroImage.src`, `categories[].image` |
| `quotidien.json` | Hero + cartes réalité | `heroImage.src`, `facettes[].image` |
| `difficultes.json` | Hero + cartes défis | `heroImage.src`, `challenges[].image` |
| `espaces.json` | Hero + cartes espaces | `heroImage.src`, `spaces[].image` |
| `achats.json` | Hero | `heroImage.src` |
| `economie.json` | Hero | `image.src` |
| `formation.json` | Hero | `image.src` |
| `outils.json` | Hero + cartes outils | `image.src`, `tools[].image` |
| `produits.json` | Hero | `image.src` |
| `galerie.json` | Hero + galerie photos | `heroImage.src`, `images[].src` |
| `contact.json` | Hero | `heroImage.src` |
| `reseau.json` | Hero | `heroImage.src` |
| `protocoles.json` | Hero | `heroImage.src` |

---

## Astuces

- **Taille recommandée** : `?w=1200&q=80` pour les héros, `?w=600&q=80` pour les cartes
- **Texte alternatif** (`alt`) : décris l'image pour l'accessibilité
- **Crédit** (`credit`) : indique toujours "Nom — Unsplash" pour respecter la licence
- **Teste toujours** après modification en actualisant la page
