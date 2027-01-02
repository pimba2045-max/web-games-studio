# Web Games Studio

Collection de jeux web créatifs, légers et immédiatement jouables dans le navigateur — pensés pour des sessions courtes, une forte rejouabilité et un partage social instantané.

## Exigence obligatoire : Compatibilité iPad (tactile)

> **Règle du projet :** **Tous les jeux** présents dans ce dépôt **doivent être jouables nativement en tactile sur iPad** (Safari iPadOS, orientations portrait et paysage).

Avant qu'un jeu soit considéré comme valide dans `games/`, il doit respecter les critères suivants :
- **Contrôles tactiles natifs** : joystick virtuel 360°, glisser-déposer ou tap/drag direct sur le canvas — **aucune mécanique ne doit dépendre uniquement d'un clavier ou du survol souris (`hover`)**.
- **Vrai multi-touch (`pointerId`)** : permettre par exemple de se déplacer du pouce gauche tout en déclenchant une action du pouce droit sans latence.
- **Ergonomie Safari iPadOS** : `touch-action: none` sur les zones de jeu, `touch-action: manipulation` sur les boutons (suppression du délai de double-tap), `-webkit-touch-callout: none` et `user-select: none`.
- **Interface adaptative** : lisible et manipulable sur les tailles d'écran iPad (`768 px` à `1366 px`, portrait et paysage) sans masquer les contrôles tactiles avec un breakpoint trop restrictif (éviter `lg:hidden`).
- **Audio compatible iPadOS** : déverrouillage automatique du contexte Web Audio dès le premier toucher/geste utilisateur, avec bouton muet.

## Structure du dépôt

```text
web-games-studio/
├── README.md                  # Présentation générale et exigence iPad
├── docs/
│   ├── idees-jeux.md          # Concepts détaillés, mécaniques et captures
│   ├── avancement.md          # Niveau de réalisation et feuille de route
│   ├── pitch-deck.html        # Présentation interactive (4 slides, export PDF)
│   └── assets/                # Screenshots de référence des 4 concepts
└── games/
    ├── README.md              # Liste des jeux et checklist iPad
    ├── echo-heist/
    │   └── index.html         # Echo Heist — Niveau 1 (jouable sur iPad & desktop)
    ├── alchimot/
    │   └── index.html         # Alchimot — Duel élémentaire (jouable sur iPad & desktop)
    ├── tiny-planet-express/
    │   └── index.html         # Tiny Planet Express — 3 niveaux (jouable sur iPad & desktop)
    └── bridge-squad/
        └── index.html         # Bridge Squad — Niveau 1 (jouable sur iPad & desktop)
```

## Catalogue des jeux

| Jeu | Genre | Statut actuel | Documentation | Jouer |
| :--- | :--- | :--- | :--- | :--- |
| **Echo Heist** | Action-Puzzle Arcade (boucles temporelles) | **Prototype jouable — Niveau 1** (tactile iPad OK) | [Idées](./docs/idees-jeux.md#1-echo-heist--braquage-temporel-solo-coop) · [Avancement](./docs/avancement.md) | [`games/echo-heist/index.html`](./games/echo-heist/index.html) |
| **Alchimot** | Word-Battler Tactique & Physique | **Prototype jouable** (tactile iPad OK) | [Idées](./docs/idees-jeux.md#2-alchimot--duel-de-mots--physique-élémentaire) · [Avancement](./docs/avancement.md) | [`games/alchimot/index.html`](./games/alchimot/index.html) |
| **Tiny Planet Express** | Puzzle-Arcade Physique Orbitale | **Prototype jouable — 3 niveaux** (tactile iPad OK) | [Idées](./docs/idees-jeux.md#3-tiny-planet-express--logistique-orbitale-par-gravité) · [Avancement](./docs/avancement.md) | [`games/tiny-planet-express/index.html`](./games/tiny-planet-express/index.html) |
| **Bridge Squad** | Arcade Shooter Runner (Pont & Boss) | **Prototype jouable — Niveau 1** (tactile iPad OK) | [Idées](./docs/idees-jeux.md#4-bridge-squad--assaut-sur-le-pont) · [Avancement](./docs/avancement.md) | [`games/bridge-squad/index.html`](./games/bridge-squad/index.html) |

## Lancer un jeu en local

Les jeux sont autonomes (HTML5 / Canvas / JavaScript sans build). Ouvrez simplement le fichier `index.html` concerné ou servez le dossier en local :

```bash
python3 -m http.server 8000
```

Puis ouvrez `http://localhost:8000/games/echo-heist/` (ou activez **GitHub Pages** sur la branche `main` pour y accéder directement depuis un iPad).
