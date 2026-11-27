# MacroEdge Desk — édition GitHub Pages

**Tableau de bord macro Forex / Or : scoring déterministe, données de marché et analyse rédigée par Gemini.**

Cette version est le **front statique** de MacroEdge Desk, publié sur GitHub Pages. Un seul fichier `index.html`, sans build, qui peut fonctionner avec un relais serverless pour les appels API.

**[▶ Ouvrir le tableau de bord](https://xian005.github.io/MACROEDGE-HOME/)**

> Aide à l'analyse, pas un conseil en investissement. Les scores sont un modèle heuristique.

---

## Fonctionnalités

| Onglet | Contenu |
|---|---|
| **Dashboard** | Vue synthétique : paires suivies, score, tendance, niveaux clés |
| **Analyse approfondie** | Décomposition du score par composante et justification |
| **News** | Flux économiques et actualités, avec score de sentiment |
| **Générateur** | Génération de scénarios / analyses via Gemini |
| **Journal** | Historique local des analyses et décisions |
| **Réglages** | Relais, clés API, paires, thème, sources de données |

- **Scoring déterministe** : politique 30 %, momentum 30 %, structure 15 %, risque 10 %, news 15 %.
- **Multi-sources avec repli** : Twelve Data, Alpha Vantage, Finnhub, Frankfurter, Stooq, ForexFactory, flux RSS.
- **Cache local** avec données marquées comme périmées plutôt que pages vides.
- **Thème clair / sombre**, interface responsive.
- **Stockage local** : `localStorage`, avec repli en mémoire si le stockage est bloqué ou plein.

## Le relais, pièce essentielle

La plupart des sources de marché ne sont pas accessibles directement depuis le navigateur (CORS, clés API). MacroEdge Desk passe donc par une route serverless unique :

```
GET/POST /api/analyze?action=...
```

Le code du relais, sa configuration Vercel et la version complète du projet vivent dans le dépôt principal :

**→ [XIAN005/MACROEDGE](https://github.com/XIAN005/MACROEDGE)**

Sans relais configuré, l'application reste utilisable en mode dégradé : seules les sources ouvertes au CORS (comme Frankfurter) répondent, le reste est marqué indisponible.

### Configurer le relais

1. Déploie le relais sur Vercel depuis le dépôt `MACROEDGE`.
2. Ouvre **Réglages → Relais**.
3. Colle l'URL du projet, par exemple `https://mon-projet.vercel.app`. Le chemin `/api/analyze` est ajouté automatiquement.
4. Facultatif : saisis tes clés Gemini, Twelve Data, Alpha Vantage et Finnhub dans les réglages.

Les clés sont stockées **dans le navigateur** (champs `password`, `localStorage`) et envoyées au relais dans les en-têtes. Pour un usage public, préfère les variables d'environnement Vercel côté serveur — ne publie jamais de clé dans le HTML.

## Lancer en local

```bash
git clone https://github.com/XIAN005/MACROEDGE-HOME.git
cd MACROEDGE-HOME
# ouvrir index.html dans un navigateur
```

Pour les appels au relais en local, sers le fichier via HTTP plutôt qu'en `file://` :

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Déploiement

Le dépôt est prêt pour GitHub Pages :

1. **Settings → Pages**.
2. Source : branche `main`, dossier `/ (root)`.
3. L'URL `https://<utilisateur>.github.io/MACROEDGE-HOME/` sert `index.html`.

Aucune étape de build, aucune dépendance npm.

## Technique

| | |
|---|---|
| **Front** | HTML, CSS, JavaScript vanilla |
| **Build** | Aucun |
| **Stockage** | `localStorage` + cache mémoire |
| **Relais** | Route serverless `/api/analyze` (Vercel) |
| **Sources** | Twelve Data, Alpha Vantage, Finnhub, Frankfurter, Stooq, ForexFactory, RSS |
| **IA** | Gemini, via le relais |

## Structure

```
MACROEDGE-HOME/
├── index.html   # application complète (UI, styles, logique)
└── README.md
```

## Voir aussi

- **[MACROEDGE](https://github.com/XIAN005/MACROEDGE)** — relais serverless, configuration Vercel et code source principal.
- **[Gourdes²](https://github.com/XIAN005/Gourdes2)** — autre outil financier offline-first, en PWA.
- **[Traft](https://github.com/XIAN005/Traders-Draft)** — risk manager et checklist pré-trade.

---

Conçu et développé par [Xian (NCT)](https://github.com/XIAN005).
