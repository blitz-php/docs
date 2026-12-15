---
title: Contexte
---

<a name="introduction"></a>
## Introduction

Les fonctionnalités de « contexte » de BlitzPHP vous permettent de capturer, récupérer et partager des informations tout au long des requêtes, des tâches en file d'attente (*jobs*) et des commandes exécutées au sein de votre application. Ces informations capturées peuvent également être incluses dans les journaux (*logs*) écrits par votre application, vous offrant ainsi une meilleure compréhension de l'historique d'exécution qui a précédé l'écriture d'une entrée de journal et vous permettant de tracer les flux d'exécution dans un système distribué.

<a name="fonctionnement"></a>
### Fonctionnement

La meilleure façon de comprendre les capacités du contexte dans BlitzPHP est de le voir en action avec les fonctionnalités de journalisation intégrées. Pour commencer, vous pouvez [ajouter des informations au contexte](#capturer-le-contexte) à l'aide de la fonction globale `context()`. Dans cet exemple, nous allons utiliser un [middleware](/docs/{version}/middleware) pour ajouter l'URL de la requête et un identifiant de traçage unique au contexte lors de chaque requête entrante :

```php
<?php

namespace App\Middlewares;

use BlitzPHP\Utilities\String\Uuid;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Server\MiddlewareInterface;
use Psr\Http\Server\RequestHandlerInterface;

class AddContext implements MiddlewareInterface
{
    /**
     * Traite une requête entrante.
     */
    public function process(ServerRequestInterface $request, RequestHandlerInterface $handler): ResponseInterface
    {
        context()->add('url', (string) $request->getUri());
        context()->add('trace_id', Uuid::v4());

        return $handler->handle($request);
    }
}
```

> **Note**  
> BlitzPHP inclut également le middleware intégré `BlitzPHP\Middlewares\RequestId`, qui extrait l'en-tête `X-Request-ID` (ou en génère un automatiquement) et l'enregistre dans le contexte sous la clé `request_id`.

Lorsque l'option `'context' => ['log_global' => true]` est activée dans votre fichier `app/Config/log.php`, les informations publiques ajoutées au contexte sont automatiquement jointes sous forme de métadonnées (clé `_blitz_context`) à toutes les entrées de [journalisation](/docs/{version}/journalisation) écrites durant la requête. L'ajout du contexte en tant que métadonnées permet de distinguer les informations transmises à chaque appel de journalisation de celles partagées globalement via `context()`. Par exemple, imaginons que nous écrivions l'entrée de journal suivante :

```php
logger()->info('Utilisateur authentifié.', ['auth_id' => auth()->id()]);
```

Le journal écrit contiendra le `auth_id` transmis à l'entrée du journal, mais également `url` et `trace_id` issus du contexte global dans la clé `_blitz_context` :

```text
Utilisateur authentifié. {"auth_id":27,"_blitz_context":{"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}}
```

Les informations ajoutées au contexte sont également mises à disposition des jobs envoyés dans la [file d'attente](/docs/{version}/file-d-attente) (`blitz-php/queue`). Par exemple, imaginons que nous envoyions un job `ProcessPodcast` dans la file après avoir ajouté quelques informations au contexte :

```php
// Dans notre middleware...
context()->add('url', (string) $request->getUri());
context()->add('trace_id', Uuid::v4());

// Dans notre contrôleur...
ProcessPodcast::dispatch($podcast);
```

Lorsqu'un job est mis en file d'attente, toutes les informations actuellement stockées dans le contexte sont capturées (*déshydratées*) et partagées dans le payload du job. Les informations capturées sont ensuite restaurées (*hydratées*) dans le contexte courant lorsque le worker exécute le job. Ainsi, si la méthode `handle` de notre job écrit dans le journal :

```php
<?php

namespace App\Jobs;

use App\Entities\Podcast;
use BlitzPHP\Queue\Job;

class ProcessPodcast extends Job
{
    public function __construct(
        public readonly Podcast $podcast,
    ) {
    }

    /**
     * Exécute le job.
     */
    public function handle(): void
    {
        logger()->info('Traitement du podcast.', [
            'podcast_id' => $this->podcast->id,
        ]);

        // ...
    }
}
```

L'entrée de journal résultante contiendra les informations qui avaient été ajoutées au contexte pendant la requête ayant initialement envoyé le job :

```text
Traitement du podcast. {"podcast_id":95,"_blitz_context":{"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}}
```

Bien que nous ayons mis l'accent sur les fonctionnalités liées à la journalisation du contexte de BlitzPHP, la documentation qui suit montre également comment le contexte vous permet de partager des informations entre une requête HTTP et un job en file d'attente, et même d'ajouter des [données de contexte cachées](#contexte-cache) qui ne sont pas écrites dans les journaux.

<a name="capturer-le-contexte"></a>
## Capturer le contexte

Vous pouvez enregistrer des informations dans le contexte courant à l'aide de la méthode `add` de l'instance retournée par `context()` :

```php
context()->add('key', 'value');
```

Pour ajouter plusieurs éléments en une seule fois, vous pouvez passer un tableau associatif à la méthode `add` (ou directement à la fonction globale `context()`) :

```php
context()->add([
    'first_key' => 'value',
    'second_key' => 'value',
]);

// Raccourci équivalent avec la fonction globale :
context([
    'first_key' => 'value',
    'second_key' => 'value',
]);
```

> **Note**  
> Les clés du contexte prennent en charge la notation pointée (`user.profile.role`) pour lire, écrire et supprimer des valeurs dans des tableaux imbriqués.

La méthode `add` écrasera toute valeur existante partageant la même clé. Si vous souhaitez ajouter une information au contexte uniquement si la clé n'existe pas déjà, vous pouvez utiliser la méthode `addIf` :

```php
context()->add('key', 'first');

context()->get('key');
// "first"

context()->addIf('key', 'second');

context()->get('key');
// "first"
```

Le contexte propose également des méthodes pratiques pour incrémenter ou décrémenter une clé donnée. Ces deux méthodes acceptent au moins un argument : la clé à suivre. Un second argument peut être fourni pour indiquer la quantité à incrémenter ou décrémenter :

```php
context()->increment('records_added');
context()->increment('records_added', 5);

context()->decrement('records_added');
context()->decrement('records_added', 5);
```

<a name="contexte-conditionnel"></a>
### Contexte conditionnel

La méthode `when` peut être utilisée pour ajouter des données au contexte en fonction d'une condition donnée. La première closure fournie à la méthode `when` sera invoquée si la condition évaluée est vraie (`true`), tandis que la seconde closure sera invoquée si la condition est fausse (`false`). La méthode `unless` fonctionne de manière inverse :

```php
context()->when(
    auth()->user()->isAdmin(),
    fn ($context) => $context->add('permissions', auth()->user()->permissions),
    fn ($context) => $context->add('permissions', []),
);
```

<a name="contexte-a-portee-limitee"></a>
### Contexte à portée limitée

La méthode `scope` permet de modifier temporairement le contexte pendant l'exécution d'un callback donné et de restaurer le contexte à son état d'origine une fois l'exécution terminée (même si une exception est levée). De plus, vous pouvez passer des données supplémentaires à fusionner dans le contexte (en deuxième et troisième arguments) pendant l'exécution de la closure :

```php
context()->add('trace_id', 'abc-999');
context()->addHidden('user_id', 123);

context()->scope(
    function () {
        context()->add('action', 'adding_friend');

        $userId = context()->getHidden('user_id');

        logger()->debug("Ajout de l'utilisateur [{$userId}] à la liste d'amis.");
        // Ajout de l'utilisateur [987] à la liste d'amis.  {"_blitz_context":{"trace_id":"abc-999","user_name":"dimitri","action":"adding_friend"}}
    },
    data: ['user_name' => 'dimitri'],
    hidden: ['user_id' => 987],
);

context()->all();
// [
//     'trace_id' => 'abc-999',
// ]

context()->allHidden();
// [
//     'user_id' => 123,
// ]
```

> **Attention**  
> Si un objet présent dans le contexte est muté à l'intérieur d'une closure `scope`, cette modification sera également visible en dehors de la portée du scope.

<a name="piles"></a>
### Piles

Le contexte offre la possibilité de créer des « piles » (*stacks*), qui sont des listes de données stockées dans l'ordre dans lequel elles ont été ajoutées. Vous pouvez ajouter des informations à une pile en appelant la méthode `push` :

```php
context()->push('breadcrumbs', 'first_value');

context()->push('breadcrumbs', 'second_value', 'third_value');

context()->get('breadcrumbs');
// [
//     'first_value',
//     'second_value',
//     'third_value',
// ]
```

Les piles sont particulièrement utiles pour capturer un historique d'informations au cours d'une requête, comme les [événements](/docs/{version}/evenements) qui surviennent dans votre application. Par exemple, vous pouvez enregistrer un écouteur qui empile chaque requête exécutée avec sa durée :

```php
service('event')->on('db.query', function ($event) {
    context()->push('queries', [$event->time, $event->sql]);
});
```

Vous pouvez vérifier si une valeur est présente dans une pile à l'aide des méthodes `stackContains` et `hiddenStackContains` :

```php
if (context()->stackContains('breadcrumbs', 'first_value')) {
    // ...
}

if (context()->hiddenStackContains('secrets', 'first_value')) {
    // ...
}
```

Les méthodes `stackContains` et `hiddenStackContains` acceptent également une closure comme second argument, ce qui vous donne un contrôle total sur la comparaison des valeurs :

```php
use BlitzPHP\Utilities\String\Text;

return context()->stackContains('breadcrumbs', function ($value) {
    return Text::startsWith($value, 'query_');
});
```

<a name="recuperer-le-contexte"></a>
## Récupérer le contexte

Vous pouvez récupérer des informations depuis le contexte à l'aide de la méthode `get` (ou en passant directement la clé à la fonction globale `context()`) :

```php
$value = context()->get('key');

// Équivalent avec la fonction globale (accepte aussi une valeur par défaut) :
$value = context('key', 'default');
```

Les méthodes `only` et `except` permettent de récupérer un sous-ensemble des informations présentes dans le contexte :

```php
$data = context()->only(['first_key', 'second_key']);

$data = context()->except(['first_key']);
```

La méthode `pull` permet de récupérer une information du contexte et de la supprimer immédiatement :

```php
$value = context()->pull('key');
```

Si des données du contexte sont stockées dans une [pile](#piles), vous pouvez dépiler le dernier élément à l'aide de la méthode `pop` :

```php
context()->push('breadcrumbs', 'first_value', 'second_value');

context()->pop('breadcrumbs');
// "second_value"

context()->get('breadcrumbs');
// ['first_value']
```

Les méthodes `remember` et `rememberHidden` permettent de récupérer une information du contexte tout en enregistrant la valeur retournée par la closure fournie si l'information demandée n'existe pas encore :

```php
$permissions = context()->remember(
    'user-permissions',
    fn () => $user->permissions,
);
```

Si vous souhaitez récupérer l'ensemble des informations publiques stockées dans le contexte, vous pouvez appeler la méthode `all` :

```php
$data = context()->all();
```

<a name="verifier-l-existence-d-un-element"></a>
### Vérifier l'existence d'un élément

Vous pouvez utiliser les méthodes `has` et `missing` pour déterminer si le contexte possède une valeur enregistrée pour la clé donnée :

```php
if (context()->has('key')) {
    // ...
}

if (context()->missing('key')) {
    // ...
}
```

La méthode `has` retournera `true` quelle que soit la valeur stockée. Par exemple, une clé associée à la valeur `null` sera considérée comme présente :

```php
context()->add('key', null);

context()->has('key');
// true
```

<a name="supprimer-du-contexte"></a>
## Supprimer du contexte

La méthode `forget` permet de supprimer une clé et sa valeur du contexte courant :

```php
context()->add(['first_key' => 1, 'second_key' => 2]);

context()->forget('first_key');

context()->all();
// ['second_key' => 2]
```

Vous pouvez supprimer plusieurs clés en une seule fois en passant un tableau à la méthode `forget` :

```php
context()->forget(['first_key', 'second_key']);
```

Pour vider intégralement le contexte (données publiques et données cachées), utilisez `flush()` :

```php
context()->flush();
```

<a name="contexte-cache"></a>
## Contexte caché

Le contexte offre la possibilité de stocker des données « cachées ». Ces informations cachées ne sont jamais ajoutées aux journaux et ne sont pas accessibles via les méthodes de récupération documentées ci-dessus. Le contexte fournit un ensemble de méthodes dédiées pour manipuler les données cachées :

```php
context()->addHidden('key', 'value');

context()->getHidden('key');
// 'value'

context()->get('key');
// null
```

Les méthodes cachées reproduisent exactement le comportement des méthodes publiques documentées précédemment :

```php
context()->addHidden(/* ... */);
context()->addHiddenIf(/* ... */);
context()->pushHidden(/* ... */);
context()->getHidden(/* ... */);
context()->pullHidden(/* ... */);
context()->popHidden(/* ... */);
context()->onlyHidden(/* ... */);
context()->exceptHidden(/* ... */);
context()->rememberHidden(/* ... */);
context()->allHidden(/* ... */);
context()->hasHidden(/* ... */);
context()->missingHidden(/* ... */);
context()->hiddenStackContains(/* ... */);
context()->forgetHidden(/* ... */);
```

> **Note**  
> Par mesure de sécurité, les données cachées sont automatiquement exclues lors de la sérialisation standard PHP (`serialize()`), lors du clonage (`clone`), et sont masquées par `SensitiveParameterValue` dans les sorties de débogage (`var_dump()`). En revanche, elles sont propagées de manière sécurisée vers les jobs en file d'attente via la déshydratation explicite.

<a name="evenements"></a>
## Événements

Le contexte déclenche deux [événements](/docs/{version}/evenements) (`Context::EVENT_DEHYDRATING` et `Context::EVENT_HYDRATED`) qui vous permettent d'intervenir dans le processus de déshydratation et d'hydratation du contexte.

Pour illustrer l'utilité de ces événements, imaginons que dans un middleware de votre application vous définissiez la configuration `app.locale` à partir de l'en-tête HTTP `Accept-Language` de la requête entrante. Les événements du contexte vous permettent de capturer cette valeur pendant la requête et de la restaurer lors de l'exécution d'un job en file d'attente, garantissant ainsi que les notifications envoyées par un worker utilisent la bonne langue. Nous pouvons utiliser ces événements et le [contexte caché](#contexte-cache) pour y parvenir, comme illustré ci-dessous.

<a name="deshydratation"></a>
### Déshydratation (`dehydrating`)

Lorsqu'un job est envoyé dans la file d'attente, les données du contexte sont « déshydratées » et capturées avec le payload du job. La méthode `context()->dehydrating()` vous permet d'enregistrer une closure qui sera invoquée pendant ce processus de déshydratation. À l'intérieur de cette closure, vous pouvez modifier les données qui seront partagées avec le job en file d'attente.

Typiquement, vous pouvez enregistrer vos callbacks `dehydrating` dans la méthode `listen()` d'un écouteur d'événements de votre application (par exemple `App\Listeners\AppListener`) :

```php
<?php

namespace App\Listeners;

use BlitzPHP\Context\Context;
use BlitzPHP\Contracts\Event\EventListenerInterface;
use BlitzPHP\Contracts\Event\EventManagerInterface;

class AppListener implements EventListenerInterface
{
    /**
     * {@inheritDoc}
     */
    public function listen(EventManagerInterface $manager): void
    {
        context()->dehydrating(function (Context $context) {
            $context->addHidden('locale', config('app.locale'));
        });
    }
}
```

> **Note**  
> Vous ne devez pas utiliser `context()` à l'intérieur du callback `dehydrating`, car cela modifierait le contexte du processus courant. Veillez à n'apporter des modifications qu'à l'instance `$context` passée en argument au callback.

<a name="hydratation"></a>
### Hydratation (`hydrated`)

Lorsqu'un job en file d'attente commence son exécution dans le worker, tout le contexte partagé avec ce job est « hydraté » dans le contexte courant. La méthode `context()->hydrated()` vous permet d'enregistrer une closure qui sera invoquée lors de ce processus d'hydratation :

```php
<?php

namespace App\Listeners;

use BlitzPHP\Context\Context;
use BlitzPHP\Contracts\Event\EventListenerInterface;
use BlitzPHP\Contracts\Event\EventManagerInterface;

class AppListener implements EventListenerInterface
{
    /**
     * {@inheritDoc}
     */
    public function listen(EventManagerInterface $manager): void
    {
        context()->hydrated(function (Context $context) {
            if ($context->hasHidden('locale')) {
                config(['app.locale' => $context->getHidden('locale')]);
            }
        });
    }
}
```

> **Note**  
> Vous ne devez pas modifier un autre contexte que l'instance `$context` passée en argument au callback `hydrated` : veillez à n'interagir qu'avec le paramètre reçu par la closure.
