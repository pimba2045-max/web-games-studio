# Niveau de réalisation & Feuille de route

Suivi de l'avancement des jeux du dépôt **Web Games Studio**. Chaque jeu doit valider le critère **jouable sur iPad (tactile)** avant d'être considéré comme prêt.

## Tableau de synthèse

| Jeu | Phase actuelle | Avancement estimé | Jouable sur iPad | Dossier du jeu |
| :--- | :--- | :---: | :---: | :--- |
| **Echo Heist** | Prototype jouable — Niveau 1 (*La Salle du Diamant*) | **45 %** | **Oui** (joystick 360° + drag carte + multi-touch) | [`games/echo-heist/`](../games/echo-heist/index.html) |
| **Alchimot** | Concept & maquette visuelle | **10 %** | Prévu dès la V1 (glisser-déposer tactile) | À créer (`games/alchimot/`) |
| **Tiny Planet Express** | Concept & maquette visuelle | **10 %** | Prévu dès la V1 (fronde à un doigt) | À créer (`games/tiny-planet-express/`) |

---

## Détail par jeu

### 1. Echo Heist

**Réalisé (Niveau 1 — `games/echo-heist/index.html`) :**
- [x] Concept validé et capture visuelle de référence ([`assets/echo_heist.jpg`](./assets/echo_heist.jpg)).
- [x] Moteur de boucles temporelles de 10 s (jusqu'à 5 boucles simultanées).
- [x] Clones fantômes (**Échos**) synchronisés avec stationnement automatique en cas de validation anticipée (`R` / bouton tactile).
- [x] Dalles de pression (`P1` cyan, `P2` magenta) reliées aux lasers correspondants.
- [x] Garde robotique avec patrouille, cône de vision raycasté bloqué par les murs et réaction aux leurres sonores.
- [x] Règle du **Paradoxe** (collision joueur ↔ ancien Écho après `1,0 s`).
- [x] Effets sonores procéduraux Web Audio avec bouton `Son ON / OFF` et déverrouillage Safari iPadOS.
- [x] Mode **Revoir la chorégraphie** après victoire.
- [x] **Compatibilité tactile iPad** :
  - Joystick virtuel analogique 360° dédié (pouce gauche).
  - Joystick flottant par glissement direct n'importe où sur le canvas.
  - Multi-touch (`pointerId`) permettant de bouger et déclencher *Leurre sonore* / *Valider boucle* simultanément.
  - Barre tactile affichée automatiquement sur iPad/écrans tactiles et activable/désactivable via `Tactile ON / OFF`.
  - Protection Safari iPadOS (`touch-action: none`, `touch-action: manipulation`, `-webkit-touch-callout: none`).

**À venir :**
- [ ] Validation manuelle réelle sur iPad (portrait et paysage) pour affiner la taille/sensibilité du joystick.
- [ ] Niveau 2 et niveau 3 (nouveaux pièges : portes temporisées, caméras rotatives, double garde).
- [ ] Mode « Braquage du Jour » (seed quotidienne partagée).
- [ ] Export GIF/vidéo courte de la chorégraphie finale.

---

### 2. Alchimot

**Réalisé :**
- [x] Concept validé et capture visuelle de référence ([`assets/alchimot.jpg`](./assets/alchimot.jpg)).

**À venir :**
- [ ] Prototype solo HTML5 avec physique 2D de balance (Matter.js ou moteur léger custom).
- [ ] Tuiles-lettres élémentaires (Feu, Glace, Vent, Plomb) et dictionnaire français.
- [ ] Contrôles tactiles iPad (glisser-déposer de tuiles fluide + zone de dépôt large).
- [ ] Mode duel 1v1 partageable par lien.

---

### 3. Tiny Planet Express

**Réalisé :**
- [x] Concept validé et capture visuelle de référence ([`assets/tiny_planet_express.jpg`](./assets/tiny_planet_express.jpg)).

**À venir :**
- [ ] Prototype HTML5 Canvas avec simulation gravitationnelle N-corps et trajectoire prédictive.
- [ ] Contrôle tactile iPad à un seul doigt (tirer-relâcher façon fronde).
- [ ] Planètes mobiles, trous noirs aspirants et satellites-trampolines.
- [ ] Éditeur de systèmes solaires partageables par URL.
