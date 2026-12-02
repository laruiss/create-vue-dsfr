# Proposal

## Why

Les templates Vue 3 (`template-vue3-ts-simple`, `template-vue3-ts-complet`) ont pris du retard sur l'outillage que génère désormais create-vue (référence : projet `vue-init-vite8`, Vite 8.4, Vitest 5, Node 26, TypeScript servi par `typescript-native-bridge`). VueDsfr a par ailleurs publié une version majeure 9. Un projet généré aujourd'hui part donc avec des dépendances en retard, dont certaines majeures.

## What Changes

- Aligner toutes les dépendances communes avec `vue-init-vite8` dans les deux templates (vue, vue-router, pinia, vite, `@vitejs/plugin-vue`, eslint et plugins, oxlint, vue-tsc, `npm-run-all2`, `@types/node`, Playwright, jsdom, `@vue/test-utils`…).
- **BREAKING** (projets générés) : Vitest 4 → 5 dans le template complet.
- **BREAKING** (projets générés) : `@gouvminint/vue-dsfr` 8.19 → 9.2.4 (dernière version) ; `@iconify/vue` → 5.0.5 (dernière version) ; `@gouvfr/dsfr` reste en `~1.14.4`.
- **BREAKING** (projets générés) : Node 26 comme base — `@tsconfig/node24` → `@tsconfig/node26`, `engines.node` → `^24.22.1 || >=26.13.0`.
- Suppression du bloc `volta` du template simple : le choix d'un gestionnaire de versions Node revient à l'équipe du projet généré, pas au générateur.
- TypeScript : `typescript ~7.0.2` remplacé par `npm:typescript-native-bridge`, **version figée** (`6.0.3-bridge.19.tsgo.7.0.2`), avec l'`overrides` correspondant.
- Configuration reprise de create-vue : `allowImportingTsExtensions` dans `tsconfig.node.json`, import `./vite.config.ts` dans `vitest.config.ts`, réglages VS Code `js/ts.tsdk.*`, entrées `.gitignore` manquantes.
- Suppression de oxfmt et prettier du template simple (script `format`, `.oxfmtrc.json`, `oxfmt`, `eslint-config-prettier`, `skipFormatting`).

## Capabilities

### New Capabilities

Aucune.

### Modified Capabilities

Aucune. Il s'agit d'une mise à jour d'outillage des templates : le CLI `create-vue-dsfr` et la structure des projets générés ne changent pas. Le changement est marqué `skip_specs: true`.

## Impact

- `template-vue3-ts-simple/` : `package.json`, `tsconfig.node.json`, `eslint.config.ts`, `.oxfmtrc.json` (supprimé), `.vscode/settings.json`, `_gitignore`.
- `template-vue3-ts-complet/` : `package.json`, `tsconfig.node.json`, `vitest.config.ts`, `.vscode/settings.json`, `_gitignore`.
- Hors périmètre : templates Nuxt, `index.js`, dépendances du CLI lui-même.
- Les utilisateurs des projets générés devront disposer de Node ≥ 24.22.1 (ou ≥ 26.13.0).
