# 📐 GéoLLM Evaluator
### Comparaison de la capacité de différents LLMs à résoudre des problèmes de géométrie du collège avec étapes de raisonnement

---

## 🎯 Description du projet

Ce projet évalue et compare la capacité de différents profils de LLM (Large Language Models) à résoudre des problèmes de géométrie de niveau collège. Il ne s'agit pas seulement de vérifier si la réponse finale est correcte, mais aussi d'analyser la **qualité du raisonnement étape par étape**.

L'application est entièrement contenue dans un **seul fichier HTML** — aucune installation requise.

---

## 🧠 Les 3 profils LLM comparés

| Profil | Description | Comportement attendu |
|--------|-------------|----------------------|
| 🧠 **Expert Formel** | Raisonnement rigoureux avec formules complètes | Cite les théorèmes, détaille chaque calcul |
| ⚡ **Rapide Direct** | Va à l'essentiel, concis | Peut sauter des étapes de justification |
| 📖 **Pédagogique** | Explique pour des élèves de collège | Langage simple, encourage, guide pas à pas |

> Les 3 profils utilisent le même modèle sous-jacent (Claude Sonnet), mais avec des **system prompts différents** — ce qui permet d'observer comment le *prompting* influence la qualité et le style du raisonnement.

---

## 📦 Structure du projet

```
GeoLLM-Evaluator/
│
├── index.html       ← Application complète (HTML + CSS + JS)
└── README.md        ← Ce fichier
```

---

## ⚙️ Pipeline de traitement

```
Problème de géométrie
        │
        ▼
┌─────────────────────┐
│  Appel 1 : LLM      │  → Le LLM sélectionné résout le problème
│  (résolution)       │     selon son profil (Expert / Rapide / Pédagogique)
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│  Appel 2 : LLM      │  → Un second appel évalue la réponse :
│  (évaluation)       │     - Réponse correcte ? (oui/non)
│                     │     - Score de raisonnement (/15)
│                     │     - Analyse étape par étape
│                     │     - Type d'erreur détecté
└─────────────────────┘
        │
        ▼
   Tableau de bord
   des résultats
```

---

## 📊 Métriques d'évaluation

| Métrique | Description |
|----------|-------------|
| **Réponse exacte** | La réponse finale est-elle correcte ? (oui/non) |
| **Score de raisonnement** | Qualité de la chaîne de raisonnement, de 0 à 15 |
| **Analyse par étapes** | Évaluation de : identification des données, théorème utilisé, calculs, réponse finale |
| **Type d'erreur** | Classification : `aucune` / `calcul` / `logique` / `visuelle` |

---

## 📚 Dataset

20 problèmes de géométrie de niveau collège, couvrant :

- **Pythagore** — triangles rectangles, diagonales
- **Cercle** — aire, périmètre, corde, secteur, couronne
- **Triangles** — isocèle, équilatéral, hauteur, médiane
- **Quadrilatères** — losange, trapèze, parallélogramme, carré
- **Angles** — alterno-internes, somme des angles, triangle rectangle
- **Similitude** — rapport de similitude, périmètres

Chaque problème inclut :
- L'énoncé en langage naturel
- La catégorie et le niveau de difficulté (Facile / Moyen / Difficile)
- La réponse attendue (pour évaluation automatique)

---

## 🚀 Utilisation en local

### Prérequis
- Un navigateur web (Chrome, Firefox, Edge...)
- Une clé API Anthropic (voir ci-dessous)

### Lancer l'application
1. Télécharger le fichier `index.html`
2. L'ouvrir dans un navigateur (double-clic)
3. Entrer votre clé API Anthropic dans le champ en haut de la page
4. Sélectionner un problème dans l'onglet **Dataset**
5. Choisir un profil LLM dans l'onglet **Test LLM**
6. Cliquer sur **🚀 Lancer l'évaluation**
7. Consulter les résultats dans l'onglet **📊 Résultats**

### Obtenir une clé API Anthropic
1. Créer un compte sur [console.anthropic.com](https://console.anthropic.com)
2. Aller dans **"API Keys"** → **"Create Key"**
3. Copier la clé (format : `sk-ant-api03-...`)
4. La coller dans le champ en haut de l'application

> ℹ️ Anthropic offre un crédit de départ suffisant pour effectuer tous les tests du projet.

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|-------------|------|
| **HTML / CSS / JavaScript** | Interface complète, sans framework |
| **API Anthropic (Claude Sonnet)** | Résolution des problèmes + évaluation automatique |
| **Fetch API** | Appels HTTP vers l'API Anthropic |
| **JSON** | Format de communication pour l'évaluation structurée |

---

## 💡 Résultats attendus

L'expérience montre que :
- Le profil **Expert Formel** obtient généralement les meilleurs scores de raisonnement car il cite les théorèmes et détaille les calculs
- Le profil **Rapide Direct** est plus efficace sur les problèmes simples mais fait plus d'erreurs de type *logique* sur les problèmes complexes
- Le profil **Pédagogique** obtient un bon taux de réponses exactes grâce à son approche structurée, mais son score de raisonnement formel est parfois inférieur à l'Expert

---

## 👨‍💻 Auteur

Projet réalisé dans le cadre du cours d'Intelligence Artificielle.

---

## 📄 Licence

Projet académique — usage éducatif uniquement.
