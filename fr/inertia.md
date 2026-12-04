---
title: Inertia
---

<a name="introduction"></a>
## Introduction

`blitz-php/inertia` est l'adaptateur officiel côté serveur de <a href="https://inertiajs.com" target="_blank">Inertia.js</a> pour BlitzPHP. Il vous permet de créer des applications monopages (SPA) modernes avec Vue, React ou Svelte tout en conservant le routage, les contrôleurs, la validation et l'authentification côté serveur de BlitzPHP, sans avoir à bâtir une API REST séparée.

<a name="installation"></a>
## Installation

<a name="installation-cote-serveur"></a>
### 1. Installation du package PHP

Installez l'adaptateur Inertia dans votre application BlitzPHP via Composer :

```bash
composer require blitz-php/inertia
```

> **Note**  
> Le package `blitz-php/inertia` requiert PHP `>= 8.0` et installe `blitz-php/http-client` (utilisé notamment pour la communication avec le serveur SSR).

<a name="initialisation-avec-klinge"></a>
### 2. Initialisation avec Klinge

Exécutez la commande `inertia:init` pour publier le fichier de configuration `app/Config/inertia.php` et générer votre middleware applicatif `app/Middlewares/Inertia.php` :

```bash
php klinge inertia:init
```

Si le middleware `App\Middlewares\Inertia` existe déjà et que vous souhaitez le régénérer, ajoutez l'option `--force` :

```bash
php klinge inertia:init --force
```

<a name="enregistrer-le-middleware"></a>
### 3. Enregistrer le middleware

Ouvrez `app/Config/middlewares.php` et ajoutez `\App\Middlewares\Inertia::class` dans le groupe `'web'` (ou dans `'globals'`) :

```php
<?php

return [
    // ...
    'groups' => [
        'api' => [],
        'web' => [
            \App\Middlewares\VerifyCsrfToken::class,
            \BlitzPHP\Middlewares\FileViewer::class,
            \BlitzPHP\Middlewares\PerformanceMetrics::class,
            \BlitzPHP\Middlewares\PageCache::class,
            \App\Middlewares\Inertia::class,
        ],
    ],
    // ...
];
```

<a name="template-racine-et-directives"></a>
## Template racine et directives

Lors de la première visite d'une page (requête sans en-tête `X-Inertia`), BlitzPHP rend une vue PHP racine (par défaut `'app'`, soit `app/Views/app.php`). Les navigations suivantes sont interceptées côté client par Inertia, qui reçoit uniquement la charge utile JSON.

La classe `BlitzPHP\Inertia\Directive` fournit deux méthodes statiques à placer dans `app/Views/app.php` :

- `Directive::inertiaHead($page)` : affiche les balises d'en-tête générées par le rendu côté serveur (SSR) lorsque celui-ci est actif ;
- `Directive::inertia($page, string $id = 'app')` : génère la balise `<div id="app" data-page="..."></div>` contenant les données initiales de la page (ou le HTML pré-rendu en mode SSR).

Voici un exemple de fichier `app/Views/app.php` utilisant [Vite](/docs/{version}/vite) :

```php
<?php use BlitzPHP\Inertia\Directive; ?>
<!DOCTYPE html>
<html lang="<?= config('app.locale', 'fr') ?>">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <?= Directive::inertiaHead($page) ?>
    <?= vite(['resources/css/app.css', 'resources/js/app.js']) ?>
</head>
<body>
    <?= Directive::inertia($page) ?>
</body>
</html>
```

> **Note**  
> Vous pouvez également passer un identifiant personnalisé en second argument de `Directive::inertia($page, 'root')` pour obtenir `<div id="root" data-page="..."></div>`, ou appeler `inertia()->app($page)` et `inertia()->head($page)`.

<a name="configuration-cote-client"></a>
### Configuration côté client (Vue 3 / React)

Installez l'adaptateur client officiel correspondant à votre framework JavaScript (par exemple `@inertiajs/vue3` ou `@inertiajs/react`) ainsi que [Vite](/docs/{version}/vite), puis initialisez votre application dans `resources/js/app.js` :

```js
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';

createInertiaApp({
    resolve: (name) => {
        const pages = import.meta.glob('./Pages/**/*.vue', { eager: true });
        return pages[`./Pages/${name}.vue`];
    },
    setup({ el, App, props, plugin }) {
        createApp({ render: () => h(App, props) })
            .use(plugin)
            .mount(el);
    },
});
```

<a name="creer-des-reponses-inertia"></a>
## Créer des réponses Inertia

Dans vos contrôleurs ou vos routes, utilisez le helper global `inertia()` ou la façade statique `BlitzPHP\Inertia\Inertia::render()` :

```php
<?php

namespace App\Controllers;

use App\Entities\Article;
use BlitzPHP\Inertia\Inertia;
use BlitzPHP\Inertia\Response;

class ArticleController extends AppController
{
    public function show(int $id): Response
    {
        $article = Article::findOrFail($id);

        return inertia('Articles/Show', [
            'article' => [
                'id'      => $article->id,
                'title'   => $article->title,
                'content' => $article->content,
            ],
        ]);

        // Équivalent via la classe statique :
        // return Inertia::render('Articles/Show', ['article' => ...]);
    }
}
```

Le premier argument (`'Articles/Show'`) correspond au nom du composant frontend (par exemple `resources/js/Pages/Articles/Show.vue`). Le second argument accepte un tableau associatif ou un objet implémentant `BlitzPHP\Contracts\Support\Arrayable`.

<a name="methodes-de-reponse"></a>
### Méthodes fluides sur `Response`

L'objet `BlitzPHP\Inertia\Response` propose plusieurs méthodes fluides :

```php
return inertia('Dashboard')
    // Ajouter des props supplémentaires à la page
    ->with('stats', ['users' => 120, 'orders' => 45])
    ->with('notificationsCount', 3)
    // Transmettre des variables uniquement à la vue PHP racine (app.php)
    ->withViewData('metaDescription', 'Tableau de bord administrateur')
    // Utiliser temporairement une autre vue racine PHP que 'app'
    ->rootView('admin');
```

<a name="evaluation-paresseuse-et-rechargements-partiels"></a>
### Évaluation paresseuse et rechargements partiels

Les propriétés passées à `inertia()` peuvent être :

- Des **closures** (`Closure`), évaluées uniquement lorsque la propriété est effectivement incluse dans la réponse ;
- Des **promesses** (`GuzzleHttp\Promise\PromiseInterface`), résolues automatiquement via `->wait()` ;
- Des objets **`Arrayable`** ou des tableaux imbriqués (la notation par points dans les clés comme `'user.name'` est également dépliée automatiquement).

Lorsque le client Inertia demande un rechargement partiel via les en-têtes `X-Inertia-Partial-Component` et `X-Inertia-Partial-Data`, seules les clés demandées sont conservées et résolues, ce qui évite les requêtes inutiles côté serveur.

<a name="le-middleware-inertia"></a>
## Le middleware Inertia

La classe générée `App\Middlewares\Inertia` étend `BlitzPHP\Inertia\Middleware` et centralise le comportement global d'Inertia dans votre application :

```php
<?php

namespace App\Middlewares;

use BlitzPHP\Inertia\Middleware;
use Psr\Http\Message\ServerRequestInterface;

class Inertia extends Middleware
{
    /**
     * Le template racine qui est chargé lors de la première visite de la page.
     */
    protected string $rootView = 'app';

    /**
     * Détermine la version actuelle des assets.
     */
    public function version(ServerRequestInterface $request): ?string
    {
        return parent::version($request);
    }

    /**
     * Définit les données partagées par défaut.
     */
    public function share(ServerRequestInterface $request): array
    {
        return array_merge(parent::share($request), [
            'appName' => config('app.name'),
            'auth'    => [
                'user' => fn () => auth()->user(),
            ],
            'flash' => [
                'success' => fn () => session()->getFlashdata('success'),
                'error'   => fn () => session()->getFlashdata('error'),
            ],
        ]);
    }
}
```

<a name="versioning-des-assets"></a>
### Versioning des assets

La méthode `Middleware::version()` calcule automatiquement un identifiant de version des assets dans l'ordre suivant :

1. Si `config('app.asset_url')` est défini, elle retourne `md5(config('app.asset_url'))` ;
2. Sinon, si `public/mix-manifest.json` existe, elle retourne `md5_file(...)` ;
3. Sinon, si `public/build/manifest.json` (généré par [Vite](/docs/{version}/vite)) existe, elle retourne `md5_file(...)` ;
4. Sinon, elle retourne `null`.

Si une requête Inertia `GET` arrive avec un en-tête `X-Inertia-Version` différent de la version courante, le middleware appelle `onVersionChange()` et déclenche une visite complète côté client (`409 Conflict` avec l'en-tête `X-Inertia-Location`) pour recharger automatiquement les nouveaux assets.

<a name="detecteurs-de-requete"></a>
### Détecteurs de requête

Lorsqu'il traite une `ServerRequest`, le middleware enregistre trois détecteurs pratiques sur l'objet requête :

- `$request->is('inertia')` : `true` si l'en-tête `X-Inertia` est présent ;
- `$request->is('inertia-partial-component')` : `true` si l'en-tête `X-Inertia-Partial-Component` est présent ;
- `$request->is('inertia-partial-data')` : `true` si l'en-tête `X-Inertia-Partial-Data` est présent.

<a name="partage-de-donnees"></a>
## Partage de données (`share`)

En plus de `Middleware::share()`, vous pouvez partager des données globalement à tout moment (par exemple dans un contrôleur parent ou un écouteur d'événement) via `Inertia::share()` ou `inertia()->share()` :

```php
use BlitzPHP\Inertia\Inertia;

// Clé / valeur (supporte la notation par points)
Inertia::share('app.name', config('app.name'));
Inertia::share('auth.user', fn () => auth()->user());

// Tableau associatif
Inertia::share([
    'locale' => service('request')->getLocale(),
]);

// Lire les données partagées
$shared = Inertia::getShared();
$user   = Inertia::getShared('auth.user');
```

<a name="validation-et-erreurs"></a>
## Validation et erreurs

Par défaut, `BlitzPHP\Inertia\Middleware::share()` injecte automatiquement la prop `errors` via `resolveValidationErrors($request)`.

Lorsque vous utilisez la [validation BlitzPHP](/docs/{version}/validation) dans un contrôleur :

```php
public function store()
{
    $validated = $this->request->validate([
        'title' => 'required|max:255',
        'body'  => 'required',
    ]);

    Article::create($validated);

    return redirect('/articles')->with('success', 'Article créé avec succès.');
}
```

En cas d'échec de validation, BlitzPHP redirige vers l'URL précédente et place les erreurs dans la session (`errors`). Lors de la requête suivante, le middleware Inertia formate ces erreurs (y compris les sacs d'erreurs nommés transmis via l'en-tête `X-Inertia-Error-Bag`) et les expose directement dans `props.errors` côté frontend.

<a name="redirections"></a>
## Redirections

<a name="redirections-internes"></a>
### Redirections internes (`303 See Other`)

Lorsqu'une action soumise en `PUT`, `PATCH` ou `DELETE` renvoie une redirection HTTP `302 Found`, le middleware Inertia la convertit automatiquement en `303 See Other` afin que le navigateur effectue la redirection suivante en `GET` plutôt que de rejouer le `PUT`/`PATCH`/`DELETE`.

Vous pouvez également déclencher directement une redirection `303` depuis `Inertia` :

```php
return Inertia::redirect('/articles');
```

Si une action Inertia renvoie une réponse vide avec un code `200 OK`, le middleware appelle `onEmptyResponse()`, qui redirige par défaut vers la page précédente (`Inertia::redirectResponse()->back()`).

<a name="redirections-externes"></a>
### Redirections externes (`Inertia::location`)

Pour rediriger vers une URL externe (ou une page non gérée par Inertia), utilisez `Inertia::location()` ou le helper global `inertia_location()` :

```php
use BlitzPHP\Inertia\Inertia;

return Inertia::location('https://blitzphp.com');

// Ou avec le helper global :
return inertia_location('https://blitzphp.com');
```

Si la requête provient d'Inertia (`X-Inertia`), BlitzPHP renvoie une réponse `409 Conflict` accompagnée de l'en-tête `X-Inertia-Location`, ce qui provoque une redirection complète côté navigateur (`window.location`). Sinon, une redirection HTTP classique est renvoyée.

<a name="rendu-cote-serveur-ssr"></a>
## Rendu côté serveur (SSR)

Le package `blitz-php/inertia` intègre nativement le support du rendu côté serveur (SSR) via l'espace de noms `BlitzPHP\Inertia\Ssr`.

<a name="configuration-du-ssr"></a>
### Configuration (`app/Config/inertia.php`)

La configuration publiée par `php klinge inertia:init` dans `app/Config/inertia.php` contient les options SSR :

```php
<?php

return [
    'ssr' => [
        'enabled' => false,
        'url'     => 'http://127.0.0.1:13714/render',
        // Optionnel : chemin explicite vers le bundle SSR
        // 'bundle' => base_path('bootstrap/ssr/ssr.mjs'),
    ],
];
```

Passez `'enabled' => true` lorsque votre serveur de rendu Node.js est prêt.

<a name="fonctionnement-interne-du-ssr"></a>
### Architecture SSR (`Gateway`, `HttpGateway`, `BundleDetector`)

Lorsque `Directive::inertia($page)` ou `Directive::inertiaHead($page)` s'exécute :

1. Il sollicite `BlitzPHP\Inertia\Services::httpGateway()`, qui retourne une instance de `BlitzPHP\Inertia\Ssr\HttpGateway` (implémentant l'interface `BlitzPHP\Inertia\Ssr\Gateway` et sa méthode `dispatch(array $page): ?Response`).
2. `HttpGateway` vérifie que `config('inertia.ssr.enabled')` vaut `true` **et** que `BlitzPHP\Inertia\Ssr\BundleDetector::detect()` trouve un bundle SSR existant parmi les emplacements suivants :
   - `config('inertia.ssr.bundle')` (si défini) ;
   - `base_path('bootstrap/ssr/ssr.mjs')` ;
   - `base_path('bootstrap/ssr/ssr.js')` ;
   - `public_path('js/ssr.js')`.
3. Si les deux conditions sont remplies, `HttpGateway` envoie la charge utile `$page` en JSON via `Services::httpclient()` à l'URL `ssr.url` (par défaut `http://127.0.0.1:13714/render`).
4. En cas de succès, il retourne un objet `BlitzPHP\Inertia\Ssr\Response` contenant les propriétés publiques `$head` (chaîne de balises d'en-tête) et `$body` (HTML pré-rendu). Si le serveur SSR est injoignable, il retombe silencieusement sur le rendu côté client classique.

<a name="point-d-entree-ssr-nodejs"></a>
### Exemple de point d'entrée SSR (`resources/js/ssr.js`)

Créez un fichier `resources/js/ssr.js` pour votre serveur de rendu Node.js (exemple avec Vue 3) :

```js
import { createSSRApp, h } from 'vue';
import { renderToString } from '@vue/server-renderer';
import { createInertiaApp } from '@inertiajs/vue3';
import createServer from '@inertiajs/vue3/server';

createServer((page) =>
    createInertiaApp({
        page,
        render: renderToString,
        resolve: (name) => {
            const pages = import.meta.glob('./Pages/**/*.vue', { eager: true });
            return pages[`./Pages/${name}.vue`];
        },
        setup({ App, props, plugin }) {
            return createSSRApp({ render: () => h(App, props) }).use(plugin);
        },
    })
);
```

Compilez le bundle SSR avec Vite, puis démarrez le processus Node.js en production :

```bash
# Compiler le client et le bundle SSR
npx vite build
npx vite build --ssr

# Lancer le serveur de rendu Inertia SSR (port 13714 par défaut)
node bootstrap/ssr/ssr.mjs
```
