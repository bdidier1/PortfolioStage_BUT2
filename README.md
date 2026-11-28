# Portfolio de stage BUT2 : EzDEV

Le portfolio de mon stage de 2<sup>e</sup> année de BUT Informatique chez **EzDEV** (Montreux-Château, 7 avril – 11 juin 2026) : le contexte de l'entreprise, ma mission, les compétences mises en jeu et les traces de mon travail, chacune annotée.

**Voir le site : [bdidier1.github.io/PortfolioStage_BUT2](https://bdidier1.github.io/PortfolioStage_BUT2/)**

## La mission

EzDEV édite EzGED, un logiciel de gestion électronique de documents écrit en Python. Ma mission : préparer son passage de Python 3.11 à Python 3.13 sans rien casser, en modernisant les outils de développement et en automatisant les tests.

## Contenu du site

| Page | Contenu |
| :--- | :--- |
| Accueil | Contexte de l'entreprise (avec son organigramme), sujet du stage et savoir-faire mis en jeu |
| Technique | Le script d'analyse : chaque appel à une dépendance et sa couverture par les tests |
| Suivi de projet | L'intégration continue GitLab et les mises à jour automatiques des dépendances avec Renovate |
| Intégration en entreprise | La prise en main d'un projet inconnu, à l'aide d'un audit automatique avec Ruff |

## Technologies

Vue 3 · Vue Router · Vuetify · Vite, publié sur GitHub Pages.

## Lancer en local

Node.js 18 ou plus récent est nécessaire.

```bash
npm install
npm run dev
```

Le site s'ouvre sur http://localhost:5173/PortfolioStage_BUT2/. Pour le publier : `npm run build` puis `npm run deploy` (branche `gh-pages`).

---

Mon portfolio actuel : [bdidier1.github.io/Portfolio_BUT3](https://bdidier1.github.io/Portfolio_BUT3/).
