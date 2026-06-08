# Comment fonctionne le ChatBot

Fichier : `web/src/components/chatbot/ChatBot.tsx` (219 lignes)

**Principe :** Aucun backend, aucune API, aucune base de données. Tout est dans un seul fichier.

---

## 1. Structure générale

```
ChatBot.tsx (219 lignes)
│
├── Interface Message (l.5-8)
│     └── { role: "bot" | "user", text: string }
│
├── Constante FAQ (l.10-67)
│     └── 14 questions/réponses codées en dur
│
├── Fonction findAnswer() (l.69-80)
│     └── Moteur de recherche par mots-clés
│
└── Composant ChatBot (l.87-219)
      ├── État (useState)
      ├── Envoi (handleSend)
      ├── Interface (JSX)
      └── Bouton flottant
```

---

## 2. La FAQ — Le cerveau (lignes 10-67)

```typescript
const FAQ = [
  {
    keywords: ["métier", "libraire", "c'est quoi"],
    answer: "Un libraire est un professionnel du livre..."
  },
  {
    keywords: ["formation", "étudier", "diplôme"],
    answer: "Plusieurs formations existent : Bac Pro Commerce..."
  },
  // ... 14 entrées au total
];
```

Chaque entrée contient :
- **`keywords`** : mots-clés qui déclenchent la réponse
- **`answer`** : réponse affichée

Les 14 thèmes couverts :
1. Métier / définition
2. Formation / diplômes
3. Salaire / revenus
4. Quotidien / journée type
5. Qualités / compétences
6. Espaces / librairies
7. Achats / circuit du livre
8. Difficultés / défis
9. Outils / logiciels
10. Prix du livre / loi Lang
11. Paiement / moyens
12. Vidéo / reportage
13. Contact
14. Commentaires / impressions

---

## 3. Le moteur de recherche (lignes 69-80)

```typescript
function findAnswer(input: string): string {
  // 1. Nettoie la saisie : minuscules, enlève les accents
  const lower = input.toLowerCase()
                    .normalize("NFD")
                    .replace(/[\u0300-\u036f]/g, "");

  // 2. Parcourt chaque entrée de la FAQ
  for (const faq of FAQ) {
    for (const kw of faq.keywords) {
      // Nettoie aussi le mot-clé
      const normalized = kw.toLowerCase()...;
      // 3. Si la question contient ce mot-clé → réponse trouvée !
      if (lower.includes(normalized)) {
        return faq.answer;
      }
    }
  }
  // 4. Aucun mot-clé trouvé → message par défaut
  return "Désolé, je n'ai pas trouvé de réponse...";
}
```

**Exemple :** Si tu tapes "Je veux devenir libraire" :
1. "je veux devenir libraire" (minuscule + sans accents)
2. Parcourt les mots-clés : "métier" ? non → "libraire" ? OUI !
3. Renvoie la réponse sur le métier de libraire

---

## 4. Les états du composant (lignes 87-93)

```typescript
const [open, setOpen] = useState(false);
    → Chat ouvert ou fermé

const [messages, setMessages] = useState([
    { role: "bot", text: "Bonjour ! 👋 ..." }
]);
    → Historique des messages affichés

const [input, setInput] = useState("");
    → Ce que l'utilisateur est en train de taper
```

---

## 5. Envoi d'un message (lignes 101-110)

```typescript
function handleSend() {
  const text = input.trim();
  if (!text) return;                      ← Ignorer si vide

  setMessages([...messages,               ← 1. Ajoute le message
    { role: "user", text }
  ]);
  setInput("");                            ← 2. Vide le champ

  setTimeout(() => {                       ← 3. Délai 400ms (simule réflexion)
    const reply = findAnswer(text);        ← 4. Cherche la réponse
    setMessages([...messages,              ← 5. Affiche la réponse
      { role: "bot", text: reply }
    ]);
  }, 400);
}
```

---

## 6. Affichage des bulles (lignes 157-174)

```tsx
{messages.map((msg, i) => (
  <div key={i} className={
    msg.role === "user" ? "justify-end" : "justify-start"
  }>
    <div className={msg.role === "user"
      ? "bg-accent text-white"    ← Bulle orange à droite
      : "bg-gray-100 text-ink"     ← Bulle grise à gauche
    }>
      {msg.text}
    </div>
  </div>
))}
```

---

## 7. Bouton flottant (lignes 201-216)

Un cercle orange de 56x56 pixels fixe en bas à droite :

```tsx
<button className="fixed bottom-6 right-6 z-40
                   flex h-14 w-14 items-center justify-center
                   rounded-full bg-accent text-white
                   shadow-lg hover:shadow-xl ...">
  {open ? <Croix /> : <Bulles />}
</button>
```

L'icône change selon l'état :
- **Fermé** → icône de bulles de discussion
- **Ouvert** → icône de croix

---

## 8. Intégration dans toutes les pages

Dans `web/src/app/layout.tsx` (ligne 44) :

```tsx
<body>
  <Header />
  <main>{children}</main>     ← Contenu de la page
  <Footer />
  <ChatBot />                ← Présent sur toutes les pages
</body>
```

Le ChatBot est dans le **layout racine**, donc il apparaît sur les 14 pages du site.

---

## 9. Design / Apparence

| Élément | Style |
|---------|-------|
| Bouton flottant | Cercle orange (#ff6944), ombre, en bas à droite |
| Fond overlay | Noir semi-transparent (30%) + flou |
| Fenêtre chat | Largeur 400px, fond blanc, coins arrondis en haut |
| Header | Bordeaux (#6b2c3e), texte blanc, icône robot 🤖 |
| Bulle utilisateur | Orange (#ff6944), alignée à droite |
| Bulle bot | Gris clair (#f3f4f6), alignée à gauche |
| Champ de saisie | Bordure grise, focus orange |

---

## 10. Comment ajouter une question

1. Ouvre `web/src/components/chatbot/ChatBot.tsx`
2. Ajoute une entrée dans le tableau `FAQ` :

```typescript
{
  keywords: ["mot-clé1", "mot-clé2", "mot-clé3"],
  answer: "Votre réponse ici, sur plusieurs lignes si besoin."
},
```

3. Sauvegarde → le changement est immédiat (pas besoin de redémarrer)

### Exemple concret

```typescript
{
  keywords: ["stage", "alternance", "embauche"],
  answer: "Les librairies proposent régulièrement des stages et des contrats en alternance. Rapprochez-vous des librairies près de chez vous ou consultez les offres sur les sites spécialisés."
},
```

---

## 11. Résumé

```
Utilisateur tape "c'est quoi un libraire"
        │
        ▼
handleSend()
        │
        ├── Ajoute le message à l'historique
        ├── Vide le champ de saisie
        │
        ▼ (400ms plus tard)
findAnswer("c'est quoi un libraire")
        │
        ├── "c'est quoi" dans keywords ? OUI !
        │
        ▼
Renvoie la réponse "Un libraire est un professionnel..."
        │
        ▼
Affiche la bulle dans le chat
```

Pas d'IA, pas de serveur, pas de base de données. Juste une recherche textuelle dans un tableau d'objets JavaScript. Simple, léger, efficace.
