---
title: Pipeline
---

<a name="introduction"></a>
## Introduction

Le composant **Pipeline** de BlitzPHP offre un moyen simple et élégant de faire transiter une donnée ou un objet (appelé *passable*) à travers une série d'étapes (*pipes*) : closures, classes invocables, classes avec méthode `handle()` ou callables. Chaque étape peut inspecter, modifier ou court-circuiter la donnée avant de passer la main à l'étape suivante via `$next($passable)`.

---

<a name="demarrage-rapide"></a>
## Démarrage rapide

Utilisez la fonction globale [`pipeline()`](/docs/{version}/fonctions#fn-pipeline) pour créer une nouvelle instance et enchaîner vos étapes :

```php
use Closure;

$resultat = pipeline($utilisateur)
    ->through([
        function ($user, Closure $next) {
            $user->name = trim($user->name);

            return $next($user);
        },
        function ($user, Closure $next) {
            $user->active = true;

            return $next($user);
        },
    ])
    ->then(fn ($user) => $user);
```

Si vous souhaitez simplement récupérer la valeur finale telle qu'elle ressort de la dernière étape, utilisez `thenReturn()` au lieu de `then()` :

```php
$utilisateur = pipeline($utilisateur)
    ->through([
        NormaliserNom::class,
        ActiverAbonnement::class,
        EnvoyerEmailBienvenue::class,
    ])
    ->thenReturn();
```

Vous pouvez également écrire `pipeline()->send($utilisateur)->through([...])->thenReturn()`.

---

<a name="ecrire-des-etapes"></a>
## Écrire des étapes

### Classes avec `handle()` ou `__invoke()`

Lorsqu'un nom de classe est passé à `through()` ou `pipe()`, BlitzPHP l'instancie automatiquement via le [conteneur d'injection de dépendances](/docs/{version}/conteneur). Vos étapes peuvent donc déclarer leurs dépendances dans leur constructeur :

```php
<?php

namespace App\Pipes;

use Closure;

class ActiverAbonnement
{
    public function __construct(
        private readonly BillingService $billing,
    ) {
    }

    public function handle(object $user, Closure $next): mixed
    {
        $this->billing->activate($user);

        return $next($user);
    }
}
```

> **Astuce**  
> Si la méthode `handle()` n'existe pas mais que la classe définit `__invoke()`, BlitzPHP l'invoquera automatiquement.

### Changer le nom de la méthode appelée (`via`)

Par défaut, BlitzPHP appelle la méthode `handle()` sur chaque classe ou objet d'étape. Vous pouvez modifier ce nom via `via()` :

```php
$rapport = pipeline($donnees)
    ->via('process')
    ->through([
        FiltrerLignes::class,
        CalculerTotaux::class,
    ])
    ->thenReturn();
```

### Passer des paramètres à une étape

Vous pouvez transmettre des paramètres scalaires supplémentaires à une étape en les séparant par `:` puis `,` après le nom de classe :

```php
$texte = pipeline($contenu)
    ->through([
        NettoyerHtml::class,
        LimiterLongueur::class . ':160,...',
    ])
    ->thenReturn();
```

La méthode `handle()` reçoit alors ces paramètres à la suite de `$next` :

```php
public function handle(string $passable, Closure $next, int $max, string $suffix = ''): mixed
{
    $passable = mb_substr($passable, 0, $max) . $suffix;

    return $next($passable);
}
```

---

<a name="etapes-dynamiques-et-conditions"></a>
## Ajout dynamique et conditions

Utilisez `pipe()` pour ajouter une ou plusieurs étapes à un pipeline déjà configuré, et `when()` / `unless()` (via le trait `Conditionable`) pour ajouter des étapes de manière conditionnelle :

```php
$commande = pipeline($commande)
    ->through([
        ValiderPanier::class,
    ])
    ->when($appliquerRemise, fn ($p) => $p->pipe(AppliquerCodePromo::class))
    ->unless($clientExempte, fn ($p) => $p->pipe(CalculerTaxes::class))
    ->thenReturn();
```

---

<a name="court-circuit-et-finally"></a>
## Court-circuit et `finally()`

Une étape peut interrompre la chaîne en retournant directement une valeur sans appeler `$next($passable)` :

```php
function ($commande, Closure $next) {
    if ($commande->estAnnulee()) {
        return $commande; // Les étapes suivantes ne seront pas exécutées
    }

    return $next($commande);
}
```

Pour exécuter une logique de nettoyage quoi qu'il arrive (que le pipeline réussisse, soit court-circuité ou lève une exception), utilisez `finally()` :

```php
$resultat = pipeline($tache)
    ->through([
        EtapeCritique::class,
    ])
    ->finally(function ($tache): void {
        logger()->info('Fin du traitement de la tâche', ['id' => $tache->id]);
    })
    ->thenReturn();
```

---

<a name="transactions-base-de-donnees"></a>
## Transactions base de données (`withinTransaction`)

La méthode `withinTransaction()` enveloppe l'exécution complète du pipeline dans une transaction SQL. Si une étape lève une exception, toutes les requêtes effectuées dans les étapes précédentes sont automatiquement annulées (`rollback`) :

```php
$commande = pipeline($commande)
    ->withinTransaction()
    ->through([
        CreerCommande::class,
        DebiterCompte::class,
        DecrementerStock::class,
    ])
    ->thenReturn();
```

Vous pouvez également spécifier une connexion particulière ou le nombre de tentatives en cas de *deadlock* :

```php
->withinTransaction(connection: 'secondary', attempts: 3)
```
