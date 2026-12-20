# codex-live-ui

Interface web pour lire en direct `status.md` du dépôt privé [`codex-live`](https://github.com/thierryzhou973-hue/codex-live).
Un seul fichier : `index.html` (HTML + CSS + JS inline, aucune dépendance, aucun build).

## Accès

**→ https://thierryzhou973-hue.github.io/codex-live-ui/**

1. Ouvrir la page.
2. Coller une fois un jeton GitHub en **lecture seule** :
   - fine-grained token → *Only select repositories* → `codex-live` → *Repository permissions* → **Contents : Read-only** ;
   - ou token classique avec le scope `repo`.
3. « Connecter ».

Le jeton reste dans le `localStorage` du navigateur et n'est envoyé qu'à `api.github.com`.
Il n'est jamais stocké dans ce dépôt.

## Ce que fait l'interface

- Pastille de fraîcheur (« en direct · il y a N s », ralenti, gelé, pause) + âge de `maj`.
- Chips `maj` / `hôte` / `cible` / `lignes`, terminal sombre à défilement interne, auto-scroll
  avec bouton « ↓ aller en bas ».
- Barre : Pause, A− / A+, Rafraîchir, Token (déconnexion).
- Lecture via l'API GitHub Contents avec `ETag` (un 304 ne consomme pas de quota).
- Gère les deux formats de `status.md` : `codex-live.py` (`- **maj** : … (rafraîchi toutes les 3 s)`,
  ```` ````text ````) et `# CODEX LIVE` / `maj: … EST` / ```` ``` ```` ; cadence détectée seule
  (poll 3 s si annoncée à 3 s, sinon 10 s).
- Masquage défensif côté navigateur (`ghp_…`, `github_pat_…`, `sk-…`, `Bearer …` → `***`) et
  contenu échappé avant affichage.

## Mise à jour

Le fichier source de référence est `ui/codex-live.html` dans le dépôt privé `codex-live` ;
`index.html` ici en est la copie publiée par GitHub Pages.