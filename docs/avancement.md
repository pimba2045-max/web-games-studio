# Niveau de réalisation & Feuille de route

Suivi de l'avancement des jeux du dépôt **Web Games Studio**. Chaque jeu doit valider le critère **jouable sur iPad (tactile)** avant d'être considéré comme prêt.

## Tableau de synthèse

| Jeu | Phase actuelle | Avancement estimé | Jouable sur iPad | Dossier du jeu |
| :--- | :--- | :---: | :---: | :--- |
| **Echo Heist** | Prototype jouable — Niveau 1 (*La Salle du Diamant*) | **45 %** | **Oui** (joystick 360° + drag carte + multi-touch) | [`games/echo-heist/`](../games/echo-heist/index.html) |
| **Alchimot** | Prototype jouable — Duel contre Alphonse | **60 %** | **Oui** (tuiles tactiles iPad + balance animée) | [`games/alchimot/`](../games/alchimot/index.html) |
| **Tiny Planet Express** | Prototype jouable — 3 niveaux | **65 %** | **Oui** (fronde tactile 1 doigt iPad) | [`games/tiny-planet-express/`](../games/tiny-planet-express/index.html) |
| **Bridge Squad** | Prototype jouable — Niveau 1 (*Le Pont de l'Île Rouge*) | **45 %** | **Oui** (glissement direct iPad + améliorations multi-touch) | [`games/bridge-squad/`](../games/bridge-squad/index.html) |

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

**Réalisé (`games/alchimot/index.html`) :**
- [x] Concept validé et capture visuelle de référence ([`assets/alchimot.jpg`](./assets/alchimot.jpg)).
- [x] Balance alchimique animée avec physique à ressort amorti et prévisualisation de l'angle/bascule avant lancement.
- [x] Tuiles élémentaires actives : **Feu**, **Glace**, **Vent**, **Plomb (4g)** et **Foudre (×2)**.
- [x] Duel de 90 s contre **Alphonse (Rival)** avec barre de charge de sort et chute de tuiles Plomb.
- [x] Dictionnaire français intégré + validation phonétique + bouton **Indice 💡** et **Mélanger**.
- [x] Effets sonores procéduraux Web Audio avec bouton `Son ON / OFF`.
- [x] **Compatibilité tactile iPad** : grosses tuiles tactiles (`min-h-[58px]`), boutons `LANCER !` / `Effacer` / `Indice` / `Mélanger` optimisés, `touch-action: manipulation`, `touch-action: none` et déverrouillage audio Safari iPadOS.

**À venir :**
- [ ] Mode duel 1v1 en ligne partageable par lien.
- [ ] Dictionnaire français complet téléchargeable / mode « Tour quotidienne ».
- [ ] Glisser-déposer direct des tuiles entre les plateaux en complément du tap.

---

### 3. Tiny Planet Express

**Réalisé (`games/tiny-planet-express/index.html`) :**
- [x] Concept validé et capture visuelle de référence ([`assets/tiny_planet_express.jpg`](./assets/tiny_planet_express.jpg)).
- [x] Simulation gravitationnelle N-corps à pas fixe (`1/60 s`) avec trajectoire prédictive en pointillés et trace fantôme du tir précédent.
- [x] **Contrôle tactile iPad à un seul doigt** : mode **Fronde** (tirer en arrière) et mode **Visée** (glisser vers l'avant), `touch-action: none`, `setPointerCapture` et rappel instantané en vol.
- [x] Corps célestes interactifs : planètes miniatures (phare rotatif, anneaux pastel), trous noirs aspirants et satellite-trampoline élastique.
- [x] 3 niveaux jouables et vérifiés (*Phare en Orbite*, *Le Slalom du Trou Noir*, *Billard Cosmique*) avec 3 étoiles dorées par niveau et combo **Hyper-Livraison (×5)**.
- [x] Effets sonores procéduraux Web Audio avec bouton `Son ON / OFF` et déverrouillage Safari iPadOS.

**À venir :**
- [ ] Planètes en orbite mobile.
- [ ] Éditeur de systèmes solaires partageables par URL.
- [ ] Niveaux supplémentaires (4 à 10) et classement par nombre de tirs.

---

### 4. Bridge Squad

**Réalisé (Niveau 1 — `games/bridge-squad/index.html`) :**
- [x] Concept validé et capture visuelle de référence ([`assets/bridge_squad.jpg`](./assets/bridge_squad.jpg)).
- [x] Rendu 2.5D en perspective sur pont océanique (ciel, mer turquoise, îles tropicales en parallaxe, lampadaires et pointillés défilants).
- [x] Phalange d'escouade bleue dynamique (jusqu'à 45 sprites visibles optimisés 60 FPS) avec badge `×N` doré et évolution visuelle des rafales (`Fusil`, `Double Rafale`, `Plasma`, `Minigun`).
- [x] Portails bonus/malus évolutifs au tir (`+`, `-`, `×`, `÷`, `Cadence +%`) : tirer sur un malus rouge le convertit en bonus bleu avant la traversée.
- [x] Caisses d'armes dorées lumineuses, caisses en bois à HP (fissures + récompenses `$` et troupes) et barils TNT explosifs avec dégâts de zone et réactions en chaîne.
- [x] Séquence de 10 rencontres scriptées menant au boss final **Mech Titan** (barrages télégraphiés à esquiver + renforts réguliers).
- [x] Boutique d'améliorations en direct (**Puissance** et **Escouade +6**) conservée entre les essais en cas de défaite.
- [x] Effets sonores procéduraux Web Audio avec bouton `Son ON / OFF` et déverrouillage Safari iPadOS.
- [x] **Compatibilité tactile iPad** : glissement horizontal direct sur le canvas ou la barre `Glisser pour déplacer` (`Pointer Events` + `pointerId`), multi-touch pour acheter les améliorations pendant le mouvement, `touch-action: none` / `manipulation` et hauteur adaptative portrait/paysage.

**À venir :**
- [ ] Validation manuelle réelle sur iPad (portrait et paysage) pour affiner la sensibilité du glissement et l'équilibrage du boss.
- [ ] Niveaux 2 à 10 avec nouveaux biomes (pont nocturne, désert, usine) et nouveaux types de boss.
- [ ] Sauvegarde persistante (`localStorage`) des pièces, diamants et niveaux d'amélioration.
- [ ] Pouvoirs actifs spéciaux (frappe aérienne, bouclier temporaire) débloqués avec les diamants.

