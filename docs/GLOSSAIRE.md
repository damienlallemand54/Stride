# Glossaire — Stride

Le vocabulaire métier de Stride. Chaque concept a un seul terme en français et un seul nom dans le code.

| Terme | Nom dans le code | Définition | Exemple |
|---|---|---|---|
| Séance | `Workout` | Un entraînement placé un jour donné. Il contient un prévu et un réalisé. Il peut y en avoir plusieurs par jour. | Seuil du matin |
| Type de séance | `WorkoutType` | La catégorie d'une séance, avec un nom et une couleur, personnalisable. | Footing (vert), Seuil (orange) |
| Moment de la journée | `DayPeriod` | Le moment où se fait une séance, facultatif : matin, midi ou soir. Valeurs : `Morning`, `Midday`, `Evening`. | matin / midi / soir |
| Prévu texte | `PlannedWorkoutText` | Un prévu écrit en texte libre. Il peut devenir un prévu par blocs tant qu'aucun réalisé n'est saisi. | `5 x 6 r1 (30min)` |
| Prévu par blocs | `PlannedWorkoutBlocks` | Un prévu fait d'une suite d'étapes. Il peut devenir un prévu texte tant qu'aucun réalisé n'est saisi. | `10 × (400/300) + 3 × 300` |
| Étape | `WorkoutStep` | Un élément d'un prévu par blocs, ou du groupe d'une série : un bloc, une série ou une récupération. | `10 × 400`, `r 3'`, `2 × (1000/1500/1000)` |
| Bloc | `Block` | Une étape faite d'un effort répété : un type facultatif, un effort, un nombre de répétitions, une récupération entre les répétitions, une note. | 10 × 400 en 1'10, r 45" |
| Type de bloc | `BlockType` | La nature facultative d'un bloc, personnalisable comme les types de séance. | Échauffement, Gammes, Travail, Retour au calme |
| Série | `BlockSeries` | Une étape qui répète un groupe d'étapes : un nombre de passages, et une récupération entre deux passages. Une série peut contenir d'autres séries. | `2 × [3 × (300/200/100)]`, r 3' entre les passages |
| Passage | `SeriesRound` | Une exécution du groupe d'une série. | Le 2e passage de `2 × (1000/1500/1000)` |
| Nombre de passages | `SeriesRoundCount` | Le nombre de fois que le groupe d'une série est répété. | Le 2 de `2 × (1000/1500/1000)` |
| Effort | `Effort` | La partie active d'un bloc : une mesure, avec une cible facultative. | 400 m en 1'10 |
| Mesure | `DurationOrDistance` | Une durée ou une distance, jamais les deux. | 6', 400 m |
| Nombre de répétitions | `RepetitionCount` | Le nombre de fois que l'effort d'un bloc est répété. | Le 10 de 10 × 400 |
| Répétition | `Repetition` | Une exécution de l'effort, avec son réalisé facultatif (chrono, fréquence cardiaque). | Le 3e 400 m, en 1'09 |
| Récupération | `Recovery` | Une pause entre deux répétitions d'un bloc, entre deux passages d'une série, ou entre deux étapes (c'est alors une étape à part). Elle a une mesure, une forme (active, marchée, statique) et une cible facultative. Il n'y en a jamais après la dernière répétition ni après le dernier passage. | 45" trot, 3' marchée |
| Cible | `Target` | L'objectif d'un effort ou d'une récupération : allure, fréquence cardiaque, zone ou chrono. | 1'10 au 400 m |
| Zone | `Zone` | Une zone d'intensité, utilisée comme simple étiquette : l'application ne connaît pas ses valeurs. | SV1, SV2 |
| Prévu | `Planned` | Ce qui est planifié pour une séance. Il a deux formes : un texte libre (prévu texte) ou une suite d'étapes (prévu par blocs). | |
| Réalisé | `Actual` | Ce qui a réellement été fait : valeurs globales, RPE et détail facultatif des répétitions, pour un prévu texte comme pour un prévu par blocs. | 1h06'56 à 4'05 (156 bpm), RPE 7 |
| Statut | `CompletionStatus` | L'état d'une séance, choisi par l'utilisateur. Valeurs : `Pending` (à faire, par défaut), `Done` (✔), `Modified` (modifié : faite, mais autrement que prévu), `Skipped` (✘). | à faire / ✔ / modifié / ✘ |
| RPE | `Rpe` | L'effort perçu, de 1 à 10. | 7 |
| Charge | `TrainingLoad` | RPE × durée réalisée en minutes, calculée et jamais saisie. Elle vaut 0 pour une séance non faite (✘), et n'existe pas s'il manque le RPE ou la durée. | 7 × 60 = 420 |
| Modèle de séance | `WorkoutTemplate` | Une séance, avec son prévu texte ou par blocs, enregistrée pour être réutilisée. | Seuil 5 × 6' r1' |
| Compétition | `Race` | Une séance particulière qui a, en plus, une épreuve, un objectif et un résultat. | 10 km route |
| Épreuve | `RunningEvent` | Une course disputée sur une distance et un terrain donnés. | 400 m haies, 10 km route, cross court |
| Utilisateur | `User` | Une personne qui a un compte. Sur chaque plan, elle est entraîneur, athlète, ou les deux (plus tard). | |
| Plan | `TrainingPlan` | Un ensemble de séances suivi par des athlètes (plus tard). | Plan 400 m |
| Entraîneur | `Coach` | Un rôle sur un plan : écrit les séances (plus tard). | |
| Athlète | `Athlete` | Un rôle sur un plan : consulte et renseigne son réalisé (plus tard). | |
| Brouillon | `Draft` | Une séance en préparation, invisible pour les athlètes. Une séance qui n'est pas en brouillon est confirmée (plus tard). | |
