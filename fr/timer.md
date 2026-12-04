---
title: Timer
---

<a name="introduction"></a>
## Introduction

La classe `BlitzPHP\Debug\Timer` fournit un moyen simple et précis de mesurer le temps d'exécution de différentes parties de votre application (requêtes, traitements lourds, appels externes, rendu de vues, etc.).

En plus de son utilisation directe pour le benchmarking manuel, `Timer` est utilisé en interne par le framework pour suivre les étapes du cycle de vie d'une requête et alimenter la chronologie de la barre d'outils de débogage (Debug Toolbar).

<a name="recuperer-une-instance"></a>
## Récupérer une instance

Vous pouvez accéder à l'instance partagée du service `timer` de plusieurs façons :

```php
// Via la fonction globale service()
$timer = service('timer');

// Via la classe Services
$timer = \BlitzPHP\Container\Services::timer();

// Via la fonction d'assistance globale timer()
$timer = timer();
```

Si vous avez besoin d'une instance isolée qui n'interfère pas avec les minuteurs globaux de l'application, vous pouvez instancier la classe directement ou demander une instance non partagée :

```php
use BlitzPHP\Debug\Timer;

$timer = new Timer();
// ou
$timer = single_service('timer');
```

<a name="utilisation-de-base"></a>
## Utilisation de base

<a name="demarrer-et-arreter-un-minuteur"></a>
### Démarrer et arrêter un minuteur

Pour mesurer la durée d'une opération, démarrez un minuteur avec `start()`, exécutez votre code, puis arrêtez-le avec `stop()`. Les méthodes `start()` et `stop()` retournent `$this`, ce qui permet de chaîner les appels.

```php
$timer = service('timer');

$timer->start('traitement_donnees');

// Code à mesurer...
sleep(1);

$timer->stop('traitement_donnees');

$duree = $timer->getElapsedTime('traitement_donnees'); // ex: 1.0004 (en secondes)
```

> **Note**  
> Les noms des minuteurs sont insensibles à la casse : `'Traitement'` et `'traitement'` désignent exactement le même minuteur.

Vous pouvez également fournir manuellement un horodatage de départ (au format `microtime(true)`) en second paramètre de `start()`. Ceci est utile si vous souhaitez mesurer une durée à partir d'un moment antérieur déjà capturé :

```php
$debut = microtime(true);

// Opérations préalables...

$timer->start('mon_operation', $debut);
```

> **Attention**  
> L'appel à `stop()` sur un minuteur qui n'a pas été démarré lève une exception `RuntimeException` (`Cannot stop timer: invalid name given.`).

<a name="mesurer-une-fonction-de-rappel"></a>
### Mesurer une fonction de rappel

La méthode `record()` permet de démarrer un minuteur, d'exécuter une fonction `callable`, d'arrêter automatiquement le minuteur et de retourner la valeur produite par la fonction :

```php
$utilisateurs = $timer->record('chargement_utilisateurs', function () {
    return $userRepository->findAllActive();
});
```

<a name="fonction-globale-timer"></a>
### La fonction globale `timer()`

BlitzPHP met à disposition la fonction d'assistance globale `timer()` (définie dans les [helpers globaux](/docs/{version}/fonctions)) qui offre trois comportements selon les arguments passés :

1. **Sans argument** : retourne l'instance partagée de `BlitzPHP\Debug\Timer`.
2. **Avec un nom et un callable** : exécute `$timer->record($name, $callable)` et retourne la valeur renvoyée par le callable.
3. **Avec un nom uniquement** : bascule automatiquement — démarre le minuteur s'il n'existe pas encore, ou l'arrête s'il existe déjà.

```php
// 1. Récupérer l'instance
$timer = timer();

// 2. Mesurer un callable
$resultat = timer('calcul_complexe', fn () => $service->compute());

// 3. Démarrer puis arrêter automatiquement par bascule
timer('export_csv');
// ... génération du fichier CSV ...
timer('export_csv'); // Arrête le minuteur 'export_csv'

echo timer()->getElapsedTime('export_csv');
```

> **Note**  
> Si vous utilisez `timer('nom')` en mode bascule pour démarrer un minuteur puis l'arrêter, un troisième appel avec le même nom tentera à nouveau de l'arrêter (car `has('nom')` reste `true`) et écrasera son heure de fin. Pour redémarrer un minuteur existant, utilisez explicitement `timer()->start('nom')`.

<a name="consulter-les-resultats"></a>
## Consulter les résultats

<a name="verifier-l-existence-d-un-minuteur"></a>
### Vérifier l'existence d'un minuteur

Utilisez `has()` pour savoir si un minuteur a déjà été enregistré :

```php
if ($timer->has('traitement_donnees')) {
    // Le minuteur existe
}
```

<a name="obtenir-le-temps-ecoule"></a>
### Obtenir le temps écoulé

La méthode `getElapsedTime()` retourne la durée en secondes sous forme de `float`, arrondie au nombre de décimales souhaité (4 par défaut), ou `null` si le minuteur n'existe pas :

```php
// Avec la précision par défaut (4 décimales)
$duree = $timer->getElapsedTime('traitement_donnees'); // ex: 0.0421

// Avec une précision de 6 décimales
$dureePrecise = $timer->getElapsedTime('traitement_donnees', 6); // ex: 0.042138
```

Si le minuteur a été démarré mais n'a pas encore été arrêté via `stop()`, `getElapsedTime()` calcule la durée jusqu'à l'instant présent (`microtime(true)`) sans arrêter le minuteur pour autant.

<a name="recuperer-tous-les-minuteurs"></a>
### Récupérer tous les minuteurs

La méthode `getTimers()` retourne un tableau associatif de tous les minuteurs enregistrés, indexés par leur nom en minuscules, avec la durée pré-calculée :

```php
$timers = $timer->getTimers(4);

/*
[
    'total_execution' => [
        'start'    => 1700000000.1234,
        'end'      => null,
        'duration' => 0.0542,
    ],
    'traitement_donnees' => [
        'start'    => 1700000000.1300,
        'end'      => 1700000000.1721,
        'duration' => 0.0421,
    ],
]
*/
```

<a name="integration-avec-le-framework-et-la-debug-toolbar"></a>
## Intégration avec le framework et la Debug Toolbar

<a name="minuteurs-internes-du-framework"></a>
### Minuteurs internes du framework

Lors du traitement d'une requête HTTP par `BlitzPHP\Router\Dispatcher`, plusieurs minuteurs sont automatiquement créés sur le service partagé `timer` :

<div class="overflow-auto">

Minuteur | Rôle
-------- | ----
`total_execution` | Temps d'exécution global depuis le démarrage du `Dispatcher`.
`bootstrap` | Phase d'initialisation de la requête, de la réponse et des événements `pre_system`.
`routing` | Résolution de la route correspondante et extraction des middlewares.
`controller` | Exécution complète du contrôleur (instanciation + méthode appelée).
`controller_constructor` | Instanciation et initialisation du contrôleur.

</div>

<a name="affichage-dans-la-debug-toolbar"></a>
### Affichage dans la Debug Toolbar

Le collecteur `BlitzPHP\Debug\Toolbar\Collectors\TimersCollector` récupère automatiquement les minuteurs enregistrés dans le service partagé `timer` via `service('timer')->getTimers(6)` et les affiche dans l'onglet **Timeline** de la barre d'outils de débogage.

- Chaque nom de minuteur est formaté automatiquement en remplaçant les tirets bas `_` par des espaces et en mettant la première lettre de chaque mot en majuscule (par exemple, `traitement_donnees` devient `Traitement Donnees`).
- Le composant affiché dans la timeline est `Timer`.
- Le minuteur `total_execution` est ignoré par `TimersCollector` car il sert à mesurer la durée totale de la requête.

> **Attention**  
> Pour apparaître dans la chronologie de la Debug Toolbar, un minuteur doit impérativement avoir été arrêté avec `stop()` (ou mesuré avec `record()`). Les minuteurs dont la clé `end` vaut `null` sont ignorés par `TimersCollector`.

<a name="reference-des-methodes"></a>
## Référence des méthodes

<div class="overflow-auto">

Méthode | Signature | Description
------- | --------- | -----------
`start` | `start(string $name, ?float $time = null): self` | Démarre un minuteur (ou utilise l'horodatage `$time` fourni).
`stop` | `stop(string $name): self` | Arrête un minuteur actif. Lève `RuntimeException` s'il n'existe pas.
`getElapsedTime` | `getElapsedTime(string $name, int $decimals = 4): ?float` | Retourne la durée écoulée en secondes, ou `null` si le minuteur n'existe pas.
`getTimers` | `getTimers(int $decimals = 4): array` | Retourne tous les minuteurs avec `start`, `end` et `duration`.
`has` | `has(string $name): bool` | Indique si un minuteur portant ce nom existe.
`record` | `record(string $name, callable $callable): mixed` | Mesure l'exécution d'un callable et retourne sa valeur de retour.

</div>
