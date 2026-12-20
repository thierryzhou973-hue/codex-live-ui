# codex-live-ui

Interface web **vue chat** pour lire en direct `status.md` du dépôt privé [`codex-live`](https://github.com/thierryzhou973-hue/codex-live).
Un seul fichier : `index.html` (HTML + CSS + JS inline, aucune dépendance, aucun build).

## Accès

**→ https://thierryzhou973-hue.github.io/codex-live-ui/**

1. Ouvrir la page.
2. Coller une fois un jeton GitHub :
   - **lecture seule** pour seulement lire : fine-grained token → *Only select repositories* → `codex-live` → **Contents : Read-only** ;
   - **Read and write** pour lire *et envoyer* des messages/images/vidéos (sinon le bouton d'envoi reste grisé) ;
   - ou token classique avec le scope `repo`.
3. « Connecter ».

Le jeton reste dans le `localStorage` du navigateur et n'est envoyé qu'à `api.github.com`.
Il n'est jamais stocké dans ce dépôt.

## Ce que fait l'interface

- **Vue chat** : le capture TUI de Codex est relu comme une conversation — bulle utilisateur (prompt,
  compteur de relances auto), bulle Codex avec les avancements `**…**`, la prose de l'agent, et des
  blocs **repliés** « Terminal » (commande + sortie, cliquables) et « Code » (N lignes).
- Chips : modèle, session, tokens ; pastille de fraîcheur (« en direct · il y a N s », ralenti, gelé).
- Barre : Pause, A− / A+, Rafraîchir, Token (déconnexion) ; indicateur « Codex travaille… ».
- Lecture via l'API GitHub Contents avec `ETag` (un 304 ne consomme pas de quota).
- Gère les deux formats de `status.md` (`codex-live.py` et `# CODEX LIVE` / `maj: … EST`) ; cadence
  détectée seule (poll 3 s si annoncée à 3 s, sinon 10 s).
- **Composeur (envoi)** : champ texte, boutons 📷 image et 🎬 vidéo. L'envoi écrit dans le dépôt privé un commit
  `inbox/msg-….json` (+ `inbox/media/…` ; images > 700 Ko compressées en JPEG ≤ 1600 px, vidéo max 25 Mo).
  Un relais `relay/inbox-relay.py` sur la machine de Codex injecte le message dans tmux ; l'UI affiche alors
  « ✓✓ reçu par le relais Codex ». Sans relais, le message reste « ✓ déposé dans inbox ».
- Masquage défensif côté navigateur (`ghp_…`, `github_pat_…`, `sk-…`, `Bearer …` → `***`), contenu échappé.

## Mise à jour

Le fichier source de référence est `ui/codex-live.html` dans le dépôt privé `codex-live` ;
`index.html` ici en est la copie publiée par GitHub Pages.
