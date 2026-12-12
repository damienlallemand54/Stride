# Direction artistique

L'identité visuelle de Stride : logo, couleurs, typographie, formes, mouvement et ton.
Les choix techniques de l'interface (Tailwind CSS, shadcn/ui, Motion) sont dans [ARCHITECTURE.md](ARCHITECTURE.md).

Ce document se suffit à lui-même. Les planches visuelles qui l'illustrent sont dans un tableau de design
privé (https://claude.ai/artifact/4WaGnP2tGdtuLLa8PNTWwt, artboards « Direction artistique », « Logos finalistes »
et « Stride — vue Semaine »).

## Positionnement

**Le carnet de piste : précis, nerveux, sobre.** Stride est l'outil d'un athlète, pas une appli de bien-être.

- Les références visuelles viennent de la piste : couloirs, chrono, tableau d'affichage, dossard.
- **Le chiffre est l'image.** Pas de photos : les données (km, allures, numéros de jour) portent le visuel.
- Pas de coach qui félicite, pas de réseau social, pas de gamification (badges, confettis).

## Nom

**Stride.** Plusieurs applis de course portent un nom proche (Stride Runner, Stride: Training Partner,
STRIDE: The Track & Field App…). Le nom est retenu, mais la disponibilité de la marque est à vérifier
avant toute sortie publique.

## Logo

Le symbole **A2 « Foulée »** : les deux jambes en pleine foulée, genou avant haut, jambe arrière en poussée,
d'un seul trait qui s'affine vers les pieds.

### Déclinaisons

| Déclinaison | Usage |
|---|---|
| Symbole noir sur citron | Icône d'appli, favicon |
| Symbole citron sur nuit | Icône en mode sombre (iOS) |
| Symbole monochrome | Icônes teintées (iOS) et icônes à thème (Android) |
| Symbole citron, sans tuile | Dans l'appli : rail de navigation, en-tête |
| Logotype : symbole + « STRIDE » en Barlow Condensed italique 800, en SVG (fichier à produire) | Écran de démarrage, site, en-tête mobile |

### Règles

- **Un seul dessin, jamais retouché selon la taille.** Seul le cadrage change d'un format à l'autre.
- **Zone de protection** : un quart de la hauteur du symbole, tout autour.
- **Tailles minimales** : 16 px pour le symbole, 80 px de large pour le logotype.
- **Interdits** : citron sur fond blanc (contraste d'environ 1,3:1), contour, ombre, dégradé, déformation.

### Tracé de référence

Dessiné sur une grille de 64 à partir de cinq points (pied arrière, genou arrière, hanche, genou avant,
pied avant). Le tibia avant est parallèle à la cuisse arrière. La couleur suit le contexte (`currentColor`),
ce qui ne fonctionne que si le SVG est inséré dans la page : en fichier autonome (favicon, `<img>`),
la couleur doit être écrite dans le fichier.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
  <path fill="currentColor" d="M6.75 51.5L23.25 44.5Q26.5 43 28.5 39.75L34.75 29.5Q36.5 26.5 40 27.25L46.25 29Q49.5 30 48.25 33.5L45 42.75A1.75 1.75 0 0 0 48 44.25L58 29Q60 26 56.75 24.5L34.25 14.25Q31 12.5 29.75 16L22.25 34.25Q21 37.5 18 39.5L5.25 48.5A1.75 1.75 0 0 0 6.75 51.5Z"/>
</svg>
```

Dans une icône d'appli, le symbole occupe environ 72 % de la tuile (60 % dans le rond Android).

## Couleurs

**Le citron se mérite.** Hors logo, il a trois usages, et seulement trois :

- l'action principale, une seule par écran ;
- le marquage d'aujourd'hui ;
- la coche des séances faites, **toujours en trait, jamais en pastille pleine**.

| Rôle | Couleur | Usage |
|---|---|---|
| Citron | `#C6F432` | Couleur de marque, action principale, aujourd'hui, coche « fait » |
| Nuit | `#0B0D10` | Fond de l'appli |
| Carte | `#121519` | Cartes et panneaux |
| Carte du jour | `#1B2026` | Surface la plus claire |
| Bordure | `#1F242A` | Bordures de 1 px |
| Texte | `#F2F4F7` | Texte principal |
| Texte doux | `#C9CED6` | Texte courant |
| Texte secondaire | `#9AA3AF` | Légendes, détails |

- **La profondeur se fait par des surfaces plus claires**, pas par des ombres.
- **Types de séance : une couleur par niveau d'intensité et d'impact musculaire**, pas une couleur par type.
  Chaque type est rangé dans un niveau, et prend sa couleur. Les exemples ci-dessous sont indicatifs :
  les types par défaut restent à définir (voir les questions ouvertes de [SPEC.md](SPEC.md)).

  | Niveau | Couleur | Exemples de types |
  |---|---|---|
  | Récupération | `#3EE6C1` | Footing, récup |
  | Seuil | `#7C83FF` | Seuil 1, seuil 2 |
  | Haute intensité | `#FF5CC8` | VMA, côtes, spé, musculation |

  Les teintes vont du froid au chaud quand l'intensité monte, sans aller jusqu'à l'orange ni au rouge,
  réservés aux statuts. Les couleurs des niveaux ne sont pas modifiables en V1 ; un nuancier de teintes
  compatibles viendra après. Limite connue : le rose Haute intensité reste assez proche du rouge « non faite » ;
  la forme de la croix les distingue, à vérifier sur une séance de haute intensité non faite.
- **Barre de répartition du bilan de la semaine** : la répartition du temps de course, un segment plein
  par niveau, avec un court fondu à chaque jonction.
  Pas de dégradé continu, qui ne laisserait plus lire les proportions.
- **Statuts : des icônes au trait, sans pastille.** Le mot s'affiche au survol et au focus, et il est
  toujours lu par les lecteurs d'écran. À faire : aucune icône. Pour les trois autres, une même logique :
  coche citron `#C6F432` (fait), flèches orange `#FF9F43` (modifié), croix rouge `#FF4D6A` (non faite).
  La forme suffit à les distinguer, y compris pour les daltoniens. Une séance non faite a aussi son prévu barré.
- **Pas de mode clair en V1.** Il sera à prévoir pour le mobile, avec un accent plus foncé : le citron
  ne fonctionne pas sur fond blanc.

## Typographie

| Police | Usage |
|---|---|
| Barlow Condensed 800 | Grands chiffres (numéros de jour) |
| Barlow Condensed 700 | Titres, valeurs (km), étiquettes en capitales espacées |
| Barlow Condensed 800 italique | Réservé au logotype, livré en SVG vectorisé : l'app ne charge pas cette graisse |
| Inter 400 à 700 | Tout le reste |

- **Chiffres à chasse fixe** (`font-variant-numeric: tabular-nums`) pour les allures, chronos et km.
- **Capitales espacées avec parcimonie** : étiquettes et titres de section, jamais de phrases.

## Formes, motif et icônes

- **Des angles fins**, pour un outil précis plutôt qu'une appli grand public. Bordures de 1 px.

  | Rayon | Usage |
  |---|---|
  | 0 | Les couloirs |
  | 4 px | Cartes |
  | 6 px | Boutons, champs |
  | 8 px | Panneaux, fenêtres |

  L'icône d'appli garde le carré arrondi imposé par le téléphone.
- **Un seul motif : les couloirs**, c'est-à-dire les colonnes de la semaine séparées par des lignes fines.
  Aucune forme décorative. Le trait effilé reste réservé au logo.
- **Le couloir du jour s'allume** : deux traits citron à gauche et à droite, sans bord en haut ni en bas,
  et une légère lueur citron. Traits et lueur apparaissent en fondu dans l'en-tête et s'éteignent en fondu
  sur la dernière ligne : le couloir n'a ni début ni fin. Les traits sont pleins là où sont les séances.
- **Icônes au trait** de 1,6 px, bouts arrondis : jeu Lucide de shadcn/ui, réglé à `strokeWidth={1.6}`
  (2 px par défaut).
  Exception : le croissant de lune plein du jour de repos, c'est-à-dire un jour sans aucun créneau coché.
  Les moments de la journée (matin, midi, soir) s'écrivent en texte, pas en icône.

## Mouvement

- **Court** : entre 160 et 520 ms, en ralentissant à l'arrivée (ease-out).
- **De gauche à droite** : les éléments apparaissent dans le sens de lecture d'une semaine.
- **Utile** : une animation fait apparaître ou confirme. Jamais de boucle décorative.

## Ton

Le carnet de piste : le vocabulaire du milieu (séance, fractionné, récup, allure, SV1), des phrases courtes,
sans point d'exclamation, sans emoji, sans félicitations.

- Oui : « À compléter », « Saisir le réalisé ».
- Non : « Bravo, super séance ! »
