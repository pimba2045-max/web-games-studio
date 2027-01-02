# Idées de jeux web

Présentation détaillée des 4 concepts créatifs retenus pour **Web Games Studio**. Une version interactive à 4 slides (avec export PDF paysage) est également disponible dans [`pitch-deck.html`](./pitch-deck.html).

---

## 1. Echo Heist — Braquage Temporel Solo-Coop

![Capture conceptuelle d'Echo Heist](./assets/echo_heist.jpg)

- **Genre** : Action-Puzzle Arcade
- **Durée de session** : 2 à 3 minutes
- **Contrôles cibles** : Tactile iPad (joystick analogique 360° ou glisser directement sur la carte + boutons multi-touch *Leurre* / *Valider boucle*) · Clavier desktop (`ZQSD` / Flèches, `Espace`, `R`, `⌫`)
- **Le Concept** : Vous êtes votre propre équipe de braqueurs dans des boucles temporelles de 10 secondes.
- **Mécanique principale** :
  1. **Boucle de 10 s** : Effectuez une action (maintenir une dalle de pression, pirater un accès, distraire un garde robotique).
  2. **Échos synchronisés** : Le temps rembobine ; votre passage précédent devient un fantôme qui rejoue vos mouvements à la milliseconde près (et reste stationné à sa position finale si vous validez tôt).
  3. **Règle du Paradoxe** : Toucher ou bloquer l'un de vos anciens Échos détruit la boucle — il faut chorégraphier jusqu'à 5 versions de soi-même.
- **Pourquoi ça attire les joueurs** : « Braquage du Jour » mondial identique pour tous + génération/replay de la chorégraphie finale à partager sur X / Discord.

---

## 2. Alchimot — Duel de Mots & Physique Élémentaire

![Capture conceptuelle d'Alchimot](./assets/alchimot.jpg)

- **Genre** : Word-Battler Tactique
- **Durée de session** : 90 secondes
- **Contrôles cibles** : Tactile iPad (glisser-déposer direct des tuiles-lettres et tap pour valider un mot) · Souris desktop
- **Le Concept** : Un mélange entre *Wordle* et un jeu de physique où chaque lettre possède un poids et un pouvoir élémentaire.
- **Mécanique principale** :
  1. **Balance instable** : Les tuiles-lettres reposent sur un plateau en équilibre qui penche selon le poids restant.
  2. **Lettres élémentaires** : Former un mot déclenche ses effets (**Feu** brûle les voisines, **Glace** fige le plateau, **Vent** inverse la gravité, **Plomb** fait basculer la balance).
  3. **Risque / Récompense** : Un mot rare inflige un sort massif en duel 1v1, mais retirer trop de poids d'un côté précipite vos meilleures lettres dans le vide.
- **Pourquoi ça attire les joueurs** : Duels instantanés via un simple lien d'invitation (zéro inscription), combos spectaculaires et mode « Tour quotidienne ».

---

## 3. Tiny Planet Express — Logistique Orbitale par Gravité

![Capture conceptuelle de Tiny Planet Express](./assets/tiny_planet_express.jpg)

- **Genre** : Puzzle-Arcade Physique
- **Durée de session** : 1 à 2 minutes
- **Contrôles cibles** : Tactile iPad à un seul doigt (tirer-relâcher façon fronde avec trajectoire prédictive) · Souris desktop
- **Le Concept** : Livrez des colis entre planètes miniatures en utilisant uniquement l'effet fronde de la gravité.
- **Mécanique principale** :
  1. **Visée prédictive** : Touchez/cliquez et glissez pour régler angle et puissance ; la trajectoire en pointillés se courbe en temps réel selon la gravité des astres.
  2. **Astres interactifs** : Planètes mobiles, trous noirs aspirants et satellites-trampolines transforment chaque tir en billard cosmique.
  3. **Combo Hyper-Livraison** : Enchaîner 3 assistances gravitationnelles en un seul tir active le multiplicateur ×5.
- **Pourquoi ça attire les joueurs** : Jouable à un seul doigt (mobile, iPad et desktop), sensation physique ultra-satisfaisante et éditeur de systèmes solaires partageables par URL.

---

## 4. Bridge Squad — Assaut sur le Pont

![Capture conceptuelle de Bridge Squad](./assets/bridge_squad.jpg)

- **Genre** : Arcade Shooter Runner
- **Durée de session** : 1 à 2 minutes
- **Contrôles cibles** : Tactile iPad (glissement horizontal direct sur le pont ou la barre inférieure + boutons multi-touch *Puissance* / *Escouade*) · Clavier desktop (`←`/`→`, `Q`/`D`, `1`/`2`, `R`)
- **Le Concept** : Menez une escouade tactique sur un pont océanique en tirant sans relâche pour débloquer des armes, faire basculer des portails multiplicateurs et terrasser des boss géants.
- **Mécanique principale** :
  1. **Portails évolutifs au tir** : Glissez à gauche ou à droite pour viser les barrières (`×3`, `+50`, `÷2`, `-20`) — vos rafales transforment les malus rouges en multiplicateurs bleus avant de les traverser.
  2. **Arsenal & Barils TNT** : Brisez les caisses dorées pour améliorer votre niveau d'arme et votre cadence de tir, ou faites exploser les barils TNT au milieu des lignes ennemies.
  3. **Escouade vs Boss Géants** : Faites grossir votre armée jusqu'à plus de 100 soldats, investissez vos pièces en *Puissance* et *Taille d'escouade*, et esquivez les barrages du Mech Titan final.
- **Pourquoi ça attire les joueurs** : Prise en main immédiate à un seul doigt sur iPad et mobile, progression explosive ultra-satisfaisante et montée en puissance visuelle instantanée.

---

## Exigences techniques & Jouabilité iPad

Chaque jeu développé dans ce dépôt doit impérativement être **jouable confortablement sur iPad** :

1. **Tactile en priorité (touch-first)** : Toute action (déplacement, visée, validation, pause, reset) doit être accessible au doigt sur écran tactile sans clavier externe.
2. **Support du multi-touch** : Utiliser les `Pointer Events` avec suivi par `pointerId` et `setPointerCapture` afin qu'un pouce maintienne un joystick pendant que l'autre déclenche une action.
3. **Zero-zoom & zero-callout Safari iPadOS** :
   - `touch-action: none` sur le canvas et les zones de glissement.
   - `touch-action: manipulation` sur les boutons interactifs.
   - `-webkit-touch-callout: none` et `user-select: none` sur les surfaces de jeu.
4. **Orientations portrait & paysage** : Layout fluide et boutons de taille généreuse (cible tactile ≥ `42–52 px`) visibles sur les viewports iPad (`768 px` à `1366 px`).
5. **Web Audio sécurisé iPadOS** : Initialiser/reprendre `AudioContext` lors du premier événement `touchstart` ou `pointerdown`, avec un contrôle `Son ON / OFF`.
6. **Déploiement simple** : Favoriser des prototypes autonomes (HTML5 / Canvas / JS vanilla) faciles à ouvrir sur iPad via GitHub Pages.
