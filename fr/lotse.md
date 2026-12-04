---
title: Lotse
---

<a name="introduction"></a>
## Introduction

**Lotse** (*pilote / guide* en allemand) est l'assistant officiel de développement agentique pour BlitzPHP (`blitz-php/lotse`). Léger, bilingue (`en` / `fr`) et pur PHP sans dépendance externe lourde, il fournit à vos assistants IA tout le contexte nécessaire pour produire du code BlitzPHP exact :

- **Génération de guidelines intelligentes** : détection automatique de votre architecture (`standard`, `modular`, `ddd`) et de vos packages installés, avec injection idempotente entre marqueurs `<blitz-lotse-guidelines>`.
- **Agent Skills modulaires (EN & FR)** : 15 skills spécialisés (`SKILL.md` et références approfondies) synchronisés dans les répertoires natifs de vos agents.
- **Serveur MCP local pur PHP (`php klinge lotse:mcp`)** : serveur JSON-RPC 2.0 sur `stdio` exposant **14 outils d'introspection live** sécurisés (routes, base de données en lecture seule, migrations, commandes Klinge, configuration masquée, logs, recherche documentaire).

> **Note**  
> Le package `blitz-php/lotse` requiert **PHP `^8.2`**, l'extension `ext-json` et `blitz-php/framework` (`^1.0.14-rc`). Il s'installe en dépendance de développement (`--dev`).

<a name="installation-et-commandes-klinge"></a>
## Installation et commandes Klinge

<a name="installation"></a>
### Installation via Composer

Installez Lotse en tant que dépendance de développement dans votre application BlitzPHP :

```bash
composer require blitz-php/lotse --dev
```

Exécutez ensuite l'assistant d'installation Klinge :

```bash
php klinge lotse:install
```

La commande analyse votre pile technique, vous invite à choisir la langue (`en` ou `fr`) et les agents IA à configurer, génère les guidelines, configure le serveur MCP, synchronise les Agent Skills recommandés et enregistre vos préférences dans le manifeste `lotse.json` à la racine du projet.

<a name="commande-lotse-install"></a>
### `lotse:install`

Installe et configure les guidelines, les Agent Skills et le serveur MCP pour les agents sélectionnés.

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `--lang` | Langue des guidelines et skills générés (`en` ou `fr`). |
| `--agents` | Liste d'agents IA cibles séparés par des virgules (`antigravity,copilot,claude,cursor,codex,windsurf,junie`) ou `all`. |
| `--no-mcp` | Ne pas générer les fichiers de configuration du serveur MCP. |
| `--no-guidelines` | Ne pas générer ou mettre à jour les fichiers de guidelines. |
| `--no-skills` | Ne pas synchroniser les Agent Skills dans les dossiers des agents. |
| `--no-interaction` | Exécution non interactive utilisant les agents détectés (ou `antigravity,copilot` par défaut) et la langue configurée. |
| `--publish-config` | Publie le fichier `app/Config/lotse.php` dans votre application (sans écraser s'il existe déjà). |

</div>

```bash
# Exemple d'installation non interactive en français pour plusieurs agents avec publication de la configuration
php klinge lotse:install --lang=fr --agents=antigravity,copilot,claude,cursor --publish-config --no-interaction
```

<a name="commande-lotse-update"></a>
### `lotse:update`

Met à jour les guidelines et les Agent Skills selon les options enregistrées dans `lotse.json` et la stack actuelle du projet, tout en préservant vos instructions personnalisées hors balises :

```bash
php klinge lotse:update
```

<div class="overflow-auto">

| Option | Description |
| --- | --- |
| `--lang` | Force la langue de régénération (`en` ou `fr`). |
| `--agents` | Force la liste des agents cibles (séparés par des virgules). |

</div>

Pour maintenir automatiquement vos règles IA à jour après chaque mise à jour de dépendances, ajoutez le hook `post-update-cmd` dans votre fichier `composer.json` :

```json
{
    "scripts": {
        "post-update-cmd": [
            "@php klinge lotse:update --no-header"
        ]
    }
}
```

<a name="commande-lotse-skills"></a>
### `lotse:skills`

Liste, synchronise ou ajoute manuellement des Agent Skills vers les répertoires des agents configurés :

```bash
# Lister les 15 skills intégrés et indiquer lesquels sont recommandés pour votre stack
php klinge lotse:skills list

# Synchroniser uniquement les skills recommandés pour les agents du manifeste
php klinge lotse:skills sync

# Synchroniser l'ensemble des 15 skills intégrés en français
php klinge lotse:skills sync --all --lang=fr

# Ajouter un skill spécifique vers un agent donné
php klinge lotse:skills add blitzphp-wolke --agent=claude
```

<div class="overflow-auto">

| Argument / Option | Description |
| --- | --- |
| `action` *(argument)* | Action à exécuter : `list` (par défaut), `sync` ou `add`. |
| `name` *(argument)* | Nom du skill à copier lorsque `action` vaut `add`. |
| `--lang` | Langue des skills (`en` ou `fr`). |
| `--agent` | Agent cible spécifique (sinon les agents du manifeste `lotse.json`, ou `antigravity` par défaut). |
| `--all` | Avec `sync`, copie tous les skills intégrés au lieu des seuls skills recommandés. |

</div>

<a name="commande-lotse-mcp"></a>
### `lotse:mcp`

Démarre le serveur MCP JSON-RPC 2.0 sur les flux `STDIN` / `STDOUT` (`$suppress = true` pour empêcher toute bannière CLI d'altérer le flux JSON-RPC). Cette commande est destinée à être lancée directement par votre IDE ou client IA :

```bash
php klinge lotse:mcp --no-header
```

<a name="configuration"></a>
## Configuration (`app/Config/lotse.php`)

Publiez le fichier de configuration avec `php klinge lotse:install --publish-config` pour personnaliser le comportement de Lotse dans `app/Config/lotse.php` :

```php
<?php

declare(strict_types=1);

$env = static fn (string $key, mixed $default = null): mixed => function_exists('env') ? env($key, $default) : $default;

return [
    'enabled' => (bool) $env('LOTSE_ENABLED', true),
    'lang'    => $env('LOTSE_LANG', 'en'),
    'agents'  => [],

    'guidelines' => [
        'enabled'     => true,
        'custom_path' => '.ai/guidelines',
        'marker'      => 'blitz-lotse-guidelines',
    ],

    'skills' => [
        'enabled'     => true,
        'custom_path' => '.ai/skills',
    ],

    'mcp' => [
        'enabled'         => true,
        'server_name'     => 'blitzphp-lotse',
        'allow_tinker'    => (bool) $env('LOTSE_ALLOW_TINKER', false),
        'query_max_rows'  => 100,
        'log_max_entries' => 50,
        'tools'           => [
            'include' => [],
            'exclude' => [],
        ],
    ],

    'docs' => [
        'remote_url'     => $env('LOTSE_DOCS_API_URL', null),
        'remote_timeout' => 5,
        'extra_paths'    => [],
    ],

    'sensitive_keys' => [
        'password', 'passwd', 'pwd', 'secret', 'key', 'token',
        'dsn', 'private', 'salt', 'credential', 'auth', 'bearer', 'api_key', 'apikey',
    ],
];
```

<div class="overflow-auto">

| Clé | Variable `.env` | Défaut | Rôle |
| --- | --- | --- | --- |
| `enabled` | `LOTSE_ENABLED` | `true` | Active ou désactive Lotse. |
| `lang` | `LOTSE_LANG` | `'en'` | Langue par défaut (`'en'` ou `'fr'`), surchargée par `lotse.json`. |
| `guidelines.custom_path` | — | `'.ai/guidelines'` | Dossier de vos directives Markdown personnalisées. |
| `guidelines.marker` | — | `'blitz-lotse-guidelines'` | Nom de la balise XML entourant le bloc généré. |
| `skills.custom_path` | — | `'.ai/skills'` | Dossier de vos skills personnalisés. |
| `mcp.server_name` | — | `'blitzphp-lotse'` | Nom du serveur déclaré dans les fichiers MCP. |
| `mcp.allow_tinker` | `LOTSE_ALLOW_TINKER` | `false` | Autorise l'outil `tinker` hors production. |
| `mcp.query_max_rows` | — | `100` | Plafond de lignes retournées par `database-query`. |
| `mcp.log_max_entries` | — | `50` | Nombre maximal d'entrées retournées par défaut par `read-logs`. |
| `mcp.tools.include` | — | `[]` | Classes ou instances supplémentaires implémentant `ToolInterface`. |
| `mcp.tools.exclude` | — | `[]` | Noms d'outils ou noms de classes à exclure du serveur MCP. |
| `docs.remote_url` | `LOTSE_DOCS_API_URL` | `null` | Endpoint JSON distant optionnel pour compléter `search-docs`. |
| `docs.remote_timeout` | — | `5` | Délai maximal en secondes pour les requêtes vers l'API distante. |
| `docs.extra_paths` | — | `[]` | Dossiers locaux supplémentaires de fichiers `.md` à indexer. |
| `sensitive_keys` | — | *(14 motifs)* | Sous-chaînes déclenchant le masquage `***REDACTED***` dans `get-config`. |

</div>

<a name="agents-supportes"></a>
## Agents IA supportés (`AgentRegistry`)

Le registre `BlitzPHP\Lotse\Agents\AgentRegistry` embarque 7 pilotes d'agents capables de détecter automatiquement les outils déjà présents dans le projet et de générer les fichiers adaptés à chacun :

<div class="overflow-auto">

| Classe pilote | Identifiant | Nom affiché | Fichier de guidelines | Configuration MCP | Dossier de skills |
| --- | --- | --- | --- | --- | --- |
| `AntigravityAgent` | `antigravity` | Antigravity | `AGENTS.md` | `.mcp.json` *(clé `mcpServers`)* | `.agents/skills` |
| `CopilotAgent` | `copilot` | GitHub Copilot (VS Code) | `.github/copilot-instructions.md` | `.vscode/mcp.json` *(clé `servers`, `type: stdio`)* | `.github/skills` |
| `ClaudeCodeAgent` | `claude` | Claude Code | `CLAUDE.md` | `.mcp.json` *(clé `mcpServers`)* | `.claude/skills` |
| `CursorAgent` | `cursor` | Cursor | `.cursor/rules/blitzphp-lotse.mdc` *(frontmatter `alwaysApply: true`)* | `.cursor/mcp.json` *(clé `mcpServers`)* | `.cursor/skills` |
| `CodexAgent` | `codex` | OpenAI Codex | `AGENTS.md` | `.codex/config.toml` *(bloc TOML `[mcp_servers.blitzphp-lotse]`)* | `.agents/skills` |
| `WindsurfAgent` | `windsurf` | Windsurf | `.windsurf/rules/blitzphp-lotse.md` | *Non généré* | `.windsurf/skills` |
| `JunieAgent` | `junie` | JetBrains Junie | `.junie/guidelines.md` | *Non généré* | *Non généré* |

</div>

> **Note**  
> L'écriture des configurations MCP (`.mcp.json`, `.vscode/mcp.json`, `.cursor/mcp.json` ou `.codex/config.toml`) est idempotente : si d'autres serveurs MCP existent déjà dans votre fichier de configuration, Lotse met uniquement à jour l'entrée `blitzphp-lotse` sans supprimer vos autres serveurs.

<a name="detection-de-stack-et-guidelines"></a>
## Détection de stack et injection de guidelines

<a name="analyseur-package-roster"></a>
### Détection automatique (`PackageRoster` & `DetectedStack`)

`BlitzPHP\Lotse\Roster\PackageRoster` produit un objet immuable `DetectedStack` à partir de `composer.json`, `composer.lock`, `package.json` et de l'arborescence du projet :

- **Architecture** : `'ddd'` si `domain/` contient des sous-répertoires, `'modular'` si `modules/` contient des sous-répertoires, sinon `'standard'`.
- **Fichiers de routes** : découverte de `app/Config/routes.php`, `app/Routes/*.php` (`hasRoutesSplit`) et `{modules|domain}/*/Config/routes.php`.
- **Tests** : présence du répertoire `spec/` (`hasSpecs`) et du package `kahlan/kahlan`.
- **Packages écosystème** : versions verrouillées (`composer.lock`) ou contraintes (`composer.json`) de tous les packages `blitz-php/*`, `dimtrovich/blitzphp-*`, `dimtrovich/zygot`, `kahlan/kahlan` et `phpstan/phpstan`, ainsi que les paquets NPM (`vue`, `react`, `svelte`, etc.).

<a name="assemblage-et-marqueurs"></a>
### Assemblage (`GuidelineComposer`) et marqueurs (`MarkerInjector`)

`GuidelineComposer` assemble :

1. Un en-tête contextualisé décrivant la version PHP/BlitzPHP, l'architecture et les packages détectés ;
2. Les guidelines cœur (`lotse-core.md`, `blitzphp-core.md`, `routing-controllers.md`, `database-models.md`, `validation.md`, `views-native.md`, `klinge-cli.md`, `infrastructure-security.md`, `coding-conventions.md`, plus `testing-kahlan.md` si `spec/` ou `kahlan/kahlan` est détecté) ;
3. Les guidelines conditionnelles selon les packages détectés :
   - `blitz-php/wolke`, `blitz-php/schild`, `blitz-php/vollmacht`, `blitz-php/inertia`, `blitz-php/queue`, `blitz-php/tasks`, `blitz-php/parametres`, `blitz-php/http-client`, `blitz-php/socialite`, `dimtrovich/blitzphp-htmx`, `dimtrovich/blitzphp-vite`, `dimtrovich/blitzphp-glide` ;
4. Vos propres fichiers `.md` placés dans `.ai/guidelines/`.

`MarkerInjector` encadre ce bloc généré avec `<blitz-lotse-guidelines>` et `</blitz-lotse-guidelines>`. Tout texte ajouté avant ou après ces balises dans `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` ou `.cursor/rules/blitzphp-lotse.mdc` est systématiquement conservé lors des mises à jour.

<a name="agent-skills"></a>
## Agent Skills (`SkillManager`)

`BlitzPHP\Lotse\Guidelines\SkillManager` gère **15 skills intégrés** (disponibles en `en` et `fr`), chacun contenant un fichier `SKILL.md` et des documents de référence détaillés dans `references/*.md` :

<div class="overflow-auto">

| Skill | Inclus par défaut | Déclencheur automatique supplémentaire |
| --- | --- | --- |
| `blitzphp-core` | Oui | — |
| `blitzphp-api` | Oui | — |
| `blitzphp-infrastructure` | Oui | — |
| `blitzphp-security` | Oui | — |
| `blitzphp-utilities` | Oui | — |
| `blitzphp-testing` | Oui | — |
| `blitzphp-advanced` | Non | Architecture `modular` ou `ddd` |
| `blitzphp-database` | Non | `blitz-php/database` ou `blitz-php/wolke` |
| `blitzphp-wolke` | Non | `blitz-php/wolke` |
| `blitzphp-schild` | Non | `blitz-php/schild` ou `blitz-php/vollmacht` |
| `blitzphp-vollmacht` | Non | `blitz-php/vollmacht` |
| `blitzphp-jobs-tasks` | Non | `blitz-php/queue`, `blitz-php/tasks`, `blitz-php/parametres`, `blitz-php/http-client` ou `blitz-php/socialite` |
| `blitzphp-inertia` | Non | `blitz-php/inertia` |
| `blitzphp-htmx` | Non | `dimtrovich/blitzphp-htmx` |
| `blitzphp-vite-vue` | Non | `dimtrovich/blitzphp-vite`, `dimtrovich/blitzphp-glide`, `vue`, `react` ou `svelte` |

</div>

<a name="serveur-mcp-et-outils"></a>
## Serveur MCP et les 14 outils d'introspection

<a name="fonctionnement-du-serveur-mcp"></a>
### Protocole et fonctionnement (`Server`, `ToolRegistry`, `ToolResult`)

`BlitzPHP\Lotse\Mcp\Server` implémente le protocole **MCP (Model Context Protocol)** en JSON-RPC 2.0 ligne par ligne sur `stdio` (versions de protocole `2025-03-26` et `2024-11-05`) et gère les méthodes `initialize`, `ping`, `tools/list` et `tools/call`.

Pendant l'exécution de chaque outil, le serveur capture toute sortie inattendue via `ob_start()` afin de garantir qu'aucun texte parasite ne corrompe le canal JSON-RPC `STDOUT` (les diagnostics internes sont redirigés vers `STDERR` avec le préfixe `[lotse-mcp]`).

<a name="liste-des-14-outils-mcp"></a>
### Référence des 14 outils MCP

<div class="overflow-auto">

| Outil | Paramètres (`inputSchema`) | Description et données retournées |
| --- | --- | --- |
| `application-info` | *(aucun)* | Nom de l'application, `ENVIRONMENT`, versions PHP/BlitzPHP, architecture, modules, fichiers de routes, présence de `spec/`, packages écosystème & NPM, modèles (`Models/`) et entités (`Entities/`). |
| `list-routes` | `method`, `path`, `name`, `handler` | Liste les routes enregistrées avec méthode HTTP, URI, nom, contrôleur/handler et middlewares associés. |
| `database-connections` | *(aucun)* | Liste les groupes de connexions configurés (`driver`, `hostname`, `port`, `database`, `prefix`, `charset`, `is_default`) ainsi que la plateforme runtime **sans jamais exposer les mots de passe**. |
| `database-schema` | `connection`, `table`, `include_row_counts` | Inspecte le schéma live : tables, colonnes (type, longueur, nullabilité, défaut, clé primaire, auto-incrément, commentaire), index, clés étrangères et comptage optionnel des lignes. |
| `database-query` | `query` *(requis)*, `connection`, `limit` | Exécute une requête SQL **strictement en lecture seule** avec troncature au plafond `mcp.query_max_rows` (`100` par défaut). |
| `list-migrations` | `connection`, `namespace` | Liste les migrations découvertes (`App`, `modules/`, `domain/`, namespaces PSR-4) et leur statut (`ran` ou `pending`, `batch`) en lecture seule stricte. |
| `list-klinge-commands` | `group`, `search` | Liste toutes les commandes Klinge disponibles avec groupe, description, alias, arguments, options et classe PHP. |
| `get-config` | `key` | Lit une clé de configuration en notation par points avec masquage automatique des secrets (`***REDACTED***`), ou liste tous les groupes disponibles si `key` est omis. |
| `list-env-vars` | `file` (`'.env'` ou `'.env.example'`) | Liste uniquement les **noms** des variables et un indicateur booléen `has_value` — **les valeurs ne sont jamais exposées**. |
| `read-logs` | `lines`, `level`, `last_error_only`, `file` | Analyse les journaux Monolog dans `storage/logs/` (traces multi-lignes incluses) ; `last_error_only: true` extrait la dernière erreur (`EMERGENCY`, `ALERT`, `CRITICAL`, `ERROR`). |
| `get-absolute-url` | `path`, `route`, `params` | Génère une URL absolue depuis un chemin relatif (basé sur `app.base_url`) ou une route nommée (`route()` / `url_to()`). |
| `search-docs` | `query` *(requis)*, `lang` (`all`/`en`/`fr`), `topic`, `limit` (1..15) | Recherche pondérée dans la documentation Markdown embarquée (`en`/`fr`) et dossiers `docs.extra_paths`, complétée optionnellement par `RemoteDocsClient`. |
| `list-skills` | *(aucun)* | Retourne la langue active, les skills recommandés pour la stack, les skills intégrés et les skills présents dans le projet. |
| `tinker` | `code` *(requis)* | Évalue rapidement un extrait PHP dans le contexte local BlitzPHP pour le débogage (désactivé par défaut et strictement bloqué en production). |

</div>

<a name="garanties-de-securite"></a>
### Garanties de sécurité intégrées

Lotse applique des garde-fous stricts sur les outils sensibles :

- **SQL strictement en lecture seule (`database-query`)** :
  - Supprime commentaires et chaînes littérales avant analyse ;
  - Rejette toute requête contenant plusieurs instructions séparées par `;` ;
  - N'autorise que les instructions commençant par `SELECT`, `SHOW`, `DESCRIBE`, `DESC`, `EXPLAIN` ou `PRAGMA` ;
  - Bloque explicitement tout mot-clé d'écriture ou DDL (`INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, `CREATE`, `TRUNCATE`, `REPLACE`, `GRANT`, `REVOKE`, `LOCK`, `UNLOCK`, `ATTACH`, `DETACH`, `VACUUM`, `REINDEX`, `MERGE`, `CALL`, `EXECUTE`, `LOAD`, `COPY`, `RENAME`, `SET`, `INTO OUTFILE/DUMPFILE`) et vérifie avec `BlitzPHP\Database\Utils::isWritableSql()` ;
  - Plafonne le nombre de lignes retournées à `mcp.query_max_rows` (`100` par défaut).
- **Migrations en lecture seule (`list-migrations`)** : interroge directement la table des migrations sans instancier `History::__construct()`, évitant toute création implicite de table en base.
- **Masquage automatique des configurations (`get-config`)** : `GetConfigTool::redact()` parcourt récursivement tableaux et objets et remplace par `'***REDACTED***'` toute valeur dont la clé contient l'un des motifs de `sensitive_keys` (`password`, `secret`, `key`, `token`, `dsn`, `private`, `salt`, `credential`, `auth`, `bearer`, `api_key`, etc.).
- **Variables `.env` protégées (`list-env-vars`)** : seuls `.env` et `.env.example` peuvent être inspectés, et l'outil retourne exclusivement `{ name, has_value }`.
- **Verrouillage de `tinker`** : désactivé par défaut (`mcp.allow_tinker = false`). Pour l'activer en développement local, définissez `LOTSE_ALLOW_TINKER=true` dans `.env` ou `'allow_tinker' => true` dans `app/Config/lotse.php`. Même si cette option est activée, `TinkerTool` refuse toute exécution dès que `ENVIRONMENT` vaut `'production'` ou `'prod'`.

> **Attention**  
> N'activez jamais `LOTSE_ALLOW_TINKER=true` sur un serveur partagé ou accessible publiquement, et conservez toujours `ENVIRONMENT=production` en production.

<a name="personnalisation-et-extensibilite"></a>
## Personnalisation et extensibilité

<a name="guidelines-et-skills-projet"></a>
### Ajouter vos guidelines et skills d'équipe

- **Guidelines personnalisées** : déposez un ou plusieurs fichiers `.md` dans `.ai/guidelines/` (ou le chemin défini dans `guidelines.custom_path`). Ils sont triés par ordre alphabétique et inclus automatiquement sous la section *Directives personnalisées du projet* lors de `lotse:install` et `lotse:update`.
- **Skills personnalisés** : créez `.ai/skills/<mon-skill>/SKILL.md` (avec frontmatter YAML `name:` et `description:`). Ils sont automatiquement copiés dans les dossiers des agents lors de la synchronisation.

<a name="documentation-et-api-distante"></a>
### Indexation documentaire étendue et `LOTSE_DOCS_API_URL`

Vous pouvez enrichir l'outil `search-docs` de deux manières :

1. **Dossiers locaux supplémentaires** : ajoutez des chemins dans `'docs.extra_paths'` de `app/Config/lotse.php` pour indexer votre documentation interne Markdown.
2. **API documentaire distante (`RemoteDocsClient`)** : configurez `LOTSE_DOCS_API_URL` dans `.env` (ou `'docs.remote_url'` dans `app/Config/lotse.php`). Si la recherche locale retourne moins de résultats que la limite demandée, `DocSearchEngine` interroge automatiquement cette API HTTP en `GET` avec les paramètres `q`, `lang`, `topic` et `limit` (en attendant un JSON contenant `results` ou `data`).

<a name="outils-mcp-personnalises"></a>
### Ajouter ou exclure des outils MCP

Vous pouvez étendre le serveur MCP avec vos propres outils métier en implémentant `BlitzPHP\Lotse\Mcp\ToolInterface` et en déclarant la classe dans `app/Config/lotse.php` :

```php
// app/Config/lotse.php
'mcp' => [
    // ...
    'tools' => [
        'include' => [
            \App\Mcp\Tools\BusinessMetricsTool::class,
        ],
        'exclude' => [
            'tinker',
        ],
    ],
],
```

`ToolRegistry` accepte aussi bien les noms d'outils (ex. `'tinker'`) que les noms de classes (ex. `\BlitzPHP\Lotse\Mcp\Tools\TinkerTool::class`) dans `'exclude'`.
