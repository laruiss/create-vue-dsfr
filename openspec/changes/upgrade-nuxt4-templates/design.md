# Design

## Context

La référence `nuxt-init-4` est un `nuxi init` brut : trois dépendances (`nuxt`, `vue`, `vue-router`), un `nuxt.config.ts` minimal, un `tsconfig.json` à références. Côté templates :

- `tsconfig.json` est identique à la référence ;
- `nuxt.config.ts` en garde la base (`compatibilityDate: '2025-07-15'`, devtools) et n'ajoute que la configuration DSFR ;
- `_gitignore` contient déjà toutes les entrées du `.gitignore` de la référence.

Seul `package.json` diverge donc. Le template complet a en plus `vitest.config.ts` (projet Vitest `environment: 'nuxt'` via `@nuxt/test-utils/config`), `playwright.config.ts` (fixtures `@nuxt/test-utils/playwright`) et `tests/unit/home.spec.ts` / `tests/e2e/home.spec.ts`. Il ne déclare pourtant ni `vitest` ni environnement DOM, ni scripts pour lancer tests et lint.

## Goals / Non-Goals

**Goals:**

- Dépendances communes avec `nuxt-init-4` identiques à la référence ; autres dépendances à leur dernière version.
- Template complet dont les tests et le lint livrés tournent avec les scripts npm.
- Contrainte Node identique pour tous les templates.

**Non-Goals:**

- Réécrire `nuxt.config.ts`, les tests ou la configuration Vitest/Playwright.
- Ajouter un type-check (`nuxt typecheck`, `vue-tsc`) absent de la référence.
- Changer `@nuxt/a11y` : seule la version `1.0.0-alpha.1` existe.

## Decisions

### Versions

- Référence : `nuxt` ^4.7.1, `vue` ^3.5.46, `vue-router` ^5.6.1.
- DSFR (comme les templates Vue 3) : `@gouvminint/vue-dsfr` ^9.2.4, première version qui déclare les types de l'export `./styles` utilisé dans le tableau `css` de `nuxt.config.ts` ; `@iconify/vue` ^5.0.5 ; `@gouvfr/dsfr` ~1.14.4, version dont dépend vue-dsfr 9.
- Script `icons` : `chalk` ^6.0.1, `commander` ^15.1.0 ; `@iconify-json/ri` ^1.2.10 est déjà à jour.
- Complet : `@nuxt/test-utils` ^4.4.0, `@playwright/test` ^1.65.2 et `eslint` ^10.16.0 (mêmes versions que les templates Vue 3), `@nuxt/eslint` ^1.17.0 inchangé. La ligne `setups.@nuxt/test-utils` de `.nuxtrc` suit la version installée de `@nuxt/test-utils` (`4.4.0`).

### Outillage de test du template complet

- Ajouter `vitest` ^5.1.2 (version validée sur les templates Vue 3 ; `@nuxt/test-utils` 4.4 accepte `^4.0.2 || ^5.0.0`) et `@vue/test-utils` ^2.6.0, dont `mountSuspended` a besoin.
- Choisir `happy-dom` ^21.0.4 comme DOM de l'environnement `nuxt` : c'est l'environnement par défaut de `@nuxt/test-utils`, il n'exige donc aucune modification de `vitest.config.ts`.
  *Alternative écartée* : `jsdom`, cohérent avec le template Vue complet mais qui imposerait `environmentOptions.nuxt.domEnvironment: 'jsdom'`.
- Scripts : `test:unit` → `vitest`, `test:e2e` → `playwright test`, `lint` → `eslint . --fix --cache`. Ce sont les mêmes noms que dans les templates Vue 3, et `eslint .` lit `eslint.config.mjs` généré par `@nuxt/eslint`.

### Contrainte Node

Déclarer `engines.node` à `^24.22.1 || >=26.13.0` dans les deux templates. Cette contrainte est plus stricte que celle de Nuxt 4.7 (`^22.22.3 || ^24.15.0 || >=26.0.0`), ce qui est voulu : tous les templates de l'outil partagent la même. Pas de bloc `volta`, pour la même raison que dans les templates Vue 3.

## Risks / Trade-offs

- [vue-dsfr 9 (majeure)] Changements cassants possibles dans les pages ou plugins Nuxt des templates → générer chaque template, puis lancer `build` (et les tests pour le complet) ; corriger les sources du template dans ce même change si nécessaire.
- [Vitest 5 avec `@nuxt/test-utils`] Combinaison jamais exécutée dans ce template → `test:unit` dans un projet généré.
- [Lint jamais exécuté jusqu'ici] Des erreurs existantes peuvent apparaître dans les sources du template → les corriger dans les sources si elles sont légitimes, sans désactiver de règle.
- [Navigateur Playwright] `test:e2e` nécessite `npx playwright install` sur une machine neuve ; même situation que le template Vue complet, sans changement.

## Migration Plan

Aucune migration : seuls les projets générés après la publication sont concernés.
