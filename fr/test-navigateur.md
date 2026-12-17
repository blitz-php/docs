---
title: Test Navigateur
---

<a name="introduction"></a>
## Introduction

`blitz-php/spec` inclut une façade fluide **`browse()`** (`BlitzPHP\Spec\Browser\Browser` + `BrowserManager`) ainsi qu'un serveur PHP intégré automatique (`BuiltInServer`). Pour piloter un véritable navigateur Chrome/Chromium *headless* via CDP sans dépendances lourdes (aucun besoin de Selenium ni de `symfony/panther`), installez simplement le pilote léger suggéré :

```bash
composer require --dev chrome-php/chrome
```

Vous pouvez également utiliser **Playwright** en JavaScript si vous préférez une suite E2E Node.js.

<a name="tester-en-php-avec-browse"></a>
## Tester un navigateur réel avec `browse()` (`blitz-php/spec`)

La fonction globale `browse(Closure $callback, array $options = [])` démarre optionnellement le serveur PHP intégré (`serve`), pilote Chrome/Chromium et garantit la fermeture du navigateur (avec capture d'écran automatique en cas d'échec si `screenshotOnFailure` est activé) :

```php
<?php

use BlitzPHP\Spec\Browser\Browser;

describe('E2E / Parcours utilisateur', function (): void {
    it('connecte un utilisateur via le formulaire', function (): void {
        browse(function (Browser $browser): void {
            $browser
                ->visit('/login')
                ->assertTitleContains('Connexion')
                ->type('input[name="email"]', 'alice@example.com')
                ->type('input[name="password"]', 'Secret123!')
                ->press('Se connecter')
                ->waitForLocation('/dashboard')
                ->assertPathIs('/dashboard')
                ->assertSee('Bienvenue, Alice');
        }, [
            'serve'               => ['docroot' => WEBROOT],
            'screenshotOnFailure' => STORAGE_PATH . 'logs/screenshots/login-fail.png',
        ]);
    });
});
```

Méthodes et assertions principales de `Browser` :
- **Navigation & interactions** : `visit()`, `click()`, `type()`, `append()`, `clear()`, `select()`, `check()`, `uncheck()`, `press()`, `waitFor()`, `waitForText()`, `waitForLocation()`, `pause()`, `resize()`, `screenshot()`, `script()`.
- **Assertions** : `assertTitle()`, `assertTitleContains()`, `assertUrlIs()`, `assertPathIs()`, `assertPathBeginsWith()`, `assertSee()`, `assertDontSee()`, `assertSeeIn()`, `assertDontSeeIn()`, `assertPresent()`, `assertMissing()`, `assertVisible()`, `assertInputValue()`, `assertChecked()`, `assertNotChecked()`.

Les tests de bout en bout (*End-to-End* / E2E) complètent vos [tests unitaires](/docs/{version}/tests) et [tests HTTP](/docs/{version}/test-http) en validant l'application telle qu'un utilisateur réel l'expérimente : rendu CSS/HTML, exécution JavaScript, navigation SPA, cookies de session et sécurité CSRF.

<a name="preparer-environnement-testing"></a>
## Préparer l'environnement de test

Avant de démarrer vos tests navigateur, configurez un environnement `testing` isolé pour éviter d'altérer votre base de développement :

1. Créez un fichier `.env.testing` à la racine de votre projet avec une base de données dédiée (SQLite ou base MySQL/PostgreSQL de test) :

```ini
ENVIRONMENT = testing
app.baseURL = http://127.0.0.1:8085/

database.default.driver = sqlite
database.default.database = storage/database_test.sqlite
```

2. Préparez la base de test (migrations et données initiales) avant de lancer le serveur :

```bash
ENVIRONMENT=testing php klinge migrate:refresh
ENVIRONMENT=testing php klinge db:seed TestingSeeder
```

3. Lancez le serveur de développement BlitzPHP sur un port dédié aux tests E2E :

```bash
ENVIRONMENT=testing php klinge serve --host=127.0.0.1 --port=8085
```

> **Note**  
> La commande `php klinge serve` accepte les options `--host` (défaut `localhost`), `--port` (défaut `3300`) et `--php`. Choisir un port dédié (par exemple `8085`) évite tout conflit avec votre serveur de développement local.

<a name="option-1-playwright"></a>
## Option 1 : Tester avec Playwright

**Playwright** est un outil moderne, rapide et multi-navigateurs (Chromium, Firefox, WebKit) particulièrement adapté aux applications BlitzPHP classiques comme aux interfaces [Vite](/docs/{version}/vite) et [Inertia](/docs/{version}/inertia).

<a name="installation-playwright"></a>
### Installation et configuration

Installez Playwright dans votre projet via npm :

```bash
npm init playwright@latest
```

Configurez `playwright.config.ts` pour démarrer automatiquement `php klinge serve` avant la suite de tests et capturer des preuves visuelles uniquement en cas d'échec :

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
    testDir: './tests/e2e',
    fullyParallel: false,
    retries: process.env.CI ? 2 : 0,
    use: {
        baseURL: 'http://127.0.0.1:8085',
        screenshot: 'only-on-failure',
        trace: 'retain-on-failure',
        video: 'retain-on-failure',
    },
    webServer: {
        command: 'ENVIRONMENT=testing php klinge serve --host=127.0.0.1 --port=8085',
        url: 'http://127.0.0.1:8085',
        reuseExistingServer: !process.env.CI,
        timeout: 30_000,
    },
    projects: [
        {
            name: 'chromium',
            use: { ...devices['Desktop Chrome'] },
        },
    ],
});
```

<a name="tester-formulaires-et-validation-playwright"></a>
### Tester les formulaires et la validation serveur

```ts
// tests/e2e/articles.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Gestion des articles', () => {
    test('affiche les erreurs de validation si le formulaire est vide', async ({ page }) => {
        await page.goto('/articles/create');

        await page.getByRole('button', { name: 'Publier' }).click();

        await expect(page).toHaveURL(/\/articles\/create/);
        await expect(page.locator('.alert-danger')).toBeVisible();
    });

    test('crée un article valide et redirige vers la fiche', async ({ page }) => {
        await page.goto('/articles/create');

        await page.getByLabel('Titre').fill('Découvrir BlitzPHP');
        await page.getByLabel('Contenu').fill('Un framework PHP rapide et expressif.');
        await page.getByRole('button', { name: 'Publier' }).click();

        await expect(page).toHaveURL(/\/articles\/\d+/);
        await expect(page.getByRole('heading', { name: 'Découvrir BlitzPHP' })).toBeVisible();
    });
});
```

<a name="tester-authentification-schild-playwright"></a>
### Tester l'authentification Schild

Pour tester les parcours protégés par [Schild](/docs/{version}/schild-authentification) (connexion par session, redirection automatique des invités vers `/login`, déconnexion) :

```ts
// tests/e2e/auth-schild.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentification Schild', () => {
    test('redirige un visiteur anonyme vers la page de connexion', async ({ page }) => {
        await page.goto('/dashboard');

        await expect(page).toHaveURL(/\/login/);
    });

    test('connecte un utilisateur valide et accède au tableau de bord', async ({ page }) => {
        await page.goto('/login');

        await page.getByLabel('Adresse e-mail').fill('alice@example.com');
        await page.getByLabel('Mot de passe').fill('Secret123!');
        await page.getByRole('button', { name: 'Se connecter' }).click();

        await expect(page).toHaveURL('/dashboard');
        await expect(page.getByText('Bienvenue, Alice')).toBeVisible();
    });
});
```

<a name="tester-interfaces-inertia-vue-react"></a>
### Tester les interfaces Inertia / Vue / React

Lorsque vous utilisez `blitz-php/inertia` avec Vue, React ou Svelte, la navigation s'effectue via des requêtes XHR portant l'en-tête `X-Inertia` sans rechargement complet du document. Avec Playwright, vérifiez la mise à jour du DOM et l'absence de rechargement complet :

```ts
// tests/e2e/inertia-spa.spec.ts
import { test, expect } from '@playwright/test';

test('navigue entre les pages Inertia sans rechargement complet', async ({ page }) => {
    await page.goto('/users');

    // Attend l'hydratation du composant racine Inertia (#app)
    await expect(page.locator('#app')).not.toBeEmpty();

    // Intercepte la requête XHR Inertia lors du clic sur un lien <Link>
    const inertiaResponse = page.waitForResponse(
        (res) => res.url().includes('/users/create') && res.headers()['x-inertia'] === 'true'
    );

    await page.getByRole('link', { name: 'Nouvel utilisateur' }).click();
    await inertiaResponse;

    await expect(page).toHaveURL('/users/create');
    await expect(page.getByRole('heading', { name: 'Créer un utilisateur' })).toBeVisible();
});
```

> **Note**  
> Pensez à compiler vos assets front-end (`npm run build`) avant d'exécuter vos tests E2E si votre serveur Vite de développement n'est pas lancé simultanément.

<a name="option-2-symfony-panther"></a>
## Option 2 : Tester en PHP avec Symfony Panther et Kahlan

Si vous préférez écrire vos tests navigateur directement en **PHP** dans vos spécifications Kahlan (`spec/E2E/`), vous pouvez installer **Symfony Panther** (`symfony/panther`) en dépendance de développement :

```bash
composer require --dev symfony/panther
```

Panther pilote Chrome ou Firefox en mode *headless* via WebDriver tout en vous permettant de réutiliser vos helpers PHP et vos attentes Kahlan :

```php
<?php

// spec/E2E/LoginPanther.spec.php

use Symfony\Component\Panther\Client;

use function Kahlan\expect;

describe('E2E / Authentification Schild', function (): void {
    beforeAll(function (): void {
        $this->baseUrl = 'http://127.0.0.1:8085';
        $this->client  = Client::createChromeClient();
    });

    afterAll(function (): void {
        $this->client->quit();
    });

    it('permet à un utilisateur de se connecter via le formulaire', function (): void {
        $crawler = $this->client->request('GET', $this->baseUrl . '/login');

        $form = $crawler->selectButton('Se connecter')->form([
            'email'    => 'alice@example.com',
            'password' => 'Secret123!',
        ]);

        $this->client->submit($form);
        $this->client->waitFor('h1');

        expect($this->client->getCurrentURL())->toContain('/dashboard');
        expect($this->client->getCrawler()->filter('h1')->text())->toContain('Tableau de bord');
    });
});
```

<a name="captures-ecran-en-echec-panther"></a>
### Capturer une capture d'écran en cas d'échec

Avec Symfony Panther sous Kahlan, vous pouvez enregistrer une capture d'écran dans `storage/logs/screenshots/` lorsqu'une assertion échoue ou lors d'une étape critique :

```php
try {
    $this->client->waitFor('.toast-success', 5);
} catch (Throwable $e) {
    $dir = STORAGE_PATH . 'logs/screenshots/';
    if (! is_dir($dir)) {
        mkdir($dir, 0o777, true);
    }

    $this->client->takeScreenshot($dir . 'echec-' . date('Ymd-His') . '.png');

    throw $e;
}
```

<a name="execution-en-ci"></a>
## Exécution en intégration continue (CI)

Voici un exemple de workflow **GitHub Actions** combinant les vérifications PHP (`composer ci`) et les tests navigateur Playwright contre `php klinge serve` :

```yaml
# .github/workflows/e2e.yml
name: Tests E2E

on:
  push:
    branches: [main]
  pull_request:

jobs:
  e2e:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Installer PHP 8.3
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: intl, mbstring, pdo_sqlite, sqlite3

      - name: Installer Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Installer les dépendances Composer et NPM
        run: |
          composer install --prefer-dist --no-interaction
          npm ci

      - name: Compiler les assets Vite
        run: npm run build

      - name: Préparer la base de données de test
        env:
          ENVIRONMENT: testing
        run: |
          touch storage/database_test.sqlite
          php klinge migrate
          php klinge db:seed TestingSeeder

      - name: Installer les navigateurs Playwright
        run: npx playwright install --with-deps chromium

      - name: Exécuter les tests Playwright
        env:
          ENVIRONMENT: testing
        run: npx playwright test

      - name: Archiver les captures et traces en cas d'échec
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: |
            playwright-report/
            test-results/
          retention-days: 7
```
