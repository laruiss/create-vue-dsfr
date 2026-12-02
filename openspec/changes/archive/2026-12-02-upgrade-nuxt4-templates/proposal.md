# Proposal

## Why

Les templates Nuxt 4 (`template-nuxt4-ts-simple`, `template-nuxt4-ts-complet`) sont en retard sur un projet `nuxi init` à jour (référence : `nuxt-init-4`, Nuxt 4.7.1) et sur VueDsfr 9. Par ailleurs, le template complet livre une configuration Vitest/Playwright et des tests qu'un projet généré ne peut pas lancer : les dépendances et les scripts nécessaires manquent.

## What Changes

- Aligner `nuxt` (^4.7.1), `vue` (^3.5.46) et `vue-router` (^5.6.1) sur `nuxt-init-4` dans les deux templates.
- **BREAKING** (projets générés) : `@gouvminint/vue-dsfr` 8.19 → ^9.2.4 ; `@iconify/vue` → ^5.0.5 ; `@gouvfr/dsfr` reste en `~1.14.4`.
- Mettre à jour les autres dépendances des templates à leur dernière version : `chalk`, `commander` ; dans le complet, `@nuxt/test-utils` (et `.nuxtrc`), `@playwright/test`, `eslint`.
- Compléter l'outillage du template complet : `vitest`, `@vue/test-utils`, `happy-dom`, et les scripts `test:unit`, `test:e2e`, `lint`.
- **BREAKING** (projets générés) : déclarer `engines.node` à `^24.22.1 || >=26.13.0`, comme les templates Vue 3.

## Capabilities

### New Capabilities

Aucune.

### Modified Capabilities

Aucune. Mise à jour d'outillage des templates, sans changement de comportement du CLI `create-vue-dsfr` : le change est marqué `skip_specs: true`.

## Impact

- `template-nuxt4-ts-simple/package.json`.
- `template-nuxt4-ts-complet/` : `package.json`, `.nuxtrc`.
- Hors périmètre : templates Vue 3, `index.js`, configuration Nuxt (`nuxt.config.ts`, `tsconfig.json` et `_gitignore` couvrent déjà la référence).
