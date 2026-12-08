# Claude Code Plugin Marketplace

3 plugins Claude Code pour la planification agile, l'interrogation de données ERP/CRM et le développement ThingWorx.

## Installation

```bash
/plugin marketplace add Clint65/cyril-mp
```

## Plugins

### agile-planning

Planification agile avec structure Epic/Feature/User Story, optimisée pour le développement solo assisté par Claude.

```bash
/plugin install agile-planning@cyril-mp
```

| Skill | Commande | Description |
|-------|----------|-------------|
| create-plans-agile | `/create-plans-agile [projet]` | Le hub : brief, roadmap, épopées, features, stories, avancement, pause, options du projet |
| plan-us | `/plan-us <story-path>` | Créer le plan d'exécution (US-PLAN.md) d'une story, après vos réponses à ses questions |
| run-us | `/run-us <plan-path>` | Coder la story (test d'abord), la vérifier, la relire, écrire son bilan |
| test-us | `/test-us <story-path>` | Compléter les tests d'une story terminée |
| commit-us | `/commit-us <story-path>` | Commiter une story au format Conventional Commits |
| qa-report | `/qa-report [scope]` | Rapport QA : tests lancés, AC prouvés ou non |

Options par projet, dans `.planning/config.yml` : un document de décisions d'architecture, et la synchronisation des tickets GitLab.

**Guide d'utilisation : [`agile/README.md`](agile/README.md)** (le cycle d'une story, les options, les bonnes pratiques).

### databox-query

Interrogation NL->SQL de la base PostgreSQL Databox (ERP/CRM) en langage naturel francais.

```bash
/plugin install databox-query@cyril-mp
```

| Composant | Commande | Description |
|-----------|----------|-------------|
| Skill NL->SQL | *(auto-invoque)* | Traduit les questions business en SQL et retourne les resultats |
| Commande schema | `/databox-query:databox-schema [domaine]` | Affiche le schema Databox (tables, relations, conventions) |
| MCP PostgreSQL | *(integre)* | Serveur MCP PostgreSQL configure via `$DATABOX_DATABASE_URL` |

**Prerequis** : definir la variable d'environnement `DATABOX_DATABASE_URL` :

```bash
export DATABOX_DATABASE_URL="postgresql://user:password@host:5432/database"
```

### twx-databox

Developpement ThingWorx assiste pour le projet DataBox. Genere des services (ThingShapes XML), dashboards (GridStack) et tiles a partir des patterns existants.

```bash
/plugin install twx-databox@cyril-mp
```

## License

MIT
