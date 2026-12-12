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
| Symbole bleu nuit sur citron | Icône d'appli, favicon |
| Symbole citron sur bleu nuit | Icône en mode sombre (iOS) |
| Symbole monochrome | Icônes teintées (iOS) et icônes à thème (Android) |
| Symbole citron, sans tuile | Dans l'appli en thème sombre : rail de navigation, en-tête |
| Symbole bleu nuit, sans tuile | Dans l'appli en thème clair |
| Logotype : symbole + « STRIDE » en Barlow Condensed italique 800 (fichier SVG à produire) | Écran de démarrage, site, en-tête mobile ; citron sur bleu nuit ou bleu nuit sur crème |

### Règles

- **Un seul dessin, jamais retouché selon la taille.** Seul le cadrage change d'un format à l'autre.
- **Zone de protection** : un quart de la hauteur du symbole, tout autour.
- **Tailles minimales** : 16 px pour le symbole, 80 px de large pour le logotype.
- **Couleur selon le fond** : bleu nuit sur citron, citron sur bleu nuit, bleu nuit sur crème.
- **Interdits** : citron sur fond clair (contraste d'environ 1,3:1 sur du blanc), contour, ombre, dégradé,
  déformation.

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

**Un trio : citron, bleu nuit, crème.** Le couple citron et bleu nuit est la signature de Stride, dans les
deux thèmes ; seuls leurs rôles changent.

| Couleur | Valeur | Rôle |
|---|---|---|
| Citron | `#C6F432` | L'accent de la marque, dans les deux thèmes |
| Bleu nuit | `#0D1424` | Le fond du thème sombre, l'encre du thème clair (texte, boutons actifs, logo) |
| Crème | `#F5F1E8` | Le fond du thème clair |

**Le citron se mérite.** Hors logo, il a trois usages, et seulement trois :

- l'action principale, une seule par écran ;
- le marquage d'aujourd'hui ;
- la coche des séances faites, **toujours en trait, jamais en pastille pleine**.

**En thème clair, le citron n'est qu'un aplat** : le bouton principal, avec son texte en bleu nuit, et la
teinte légère du couloir du jour. Pour un texte ou un trait fin (coche, numéro du jour, titre d'accent),
on utilise le **citron encre** `#4F6B00` : le citron pur est illisible sur fond clair.

### Couleurs sémantiques

Chaque couleur est nommée par son rôle, et chaque thème donne une valeur à chaque rôle. Le code n'utilise
que les rôles : changer de thème revient à changer de palette.

| Rôle | Thème sombre | Thème clair |
|---|---|---|
| Fond | `#0D1424` | `#F5F1E8` |
| Surface (cartes, panneaux) | `#151E33` | `#FFFDF8` |
| Surface haute (carte du jour) | `#1D2840` | `#FFFFFF` |
| Surface en retrait (séance non faite) | `#111A2C` | `#F9F6EF` |
| Bordure | `#222D45` | `#E5DFD2` |
| Texte | `#F3F5FA` | `#0D1424` |
| Texte doux | `#C5CDDB` | `#363F55` |
| Texte secondaire | `#97A2B6` | `#5E677B` |
| Texte discret | `#8591A8` | `#646C80` |
| Grands chiffres atténués (jours passés) | `#5F6B84` | `#857E70` |
| Accent en aplat | `#C6F432` | `#C6F432` |
| Texte sur l'accent | `#0D1424` | `#0D1424` |
| Accent en texte ou en trait | `#C6F432` | `#4F6B00` |

La liste complète des rôles (bordures de survol, couloirs, bilan…) et leurs valeurs vivent dans l'artboard
« Stride — vue Semaine », qui bascule entre les deux thèmes. **La V1 n'a que le thème sombre**, mais le code
utilise les couleurs sémantiques dès le départ : le thème clair, prévu pour le mobile, ne sera qu'une
seconde palette.

- **La profondeur se fait par des surfaces plus claires**, pas par des ombres.
- **Types de séance : une couleur par niveau d'intensité et d'impact musculaire**, pas une couleur par type.
  Chaque type est rangé dans un niveau, et prend sa couleur. Les exemples ci-dessous sont indicatifs :
  les types par défaut restent à définir (voir les questions ouvertes de [SPEC.md](SPEC.md)).

  | Niveau | Thème sombre | Thème clair | Exemples de types |
  |---|---|---|---|
  | Récupération | `#36D4B1` | `#087A65` | Footing, récup |
  | Seuil | `#8B8FFF` | `#4549D8` | Seuil 1, seuil 2 |
  | Haute intensité | `#FF5CC8` | `#BE1B86` | VMA, côtes, spé, musculation |

  Les teintes vont du froid au chaud quand l'intensité monte, sans aller jusqu'à l'orange ni au rouge,
  réservés aux statuts. Les couleurs des niveaux ne sont pas modifiables en V1 ; un nuancier de teintes
  compatibles viendra après. Limite connue : le rose Haute intensité reste assez proche du rouge « non faite » ;
  la forme de la croix les distingue, à vérifier sur une séance de haute intensité non faite.
- **Barre de répartition du bilan de la semaine** : la répartition du temps de course, un segment plein
  par niveau, avec un court fondu à chaque jonction.
  Pas de dégradé continu, qui ne laisserait plus lire les proportions.
- **Statuts : des icônes au trait, sans pastille.** Le mot s'affiche au survol et au focus, et il est
  toujours lu par les lecteurs d'écran. À faire : aucune icône. Pour les trois autres, une même logique :
  coche (fait), flèches orange (modifié), croix rouge (non faite). La forme suffit à les distinguer,
  y compris pour les daltoniens. Une séance non faite a aussi son prévu barré.

  | Statut | Thème sombre | Thème clair |
  |---|---|---|
  | Fait | `#C6F432` | `#4F6B00` |
  | Modifié | `#FF9F43` | `#B4530A` |
  | Non faite | `#FF5A72` | `#C42340` |

## Typographie

| Police | Usage |
|---|---|
| Barlow Condensed 800 | Grands chiffres (numéros de jour) |
| Barlow Condensed 700 | Titres, valeurs (km), étiquettes en capitales espacées |
| Barlow Condensed 800 italique | Réservé au logotype, livré en SVG vectorisé : l'app ne charge pas ce style |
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
  En thème clair, les traits sont en citron encre et la lueur devient une teinte citron légère.
- **Icônes au trait** de 1,6 px, bouts arrondis : jeu Lucide de shadcn/ui, réglé à `strokeWidth={1.6}`
  (2 px par défaut).
  Exception : le croissant de lune plein du jour de repos, c'est-à-dire un jour sans aucun créneau coché.
  Les moments de la journée (matin, midi, soir) s'écrivent en texte, pas en icône.

## Mouvement

- **Court** : entre 160 et 520 ms, en ralentissant à l'arrivée (ease-out).
- **Utile** : une animation fait apparaître ou confirme. Jamais de boucle décorative.
- **Une seule entrée, dans le sens de lecture.** Tout entre avec le même mouvement : un glissement de 12 px
  depuis la gauche, un fondu et un léger flou de 4 px qui se dissipe, en 520 ms
  (`cubic-bezier(.16, 1, .3, 1)`). L'ordre suit la lecture d'une semaine :
  1. l'en-tête ;
  2. les en-têtes de jour, de gauche à droite, à 55 ms d'écart ;
  3. les cartes, cases vides et jours de repos, en diagonale : 55 ms d'écart par jour et 60 ms par ligne ;
  4. les tuiles du bilan, une par une ;
  5. les barres (volume du jour, répartition), qui se remplissent en dernier.

  Toute la séquence tient en moins d'une seconde.
- **Le couloir du jour s'allume en dernier**, en fondu, une fois les cartes en place.
- **L'animation lâche son état final** une fois terminée, pour ne pas bloquer les effets de survol
  (le soulèvement d'une carte).
- **Les mouvements réduits sont respectés** : si le système le demande, toutes les animations sont coupées.

## Accessibilité

Cible : **WCAG 2.2, niveau AA** (voir [ARCHITECTURE.md](ARCHITECTURE.md)). Pour l'identité visuelle :

- **Contraste** : au moins 4,5:1 pour le texte courant, 3:1 pour le grand texte (24 px et plus, ou 19 px
  en gras) et pour les éléments d'interface. Chaque couleur de texte est vérifiée sur chacune des surfaces
  où elle apparaît, dans les deux thèmes.
- **Jamais la couleur seule** : un statut a sa forme et son mot, un niveau a son nom.
- **Le focus clavier est toujours visible** : un contour net de 2 px, décalé de l'élément, en citron sur le
  thème sombre et en bleu nuit sur le thème clair.
- **Les mouvements réduits sont respectés** (voir Mouvement).

## Ton

Le carnet de piste : le vocabulaire du milieu (séance, fractionné, récup, allure, SV1), des phrases courtes,
sans point d'exclamation, sans emoji, sans félicitations.

- Oui : « À compléter », « Saisir le réalisé ».
- Non : « Bravo, super séance ! »
