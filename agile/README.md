# agile-planning

Un plugin Claude Code pour mener un projet story par story avec Claude : on découpe le projet en
épopées, features et user stories, puis Claude planifie, code, teste et commite chaque story, en
s'arrêtant aux moments où votre avis compte.

Tout est écrit dans des fichiers Markdown du dossier `.planning/` du projet. C'est la mémoire du
projet : une nouvelle session de Claude la relit et repart de là où on s'est arrêté.

## Sommaire

1. [Installation](#installation)
2. [Les idées à connaître](#les-idées-à-connaître)
3. [Les commandes](#les-commandes)
4. [Démarrer un projet](#démarrer-un-projet)
5. [Le cycle d'une story](#le-cycle-dune-story)
6. [La fin d'une feature](#la-fin-dune-feature)
7. [Les options du projet](#les-options-du-projet-décisions-darchitecture-et-gitlab)
8. [Bonnes pratiques](#bonnes-pratiques)
9. [Questions fréquentes](#questions-fréquentes)

## Installation

Dans Claude Code :

```
/plugin marketplace add Clint65/cyril-mp
/plugin install agile-planning@cyril-mp
```

Relancez Claude Code (ou tapez `/reload-plugins`). Pour mettre à jour plus tard :
`/plugin marketplace update cyril-mp`.

Pré-requis :
- un dépôt git dans le projet (`/run-us` lit le diff pour la revue de code, `/commit-us` livre la
  story en commit) ; si le projet n'en a pas, la skill propose `git init` ;
- pour la synchronisation GitLab (facultative) : `glab` installé et connecté (`glab auth status`).

## Les idées à connaître

### La hiérarchie

```
BRIEF.md            la vision du projet : quoi, pour qui, pourquoi
└─ ROADMAP.md       la liste des épopées
   └─ EPIC.md       une épopée (E01) : un gros morceau de valeur, 2 à 4 features
      └─ FEATURE.md une feature (F01) : une fonctionnalité cohérente, 2 à 5 stories
         └─ US-001.md            une user story : « En tant que… je veux… afin de… »
            ├─ US-001-PLAN.md    le plan d'exécution (les tâches que Claude va faire)
            └─ US-001-SUMMARY.md le bilan (ce qui a été livré, testé, décidé)
```

Sur le disque :

```
.planning/
├── config.yml              options du projet (facultatif)
├── BRIEF.md
├── ROADMAP.md
├── ISSUES.md               améliorations repérées en route, pour plus tard
└── E01-authentification/
    ├── EPIC.md
    └── F01-connexion/
        ├── FEATURE.md
        └── US-001-connexion-email/
            ├── US-001.md
            ├── US-001-PLAN.md
            └── US-001-SUMMARY.md
```

### Une user story

Un récit et des critères d'acceptation (AC) au format Given/When/Then. Les AC sont la définition de
« terminé » : chacun sera vérifié par un test ou par vous.

```markdown
---
id: US-001
feature: F01
epic: E01
points: 3
status: not_started
---

# User Story: Connexion par email

**As a** utilisateur inscrit
**I want** me connecter avec mon email et mon mot de passe
**So that** j'accède à mon compte

### AC1: Connexion valide
- **Given** je suis sur la page de connexion avec des identifiants valides
- **When** je clique sur « Se connecter »
- **Then** j'arrive sur le tableau de bord
```

Le statut avance tout seul : `not_started` → `planned` (`/plan-us`) → `in_progress` → `done`
(`/run-us`).

### Les points

| Points | Taille | Ordre de grandeur | Que faire |
|---|---|---|---|
| 1 | triviale | < 1 h | on y va |
| 2 | petite | 1-2 h | normal |
| 3 | moyenne | une demi-journée | normal |
| 5 | grosse | une journée | envisager de la découper |
| 8 | trop grosse | 1-2 jours | **à découper** |

Une story doit tenir dans une session de Claude : au-delà de 5 points, la qualité baisse en fin de
session.

## Les commandes

Chaque commande s'écrit avec ou sans le préfixe du plugin : `/plan-us` ou
`/agile-planning:plan-us`.

| Commande | Quand | Ce qu'elle fait |
|---|---|---|
| `/create-plans-agile [quoi]` | pour démarrer, savoir où on en est, découper | Le **hub** : regarde l'état du projet et propose un menu (créer le brief, la roadmap, une épopée, des stories ; voir l'avancement ; **revoir une feature terminée** ; faire une pause ; options du projet) |
| `/plan-us <story>` | une story est prête | Explore le code, propose une architecture, **vous pose ses questions**, écrit `US-XXX-PLAN.md` |
| `/run-us <plan>` | le plan est validé | Code la story tâche par tâche (test d'abord), vérifie lui-même, fait une revue de code, écrit `US-XXX-SUMMARY.md` |
| `/test-us <story>` | après `/run-us`, si on veut plus de tests | Ajoute les cas limites et les erreurs, corrige le code si un test échoue |
| `/commit-us <story>` | la story est finie | Commit au format Conventional Commits (`feat(US-001): …`) avec les bons fichiers |
| `/qa-report [E01 \| F01 \| all]` | de temps en temps | Lance tous les tests et dit quelles stories et quels AC sont prouvés, non prouvés ou manquants |

`<story>` est le chemin du fichier de la story, `<plan>` celui du plan, par exemple
`.planning/E01-auth/F01-login/US-001-connexion-email/US-001.md`. On peut aussi parler normalement
(« planifie la US-002 », « on reprend ») : Claude retrouve la bonne commande.

## Démarrer un projet

```
/create-plans-agile une application de suivi des interventions
```

Le hub propose :

```
1. Start new project (create brief)
2. Create agile roadmap with epics
3. Jump straight to epic/feature/story definition
4. Get guidance on approach
5. Project options (architecture document, GitLab sync)
```

Le parcours conseillé : **1** (Claude vous interroge pour écrire le brief), puis la roadmap, puis la
première épopée, sa première feature et ses stories. Claude propose, vous validez à chaque étape :
il ne crée rien de structurant sans votre accord.

Inutile de tout détailler d'avance : découpez la première feature en stories, les suivantes
viendront quand vous y arriverez.

## Le cycle d'une story

```
/plan-us ──► vous répondez aux questions ──► /run-us ──► vous vérifiez ──► /commit-us ──► /clear
                                                │
                                                └──► /test-us (facultatif)
```

### 1. Planifier : `/plan-us`

```
/plan-us .planning/E01-auth/F01-login/US-001-connexion-email/US-001.md
```

Claude lit la story, explore le code concerné, fait concevoir une architecture, puis revient vers
vous avec :
- pour un bug ou un retour sur un écran, ce qu'il a constaté en **reproduisant d'abord le défaut**
  (navigateur, `curl`, tests). S'il ne peut pas le reproduire, la première tâche du plan le fera ;
- sa proposition d'architecture ;
- pour une story à **modes ou variantes** (modes de conflit d'un import, options d'une commande…),
  le **tableau de tous les cas** (type d'élément × mode × état existant). Chaque case non tranchée
  devient une question, au lieu d'être découverte à la revue ;
- des **questions numérotées, chacune avec sa recommandation** :

  ```
  Q1. Où stocker la session ?  Recommandation : cookie httpOnly, parce que…
  Q2. …
  ```

Répondez simplement : « Q1 ok, Q2 plutôt X ». Une fois d'accord, il écrit `US-XXX-PLAN.md` et
passe la story à `planned`.

> `/plan-us` tourne dans un sous-agent (« fork ») pour ne pas encombrer la conversation : vous voyez
> ses questions relayées par la session principale, et vos réponses lui sont renvoyées. C'est
> normal. Si Claude répond à votre place, dites-le-lui : il doit vous poser la question.

### 2. Coder : `/run-us`

```
/run-us .planning/E01-auth/F01-login/US-001-connexion-email/US-001-PLAN.md
```

Pour chaque tâche, Claude écrit **d'abord le test de l'AC et vérifie qu'il échoue** (rouge), puis
le code qui le fait passer (vert). Un test qu'on n'a jamais vu échouer ne prouve rien. De même, un
test qui dépend d'une ressource absente (dossier, service) se déclare « sauté », jamais vert en
silence : la revue de code le vérifie.

Aux **checkpoints** prévus par le plan, Claude vérifie d'abord lui-même : il lance les commandes et,
si un navigateur est disponible (Claude in Chrome ou le navigateur de l'application Claude), ouvre
la page, clique, remplit les formulaires et prend des captures. Il ne vous laisse que ce qu'il ne
peut pas juger (l'aspect, le matériel). Cette vérification se fait dans un sous-agent, qui ne
renvoie qu'un verdict et une preuve par étape : les captures n'encombrent pas la conversation.
Pour voir une page, demandez-la : Claude en fait la capture.

À la fin : une revue de code par un agent dédié (vous choisissez de corriger maintenant, plus tard
ou pas), puis `US-XXX-SUMMARY.md`, qui dit pour chaque AC comment il a été vérifié. Claude propose
alors :

```
1. Commit this story (/commit-us)
2. Add tests for this story first (/test-us)
3. Plan next story (after committing this one, best in a fresh session)
4. Done for now
```

### 3. Compléter les tests : `/test-us` (facultatif)

Ajoute les cas limites et les chemins d'erreur, et prouve que les tests attrapent un vrai bug (il
casse le code exprès, vérifie que le test échoue, puis restaure). Utile pour une story sensible.

### 4. Commiter : `/commit-us`

Commit unique avec un message Conventional Commits : `feat` pour une fonctionnalité, `fix` pour une
correction… Le type compte si le projet publie avec semantic-release (`feat` = version mineure,
`fix` = correctif). Il commite les fichiers de la story, ses fichiers de suivi (FEATURE.md,
ROADMAP.md…) et le code listé dans le bilan, jamais ceux d'une autre story.

La planification et l'outillage en attente (rétro, autres stories, ISSUES.md, scripts, CONTRIBUTING.md)
ne vont jamais dans le commit de la story. Si les règles du projet disent qu'ils partent avec la
merge request suivante, `/commit-us` les commite juste après, sans demander, en `docs(planning): …`
et `chore(…): …`, et les cite dans son rapport. Sans cette règle, il vous demande avant.

**Une branche par story ou une branche pour la feature.** Si le projet travaille avec des branches
(règles dans `CONTRIBUTING.md` ou `CLAUDE.md`), `/plan-us` vous demande, à la première story d'une
feature, laquelle des deux vous voulez :
- **par story** (`feature/US-XXX-sujet`) : petites merge requests, chaque story arrive seule dans
  `dev` ; la story suivante attend la fusion de la précédente, ou part par-dessus ;
- **pour la feature** (`feature/E0X-F0X-sujet`) : les stories s'enchaînent sans attendre de pipeline ;
  une seule merge request, ouverte en brouillon au premier push, passée prête à la revue de la feature.

Le choix est écrit dans `FEATURE.md` (ligne `**Branch:**`) : `/plan-us` crée ou reprend la branche dès
la planification, `/run-us` vérifie qu'on est dessus avant d'écrire du code, `/commit-us` commite
dessus. Pour changer d'avis, modifiez cette ligne avant la story suivante.

Avec une branche pour la feature, la synchro GitLab ne passe les stories « In review » que si elle sait
les reconnaître dans la description de la merge request (la liste des stories que `/commit-us` y
tient à jour) ; sinon elles restent « In progress » jusqu'à la fusion, puis se ferment normalement.

Inutile de taper la commande, le menu de fin de `/run-us` la lance :
- **1** : commit seulement ; vous poussez et ouvrez la merge request vous-même ;
- **2** : commit, push et merge request vers la branche d'intégration (`glab` ou `gh`), puis synchro
  GitLab (la story passe « In review »). Claude ne fusionne jamais : c'est vous, une fois le pipeline
  vert.
  Avec une branche pour la feature : commit et push, la merge request de la feature est ouverte en
  brouillon (ou sa liste de stories mise à jour). La revue de la feature propose ensuite de la passer
  prête.

Choisir 2 dans le menu est votre demande explicite : le mode automatique de Claude Code laisse alors
passer le push. Une règle écrite dans un fichier ou une mémoire ne suffit pas, il bloquerait le push.

### 5. Repartir à neuf : `/clear`

Une story consomme beaucoup de contexte. Avant la suivante, tapez `/clear`, puis `/plan-us` sur la
story suivante. Rien n'est perdu : tout est dans `.planning/`.

### Faire une pause au milieu d'une story

`/create-plans-agile`, puis « Create handoff ». Claude écrit `.continue-here.md` (où on en est, ce
qui reste, les décisions prises) et le commite (`chore(US-XXX): pause at task 2/4`). Pour reprendre,
relancez `/create-plans-agile` : il trouve la pause et propose de reprendre.

## La fin d'une feature

Chaque story prouve ses propres critères. Mais une feature a aussi les siens (« Acceptance Criteria
(Feature Level) » dans `FEATURE.md`), qui portent sur l'ensemble : le parcours complet, ce que les
stories ne rendent possible qu'ensemble. Personne ne les vérifiait.

Quand la dernière story d'une feature est finie, la feature passe donc à l'état **Review**, pas
encore Complete. Commitez la story, tapez `/clear`, puis :

```
/create-plans-agile review F02
```

(ou `/create-plans-agile`, qui propose « Review feature F02 » en première option). La revue :

1. **relit les bilans des stories** : les critères d'acceptation restés ouverts sont listés, et
   vous décidez de les fermer d'abord ou de les noter dans `ISSUES.md` ;
2. **vérifie les critères de la feature dans l'application**, par un sous-agent (commandes,
   navigateur), et vous laisse ce qu'il ne peut pas juger (matériel, autre machine, appréciation) ;
   pour un critère en échec, elle propose une story de correction, une ligne dans `ISSUES.md` ou une
   correction du critère ;
3. **fait une courte rétro** (facultative) : un sous-agent relit les bilans, les commits et
   `ISSUES.md` pour trouver ce qui a ralenti ou coûté cher, et propose où le corriger :
   - une erreur mécanique répétée → une vérification automatique (règle de lint, hook, job de CI) ;
   - un point que la revue de code relève souvent → une règle dans le fichier de conventions du
     projet (`CONTRIBUTING.md`, ou `CLAUDE.md` si c'est là que sont ses règles) ;
   - une information utile à chaque session → une ligne courte dans `CLAUDE.md` ;
   - un choix structurant non écrit → le document d'architecture ;
   - un défaut du plugin lui-même → il vous le signale, sans rien écrire dans le projet.

   Vous acceptez ou refusez chaque proposition ; ce qui demande un vrai travail devient une story.
   On peut aussi la faire seule, après coup, sur une feature déjà terminée :
   `/create-plans-agile retro F02` ;
4. **regarde la feature suivante** à la lumière de ce qu'on vient d'apprendre : stories devenues
   inutiles, trop grosses, contraires à une décision, ou manquantes ; vous validez chaque changement ;
5. **termine la feature** : sections « Feature Review » et « Retro » dans `FEATURE.md`, statut
   Complete, épopée et roadmap à jour, synchro GitLab (c'est là que la feature se ferme dans
   GitLab), et commit `docs(F02): feature review` (ou avec la MR de la story suivante, si c'est la
   règle du projet).

## Les options du projet (décisions d'architecture et GitLab)

Deux options facultatives, réglées par projet dans `.planning/config.yml`, depuis le hub (« Project
options ») :

```yaml
# Document des décisions d'architecture
architecture_doc: "docs/ARCHITECTURE.md"

# Commande de synchronisation des tickets GitLab ; {epic} est remplacé par l'épopée (E01)
tracker_sync: "python3 tools/planning-gitlab/report.py --epopee {epic}"
```

### Le document des décisions d'architecture

Un document unique qui garde **chaque choix structurant et sa raison** : un tableau numéroté (D1,
D2…), une section par sujet, les questions encore ouvertes. Pourquoi : sans lui, chaque story
redécide (ou contredit) ce qu'une story précédente avait tranché.

- `/plan-us` lit les décisions qui concernent la story, et vous propose d'ajouter celles qu'elle
  tranche (vous validez les lignes avant qu'il les écrive).
- `/run-us` note les décisions prises en codant, et s'arrête pour vous demander si le code devait
  contredire une décision existante.
- La revue de code signale ce qui contredit une décision.

Une décision qui change n'est pas effacée : elle est révisée sur place (« Révisé le … »), pour
garder l'historique.

### La synchronisation GitLab

Recopie `.planning/` dans GitLab : une épopée et une feature deviennent des Epics, une story une
Issue (titre, récit, AC, poids = points, label `type::feature`/`type::fix`, dates, jalon, statut).
`.planning/` reste la référence : on ne modifie pas les tickets à la main, la correction serait
écrasée au passage suivant.

| Dans le projet | Statut de l'Issue |
|---|---|
| story créée | Backlog |
| `US-XXX-PLAN.md` écrit | Ready |
| premier commit `US-XXX` | In progress |
| merge request ouverte sur une branche qui contient `US-XXX` | In review |
| merge request fusionnée (le SUMMARY est sur la branche d'intégration) | Done, ticket fermé |

Une feature (ou une épopée) se ferme quand son `FEATURE.md` (ou `EPIC.md`) la dit terminée, donc
après la revue de feature, **et**
que toutes ses stories sont fermées ; une story marquée différée dans le tableau de la feature ne
la retient pas.

La synchro est lancée par les commandes aux moments où une story change d'état, sans vous demander :
avoir écrit la commande dans `config.yml` vaut accord. Pour l'arrêter, retirez `tracker_sync` du fichier.

**Mettre en place la synchro dans un nouveau projet** : hub → « Project options » → GitLab. Claude
vérifie `glab`, vous demande les chemins GitLab (groupe des Epics, projet des Issues, Epic parent),
lit les identifiants (statuts, jalons) et écrit le script, en copiant celui d'un autre projet s'il
existe (`tools/planning-gitlab/report.py` de databox-things) ou d'après la description des règles
du plugin. Il le lance d'abord **à blanc** (il affiche ce qu'il ferait), puis pour de vrai sur une
épopée, après votre accord.

## Bonnes pratiques

- **Une story = une session.** `/clear` après chaque `/commit-us`.
- **Répondez aux questions de `/plan-us`.** C'est là que se prennent les décisions ; un plan
  validé trop vite se paie au `/run-us`.
- **Gardez les stories petites** (3 points ou moins de préférence).
- **Lisez le bilan** (`US-XXX-SUMMARY.md`) avant de commiter : il dit ce qui a été vérifié, par quoi,
  et ce qui reste à vérifier par vous.
- **Ne modifiez pas les tickets GitLab à la main** : corrigez `.planning/` et relancez la synchro.
- **Écart au plan** : Claude corrige seul les bugs et les oublis évidents et les note dans le bilan ;
  il s'arrête et vous demande pour tout changement d'architecture ou de périmètre.

## Questions fréquentes

**Où en est le projet ?** `/create-plans-agile`, option « View progress ». Pour l'état des tests,
`/qa-report`.

**J'ai une idée d'amélioration en cours de story.** Dites-la : Claude la note dans
`.planning/ISSUES.md` au lieu d'élargir la story en cours.

**La story est trop grosse.** Demandez au hub de la découper (« découpe la US-004 ») ; il propose
deux ou trois stories plus petites.

**Je veux modifier un plan avant de lancer `/run-us`.** Éditez `US-XXX-PLAN.md` ou demandez à Claude
de le faire : `/run-us` exécute le plan tel qu'il est écrit.

**Claude a répondu à ma place aux questions de `/plan-us`.** Ça ne doit pas arriver : dites-le-lui,
il renverra la question.

**La synchro GitLab a échoué.** La story continue : la commande sera relancée au prochain changement
d'état. Vérifiez `glab auth status`, puis relancez-la à la main en mode à blanc (option décrite dans
le README du script) pour voir ce qu'elle ferait.
