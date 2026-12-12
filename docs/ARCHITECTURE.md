# Choix techniques et architecture

Outil de planification et de suivi d'entraînement spécialisé en athlétisme.
Uniquement sur les courses, donc sprint, haies, demi-fond, route et cross.
Pas de lancers, pas de sauts.

## Contexte et contraintes

- **V1 : web uniquement, sur PC.** Une seule personne l'utilise au départ, en local.
- **Plus tard : une app mobile** (iPhone d'abord), puis un usage multi-utilisateurs
  (entraîneurs et athlètes).
- **Pas d'import d'historique** (Excel) et pas d'intégration externe (Strava, Coros) prévue pour l'instant.
- **Pas de commercialisation prévue, mais la porte reste ouverte** : les choix techniques ne doivent pas
  la fermer.
- **Accessibilité : WCAG 2.2, niveau AA.** Elle englobe les WCAG 2.1 AA, sur lesquelles reposent la norme
  européenne EN 301 549 et le RGAA. Si Stride était un jour vendu à des particuliers, l'European Accessibility
  Act pourrait s'appliquer, au moins au parcours d'achat ; les microentreprises qui fournissent des services
  (moins de 10 personnes et moins de 2 M€ de chiffre d'affaires ou de bilan) en sont exemptées. À vérifier
  le moment venu. Les règles visuelles sont dans [DIRECTIONARTISTIQUE.md](DIRECTIONARTISTIQUE.md).
- **RGPD : les données d'entraînement sont traitées comme des données de santé.** La fréquence cardiaque,
  et les blessures ou douleurs notées en commentaire, peuvent en relever, et le RGPD les classe parmi les
  données sensibles. Conséquences retenues dès la conception :
  - hébergement de l'API, de la base et des sauvegardes dans l'Union européenne ;
  - aucun traceur ni outil d'analyse tiers, et aucune ressource chargée depuis un domaine tiers sans raison
    (les polices sont servies par l'app) ;
  - export et suppression des données à la demande de l'utilisateur ;
  - aucune donnée d'entraînement dans les logs.

  Le RGPD s'applique dès que l'app traite les données d'une autre personne que le développeur, même
  gratuitement (une bêta, un entraîneur et ses athlètes). Avant d'ouvrir l'app à d'autres utilisateurs :
  consentement explicite, registre des traitements et probablement une analyse d'impact, à vérifier avec les
  recommandations de la CNIL ou un conseil. Ces formalités ne s'imposent pas tant que le développeur est le
  seul utilisateur ; les conséquences ci-dessus, elles, guident déjà la conception.

Conséquence structurante : **l'API est le centre du système**. Le web et le mobile n'en sont que des clients.

## Stack

| Couche | Choix |
|---|---|
| API | ASP.NET Core (.NET 11 STS), REST, Minimal APIs |
| ORM | Entity Framework Core (provider Npgsql) |
| Base de données | PostgreSQL, dans Docker en local |
| Contrat d'API | OpenAPI, document généré nativement par ASP.NET Core (`Microsoft.AspNetCore.OpenApi`) |
| Client d'API | Client TypeScript généré par orval, sous forme de hooks TanStack Query |
| Front web | React + TypeScript + Vite (SPA) |
| Données côté front | TanStack Query |
| Style et composants | Tailwind CSS, shadcn/ui, Motion |
| Tests | xUnit côté API, Vitest côté front |
| Qualité du code | Warnings bloquants et `dotnet format` côté API, ESLint et Prettier côté front |
| Mobile (plus tard) | React Native + Expo |
| Monorepo | pnpm workspaces (Turborepo si besoin plus tard) |
| Auth (plus tard) | Tokens JWT + refresh token (ASP.NET Identity ou fournisseur externe) |
| Hébergement front | Cloudflare Pages |
| Hébergement API et BDD | À décider, dans l'Union européenne (local pour l'instant) |
| CI (plus tard) | GitHub Actions |

## Architecture back-end

### Monolithe modulaire organisé en hexagonal

- Un seul déploiement et une seule API, découpés en modules clairs.
- À l'intérieur, une architecture hexagonale (ports et adaptateurs) : le métier est au centre et ne dépend
  ni d'EF Core, ni d'ASP.NET.
- Elle reste **pragmatique** : 3 ou 4 projets, et pas d'interface sans raison.

```
src/
  Api/             -> endpoints (Minimal APIs), DI, configuration (adaptateur entrant)
  Application/     -> cas d'usage, ports (interfaces)
  Domain/          -> entités et règles métier, aucune dépendance technique
  Infrastructure/  -> EF Core, PostgreSQL, implémentation des ports (adaptateur sortant)
tests/
```

### Pourquoi pas les microservices

- Ils répondent à un problème d'organisation (plusieurs équipes), pas de charge.
- Un monolithe avec une API **sans état** monte en charge horizontalement : il suffit d'ajouter des instances
  derrière un load balancer.
- Le vrai goulot d'étranglement sera la base de données, et les microservices ne le résolvent pas.
- Leur coût est élevé : réseau, cohérence des données entre services, déploiements multiples, observabilité.
- Un monolithe modulaire bien découpé pourra être extrait module par module si un besoin réel apparaît.

### Règles

- L'API reste **sans état** : aucune session en mémoire serveur.
- La configuration passe par des variables d'environnement ou les user-secrets, **jamais de secret dans le code**.
- Les **migrations EF Core** sont en place dès le premier jour.
- Le contrat OpenAPI fait foi, et le client TypeScript est régénéré à chaque changement d'API.
- Les endpoints sont écrits en **Minimal APIs**, pas en contrôleurs :
  - un fichier par fonctionnalité regroupe ses endpoints avec `MapGroup` (par exemple `WorkoutEndpoints.cs`
    pour les routes `/workouts`) ;
  - `Program.cs` ne fait que brancher ces groupes, aucun endpoint n'y est écrit directement ;
  - les endpoints renvoient des `TypedResults`, pour que le document OpenAPI décrive toutes leurs réponses.
- Les **warnings sont traités comme des erreurs** : le build échoue s'il en reste un.
- **.NET est mis à jour chaque année**, à chaque version majeure. .NET 11 (STS) est supporté jusqu'au
  14 novembre 2028.

### Conventions

- La date d'une séance est un **jour, sans heure ni fuseau horaire** (`DateOnly`).
- Les identifiants sont des **GUID**, générés sans dépendre de la base.

### Tests

- **xUnit**, en commençant par les tests du domaine.
- Les tests avec une vraie base de données seront décidés quand le besoin apparaîtra.

## Base de données

- **PostgreSQL** pour son support relationnel solide, ses colonnes JSON (`jsonb`) au besoin, et son
  intégration avec EF Core.
- **En local, Postgres tourne dans Docker** :
  - Utiliser `docker-compose.yml` avec un **volume nommé**, sinon les données sont perdues quand le conteneur est supprimé.
  - Fixer la version de l'image (pas de `latest`).
  - La chaîne de connexion se trouve dans les user-secrets .NET ou dans un `.env` non commité.
  - Sauvegarder régulièrement avec `pg_dump` dès qu'il y a de vraies données.
- **Plus tard, la base passera en prod sur un serveur externe** (à décider) :
  - Option A : un Postgres managé, dans une région de l'UE (Neon, Azure Database for PostgreSQL, Render…).
  - Option B : un VPS dans l'UE (Hetzner, OVH, Scaleway) avec le même `docker compose`.
  - Seule la chaîne de connexion change, le code reste le même.

## Front-end web

- **Une SPA React + TypeScript avec Vite.** Next.js n'est pas nécessaire : un outil connecté n'a besoin
  ni de SEO ni de rendu serveur.
- TanStack Query gère les appels API et le cache. Il fonctionne aussi en React Native.
- **Les règles métier vivent dans l'API .NET, et elle fait foi.** Elle les applique et renvoie les valeurs
  calculées (allure, charge, bilans) ; les clients les affichent.
- **Exception bornée à la règle « une règle métier vit à un seul endroit »** (CLAUDE.md §7) : pour le confort
  de saisie, le client peut refléter les contraintes exposées par le contrat OpenAPI (champs requis, bornes
  comme le RPE de 1 à 10) et des calculs triviaux d'aperçu (l'allure). Rien d'autre. L'API reste seule juge
  et valide toujours ce qu'elle reçoit. Des schémas zod générés depuis le contrat éviteraient de recopier
  les bornes (voir les décisions encore ouvertes).
- **Aucune logique métier dans les composants d'interface.** Les composants affichent et relaient les actions.
  La logique d'interface (formatage des allures et des durées, aperçus de saisie) va dans des modules de
  `apps/web` (ou `apps/mobile`), en TypeScript pur (sans React, ni DOM, ni React Native), et passe dans le
  package `shared` quand le web et le mobile en ont besoin tous les deux.
- **Sens des dépendances** : `shared` importe seulement les types générés dans `api-client` (`import type`),
  jamais ses hooks, qui dépendent de React ; `api-client` n'importe jamais `shared`.
- L'URL de l'API est fournie par la variable `VITE_API_URL` (une valeur pour le dev, une pour la prod).
- Tests avec **Vitest**, qualité du code avec **ESLint** et **Prettier**.

### Interface

L'interface est une priorité : elle doit être moderne, très soignée et agréable à utiliser.

- **Tailwind CSS** pour le style, **shadcn/ui** pour les composants (leur code est copié dans le projet,
  donc entièrement personnalisable), **Motion** pour les animations et les transitions.
- Des composants animés de **Magic UI** ou d'**Aceternity UI** peuvent être repris au cas par cas, quand une
  maquette le demande. Chaque ajout est soumis à validation.
- **Polices : Barlow Condensed et Inter, servies par l'app elle-même avec Fontsource**
  (`@fontsource-variable/inter`, `@fontsource/barlow-condensed` en 700 et 800). Pas de Google Fonts en CDN :
  aucune requête vers un autre domaine (RGPD), une version figée par le lockfile, et le développement
  reste possible sans Internet. Attention : Fontsource nomme la police variable « Inter Variable », nom
  à utiliser dans la `font-family` du thème Tailwind.
- **Le logotype est un SVG**, pas du texte : le Barlow Condensed 800 italique, qui ne sert qu'à lui,
  n'est donc pas chargé.
- **Thème sombre uniquement en V1.** Un thème clair, sur fond crème, est prévu pour le mobile : il est décrit
  dans [DIRECTIONARTISTIQUE.md](DIRECTIONARTISTIQUE.md).
- **Couleurs sémantiques dès la V1.** Chaque couleur est nommée par son rôle (fond, surface, texte, accent,
  niveaux…), en variables CSS, comme le fait déjà shadcn/ui (`--background`, `--primary`…). Les composants
  n'utilisent que ces rôles, jamais une couleur en dur : le thème clair ne sera qu'une seconde palette.
- **Les maquettes précèdent le code** : une direction visuelle (couleurs, typographie, ambiance), puis chaque
  écran, validés avant d'être développés.
- Chaque incrément front inclut ses **finitions** : états de chargement, transitions, survol, responsive.

### Cloudflare Pages

- Ça ne sert qu'**une fois l'API hébergée**. Tant que l'API et la base sont en local, le front tourne aussi en
  local (`vite dev`), parce qu'un site publié ne peut pas appeler le `localhost` du PC.
- Ajouter un fichier `public/_redirects` contenant `/* /index.html 200` pour que les routes de la SPA fonctionnent
  au rechargement.
- Côté API : configurer le **CORS** pour autoriser le domaine Cloudflare.

## Mobile (plus tard)

| Option | Verdict |
|---|---|
| PWA | Possible en étape intermédiaire, mais limitée sur iOS |
| Capacitor | Une app web dans une coque native, avec une expérience moyenne |
| **React Native + Expo** | ✅ **Retenu** : du vrai natif, du code et des types partagés avec le web, une publication iOS simplifiée |
| .NET MAUI / Flutter | Écarté : une deuxième stack, sans partage de code avec le front React |

Ce que dit la section Front-end web sur les règles métier et la logique d'interface vaut aussi pour le mobile.

Première version mobile : **consultation hors ligne, saisie connectée.**

- Le cache de TanStack Query est gardé sur l'appareil. La semaine en cours et la suivante sont préchargées
  à chaque ouverture de l'app et au retour du réseau ; les semaines déjà consultées restent aussi disponibles.
  Une semaine jamais consultée indique qu'elle n'est pas disponible hors ligne.
- Hors ligne, l'app le signale, avec l'ancienneté des données affichées, et **les actions de saisie sont
  désactivées**. Par défaut, TanStack Query met en pause une écriture lancée hors ligne et la rejoue au retour
  du réseau : ce comportement est à neutraliser, sinon on obtient une saisie hors ligne sans gestion de conflit.

Ce cache en lecture seule ne change rien à la répartition des règles métier. Une saisie hors ligne demanderait
une file de synchronisation, et recalculer les bilans sur le téléphone dupliquerait des règles métier de l'API.

## Authentification (plus tard)

- Elle n'est pas nécessaire tant qu'il n'y a qu'un seul utilisateur.
- Le moment venu, utiliser **des tokens (JWT + refresh token)** plutôt que des cookies de session, pour être compatible avec le mobile.
- Choisir entre ASP.NET Identity et un fournisseur externe (Auth0, Clerk, Keycloak).

## Organisation du dépôt (monorepo)

```
/
  apps/
    web/            -> React + Vite (Cloudflare Pages)
    mobile/         -> Expo (plus tard)
  packages/
    shared/         -> logique d'interface partagée par le web et le mobile, TypeScript pur
    api-client/     -> client d'API généré par orval (hooks TanStack Query), jamais modifié à la main
  api/              -> solution .NET (Api, Application, Domain, Infrastructure, tests)
  docker-compose.yml
  docs/             -> documentation du projet
```

## Décisions encore ouvertes

- [ ] Hébergement de l'API, dans l'UE (Scaleway, OVH, Hetzner, région européenne d'Azure ou de Fly.io…)
- [ ] Hébergement de la base de prod, dans l'UE (managé ou VPS)
- [ ] Fournisseur d'authentification
- [ ] Bibliothèque de calendrier et de graphiques
- [ ] Moment du passage à une PWA ou à Expo
- [ ] Chargement des polices sur mobile, avec Expo
- [ ] Validation des formulaires par des schémas zod générés par orval depuis le contrat OpenAPI. Pour qu'une
      borne (le RPE de 1 à 10) figure dans le contrat, elle doit aussi être déclarée sur les objets de requête
      de `Api/` (attributs comme `[Range]`), en plus de la règle du domaine. Les types doivent être générés
      dans des fichiers séparés des hooks, pour que `shared` puisse les importer sans dépendre de React.
- [ ] Persistance du cache hors ligne sur mobile : bibliothèque et stockage, durée de rétention, effacement
      à la déconnexion, détection du réseau (par exemple `@react-native-community/netinfo`). Les réglages par
      défaut ne conviennent pas : le cache persisté est jeté après 24 h (`maxAge`, qui doit rester inférieur
      ou égal à `gcTime`), et les écritures en pause sont persistées puis rejouées, même après un redémarrage.
      Piste : `networkMode: 'always'` sur les écritures, qui échouent alors tout de suite, et ne pas persister
      les écritures. Ces données de santé stockées sur le téléphone doivent être chiffrées.
- [ ] RGPD, avant d'ouvrir l'app à d'autres utilisateurs : certification HDS (a priori non requise, faute d'activité
      de soin, à confirmer ; elle pèse sur le choix de l'hébergeur), durées de conservation (sauvegardes
      comprises), chiffrement au repos de la base et des sauvegardes, contrats avec les sous-traitants
      (art. 28, Cloudflare compris pour le front), mineurs (moins de 15 ans en France : consentement
      parental, probable avec les entraîneurs)
