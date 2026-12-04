---
title: Développement avec l'IA
---

<a name="introduction"></a>
## Introduction

Les assistants de codage basés sur l'intelligence artificielle (IDE agentiques et CLI IA) accélèrent considérablement la création d'applications web et d'APIs. Cependant, sans contexte précis sur le framework utilisé, les modèles de langage ont tendance à halluciner des APIs issues de Laravel ou de CodeIgniter 4 qui n'existent pas dans BlitzPHP.

Pour résoudre ce problème, BlitzPHP propose **Lotse** (`blitz-php/lotse`), la boîte à outils officielle de développement agentique du framework. Elle fournit aux assistants IA :

1. Des **guidelines contextuelles** générées automatiquement à partir de la stack réelle de votre projet ;
2. Des **Agent Skills modulaires** couvrant l'ensemble de l'écosystème BlitzPHP en français et en anglais ;
3. Un **serveur MCP local** (*Model Context Protocol*) permettant à l'agent d'inspecter votre application en direct (routes, schéma SQL, configurations, logs, documentation).

> **Note**  
> Vous souhaitez plutôt intégrer des modèles d'intelligence artificielle (OpenAI, Anthropic, Google Gemini) *au sein* de votre application BlitzPHP pour vos utilisateurs ? Consultez le guide [AI SDK](/docs/{version}/ai-sdk).

<a name="agents-ia-supportes-par-lotse"></a>
## Agents IA nativement supportés

Via [Lotse](/docs/{version}/lotse), BlitzPHP configure automatiquement les fichiers de règles, le serveur MCP et les dossiers de skills pour **7 agents et IDE majeurs** :

<div class="overflow-auto">

| Agent / IDE | Identifiant CLI | Fichier de guidelines | Configuration MCP | Dossier des skills |
| --- | --- | --- | --- | --- |
| **Antigravity** | `antigravity` | `AGENTS.md` | `.mcp.json` | `.agents/skills` |
| **GitHub Copilot (VS Code)** | `copilot` | `.github/copilot-instructions.md` | `.vscode/mcp.json` | `.github/skills` |
| **Claude Code** | `claude` | `CLAUDE.md` | `.mcp.json` | `.claude/skills` |
| **Cursor** | `cursor` | `.cursor/rules/blitzphp-lotse.mdc` | `.cursor/mcp.json` | `.cursor/skills` |
| **OpenAI Codex** | `codex` | `AGENTS.md` | `.codex/config.toml` | `.agents/skills` |
| **Windsurf** | `windsurf` | `.windsurf/rules/blitzphp-lotse.md` | *Non généré* | `.windsurf/skills` |
| **JetBrains Junie** | `junie` | `.junie/guidelines.md` | *Non généré* | *Non généré* |

</div>

Pour installer et configurer votre projet en quelques secondes :

```bash
composer require blitz-php/lotse --dev
php klinge lotse:install
```

Vous pouvez également cibler directement vos outils et votre langue préférée :

```bash
php klinge lotse:install --lang=fr --agents=antigravity,copilot,claude,cursor
```

<a name="fonctionnement-du-contexte-ia"></a>
## Fonctionnement du contexte IA avec Lotse

<a name="guidelines-contextuelles"></a>
### Guidelines contextuelles et marqueurs `<blitz-lotse-guidelines>`

Lors de l'exécution de `php klinge lotse:install` ou `php klinge lotse:update`, Lotse analyse votre projet (`composer.json`, `composer.lock`, `package.json`, structure des dossiers) pour détecter :

- la version exacte de **PHP** et de **`blitz-php/framework`** ;
- l'architecture de votre projet (`standard` sous `app/`, `modular` sous `modules/`, ou `ddd` sous `domain/`) ;
- les packages installés (`blitz-php/wolke`, `blitz-php/schild`, `blitz-php/vollmacht`, `blitz-php/inertia`, `blitz-php/queue`, `blitz-php/tasks`, `blitz-php/parametres`, `blitz-php/http-client`, `blitz-php/socialite`, `dimtrovich/blitzphp-htmx`, `dimtrovich/blitzphp-vite`, `dimtrovich/blitzphp-glide`, `kahlan/kahlan`).

Lotse assemble ensuite les directives adaptées et les injecte entre deux balises dédiées :

```markdown
<!-- Vos propres consignes d'équipe restent intactes ici -->

<blitz-lotse-guidelines>
# BlitzPHP Lotse — Contexte et règles du projet
...
</blitz-lotse-guidelines>
```

Lors des mises à jour ultérieures (`php klinge lotse:update`), seul le bloc compris entre `<blitz-lotse-guidelines>` et `</blitz-lotse-guidelines>` est remplacé. Tout ce que vous rédigez en dehors de ces balises est intégralement préservé.

Vous pouvez aussi ajouter vos propres fichiers Markdown dans `.ai/guidelines/` : Lotse les fusionnera automatiquement dans le bloc généré.

<a name="agent-skills-modulaires"></a>
### Agent Skills modulaires

Les *Agent Skills* permettent aux assistants compatibles (Antigravity, Claude Code, GitHub Copilot, Cursor, OpenAI Codex, Windsurf) de ne charger les références approfondies qu'au moment opportun, sans saturer la fenêtre de contexte initiale.

Lotse embarque **15 skills modulaires** (disponibles en `en` et en `fr`), chacun accompagné d'un fichier `SKILL.md` et de références détaillées dans `references/*.md` couvrant le cœur du framework, les APIs REST, la base de données, **Wolke ORM**, **Schild**, **Vollmacht**, les files d'attente, la sécurité, les utilitaires, **Inertia**, **HTMX**, **Vite** et les tests **Kahlan**.

```bash
# Lister les skills disponibles et ceux recommandés pour votre projet
php klinge lotse:skills list

# Synchroniser tous les skills intégrés plutôt que les seuls skills recommandés
php klinge lotse:skills sync --all

# Ajouter un skill spécifique
php klinge lotse:skills add blitzphp-wolke
```

Pour définir des skills propres à votre organisation, créez des répertoires `.ai/skills/<nom-du-skill>/SKILL.md` : ils seront copiés automatiquement vers les dossiers d'agents lors de chaque synchronisation.

<a name="serveur-mcp-local"></a>
### Serveur MCP local (`php klinge lotse:mcp`)

Les guidelines expliquent *comment* écrire du code BlitzPHP idiomatique, mais le serveur MCP permet à l'agent IA d'observer **votre application réelle** via JSON-RPC 2.0 sur `stdio` :

```bash
php klinge lotse:mcp --no-header
```

Grâce aux **14 outils MCP** fournis par Lotse, l'assistant peut notamment :

- connaître les versions exactes, l'architecture et les modèles/entités existants (`application-info`) ;
- lister les routes HTTP, leurs noms, contrôleurs et middlewares (`list-routes`) ;
- inspecter le schéma live de la base de données (`database-schema`) et exécuter des requêtes SQL **strictement en lecture seule** (`database-query`) ;
- consulter l'état des migrations (`list-migrations`) et les commandes Klinge disponibles (`list-klinge-commands`) ;
- lire les configurations avec masquage automatique des secrets (`get-config`) et lister les noms des variables d'environnement sans exposer leurs valeurs (`list-env-vars`) ;
- diagnostiquer rapidement une erreur à partir des journaux Monolog (`read-logs`) et rechercher dans la documentation BlitzPHP (`search-docs`).

> **Note**  
> Pour la liste complète des outils MCP, leurs paramètres et leurs garde-fous de sécurité, consultez la documentation dédiée à [Lotse](/docs/{version}/lotse).

<a name="bonnes-pratiques-sur-blitzphp"></a>
## Bonnes pratiques pour travailler avec l'IA sur BlitzPHP

<a name="respecter-l-architecture-et-les-conventions"></a>
### Respecter l'architecture et les conventions du framework

Pour obtenir un code propre, maintenable et sans friction dès le premier essai, veillez à orienter vos prompts et à relire le code généré selon les principes fondamentaux de BlitzPHP :

- **Conservez l'architecture existante** : si votre projet est organisé en `app/`, en modules (`modules/<NomModule>/`) ou en domaines (`domain/<Contexte>/`), demandez explicitement à l'agent de suivre l'organisation des fichiers voisins avant de créer de nouvelles classes.
- **Des contrôleurs légers** : étendez `AppController` (ou `ApplicationController` pour le Web, `RestController` / `ResourceController` pour les APIs REST, `ResourcePresenter` pour les ressources HTML). Placez la validation dans des classes `DataValidation` (`app/Validations/`), la logique métier dans `app/Services/`, et le formatage JSON dans `BlitzPHP\Utilities\Resources\Resource`.
- **Distinguez `Model` et `Entity` (Wolke ORM)** : dans BlitzPHP, les classes de `app/Models/` (`BlitzPHP\Database\Model`, instanciées via `model()`) reposent sur le Query Builder, tandis que les classes de `app/Entities/` (`BlitzPHP\Wolke\Entity`) utilisent l'ORM ActiveRecord [Wolke](/docs/{version}/wolke). Ne laissez pas l'IA mélanger les deux APIs dans un même appel.
- **Authentification Schild et OAuth2 Vollmacht** : avec [Schild](/docs/{version}/schild), l'e-mail et le mot de passe haché résident dans `auth_identities` (et non dans `users`), et les règles de validation de `app/Config/auth.php` doivent être des tableaux PHP. Avec Vollmacht, le trait est `BlitzPHP\Vollmacht\HasApiTokens` et le middleware `'auth:vollmacht'`.
- **Tableaux de configuration et lectures sécurisées** : les fichiers `app/Config/*.php` retournent des tableaux PHP. Utilisez toujours `config('fichier.cle', $defaut)` avec un second argument pour les clés optionnelles, car `config('cle.absente')` à un seul argument lève une `ConfigException`.
- **Localisation et vues natives** : le changement de langue s'effectue via `service('translator')->setLocale($locale)` (il n'existe pas de méthode `setLocale()` sur `BlitzPHP\Http\Request`). Les vues natives dans `app/Views/` utilisent `$this->extend()`, `$this->start()`, `$this->end()` et `esc()`, jamais la syntaxe Blade `@extends` / `@foreach`.
- **CLI `php klinge`** : utilisez les générateurs officiels (`php klinge make:controller`, `php klinge make:model`, `php klinge make:migration`, `php klinge make:validation`, etc.) et écrivez vos propres commandes dans `app/Commands/`.

<a name="workflow-de-verification-et-tests"></a>
### Vérifier systématiquement par les tests et l'analyse statique

Un workflow fiable avec un assistant IA repose sur une boucle de vérification courte et automatisée :

1. **Inspection préalable** : demandez à l'agent d'appeler `application-info`, `list-routes` et `database-schema` avant toute modification afin qu'il s'aligne sur l'existant.
2. **Spécifications Kahlan** : exigez l'écriture ou la mise à jour de tests dans `spec/` avec [Kahlan](/docs/{version}/tests).

```php
<?php

declare(strict_types=1);

use App\Services\InvoiceService;

describe('InvoiceService', function () {
    it('calcule correctement le total TTC', function () {
        $service = new InvoiceService();

        expect($service->computeTotal(100.0, 0.20))->toBe(120.0);
    });
});
```

> **Attention**  
> Dans Kahlan, les closures passées à `describe()`, `beforeEach()`, `afterEach()` et `it()` ne doivent **jamais** être déclarées avec `static function`, car Kahlan lie dynamiquement `$this` au contexte d'exécution du test.

3. **Validation automatisée** : exécutez systématiquement la suite de tests et les outils qualité du projet après chaque tâche confiée à l'IA :

```bash
vendor/bin/kahlan
# Ou selon les scripts configurés dans composer.json :
composer test
composer analyze
composer cs
```

<a name="maintenir-les-regles-a-jour"></a>
### Maintenir vos règles IA à jour

À chaque mise à niveau de `blitz-php/framework`, d'un package officiel ou de `blitz-php/lotse`, régénérez vos guidelines et vos skills pour que les agents disposent toujours des APIs exactes :

```bash
php klinge lotse:update
```

Vous pouvez automatiser cette étape à chaque `composer update` en ajoutant le script suivant dans votre fichier `composer.json` :

```json
{
    "scripts": {
        "post-update-cmd": [
            "@php klinge lotse:update --no-header"
        ]
    }
}
```

<a name="aller-plus-loin"></a>
## Aller plus loin

- [Lotse](/docs/{version}/lotse) — Référence complète : commandes Klinge, configuration `app/Config/lotse.php`, agents, skills, les 14 outils MCP et personnalisation.
- [AI SDK](/docs/{version}/ai-sdk) — Guide pratique pour appeler OpenAI, Anthropic ou Google Gemini depuis votre application BlitzPHP (client HTTP, streaming SSE, JSON structuré, tool calling, files d'attente et rate limiting).
