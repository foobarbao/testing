# La retenue — fiche de style

![Bannière La retenue](images/hero.svg)

> Fiche établie à partir du code réel du dépôt (`src/styles.css`, `src/components/*.tsx`, `src/screens/*.tsx`, `index.html`, `vite.config.ts`, `README.md`, `public/`).
> Les images sont citées avec des chemins relatifs au dépôt. Les trois SVG de `.unlimiter/style/images/` ont été dessinés pour cette fiche, à partir des formes et couleurs de l'app.

---

## 1. Identité

| | |
| --- | --- |
| **Nom** | La retenue (`index.html` → `<title>`, manifeste PWA `vite.config.ts` : `name: 'La retenue'`, `short_name: 'Retenue'`) |
| **Accroche** | « Comprendre la retenue dans l'addition, avec des animations. » (`index.html`, meta description) |
| **Public** | Enfants de 6 à 10 ans, sur téléphone ou tablette, souvent avec un parent (`README.md`) |
| **Langue** | Français (`<html lang="fr">`, `lang: 'fr'` du manifeste) |
| **Promesse** | Voir le moment clé : **10 unités deviennent 1 dizaine** (et 10 dizaines deviennent 1 centaine) |
| **Mascotte** | Une grenouille verte aux joues roses (`Frog`, `src/components/Icons.tsx`) |
| **Logo** | ![Icône](../../public/icon.svg) `public/icon.svg` — un **+** blanc sur carré bleu arrondi, quatre bâtonnets verts, un **1** de retenue dans un rond orange |

Déclinaisons de l'icône : `public/pwa-192.png`, `public/pwa-512.png` (aussi en *maskable*), `public/apple-touch-icon.png`.

## 2. Ambiance et émotion visée

Un **cahier de calcul devenu jouet**. Tout est gros, rond, tactile ; chaque élément a l'air de pouvoir se toucher et s'enfoncer comme un bouton de jouet (ombre plate qui disparaît à l'appui). L'écran reste calme — fond bleu très pâle, peu de texte (« la voix explique, l'écran n'affiche que 3 ou 4 mots », `README.md`) — et la couleur ne sert qu'à **porter le sens** : vert = unités, bleu = dizaines, violet = centaines, orange = retenue.

Émotions recherchées :
- **confiance** : « Presque ! Regardons ensemble ce qui se passe. » plutôt qu'une croix rouge ;
- **fierté** : étoiles qui tombent, fanfare, médailles, couronne, podium avec sa propre photo ;
- **jeu entre enfants** : concours chronométrés, duel « À deux », « Passe le téléphone à Tom ».

## 3. Références (constatées dans le code, pas des inspirations déclarées)

- **Matériel de classe Montessori / maternelle** : bâtonnets et fagots à élastique, boulier, boîte de 10 (*ten frame*), règle graduée, monnaie en euros (`src/visuals/`, `src/ten/`).
- **Compteur kilométrique** : chiffres sur fond sombre qui roulent (`src/visuals/Counter.tsx`, `.counter-digit`).
- **Interfaces d'apps éducatives mobiles** : boutons « marche » à ombre plate, gros pictos, mode sombre complet.
- **Le jeu de cour** : « amoureux de 10 », compte à rebours 3-2-1, podium or / argent / bronze.

## 4. Palette commentée

Source : variables `:root` de `src/styles.css` (l. 2-31). La couleur d'un chiffre dit toujours sa position.

| Rôle | Variable | Clair | Sombre | Usage |
| --- | --- | --- | --- | --- |
| Fond | `--bg` | `#F4F7FC` | `#161D31` | Fond de page ; aussi `background_color` du manifeste |
| Surface | `--surface` | `#FFFFFF` | `#1F2840` | Cartes, boutons secondaires, panneaux |
| Surface 2 | `--surface-2` | `#EDF1F8` | `#273250` | Onglets, pistes de progression |
| Texte | `--ink` | `#1D2742` | `#EEF2FA` | Encre bleu nuit, jamais de noir pur |
| Texte secondaire | `--muted` | `#5A6583` | `#A5AFC8` | Sous-titres (« Choisis ton niveau »), éléments inactifs |
| Ligne / ombre | `--line` | `#D5DDEA` | `#36435F` | Ombres plates, étoiles vides, points de progression |
| **Unités** | `--units` | `#23995A` | `#4FCB85` | Bâtonnets, jetons, grenouille, carte « Fais 10 ! » ; aussi « succès » |
| **Dizaines** | `--tens` | `#2B74D9` | `#6BA6F5` | Fagots, bouton principal, carte Addition, `theme-color` ; accent principal |
| Dizaines foncé | `--tens-dark` | `#1A4F9E` | `#A9CBFA` | Ombre du bouton principal, élastique du fagot |
| **Centaines** | `--hundreds` | `#8A4FD8` | `#B48CF0` | Plaques de 100, labels de centaine sur la règle |
| **Retenue** | `--carry` | `#EE7A12` | `#FF9A3D` | Le « 1 » qui monte, élastique, bouton « Montre-moi », carte « Mon calcul », compléments à 10 ; accent secondaire |
| Marque / erreur | `--mark` | `#E0444B` | `#FF7178` | Barres de dizaine sur la règle, réponse fausse, chrono urgent |
| Étoile | `--star` | `#F5BE2E` | `#F7CB52` | Étoiles gagnées |
| Pièce | `--coin` / `--coin-edge` | `#F2C14E` / `#C99A22` | | Monnaie |
| Bois | `--wood` | `#B98A5E` | `#9C7350` | Tiges du boulier |
| Surlignage | `--hl` | `#FFF4D6` | `#3A3320` | Mise en évidence douce |

Versions « douces » (fonds de colonnes) : `--units-soft #DDF3E6`, `--tens-soft #DEEAFB`, `--hundreds-soft #EEE4FB`, `--carry-soft #FDEBD8`.

Couleurs annexes :
- **Profils** (`PROFILE_COLORS`, `src/lib/profiles.ts`) : `#2B74D9 #23995A #EE7A12 #8A4FD8 #E0444B #0FA3A3 #D9A21B #C2378A`.
- **Médailles** (`MEDAL_COLOR`, `src/components/Rewards.tsx`) : bronze `#D08A4E`, argent `#C9D2DE`, or `#F5C33B`, diamant `#7FD8F2`.
- **Bulles du concours** (`.cbub.v1`-`v9`) : pastels `#FFD6D6 #FFE2C2 #FFF1B8 #DDF5C8 #CDEFE8 #D3E6FF #E2DAFF #F6D7F0 #E6E9EF`.
- **Chiffres du compteur** : `#7BE3A7` (unités), `#9CC5FA` (dizaines), `#CDB2F7` (centaines) sur fond sombre.

## 5. Typographies

Chargées hors ligne via `@fontsource` (`src/main.tsx`, `package.json`) :

| Usage | Famille | Graisses | Repli | Variable |
| --- | --- | --- | --- | --- |
| Titres, boutons, chiffres | **Fredoka** — ronde, épaisse, joyeuse | 500, 600, 700 | `'Trebuchet MS', system-ui, sans-serif` | `--font-display` |
| Texte courant | **Andika** — conçue pour l'apprentissage de la lecture (a et g « d'écolier ») | 400, 700 | `'Segoe UI', system-ui, sans-serif` | `--font-body` |

Tailles repères (`src/styles.css`) : titre d'accueil 42 px / 700, nom de carte 30 px / 700, signe d'opération 60 px, bouton principal 19 px / 600, gros bouton 22 px, compte à rebours 110 px. Texte de base 16 px.

## 6. Formes

- **Tout est arrondi** : boutons 14-18 px, cartes 22-28 px, signe d'opération 24 px, pastilles et bulles en cercle, puces en `999px` (`.btn`, `.op-card`, `.op-sign`, `.chip`).
- **Pas de bordure** sur les boutons et cartes : la profondeur vient d'une **ombre plate sans flou** (`box-shadow: 0 3px 0 var(--line)`, `0 5px 0 var(--tens-dark)` pour la carte Addition). À l'appui : `transform: translateY(2px); box-shadow: none`.
- **Cases à remplir** en pointillés, qui deviennent pleines et cerclées de bleu (ou d'orange pour la retenue) quand elles sont actives (`.slot.on`, `.entry-box.on`).
- **Cibles tactiles** : 44 px minimum (`.icon-btn`), 56-64 px pour les boutons d'action.
- Largeur d'écran limitée à 820 px, marges respectant les zones sûres (`env(safe-area-inset-*)`).

## 7. Iconographie

Pictos maison en SVG inline (`src/components/Icons.tsx`) : trait arrondi de 2,2-2,6 px, `stroke-linecap: round`, couleur `currentColor`. Retour (chevron), Rejouer, Haut-parleur, Note de musique, Jauge de vitesse, Étoile pleine/vide.

- **Grenouille** (`Frog`) : corps et yeux `var(--units)`, pupilles `#1D2742`, joues `#F7A6B8`.
- **Mini-illustrations des visuels** (`VisualIcon`) pour le choix du visuel.
- **Récompenses** (`src/components/Rewards.tsx`) : médaille à ruban rouge et bleu, couronne or à pierres rouge / bleue / verte, coupe de trophée, podium.
- **Main de geste** (`.hand`, `src/visuals/Gesture.tsx`) : main blanche cernée d'encre qui tapote ou glisse.

## 8. Textures et images

L'app n'utilise **aucune image bitmap** dans l'interface, ni texture : tout est en aplats et en SVG. Les seules « textures » viennent du matériel dessiné en CSS :
- fagots et plaques en `repeating-linear-gradient` (rayures bleues ou violettes, `.sticks .pc.r1`) ;
- perles du boulier avec reflets intérieurs (`inset 0 -3px 0 rgba(0,0,0,.18)`) ;
- pièces avec liseré (`--coin-edge`).

Pour The Unlimiter, trois SVG d'ambiance légers ont été créés dans le même esprit :

| Fond de page | Motif répétable | Bannière |
| --- | --- | --- |
| ![Fond](images/fond.svg) | ![Motif](images/motif.svg) | ![Hero](images/hero.svg) |
| `images/fond.svg` (≈ 1,6 Ko) | `images/motif.svg` (≈ 1,2 Ko, tuile 160 × 160) | `images/hero.svg` (≈ 3,7 Ko) |

Les photos des joueurs (192 × 192, ≈ 5 Ko) sont prises par l'enfant et **restent dans le navigateur** (`localStorage`, clé `retenue:profiles`) : il n'y en a aucune dans le dépôt.

## 9. Animations et micro-interactions

Durée de base `--dur: 600ms`, modifiée par le réglage de vitesse (`src/App.tsx`) et ramenée à 1 ms si `prefers-reduced-motion` (`src/styles.css`, l. ~650).

| Animation | Où | Effet |
| --- | --- | --- |
| `pulse` | `.btn.pulse`, chiffre cible, chrono urgent | Grossit de 6 % pour dire « touche-moi » |
| `shake` | `.answer.shake`, `.pair.miss`, `.cbub.miss` | Tremblement doux d'une réponse fausse |
| `glow` | `.pc.grouped` | Les 10 éléments regroupés brillent d'orange |
| `appear` / `pop-in` / `arrive` | pièces, bulles, trophées | Apparition en rebond |
| `hop` | `.frog` | La grenouille bondit sur la règle |
| `roll` / `bump` | `.counter-digit` | Le chiffre roule puis saute |
| `flash` | « +1 dizaine ! » | Étiquette qui surgit et s'efface |
| `fall` | `.burst` | Pluie d'étoiles quand c'est juste |
| `hint` / `target` | colonne ou visuel à toucher | Halo orange pulsé |
| `tap` / `slide` | `.hand` | La main montre le geste attendu |
| `rise` | `.cg-pops` | « +1 » vert qui monte au concours |
| `count` | `.cd-num`, photomaton | Compte à rebours 3-2-1 géant (orange) |
| `flashout` | `.booth-flash` | Flash blanc de l'appareil photo |
| `breathe` / `pass` | `.handoff-photo`, `.pass-phone` | La photo respire, le téléphone se balance |
| `spin` | `.reward-hero` | Rayons lents derrière le vainqueur |

S'y ajoutent les sons (« clic » du compteur, fanfare, `src/lib/sound.ts`) et la **voix** de synthèse active par défaut (`src/lib/speech.ts`).

## 10. Ton et vocabulaire de l'interface

- **Tutoiement**, impératif, phrases de 2 à 6 mots : « Choisis ton niveau », « Choisis ton visuel », « Fais un fagot ! », « Va à la banque ! », « À toi ! ».
- **Encouragement, jamais de reproche** : « Presque ! », « Essaie encore ! Remplis la boîte pour compter. », « Égalité ! Bravo à tous les deux ! ».
- **Célébration** : « Bravo ! », « Champion ! », « Nouveau record ! », « Sans faute ! », « Nouveau trophée ! ».
- **Vocabulaire du matériel**, jamais abstrait : fagot, paquet de 10, banque, perles, grenouille, « amoureux de 10 ».
- **Le jeu à plusieurs** : « Qui joue ? », « Passe le téléphone à Tom », « Au tour de Léa ! », « C'est moi ! », « Revanche ».

Boutons principaux : **C'est parti !** · **Montre-moi** · **Aide** · **Valider** · **Suivant** · **Rejouer** · **Revanche** · **Nouveau joueur**. Façons de répondre : **Clavier**, **Je pose**, **Je manipule**, **Je choisis**.

## 11. À faire / à éviter

**À faire**
- Respecter partout le code couleur : vert unités, bleu dizaines, violet centaines, orange retenue (et compléments à 10).
- Garder Fredoka pour tout ce qui est titre, bouton ou chiffre ; Andika pour les phrases.
- Boutons sans bordure, ombre plate qui disparaît à l'appui, coins très arrondis.
- Très peu de mots à l'écran, gros caractères ; la voix porte l'explication.
- Prévoir le mode sombre (toutes les variables ont leur pendant) et le mouvement réduit.
- Récompenser (étoiles, médailles, couronne) et transformer l'erreur en indice.

**À éviter**
- Utiliser le bleu, le vert, le violet ou l'orange pour autre chose que leur sens numérique (pas d'orange décoratif).
- Ombres floues, dégradés, effets de verre, noir pur.
- Longs textes, consignes écrites à lire seul, vocabulaire scolaire abstrait (« report », « rang »).
- Rouge pour punir : `--mark` ne sert qu'à signaler doucement (tremblement, chrono urgent).
- Ajouter des photos ou des images bitmap lourdes : l'app est légère et fonctionne hors ligne.

---

### Manques constatés
- Aucun `CLAUDE.md` dans le dépôt : consignes appliquées telles que données dans la demande.
- Aucune capture d'écran ni illustration bitmap de l'app dans le dépôt (`public/` ne contient que les icônes).
- Aucune référence ou inspiration déclarée par l'auteur ; la section 3 décrit ce que montre le code.
- Les sons sont générés par code (`src/lib/sound.ts`) : pas de fichier audio à cataloguer.
