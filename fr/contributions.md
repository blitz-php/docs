---
title: Guide de contribution
---

<a name="introduction"></a>
## Introduction

BlitzPHP est un projet open-source communautaire publié sous licence MIT. Toutes les contributions sont les bienvenues : corrections de bogues, nouvelles fonctionnalités, amélioration des tests, traductions ou enrichissement de la documentation.

Ce guide vous présente l'organisation des dépôts BlitzPHP, les bonnes pratiques pour ouvrir une issue ou soumettre une Pull Request, ainsi que les outils de qualité et de test utilisés par le projet.

<a name="depots-de-l-ecosysteme"></a>
## Dépôts de l'écosystème BlitzPHP

L'écosystème est hébergé sous l'organisation GitHub [`blitz-php`](https://github.com/blitz-php) et réparti en plusieurs dépôts spécialisés :

<div class="overflow-auto">

| Dépôt | Description |
|---|---|
| `blitz-php/framework` | Cœur du framework BlitzPHP |
| `blitz-php/app-skeleton` | Squelette d'application par défaut |
| `blitz-php/database` | Couche d'abstraction PDO, Query Builder, migrations et seeders |
| `blitz-php/wolke` | ORM officiel de BlitzPHP |
| `blitz-php/schild` | Authentification et autorisation |
| `blitz-php/vollmacht` | Serveur OAuth2 officiel |
| `blitz-php/coding-standard` | Normes de codage officielles basées sur PHP CS Fixer |
| Composants centraux (`core-components`) | `annotations`, `autoloader`, `cache`, `contracts`, `filesystem`, `session`, `traits`, `translator`, `utilities` |
| Composants officiels (`components`) | `http-client`, `inertia`, `parametres`, `queue`, `socialite`, `tasks` |
| Documentation (`docs`) | Documentation officielle (notamment `docs/fr/`) |

</div>

Assurez-vous d'ouvrir vos issues et Pull Requests sur le dépôt correspondant au composant concerné.

<a name="signaler-un-bogue-ou-proposer-une-evolution"></a>
## Signaler un bogue ou proposer une évolution

<a name="ouvrir-une-issue"></a>
### Ouvrir une issue

Avant de créer une nouvelle issue, recherchez dans les issues existantes si le problème n'a pas déjà été signalé ou résolu. Pour un rapport efficace, incluez :

- Un titre clair et descriptif ;
- La version exacte de **PHP** et du package BlitzPHP concerné (`composer show blitz-php/*`) ;
- Les étapes précises permettant de reproduire le problème (avec un extrait de code minimal si possible) ;
- Le comportement attendu et le comportement observé (ainsi que le message d'erreur complet).

> **Note**  
> Pour les questions d'utilisation générale ou les propositions de fonctionnalités majeures, privilégiez les **GitHub Discussions** (disponibles notamment sur `schild`, `vollmacht` et `framework`) avant d'entamer un développement conséquent.

<a name="failles-de-securite"></a>
### Failles de sécurité

Si vous découvrez une vulnérabilité de sécurité dans BlitzPHP ou l'un de ses paquets officiels, **ne créez pas d'issue publique**. Contactez directement le mainteneur principal (`devcode.dst@gmail.com`) afin que le correctif soit préparé et publié de manière responsable.

<a name="soumettre-une-pull-request"></a>
## Soumettre une Pull Request

<a name="workflow-git"></a>
### Workflow Git

1. **Forkez** le dépôt concerné sur GitHub et clonez votre fork localement :

```shell
git clone https://github.com/<votre-compte>/framework.git
cd framework
composer install
```

2. **Choisissez la bonne branche cible** :
   - Pour un correctif ou une amélioration compatible avec la version stable actuelle, créez votre branche depuis la branche stable (`main` ou `1.x` selon le dépôt).
   - Pour les évolutions destinées à la prochaine version ou à la documentation à venir, basez-vous sur la branche `dev` lorsque celle-ci est utilisée.

3. **Créez une branche dédiée** avec un nom explicite :

```shell
git checkout -b fix/router-parameter-binding
```

4. **Développez, testez et formatez** votre code en suivant les standards décrits ci-dessous.
5. **Poussez votre branche** et ouvrez une Pull Request claire en décrivant le contexte, les changements apportés et les tests associés.

> **Attention**  
> Gardez vos Pull Requests ciblées sur un seul sujet (un correctif ou une fonctionnalité) et évitez d'inclure des modifications de formatage sur des fichiers sans rapport avec votre contribution.

<a name="normes-de-codage-et-analyse-statique"></a>
## Normes de codage et analyse statique

<a name="blitz-php-coding-standard"></a>
### `blitz-php/coding-standard` et PHP CS Fixer

Tous les dépôts BlitzPHP appliquent les règles officielles définies par [`blitz-php/coding-standard`](https://github.com/blitz-php/coding-standard), basées sur **PHP CS Fixer** (`friendsofphp/php-cs-fixer`) et **Nexus CS Config** (`nexusphp/cs-config`), avec des règles inspirées de `CodeIgniter/coding-standard`.

Si vous souhaitez contribuer aux règles de style elles-mêmes, soumettez d'abord une Pull Request de preuve de concept (POC) sur `blitz-php/framework` afin de valider l'impact sur le code existant avant de proposer la règle sur `blitz-php/coding-standard`.

Dans chaque dépôt BlitzPHP, vous disposez des scripts Composer suivants pour vérifier et corriger le style de code :

```shell
# Vérifier la conformité aux normes de codage (sans modifier les fichiers)
composer cs

# Corriger automatiquement le style de code
composer cs:fix
```

Pour adopter ces mêmes normes dans vos propres projets ou modules BlitzPHP :

```shell
composer require --dev blitz-php/coding-standard
```

Créez ensuite un fichier `.php-cs-fixer.dist.php` à la racine :

```php
<?php

use BlitzPHP\CodingStandard\Blitz;
use Nexus\CsConfig\Factory;

return Factory::create(new Blitz())->forProjects();
```

Pour un package ou une bibliothèque open-source souhaitant inclure les en-têtes de licence, utilisez `forLibrary()` (comme dans `blitz-php/framework`) :

```php
<?php

use BlitzPHP\CodingStandard\Blitz;
use Nexus\CsConfig\Factory;

return Factory::create(new Blitz())->forLibrary(
    'Nom de votre bibliothèque',
    'Votre Nom',
    'email@exemple.com',
    2026,
);
```

<a name="analyse-statique-phpstan-et-rector"></a>
### Analyse statique avec PHPStan et Rector

BlitzPHP s'appuie sur **PHPStan** (niveau 4 dans `blitz-php/framework`, jusqu'au niveau 6 ou `max` dans certains composants comme `blitz-php/parametres` ou `blitz-php/coding-standard`) et sur **Rector** pour maintenir un typage fiable et un code moderne.

Exécutez l'analyse statique avant de soumettre votre Pull Request :

```shell
# Dans blitz-php/framework (exécute PHPStan + Rector en mode --dry-run)
composer analyze

# Vérifier uniquement PHPStan
composer phpstan:check
```

Sur les packages proposant un script d'intégration continue complet (comme `blitz-php/schild` ou `blitz-php/vollmacht`), vous pouvez tout valider en une seule commande :

```shell
composer ci
```

<a name="execution-des-tests"></a>
## Exécution des tests avec Kahlan

La quasi-totalité des dépôts BlitzPHP utilise [**Kahlan**](https://kahlan.github.io/docs/) (`describe`, `it`, `expect`) pour les tests unitaires et fonctionnels, complété par des helpers de test dans `BlitzPHP\Spec\*` (dossier `spec/` ou `tests/` selon le dépôt).

Pour lancer l'ensemble de la suite de tests :

```shell
composer test
```

Ou directement via le binaire Kahlan :

```shell
vendor/bin/kahlan
```

Pour générer un rapport de couverture de code (nécessite l'extension Xdebug ou PHPDBG) :

```shell
composer test:cov
```

> **Note**  
> Toute correction de bogue doit idéalement être accompagnée d'un test qui échouait avant votre correctif et passe après, et toute nouvelle fonctionnalité doit être couverte par des spécifications Kahlan.

<a name="contribuer-a-la-documentation"></a>
## Contribuer à la documentation (`docs/fr/`)

La documentation officielle française est rédigée en Markdown dans `docs/fr/` et structurée par le fichier `docs/fr/index.json`.

<a name="branches-de-la-documentation"></a>
### Branches cibles

- Pour la **version stable actuelle**, soumettez votre Pull Request vers la branche correspondante (par exemple `1.x`).
- Pour la **prochaine version** de BlitzPHP, soumettez vos modifications vers la branche `dev`.

<a name="conventions-de-redaction"></a>
### Conventions de rédaction

Lorsque vous ajoutez ou modifiez une page dans `docs/fr/`, veillez à respecter les conventions suivantes :

1. **Frontmatter YAML** en tête de fichier :

```markdown
---
title: Titre exact du chapitre
---
```

2. **Ancres HTML** immédiatement avant chaque titre (`##`, `###`, `####`), en minuscules ASCII sans accents ni apostrophes, mots séparés par `-` :

```markdown
<a name="ma-section"></a>
## Ma section
```

3. **Encadrés** avec deux espaces obligatoires à la fin de la première ligne :

```markdown
> **Note**  
> Votre remarque ici.

> **Attention**  
> Votre avertissement ici.
```

4. **Liens internes** au format `/docs/{version}/<slug>` en utilisant les slugs déclarés dans `docs/fr/index.json`.
5. **Exactitude technique** : utilisez toujours `php klinge ...` pour les commandes CLI, `app/Config/` pour la configuration, `AppController` pour les contrôleurs, `BlitzPHP\Facades\*` pour les façades et `service(...)` pour les services.
6. **Tableaux larges** : enveloppez les tableaux larges dans `<div class="overflow-auto"> ... </div>`.
