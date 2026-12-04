---
title: Vite
---

<a name="introduction"></a>
## Introduction

<a href="https://vitejs.dev/" target="_blank">Vite</a> est un outil de build frontend moderne extrêmement rapide qui offre un serveur de développement avec rechargement à chaud instantané (*Hot Module Replacement* / HMR) et un regroupement optimisé pour la production basé sur Rollup.

BlitzPHP ne nécessite pas de package PHP dédié pour fonctionner avec Vite : vous pouvez intégrer Vite directement dans n'importe quelle application BlitzPHP à l'aide de Node.js/NPM, d'un fichier `vite.config.js` produisant un manifeste dans `public/build/manifest.json`, et d'une simple fonction d'aide PHP pour vos vues. De plus, l'adaptateur officiel [Inertia](/docs/{version}/inertia) pour BlitzPHP détecte déjà automatiquement `public/build/manifest.json` pour la gestion du versioning des assets.

> **Note**  
> Si vous utilisez plutôt **Laravel Mix** (Webpack), BlitzPHP inclut nativement la fonction globale `mix()` dans le noyau du framework. Voir la section [Alternative : Laravel Mix](#alternative-laravel-mix).

<a name="installation-et-configuration"></a>
## Installation et configuration de Vite

<a name="installer-vite-avec-npm"></a>
### 1. Installer Vite via NPM

Assurez-vous que <a href="https://nodejs.org/" target="_blank">Node.js</a> et NPM sont installés sur votre machine, puis initialisez `package.json` (s'il n'existe pas encore) et installez Vite à la racine de votre projet BlitzPHP :

```bash
npm init -y
npm install --save-dev vite
```

Ajoutez les scripts `dev` et `build` dans votre fichier `package.json` :

```json
{
    "private": true,
    "type": "module",
    "scripts": {
        "dev": "vite",
        "build": "vite build"
    },
    "devDependencies": {
        "vite": "^5.0.0"
    }
}
```

<a name="structure-des-fichiers-frontend"></a>
### 2. Organiser vos fichiers sources

Placez vos fichiers sources CSS et JavaScript dans un répertoire `resources/` à la racine du projet :

```text
mon-projet/
├── app/
├── public/
│   └── build/          # Généré par `npm run build`
├── resources/
│   ├── css/
│   │   └── app.css
│   └── js/
│       └── app.js
├── package.json
└── vite.config.js
```

<a name="configurer-vite-config-js"></a>
### 3. Configurer `vite.config.js`

Créez un fichier `vite.config.js` à la racine du projet. L'élément clé pour l'intégration avec BlitzPHP est l'activation du manifeste (`manifest: true`) et la compilation vers `public/build/` :

```js
import { defineConfig } from 'vite';
import fs from 'node:fs';
import path from 'node:path';

// Plugin minimal pour créer/supprimer `public/hot` pendant `npm run dev`
function blitzHotFile() {
    const hotPath = path.resolve('public/hot');

    return {
        name: 'blitzphp-hot-file',
        configureServer(server) {
            server.httpServer?.once('listening', () => {
                const address = server.httpServer.address();
                const port = typeof address === 'object' && address ? address.port : 5173;
                fs.writeFileSync(hotPath, `http://localhost:${port}`);
            });

            const clean = () => {
                if (fs.existsSync(hotPath)) {
                    fs.unlinkSync(hotPath);
                }
            };

            process.on('exit', clean);
            process.on('SIGINT', () => { clean(); process.exit(); });
            process.on('SIGTERM', () => { clean(); process.exit(); });
        },
    };
}

export default defineConfig({
    base: '/build/',
    plugins: [blitzHotFile()],
    build: {
        outDir: 'public/build',
        emptyOutDir: true,
        manifest: true,
        rollupOptions: {
            input: [
                'resources/css/app.css',
                'resources/js/app.js',
            ],
        },
    },
});
```

> **Note**  
> Le fichier temporaire `public/hot` permet à votre application PHP de savoir automatiquement si le serveur de développement Vite est en cours d'exécution. Pensez à ajouter `/public/hot` et `/public/build` à votre `.gitignore` (si vous compilez les assets lors du déploiement).

<a name="chargement-des-assets-dans-les-vues"></a>
## Chargement des assets dans vos vues BlitzPHP

<a name="creer-un-helper-vite"></a>
### Créer un helper `vite()`

Créez le fichier `app/Helpers/vite.php` afin de disposer d'une fonction `vite()` capable de charger vos points d'entrée aussi bien en développement (via le serveur HMR) qu'en production (via `public/build/manifest.json`) :

```php
<?php

if (! function_exists('vite')) {
    /**
     * Génère les balises HTML (<link> et <script>) pour les points d'entrée Vite.
     *
     * @param list<string>|string $entrypoints
     */
    function vite(array|string $entrypoints, string $buildDirectory = 'build'): string
    {
        static $manifests = [];

        $entrypoints = (array) $entrypoints;
        $hotFile     = public_path('hot');

        // 1. Mode développement (serveur Vite actif)
        if (is_file($hotFile)) {
            $devServerUrl = rtrim(file_get_contents($hotFile), '/');
            $tags         = [
                '<script type="module" src="' . $devServerUrl . '/@vite/client"></script>',
            ];

            foreach ($entrypoints as $entry) {
                $entry = ltrim($entry, '/');
                if (str_ends_with($entry, '.css')) {
                    $tags[] = '<link rel="stylesheet" href="' . $devServerUrl . '/' . $entry . '" />';
                } else {
                    $tags[] = '<script type="module" src="' . $devServerUrl . '/' . $entry . '"></script>';
                }
            }

            return implode("\n", $tags);
        }

        // 2. Mode production (lecture du manifest.json)
        $manifestPath = public_path(trim($buildDirectory, '/') . '/manifest.json');

        if (! isset($manifests[$manifestPath])) {
            if (! is_file($manifestPath)) {
                throw new RuntimeException("Le manifeste Vite est introuvable : {$manifestPath}. Exécutez `npm run build`.");
            }

            $manifests[$manifestPath] = json_decode(file_get_contents($manifestPath), true);
        }

        $manifest = $manifests[$manifestPath];
        $tags     = [];
        $basePath = '/' . trim($buildDirectory, '/') . '/';

        foreach ($entrypoints as $entry) {
            $entry = ltrim($entry, '/');

            if (! isset($manifest[$entry])) {
                throw new RuntimeException("Point d'entrée Vite introuvable dans le manifeste : {$entry}");
            }

            $chunk = $manifest[$entry];

            // Feuilles de style associées à un point d'entrée JS
            foreach ($chunk['css'] ?? [] as $cssFile) {
                $tags[] = '<link rel="stylesheet" href="' . $basePath . $cssFile . '" />';
            }

            // Fichier principal (CSS ou JS)
            if (str_ends_with($chunk['file'], '.css')) {
                $tags[] = '<link rel="stylesheet" href="' . $basePath . $chunk['file'] . '" />';
            } else {
                $tags[] = '<script type="module" src="' . $basePath . $chunk['file'] . '"></script>';
            }
        }

        return implode("\n", array_unique($tags));
    }
}
```

Chargez ce helper dans vos vues ou globalement via `helper('vite')` (par exemple dans le constructeur de `App\Controllers\AppController` ou via `app/Config/autoload.php`). Consultez la page [Helpers](/docs/{version}/helpers) pour plus de détails sur le chargement automatique des helpers applicatifs.

<a name="utiliser-le-helper-dans-une-vue"></a>
### Utiliser `vite()` dans une vue PHP

Dans votre layout principal (par exemple `app/Views/layouts/app.php`), appelez `vite()` à l'intérieur de `<head>` :

```php
<!DOCTYPE html>
<html lang="<?= config('app.locale', 'fr') ?>">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title><?= esc($title ?? config('app.name')) ?></title>

    <?= vite(['resources/css/app.css', 'resources/js/app.js']) ?>
</head>
<body>
    <?= $this->renderSection('content') ?>
</body>
</html>
```

<a name="utilisation-avec-vue-react-et-inertia"></a>
## Association avec Vue, React et Inertia

Vite s'intègre naturellement avec des frameworks JavaScript modernes ainsi qu'avec [Inertia](/docs/{version}/inertia) (voir aussi la présentation générale du [Frontend](/docs/{version}/frontend)).

<a name="exemple-avec-vue-3"></a>
### Exemple avec Vue 3

Installez le plugin Vite officiel pour Vue :

```bash
npm install --save-dev @vitejs/plugin-vue
npm install vue @inertiajs/vue3
```

Mettez à jour `vite.config.js` :

```js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    base: '/build/',
    plugins: [
        // blitzHotFile(), // reprenant le plugin défini ci-dessus
        vue({
            template: {
                transformAssetUrls: {
                    base: null,
                    includeAbsolute: false,
                },
            },
        }),
    ],
    build: {
        outDir: 'public/build',
        emptyOutDir: true,
        manifest: true,
        rollupOptions: {
            input: ['resources/css/app.css', 'resources/js/app.js'],
        },
    },
});
```

<a name="exemple-avec-react"></a>
### Exemple avec React

Installez le plugin Vite officiel pour React :

```bash
npm install --save-dev @vitejs/plugin-react
npm install react react-dom @inertiajs/react
```

Dans `vite.config.js`, remplacez `vue()` par `react()` :

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
    base: '/build/',
    plugins: [
        // blitzHotFile(),
        react(),
    ],
    build: {
        outDir: 'public/build',
        emptyOutDir: true,
        manifest: true,
        rollupOptions: {
            input: ['resources/css/app.css', 'resources/js/app.js'],
        },
    },
});
```

> **Attention**  
> Avec `@vitejs/plugin-react` en mode développement (HMR), React Fast Refresh nécessite l'injection d'un préambule avant le point d'entrée JS (`import RefreshRuntime from "http://localhost:5173/@react-refresh"; RefreshRuntime.injectIntoGlobalHook(window); ...`). Pensez à l'ajouter dans le bloc de développement de votre helper `vite()` si vous utilisez React avec HMR.

<a name="integration-avec-inertia"></a>
### Intégration avec `blitz-php/inertia`

Dans votre vue racine Inertia `app/Views/app.php` :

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

L'adaptateur `BlitzPHP\Inertia\Middleware::version()` vérifie automatiquement l'empreinte MD5 du fichier `public/build/manifest.json`. Ainsi, à chaque nouveau build de production, Inertia détecte le changement de version et force le rechargement des nouveaux assets chez vos utilisateurs.

<a name="execution-dev-et-production"></a>
## Développement et compilation en production

<a name="lancer-en-developpement"></a>
### Serveur de développement (HMR)

Lancez le serveur PHP de BlitzPHP et le serveur de développement Vite dans deux terminaux distincts :

```bash
# Terminal 1 : serveur backend BlitzPHP (http://localhost:3300)
php klinge serve

# Terminal 2 : serveur Vite avec HMR (http://localhost:5173)
npm run dev
```

<a name="compiler-pour-la-production"></a>
### Compiler pour la production

Avant de déployer votre application, générez les assets minifiés et le fichier `public/build/manifest.json` :

```bash
npm run build
```

Vite produit des fichiers CSS et JS avec empreinte de contenu (*content hash*, ex. `public/build/assets/app-4f8a2c1b.js`), vous permettant d'activer une mise en cache HTTP agressive côté serveur Web sans risque de servir d'anciennes versions.

<a name="alternative-laravel-mix"></a>
## Alternative : Laravel Mix (`mix()`)

Si votre projet utilise **Laravel Mix** (Webpack) au lieu de Vite, BlitzPHP intègre déjà la fonction globale `mix(string $path, string $manifestDirectory = ''): string` dans `framework/src/Helpers/assets.php` :

- En mode développement, si un fichier `public/hot` existe, `mix()` pointe automatiquement vers le serveur HMR (en utilisant `config('mix.hot_proxy_url')` ou `//localhost:3300` par défaut) ;
- En production, `mix()` lit `public/mix-manifest.json` et préfixe l'URL avec `config('mix.url')`.

```php
<link rel="stylesheet" href="<?= mix('css/app.css') ?>">
<script src="<?= mix('js/app.js') ?>" defer></script>
```
