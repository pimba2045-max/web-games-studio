# Jeux jouables

Ce répertoire regroupe les prototypes et versions jouables de **Web Games Studio**.

## Jeux disponibles

| Jeu | Fichier principal | Niveau / Contenu | Tactile iPad |
| :--- | :--- | :--- | :---: |
| **Echo Heist** | [`echo-heist/index.html`](./echo-heist/index.html) | Niveau 1 : *La Salle du Diamant* | **Oui** |
| **Alchimot** | [`alchimot/index.html`](./alchimot/index.html) | Duel élémentaire de 90 s contre Alphonse | **Oui** |
| **Tiny Planet Express** | [`tiny-planet-express/index.html`](./tiny-planet-express/index.html) | 3 niveaux orbitaux à gravité N-corps | **Oui** |
| **Bridge Squad** | [`bridge-squad/index.html`](./bridge-squad/index.html) | Niveau 1 : *Le Pont de l'Île Rouge* (Boss Mech Titan) | **Oui** |

## Exigence obligatoire : Tous les jeux doivent être jouables sur iPad

Chaque nouveau jeu ajouté sous `games/<nom-du-jeu>/` doit être **jouable en tactile sur iPad** (Safari iPadOS) dès sa première version.

### Checklist avant ajout d'un nouveau jeu

- [ ] **Déplacement / interaction 100 % tactile** (joystick analogique 360°, drag direct sur canvas, tap/fronde — jamais uniquement clavier ou survol souris).
- [ ] **Multi-touch (`Pointer Events` + `pointerId`)** si une action doit pouvoir être déclenchée pendant un mouvement.
- [ ] **CSS Safari iPadOS** : `touch-action: none` sur le canvas et les contrôles de glissement, `touch-action: manipulation` sur les boutons, `-webkit-touch-callout: none` et `user-select: none`.
- [ ] **Responsive iPad** : boutons suffisamment grands (≥ `42–52 px`) et contrôles tactiles visibles jusqu'à `1366 px` sur appareil tactile (ne pas utiliser `lg:hidden` pour les cacher).
- [ ] **Audio** : déverrouillage `AudioContext` au premier `touchstart` / `pointerdown` + bouton muet.
- [ ] **Autonomie** : fichier `index.html` directement ouvrable dans un navigateur (ou via GitHub Pages).
