<p align="right"><img src="../../docs/images/logo_uca.png" alt="Université Clermont Auvergne" width="280"></p>

# SAÉ — Séance introductive : structurer le problème du slalom en équipe

**Master Automatique-Robotique — Université Clermont Auvergne**\
Année universitaire 2026-2027

Hackathon ROS2 « Slalom autonome du Limo » — dépôt : <https://github.com/thchateau/Limo_Slalom>

## Fiche d'identité

| Rubrique | Contenu |
|---|---|
| Formation | Master Automatique-Robotique, Université Clermont Auvergne |
| Année universitaire | 2026-2027 |
| Intitulé | Structurer et planifier la résolution du slalom autonome du Limo |
| Place dans le hackathon | Ouverture de la séquence « Cadrage, prise en main et backlog » |
| Durée | 1 h 30 environ |
| Organisation | Groupes de 4 étudiants, de préférence les futures équipes du hackathon |
| Dépôt | <https://github.com/thchateau/Limo_Slalom> |
| Matériel | Sujet `SUJET.md`, une fiche individuelle par étudiant, un canevas de synthèse par groupe (A3 ou fichier partagé), un minuteur, un tableau ou un vidéoprojecteur pour les pitchs |
| Prérequis | Lecture rapide du sujet ; aucune connaissance préalable du code n'est attendue |
| Livrable | Canevas de synthèse et pitch de 3 minutes |

## Situation professionnelle

Une petite équipe de robotique reçoit un cahier des charges : faire franchir de manière autonome
un parcours de portes à un robot mobile Limo, équipé d'un lidar, sur des parcours qu'elle ne
connaît pas à l'avance. Avant d'écrire la moindre ligne de code, l'équipe dispose de 1 h 30 pour
comprendre le problème, confronter les idées de chacun, s'accorder sur une stratégie et la
présenter à son commanditaire.

Comme dans une réunion de lancement de projet, la qualité attendue ne tient pas à la solution
technique, encore provisoire, mais à la clarté du raisonnement, au partage de la parole et à la
capacité du groupe à converger vers un plan d'action réaliste.

## Objectifs d'apprentissage

À l'issue de la séance, chaque étudiant doit être capable de :

- reformuler le problème du slalom avec ses propres mots, en distinguant les entrées, les
  sorties, les contraintes et les critères de réussite ;
- décomposer le problème en sous-problèmes traitables séparément (perception, décision,
  commande, sécurité, tests) ;
- écouter et reformuler la proposition d'un pair sans la juger ;
- argumenter un choix et accepter une décision collective fondée sur des critères explicites ;
- produire une synthèse écrite courte et la présenter oralement en temps limité ;
- tenir un rôle au service du groupe.

## Compétences mobilisées

| Compétence | Manifestation observable pendant la séance |
|---|---|
| Analyser un besoin | Le groupe identifie les données disponibles, les contraintes et les cas difficiles |
| Concevoir une architecture | Le groupe propose un découpage en blocs avec leurs entrées et leurs sorties |
| Travailler en équipe | Chacun s'exprime, les rôles sont tenus, la décision est explicite |
| Communiquer | Le pitch est structuré, tient dans le temps et répond aux questions |
| Organiser un projet | Le groupe formule ses premières tâches avec un critère de fin vérifiable |

## Les quatre rôles

Les rôles sont attribués au début de la séance, par tirage au sort ou par choix du groupe. Chaque
rôle s'ajoute à la participation au fond : tous les membres réfléchissent et contribuent.

### Maître du temps

- Annonce le début et la fin de chaque phase, et le temps restant à mi-phase puis 2 minutes avant
  la fin.
- Rappelle l'objectif de la phase lorsque la discussion dérive.
- Propose de trancher ou de reporter un point lorsque le débat bloque.
- Phrases utiles : « Il nous reste 5 minutes pour converger. » ; « Ce point est important,
  on le note dans les questions ouvertes et on avance. »

### Distributeur de parole

- Organise les tours de parole et veille à ce que chacun s'exprime.
- Sollicite les personnes silencieuses et modère celles qui monopolisent la parole.
- Fait respecter les règles de l'écoute active : pas d'interruption, reformulation avant
  réponse.
- Phrases utiles : « Avant de répondre, peux-tu reformuler ce qu'il vient de dire ? » ;
  « On ne t'a pas encore entendu sur ce point, qu'en penses-tu ? »

### Secrétaire

- Note les idées de chaque membre, sans les filtrer pendant les phases d'écoute.
- Distingue ce qui est décidé, ce qui reste en débat et les questions ouvertes.
- Tient le canevas de synthèse et le relit à voix haute avant la phase de pitch.
- Phrases utiles : « Je note que nous avons décidé ... ; est-ce que tout le monde est
  d'accord ? »

### Orateur

- Prépare et présente le pitch de 3 minutes au nom du groupe.
- Pendant le débat, demande des précisions sur ce qu'il devra expliquer.
- Répond aux questions avec l'aide du groupe ; il peut passer la parole à un autre membre.
- Le pitch présente la position du groupe, et non son avis personnel.

## Déroulement

| Phase | Durée | Modalité | Production |
|---|---:|---|---|
| 0. Lancement | 10 min | Collectif | Groupes formés, rôles attribués, consignes comprises |
| 1. Réflexion individuelle | 10 min | Individuel, en silence | Fiche individuelle remplie |
| 2. Écoute active | 15 min | Tour de table | Liste des idées de chacun, notée par le secrétaire |
| 3. Débat et convergence | 20 min | Groupe | Décisions argumentées et questions ouvertes |
| 4. Synthèse | 10 min | Groupe | Canevas de synthèse complété |
| 5. Pitchs | 20 min | Devant la classe | 3 min de pitch et 2 min de questions par groupe |
| 6. Bilan | 5 min | Collectif | Points communs, divergences, suite du hackathon |
| **Total** | **90 min** | | |

La durée des pitchs est calculée pour quatre groupes. Avec davantage de groupes, réduire les
questions à une minute ou faire pitcher deux groupes en parallèle devant deux enseignants.

### Phase 0 — Lancement (10 min)

L'enseignant présente le défi en s'appuyant sur l'illustration du monde de slalom, rappelle le
contrat de la finale (mondes inédits, seules interfaces `/scan` et `/cmd_vel`) et le critère de
classement. Il explique ensuite le déroulement, les rôles et les règles de la séance. Les groupes
s'installent et attribuent les rôles.

Règles communes :

- toutes les idées sont recevables pendant les phases 1 et 2 ;
- on critique une idée, jamais une personne ;
- une décision est prise lorsque le groupe peut la justifier par un critère ;
- les questions non résolues sont notées, pas ignorées.

### Phase 1 — Réflexion individuelle (10 min)

Chaque étudiant lit le sujet et remplit seul la fiche individuelle (annexe A). Le silence est
demandé : l'objectif est que chacun arrive à la phase suivante avec ses propres idées, et non
avec celles de la personne la plus rapide du groupe.

Le maître du temps annonce la fin de la phase. Une fiche incomplète n'est pas un problème : les
questions sans réponse sont aussi une information utile.

### Phase 2 — Écoute active (15 min)

Le distributeur de parole organise un tour de table. Pour chaque membre :

1. il présente ses réponses pendant 2 minutes au plus, sans être interrompu ;
2. son voisin de droite reformule l'essentiel en 30 secondes : « Si je t'ai bien compris, tu
   proposes ... » ;
3. l'auteur valide ou corrige la reformulation ;
4. les autres ne posent que des questions de clarification, sans donner leur avis.

Le secrétaire note les idées de chaque personne en colonnes séparées, puis entoure les idées qui
reviennent plusieurs fois. Le débat sur le fond est reporté à la phase 3.

### Phase 3 — Débat et convergence (20 min)

Le groupe compare les propositions et décide. La phase se déroule en trois temps.

1. **Divergences (5 min)** : le secrétaire liste les points sur lesquels les propositions
   diffèrent. Le groupe choisit les trois points les plus importants à trancher.
2. **Argumentation (10 min)** : pour chaque point, les options sont comparées selon des
   critères explicites. Critères proposés :
   - sécurité : le robot peut-il s'arrêter proprement en cas de doute ?
   - robustesse : la proposition fonctionne-t-elle sur un parcours inconnu ?
   - simplicité : peut-on la coder et la comprendre en quelques heures ?
   - testabilité : peut-on vérifier séparément qu'elle fonctionne ?
3. **Décision (5 min)** : pour chaque point, le groupe retient une option. En l'absence de
   consensus, chaque membre dispose de trois votes à répartir ; le distributeur de parole
   annonce le résultat et le secrétaire l'inscrit avec sa justification.

Les points à trancher porteront par exemple sur :

- la manière de reconnaître un plot puis une porte dans les mesures du lidar ;
- le découpage du logiciel en nœuds ROS2 et les informations échangées entre eux ;
- les états du robot et les conditions de passage de l'un à l'autre ;
- les situations où le robot doit s'arrêter ;
- l'ordre dans lequel développer et tester les briques.

L'enseignant circule entre les groupes. Il pose des questions (« Que fait le robot si une seule
porte est visible ? », « Comment saurez-vous que cette brique fonctionne ? ») mais ne donne
pas de solution.

### Phase 4 — Synthèse (10 min)

Le groupe complète le canevas de synthèse (annexe B), une page au plus. Le secrétaire tient le
stylo, l'orateur vérifie qu'il pourra présenter chaque rubrique. Le canevas est relu à voix haute
pendant les 2 dernières minutes ; chaque membre doit pouvoir l'expliquer.

Le canevas est ensuite photographié ou déposé dans le dépôt Git de l'équipe. Il servira de base
au backlog initial.

### Phase 5 — Pitchs (20 min)

Chaque orateur dispose de 3 minutes, sans diaporama, en s'appuyant éventuellement sur le canevas.
Structure recommandée :

1. **Le problème** en une phrase : ce que le robot doit faire et ce qui le rend difficile ;
2. **La stratégie** : comment le robot repère la porte et décide de sa trajectoire ;
3. **L'architecture** : les blocs ou nœuds, et ce qu'ils échangent ;
4. **La sécurité** : quand et comment le robot s'arrête ;
5. **Les risques** : ce qui pourrait ne pas fonctionner sur un monde inédit ;
6. **Les trois premières tâches** de l'équipe.

Le maître du temps du groupe signale la fin des 3 minutes. Pendant les 2 minutes de questions,
les autres groupes et l'enseignant interrogent l'équipe ; tous les membres peuvent répondre.

Les groupes qui écoutent notent pour chaque pitch une idée à reprendre et une question à
approfondir.

### Phase 6 — Bilan (5 min)

L'enseignant fait ressortir au tableau :

- les éléments communs à la plupart des groupes ;
- les divergences intéressantes, qui méritent d'être testées plutôt que débattues ;
- les questions ouvertes qui seront traitées pendant l'exploration du lidar.

Chaque groupe transforme ensuite ses trois premières tâches en cartes de backlog dans son outil
de suivi, avec un critère de fin vérifiable. Les rôles de la séance peuvent être conservés ou
redistribués pour le reste du hackathon.

## Évaluation

L'évaluation de la séance est **formative** : elle n'entre pas directement dans la note du
hackathon, mais le canevas et le backlog qui en découlent alimentent le critère « Organisation
Agile, collaboration et traçabilité ». L'enseignant fait un retour à chaque groupe pendant le
bilan ou au début de la séance suivante : un point fort, un point à améliorer et une question à
approfondir. Ce retour porte sur la compréhension du problème, la décomposition, la sécurité, la
planification, le fonctionnement du groupe et le pitch.

## Annexe A — Fiche individuelle de réflexion

Nom : ................................................ Groupe : ............

1. **Reformulation.** En deux phrases, que doit faire le robot ?

2. **Entrées et sorties.** De quelles informations dispose le robot ? Que doit-il produire ?

3. **Reconnaître une porte.** À quoi ressemblent deux plots dans les mesures d'un lidar ?
   Comment distinguer une porte d'un plot isolé ou d'un autre obstacle ?

4. **Situations difficiles.** Citez trois situations qui pourraient faire échouer le robot.

5. **Comportement.** Quels grands « modes » de fonctionnement le robot traverse-t-il entre le
   départ et l'arrivée ?

6. **Sécurité.** Dans quels cas le robot doit-il s'arrêter de lui-même ?

7. **Généralisation.** Qu'est-ce qui changera sur les mondes de finale ? Que faut-il éviter de
   coder en dur ?

8. **Première étape.** Par quoi commenceriez-vous, et comment sauriez-vous que cette étape est
   réussie ?

## Annexe B — Canevas de synthèse du groupe

| Rubrique | Contenu décidé par le groupe |
|---|---|
| Nom de l'équipe et rôles | |
| Le problème en une phrase | |
| Données disponibles et commande produite | |
| Principe de détection d'une porte | |
| Architecture : blocs ou nœuds et informations échangées | |
| États du robot et transitions principales | |
| Règles de sécurité et d'arrêt | |
| Trois risques principaux et parade envisagée | |
| Trois premières tâches, avec leur critère de fin | |
| Questions ouvertes | |

Schéma de l'architecture, à compléter :

```text
/scan ──> [ ............ ] ──> ( ............ ) ──> [ ............ ] ──> /cmd_vel
                                                          ^
                                    [ sécurité : ............ ]
```

## Annexe C — Cartes de rôle à découper

```text
┌──────────────────────────────────┐  ┌──────────────────────────────────┐
│ MAÎTRE DU TEMPS                  │  │ DISTRIBUTEUR DE PAROLE           │
│ Annonce début, mi-phase, -2 min. │  │ Organise les tours de parole.    │
│ Recentre sur l'objectif.         │  │ Fait parler les silencieux.      │
│ Propose de trancher ou reporter. │  │ Exige la reformulation.          │
└──────────────────────────────────┘  └──────────────────────────────────┘
┌──────────────────────────────────┐  ┌──────────────────────────────────┐
│ SECRÉTAIRE                       │  │ ORATEUR                          │
│ Note toutes les idées.           │  │ Prépare le pitch de 3 min.       │
│ Sépare décisions et questions.   │  │ Demande des précisions.          │
│ Tient le canevas de synthèse.    │  │ Porte la position du groupe.     │
└──────────────────────────────────┘  └──────────────────────────────────┘
```
