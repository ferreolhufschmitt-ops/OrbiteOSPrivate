# ORBITE : le système solaire sur ta NumWorks

**ORBITE remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un système solaire** : un soleil qui brille au milieu
des étoiles, et **les applis sont des planètes** qui tournent autour, sur
trois orbites.

![Aperçu de ORBITE](docs/accueil.png)

<p align="center"><img src="docs/orbite.gif" alt="Les planètes se mettent en orbite" width="480"></p>

> Au démarrage, le soleil s'allume et les planètes partent en spirale
> jusqu'à leur orbite.

## Ce que fait ORBITE

### Le système

- **Chaque appli est une planète** : 3 sur l'orbite intérieure (elles vont
  plus vite), 4 au milieu, 5 à l'extérieur. Puis **tes jeux `.nwa`** dans
  un deuxième système.
- Vue inclinée : les planètes qui passent derrière le soleil sont plus
  petites et cachées par lui.
- La planète choisie porte un anneau doré et son nom ; le panneau du bas
  donne sa description et son orbite.
- **OK : décoller** ! La caméra fonce sur la planète, qui grossit jusqu'à
  remplir l'écran, flash blanc… et l'appli s'ouvre.

### Les touches en plus

- **2 : vitesse** (pause, x1, x4).
- **3 : les vraies planètes.** Mercure, Vénus, la Terre, Mars, Jupiter,
  Saturne, Uranus et Neptune, dessinées en grand, avec leur distance au
  Soleil, la durée de leur année et de leur jour, leur nombre de lunes et une
  anecdote.
- **4 : une comète** traverse le ciel.
- **5 : changer d'angle** (vue plus ou moins inclinée).

<p align="center"><img src="docs/rapide.gif" alt="Vitesse x4 et comète" width="480"></p>

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/demarrage.png) | ![Titre](docs/titre.png) | ![Sélection](docs/selection.png) |
| ![Vitesse x4](docs/rapide.png) | ![Comète](docs/comete.png) | ![Autre angle](docs/vue_dessus.png) |
| ![Jeux](docs/jeux.png) | ![Décollage](docs/ouverture.png) | ![La Terre](docs/terre.png) |
| ![Mars](docs/mars.png) | ![Jupiter](docs/jupiter.png) | ![Saturne](docs/saturne.png) |

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ | planète précédente / suivante |
| ▲ ▼ | orbite intérieure / extérieure (et page suivante) |
| OK ou EXE | décoller vers la planète (ouvrir l'appli) |
| 1 | revenir au système |
| 2 | vitesse : pause, x1, x4 |
| 3 | les vraies planètes (◀ ▶ pour les parcourir) |
| 4 | une comète |
| 5 | changer d'angle |
| Retour | revenir à la première planète |

## Installation

### 1. Obtenir ORBITE

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. ORBITE ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/orbite-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build ORBITE** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **ORBITE-Mac** ou **ORBITE-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/orbite-os.git && cd orbite-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer ORBITE.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8792).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **ORBITE-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer ORBITE.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer ORBITE**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : ORBITE remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (ORBITE utilise le port 8792).
- **Les chiffres des planètes** sont arrondis (distances en unités astronomiques : 1 UA = la distance Terre-Soleil).
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout le système : étoiles, soleil, trois orbites inclinées, planètes-applis, comète, décollage, fiches des vraies planètes |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes rondes des applis dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de ORBITE est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. ORBITE est un projet de fan non officiel, sans lien avec NumWorks.
