---
title: Pagination
---

<a name="introduction"></a>
## Introduction

BlitzPHP intègre un système de pagination complet et modulable dans le namespace `BlitzPHP\Utilities\Pagination`. Il fonctionne de manière transparente avec [Wolke ORM](/docs/{version}/wolke), les modèles `BlitzPHP\Database\Model`, le [Query Builder](/docs/{version}/query-builder) et vos propres collections de données.

Trois classes de paginateur sont disponibles selon vos besoins :

- **`LengthAwarePaginator`** : calcule le nombre total d'éléments et de pages, et génère une barre de navigation numérotée complète.
- **`Paginator`** : pagination simple (*Précédent / Suivant*) sans exécuter de requête `COUNT(*)` supplémentaire.
- **`CursorPaginator`** (avec **`Cursor`**) : pagination par curseur basée sur des clauses `WHERE` ordonnées, idéale pour les très grandes tables et les flux de données en temps réel.

<a name="initialisation-de-l-etat-de-pagination"></a>
## État de pagination (`PaginationState`)

La classe `BlitzPHP\Utilities\Pagination\PaginationState` connecte automatiquement les paginateur à la requête HTTP entrante et au moteur de vues via `PaginationState::resolveUsing($container)`. Elle enregistre cinq résolveurs :

- `Paginator::viewFactoryResolver(...)` : résout `RendererInterface` pour le rendu des vues de pagination ;
- `Paginator::currentPathResolver(...)` : résout l'URL courante via `$request->fullUrl()` ;
- `Paginator::currentPageResolver(...)` : lit le numéro de page dans `$request->input($pageName)` (avec `1` par défaut) ;
- `Paginator::queryStringResolver(...)` : lit les paramètres de requête via `$request->query()` ;
- `CursorPaginator::currentCursorResolver(...)` : décode le curseur courant via `Cursor::fromEncoded($request->input($cursorName))`.

Lorsque vous utilisez les paginateur dans un contexte HTTP standard BlitzPHP, cet état est configuré pour vous. Vous pouvez toutefois surcharger individuellement chacun de ces résolveurs si nécessaire (par exemple en CLI ou dans des tests).

<a name="pagination-avec-wolke-orm"></a>
## Pagination avec Wolke ORM

L'ORM Wolke (`BlitzPHP\Wolke\Builder`) expose trois méthodes prêtes à l'emploi sur vos entités et constructeurs de requêtes.

<a name="pagination-complete-paginate"></a>
### Pagination complète (`paginate`)

La méthode `paginate()` retourne une instance de `BlitzPHP\Utilities\Pagination\LengthAwarePaginator`. Elle exécute automatiquement une requête `COUNT(*)` pour connaître le nombre total d'enregistrements et une requête limitée à la page courante :

```php
use App\Entities\Article;

// 15 articles par page (valeur par défaut de $model->getPerPage())
$articles = Article::where('published', true)
    ->orderBy('published_at', 'desc')
    ->paginate(15);

// Avec paramètres personnalisés : perPage, columns, pageName, page, total
$articles = Article::paginate(
    perPage: 20,
    columns: ['id', 'title', 'slug'],
    pageName: 'p',
    page: 2
);
```

Vous pouvez passer une closure à `$perPage` (recevant `$total`) ou à `$total` si vous souhaitez personnaliser dynamiquement la taille de page ou fournir un total précalculé.

<a name="pagination-simple-simplepaginate"></a>
### Pagination simple (`simplePaginate`)

Si vous n'avez besoin que des liens **Précédent** et **Suivant** dans votre interface et souhaitez éviter la requête `COUNT(*)` sur une table volumineuse, utilisez `simplePaginate()`, qui retourne une instance de `BlitzPHP\Utilities\Pagination\Paginator` :

```php
$articles = Article::where('published', true)
    ->orderBy('published_at', 'desc')
    ->simplePaginate(15);
```

En interne, `simplePaginate()` récupère `$perPage + 1` lignes afin de déterminer s'il existe une page suivante (`hasMorePages()`).

<a name="pagination-par-curseur-cursorpaginate"></a>
### Pagination par curseur (`cursorPaginate`)

Alors que `paginate()` et `simplePaginate()` utilisent `OFFSET` en SQL (ce qui devient lent lorsque l'offset est très élevé et peut provoquer des doublons ou sauts lors d'insertions concurrentes), `cursorPaginate()` utilise des comparaisons indexées (`>` ou `<`) basées sur les clauses `ORDER BY` de la requête et retourne une instance de `BlitzPHP\Utilities\Pagination\CursorPaginator` :

```php
$articles = Article::where('published', true)
    ->orderBy('id', 'desc')
    ->cursorPaginate(15);

// Avec un nom de paramètre et un curseur personnalisés
$articles = Article::orderBy('published_at', 'desc')
    ->orderBy('id', 'desc')
    ->cursorPaginate(perPage: 15, cursorName: 'next_cursor');
```

> **Attention**  
> Pour que la pagination par curseur soit déterministe, la requête doit comporter au moins une colonne de tri unique (ou une combinaison incluant la clé primaire, ajoutée automatiquement si aucun `orderBy` n'est défini). Les valeurs des colonnes de tri doivent être non nulles et comparables.

La classe `BlitzPHP\Utilities\Pagination\Cursor` encode les valeurs de positionnement en Base64 URL-safe (`?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0`). Vous pouvez manipuler un curseur manuellement via `Cursor::fromEncoded(?string $encoded)` et `$cursor->encode()`.

<a name="pagination-avec-database-model-et-query-builder"></a>
## Pagination avec `Database\Model` et le Query Builder

<a name="avec-blitzphp-database-model"></a>
### Avec `BlitzPHP\Database\Model`

La classe `BlitzPHP\Database\Model` (couche base de données sans ORM Wolke) propose une méthode `paginate(?int $limit = null, ?int $page = null, ?int $total = null): array` qui retourne directement un tableau associatif contenant les données (`Collection`) et les métadonnées de pagination :

```php
$model  = new \App\Models\ArticleModel();
$result = $model->paginate(limit: 15, page: (int) $this->request->query('page', 1));

/*
$result = [
    'data'       => Collection([...]),
    'pagination' => [
        'total'        => 120,
        'per_page'     => 15,
        'current_page' => 1,
        'last_page'    => 8,
        'from'         => 1,
        'to'           => 15,
    ],
];
*/
```

<a name="avec-le-query-builder-et-creation-manuelle"></a>
### Avec le Query Builder et création manuelle d'un paginateur

Sur le Query Builder (`BlitzPHP\Database\Builder\BaseBuilder`), le trait `BuildsQueries` fournit les méthodes de découpage `forPage()`, `forPageBeforeId()` et `forPageAfterId()`. Vous pouvez les combiner avec `LengthAwarePaginator`, `Paginator` ou `CursorPaginator` pour paginer n'importe quelle source de données (requête SQL brute, tableau en mémoire, réponse d'API) :

```php
use BlitzPHP\Utilities\Pagination\LengthAwarePaginator;
use BlitzPHP\Utilities\Pagination\Paginator;

$page    = Paginator::resolveCurrentPage();
$perPage = 15;

$builder = db()->table('users')->where('active', 1);
$total   = $builder->clone()->countAllResults();
$items   = $builder->forPage($page, $perPage)->collect();

$paginator = new LengthAwarePaginator(
    items: $items,
    total: $total,
    perPage: $perPage,
    currentPage: $page,
    options: [
        'path'     => Paginator::resolveCurrentPath(),
        'pageName' => 'page',
    ]
);
```

Pour une simple tranche issue d'une collection ou d'un tableau en mémoire :

```php
$allItems  = collect([...]);
$page      = Paginator::resolveCurrentPage();
$perPage   = 10;
$slice     = $allItems->forPage($page, $perPage)->values();

$paginator = new LengthAwarePaginator($slice, $allItems->count(), $perPage, $page, [
    'path' => Paginator::resolveCurrentPath(),
]);
```

<a name="personnaliser-le-paginateur"></a>
## Configurer et manipuler les paginateur

`AbstractPaginator` (parent de `LengthAwarePaginator` et `Paginator`) et `AbstractCursorPaginator` partagent de nombreuses méthodes fluides pour ajuster les URL générées et transformer les éléments :

```php
// Conserver tous les paramètres GET actuels (?search=php&sort=asc) dans les liens
$articles->withQueryString();

// Ou ajouter des paramètres de requête spécifiques
$articles->appends(['sort' => 'votes', 'dir' => 'desc']);

// Ajouter un fragment d'ancre (#liste) aux liens générés
$articles->fragment('liste');

// Modifier le chemin de base des URL générées
$articles->withPath('/blog/articles');

// Contrôler le nombre de pages affichées de chaque côté de la page active (défaut : 3)
$articles->onEachSide(2);

// Changer le nom du paramètre de page (?p=2 au lieu de ?page=2)
$articles->setPageName('p');

// Transformer chaque élément paginé en conservant le paginateur
$articles->through(fn ($article) => [
    'id'    => $article->id,
    'title' => strtoupper($article->title),
]);
```

> **Note**  
> Les classes `LengthAwarePaginator`, `Paginator` et `CursorPaginator` délèguent leurs appels inconnus à la `Collection` sous-jacente (`__call`), implémentent `IteratorAggregate`, `Countable` et `ArrayAccess`. Vous pouvez donc itérer directement sur `$paginator` avec `foreach`, appeler `$paginator->count()`, `$paginator->isEmpty()`, `$paginator->filter(...)`, ou obtenir la collection avec `$paginator->getCollection()`.

<a name="methodes-disponibles-sur-les-paginateur"></a>
### Principales méthodes d'inspection

<div class="overflow-auto">

| Méthode | Disponible sur | Description |
| --- | --- | --- |
| `items(): array` | Tous | Retourne le tableau des éléments de la page courante. |
| `count(): int` | Tous | Nombre d'éléments sur la page courante. |
| `perPage(): int` | Tous | Nombre maximal d'éléments par page. |
| `currentPage(): ?int` | `LengthAwarePaginator`, `Paginator` | Numéro de la page courante. |
| `total(): int` | `LengthAwarePaginator` | Nombre total d'éléments. |
| `lastPage(): int` | `LengthAwarePaginator` | Numéro de la dernière page. |
| `firstItem(): ?int` / `lastItem(): ?int` | `LengthAwarePaginator`, `Paginator` | Index du premier / dernier élément affiché. |
| `hasPages(): bool` | Tous | Indique s'il y a plus d'une page à afficher. |
| `onFirstPage(): bool` / `onLastPage(): bool` | Tous | Indique si l'on se trouve sur la première / dernière page. |
| `hasMorePages(): bool` | Tous | Indique s'il existe une page suivante. |
| `previousPageUrl(): ?string` / `nextPageUrl(): ?string` | Tous | URL vers la page précédente / suivante (ou `null`). |
| `url(int $page)` / `url(?Cursor $cursor)` | Tous | Génère l'URL pour une page ou un curseur donné. |
| `getUrlRange(int $start, int $end): array` | `LengthAwarePaginator`, `Paginator` | Génère un tableau `[page => url]` sur un intervalle. |
| `linkCollection(): Collection` | `LengthAwarePaginator` | Retourne la collection structurée des liens (avec `url`, `label`, `page`, `active`). |
| `cursor(): ?Cursor` | `CursorPaginator` | Retourne l'instance de curseur courante. |
| `previousCursor(): ?Cursor` / `nextCursor(): ?Cursor` | `CursorPaginator` | Retourne le curseur précédent / suivant (ou `null`). |

</div>

<a name="afficher-la-pagination-dans-les-vues"></a>
## Affichage dans les vues

Dans une vue PHP (ou Klinge), itérez sur le paginateur puis appelez `links()` (ou `render()`, ou affichez directement `<?= $articles ?>`) :

```php
<div class="articles-list">
    <?php foreach ($articles as $article): ?>
        <article>
            <h2><?= esc($article->title) ?></h2>
        </article>
    <?php endforeach; ?>
</div>

<?= $articles->links() ?>
```

Vous pouvez aussi passer un nom de vue et des données supplémentaires à `links(?string $view = null, array $data = [])` :

```php
<?= $articles->links('BlitzPHP\Wolke\Pagination\Views\tailwind') ?>
```

<a name="vues-integrees"></a>
### Vues intégrées (`Bootstrap`, `Tailwind`, `Semantic UI`)

BlitzPHP embarque plusieurs gabarits prêts à l'emploi dans `BlitzPHP\Wolke\Pagination\Views\` :

<div class="overflow-auto">

| Style | Vue complète (`LengthAwarePaginator`) | Vue simple (`Paginator` / `CursorPaginator`) |
| --- | --- | --- |
| Bootstrap 5 *(défaut)* | `BlitzPHP\Wolke\Pagination\Views\bootstrap-5` | `BlitzPHP\Wolke\Pagination\Views\simple-bootstrap-5` |
| Bootstrap 4 | `BlitzPHP\Wolke\Pagination\Views\bootstrap-4` | `BlitzPHP\Wolke\Pagination\Views\simple-bootstrap-4` |
| Bootstrap 3 | `BlitzPHP\Wolke\Pagination\Views\bootstrap-3` | `BlitzPHP\Wolke\Pagination\Views\simple-bootstrap-3` |
| Tailwind CSS | `BlitzPHP\Wolke\Pagination\Views\tailwind` | `BlitzPHP\Wolke\Pagination\Views\simple-tailwind` |
| Semantic UI | `BlitzPHP\Wolke\Pagination\Views\semantic-ui` | — |

</div>

Vous pouvez basculer globalement le framework CSS utilisé par défaut au démarrage de votre application :

```php
use BlitzPHP\Utilities\Pagination\Paginator;

// Utiliser Tailwind CSS (complet + simple)
Paginator::useTailwind();

// Ou Bootstrap (versions 3, 4 ou 5)
Paginator::useBootstrap(5); // ou useBootstrapFive(), useBootstrapFour(), useBootstrapThree()
```

<a name="personnaliser-les-vues-de-pagination"></a>
### Personnaliser les vues de pagination

Pour utiliser votre propre gabarit (par exemple `app/Views/pagination/custom.php`), indiquez son chemin à `Paginator::defaultView()` / `Paginator::defaultSimpleView()` ou ponctuellement via `links()` :

```php
// Globalement
Paginator::defaultView('pagination/custom');
Paginator::defaultSimpleView('pagination/simple-custom');

// Ou sur un paginateur précis
echo $articles->links('pagination/custom', ['ariaLabel' => 'Navigation des articles']);
```

La vue personnalisée reçoit automatiquement la variable `$paginator` (ainsi que `$elements` pour `LengthAwarePaginator`, contenant les tranches de liens `[page => url]` et les séparateurs `'...'`) :

```php
<!-- app/Views/pagination/custom.php -->
<?php if ($paginator->hasPages()): ?>
    <nav aria-label="<?= esc($ariaLabel ?? 'Pagination') ?>">
        <ul class="pagination">
            <?php if ($paginator->onFirstPage()): ?>
                <li class="disabled"><span><?= lang('Pagination.previous') ?></span></li>
            <?php else: ?>
                <li><a href="<?= $paginator->previousPageUrl() ?>" rel="prev"><?= lang('Pagination.previous') ?></a></li>
            <?php endif; ?>

            <?php foreach ($elements as $element): ?>
                <?php if (is_string($element)): ?>
                    <li class="disabled"><span><?= $element ?></span></li>
                <?php elseif (is_array($element)): ?>
                    <?php foreach ($element as $page => $url): ?>
                        <li class="<?= $page === $paginator->currentPage() ? 'active' : '' ?>">
                            <a href="<?= $url ?>"><?= $page ?></a>
                        </li>
                    <?php endforeach; ?>
                <?php endif; ?>
            <?php endforeach; ?>

            <?php if ($paginator->hasMorePages()): ?>
                <li><a href="<?= $paginator->nextPageUrl() ?>" rel="next"><?= lang('Pagination.next') ?></a></li>
            <?php else: ?>
                <li class="disabled"><span><?= lang('Pagination.next') ?></span></li>
            <?php endif; ?>
        </ul>
    </nav>
<?php endif; ?>
```

<a name="reponses-json"></a>
## Réponses JSON et API

Les trois paginateur implémentent `Arrayable`, `Jsonable` et `JsonSerializable`. Ils peuvent donc être retournés directement dans une réponse JSON ou sérialisés avec `toArray()`, `toJson()` ou `toPrettyJson()`.

Structure générée par `LengthAwarePaginator::toArray()` :

```json
{
    "current_page": 1,
    "data": [
        { "id": 1, "title": "Premier article" }
    ],
    "first_page_url": "https://example.com/articles?page=1",
    "from": 1,
    "last_page": 5,
    "last_page_url": "https://example.com/articles?page=5",
    "links": [
        { "url": null, "label": "Précédent", "active": false },
        { "url": "https://example.com/articles?page=1", "label": "1", "page": 1, "active": true },
        { "url": "https://example.com/articles?page=2", "label": "2", "page": 2, "active": false },
        { "url": "https://example.com/articles?page=2", "label": "Suivant", "page": 2, "active": false }
    ],
    "next_page_url": "https://example.com/articles?page=2",
    "path": "https://example.com/articles",
    "per_page": 15,
    "prev_page_url": null,
    "to": 15,
    "total": 72
}
```

Structure générée par `Paginator::toArray()` (`simplePaginate`) :

```json
{
    "current_page": 1,
    "current_page_url": "https://example.com/articles?page=1",
    "data": [ ... ],
    "first_page_url": "https://example.com/articles?page=1",
    "from": 1,
    "next_page_url": "https://example.com/articles?page=2",
    "path": "https://example.com/articles",
    "per_page": 15,
    "prev_page_url": null,
    "to": 15
}
```

Structure générée par `CursorPaginator::toArray()` (`cursorPaginate`) :

```json
{
    "data": [ ... ],
    "path": "https://example.com/articles",
    "per_page": 15,
    "next_cursor": "eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0",
    "next_page_url": "https://example.com/articles?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0",
    "prev_cursor": null,
    "prev_page_url": null
}
```

> **Note**  
> Si vous souhaitez transformer la structure de chaque élément avant la sérialisation JSON dans une API REST, combinez vos paginateur avec les [Ressources API](/docs/{version}/wolke-ressources) (`ArticleResource::collection($paginator)`).
