# Spécification fonctionnelle — Stride

Ce que fait Stride, pour qui, et ce qu'il ne fait pas.

## 1. Vision

Stride est un outil de planification et de suivi de l'entraînement en course : sprint, haies,
demi-fond, route et cross.

Il permet de planifier ses séances, de noter ce qui a été réellement fait, et de suivre
son volume d'entraînement dans le temps. Il doit faire gagner du temps à la saisie,
rendre une semaine ou un mois d'entraînement lisible d'un coup d'œil, et être agréable à utiliser.

## 2. Utilisateurs et rôles

### V1

Un seul utilisateur, qui planifie ses propres séances et renseigne ce qu'il a réalisé.

### Plus tard : plusieurs utilisateurs

- Un seul type de compte. Le rôle se définit sur chaque plan : **entraîneur** ou **athlète**.
  Une même personne peut avoir les deux rôles, par exemple quand elle s'entraîne seule.
- **Entraîneur** : écrit les séances, invite des athlètes, décide de ce qu'ils voient,
  écrit des notes privées ou publiques, et peut renseigner le réalisé de n'importe quel athlète.
  Un plan peut avoir plusieurs entraîneurs, qui ont tous les mêmes droits.
- **Athlète** : consulte ce que l'entraîneur lui montre et renseigne son propre réalisé.
  Il ne peut ni écrire ni modifier le prévu d'une séance.
- Une séance peut mélanger des parties communes et des parties propres à certains athlètes.
- L'athlète garde son historique, réalisé et séance prévue correspondante, même s'il quitte
  un plan ou si le plan est supprimé.
- Une séance peut être en **brouillon** : invisible pour les athlètes tant que l'entraîneur
  ne l'a pas confirmée.

## 3. Fonctionnalités V1

- **Calendrier** : vues semaine, 3 semaines (précédente, courante, suivante) et mois.
- **Séances** : plusieurs séances par jour, chacune avec son type, son moment de la journée
  (matin, midi ou soir, facultatif), son prévu, son réalisé, son statut et un commentaire.
- **Types de séance** : des types par défaut, et la possibilité d'en créer et de les renommer.
  Chaque type est rangé par l'utilisateur dans un niveau d'intensité et d'impact musculaire :
  récupération, seuil ou haute intensité. La couleur d'un type est celle de son niveau.
  Chaque type a aussi une nature, course ou musculation (renfo compris) : elle décide si son temps
  compte comme temps de course ou comme temps de musculation. Pour un type musculation,
  le niveau ne donne que la couleur : la répartition par niveau ne compte que la course.
- **Séance texte** : le prévu est écrit en texte libre.
- **Séance par blocs** : le prévu est une suite de blocs, de séries et de récupérations, combinés
  librement. Une série peut contenir d'autres séries. Chaque bloc a un type facultatif et
  personnalisable, une mesure (durée ou distance), un nombre de répétitions, une récupération,
  une cible et une note.
- **Changer de forme** : une séance texte peut devenir une séance par blocs, et inversement,
  tant qu'aucun réalisé n'est saisi. Des blocs vers le texte, le texte est rédigé automatiquement.
- **Modèles de séance** : enregistrer une séance texte ou par blocs pour la réutiliser.
- **Dupliquer et déplacer** : dupliquer une séance ou une semaine entière, déplacer une séance
  vers un autre jour. La copie reprend le prévu, pas le réalisé : c'est une nouvelle séance, à faire.
- **Réalisé** : durée, distance et fréquence cardiaque moyenne saisies, allure moyenne calculée,
  plus le détail facultatif des répétitions (chrono, fréquence cardiaque), avec les moyennes calculées.
- **RPE** : une note de 1 à 10 par séance réalisée.
- **Statut** : choisi par l'utilisateur, à faire / ✔ / modifié / ✘. Une nouvelle séance est « à faire ».
  Modifié : la séance a été faite, mais autrement que prévu. Le prévu reste tel quel, et le réalisé
  décrit ce qui a été fait.
- **Compétitions** : une séance particulière, avec en plus l'épreuve, l'objectif et le résultat.
- **Vue d'ensemble** : kilométrage par semaine, mois et année, temps de course, temps de musculation,
  charge (RPE × durée), répartition du temps de course par niveau. La charge vaut 0 pour une séance ✘.
  Elle n'est pas calculée s'il manque le RPE ou la durée, et ces séances sans charge sont signalées.
  Les temps se calculent sur la durée réalisée : une séance ✘ ou à faire compte 0.
  Le bilan de la semaine, affiché sous la vue semaine, est la vue d'ensemble de cette semaine.

## 4. Détail des fonctionnalités

Chaque fonctionnalité est détaillée ici juste avant d'être développée.

> Modèle à reprendre pour chaque fonctionnalité :
>
> `### Nom de la fonctionnalité`
>
> - **Récit utilisateur** : En tant que …, je veux …, afin de …
> - **Règles métier** : …
> - **Critères d'acceptation** : …

## 5. Hors périmètre V1

- **Plusieurs utilisateurs** : comptes, rôles d'entraîneur et d'athlète, invitations, séances
  personnalisées par athlète (voir la section 2).
- **Tableau de bord personnalisable** : choix et disposition des panneaux affichés.
- **Bilan personnalisable** : choisir les indicateurs du bilan de la semaine (par exemple, sans le
  kilométrage pour un sprinteur).
- **Couleurs personnalisables** : un nuancier de teintes compatibles avec les statuts, pour changer
  la couleur d'un niveau, avec une valeur pour chaque thème.
- **Application mobile** : hors V1. Dans sa première version, sans connexion, on peut consulter la semaine
  en cours, la suivante et les semaines déjà consultées, mais pas saisir. L'appli signale clairement
  qu'elle est hors ligne et indique la date de la dernière mise à jour des données affichées. Une semaine
  jamais consultée affiche qu'elle n'est pas disponible hors ligne. La saisie hors ligne, envoyée au retour
  du réseau, est une piste pour plus tard.
- **Import et synchronisation** : pas d'import d'un historique existant, pas de synchronisation
  avec une montre ou Strava.
- **Sprint, haies et musculation** : pas de fonctionnalités propres (type de départ, haies, exercices
  avec séries et charges). Le modèle générique les couvre en V1 ; seul le temps de musculation
  est compté à part dans la vue d'ensemble.
- **Analyse automatique du texte** : une séance texte ne se transforme pas toute seule en blocs,
  on construit les blocs soi-même.

## 6. Questions ouvertes

- **Organisation des séances** : par groupe, par plan, ou les deux ? À réfléchir avant
  de concevoir la version multi-utilisateurs.
- **Types de séance par défaut** : lesquels, et dans quel niveau ? Pour les sprinteurs notamment
  (mobilité, aérobie, technique de course, sprint court, sprint long, musculation…).
  À définir avec des entraîneurs.
- **Niveaux d'intensité** : trois niveaux fixes, ou l'utilisateur peut-il en créer ? Créer un niveau
  suppose de lui choisir une couleur, donc le nuancier, hors V1.
- **Niveau et nature d'une séance par blocs** : par séance, selon son type, ou par bloc, si le type
  d'un bloc est un type de séance ? La question se pose pour une séance qui mêle course et renfo.
