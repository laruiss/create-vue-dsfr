# Design

## Context

La référence est `vue-init-vite8` (projet create-vue à jour, commit `33bf17c`). Hors dépendances DSFR et auto-import, la configuration des templates Vue 3 en est très proche. Les écarts sont concentrés dans `package.json`, `tsconfig.node.json`, `vitest.config.ts`, `.vscode/settings.json` et `_gitignore`. Fichiers identiques à la référence, à ne pas toucher : `.oxlintrc.json`, `tsconfig.app.json`, `tsconfig.vitest.json`, `playwright.config.ts`, `.editorconfig`, `env.d.ts`.

Seules VueDsfr est réellement utilisée dans les sources des templates : `DsfrHeader`, `DsfrButton`, `VIcon`, `useScheme`, `useTabs`, via le resolver et le preset de `@gouvminint/vue-dsfr/meta`, et les styles via `@gouvminint/vue-dsfr/styles`.

## Goals / Non-Goals

**Goals:**

- Versions des dépendances communes identiques à `vue-init-vite8`.
- Projets générés reproductibles : aucune dépendance en `@latest`.
- Template simple sans formateur dédié, cohérent avec le complet.

**Non-Goals:**

- Templates Nuxt et dépendances du CLI.
- Uniformiser le style de code du `vite.config.ts` du template complet (guillemets doubles, points-virgules).
- Adopter `@gouvfr/dsfr` 1.15.

## Decisions

### Versions : copier celles de `vue-init-vite8`

Pour chaque dépendance présente à la fois dans un template et dans `vue-init-vite8`, reprendre exactement le range de la référence, y compris le préfixe `^` ou `~` (`oxlint` et `eslint-plugin-oxlint` en `~1.96.0`, `eslint-plugin-vue` en `~10.13.0`). Les dépendances propres au template simple suivent la même règle : il ne reçoit pas les dépendances de test (Vitest, Playwright, jsdom…) de la référence.
*Alternative écartée* : `npm-check-updates` sur chaque template. Les versions dériveraient de la référence, que l'utilisateur a validée, notamment pour Vitest 5.

### Dépendances DSFR

- `@gouvminint/vue-dsfr` `^9.2.4`, `@iconify/vue` `^5.0.5` (dernières versions).
- `@gouvfr/dsfr` reste en `~1.14.4`. C'est aussi ce dont dépend vue-dsfr 9.2.x, ce qui évite deux copies du DSFR dans `node_modules`.
- `unplugin-auto-import` `^21.1.0` et `unplugin-vue-components` `^32.1.0` sont déjà à leur dernière version : pas de changement.

### TypeScript : bridge figé

`"typescript": "npm:typescript-native-bridge@6.0.3-bridge.19.tsgo.7.0.2"`, plus `"overrides": { "typescript": "$typescript" }`. Le bridge expose l'API JS de TypeScript (dont ont besoin `vue-tsc` et `@vue/eslint-config-typescript`) avec la vérification de types de tsgo. L'`overrides` force toutes les dépendances transitives sur ce même paquet.
*Alternative écartée* : `@latest` comme create-vue. Un template doit produire le même arbre de dépendances d'un jour à l'autre, et le bridge publie fréquemment des versions de pré-série.

### Node 26

- `@tsconfig/node24` est remplacé par `@tsconfig/node26` `^26.0.2`, et `extends` de `tsconfig.node.json` est mis à jour en conséquence.
- `@types/node` `^26.6.11`.
- `engines.node` : `^24.22.1 || >=26.13.0`. La référence porte `>=24.22.1 || >=26.13.0`, dont la seconde branche est redondante (la première accepte déjà Node 26.0 à 26.12) ; le `^` limite la branche 24 à la LTS 24 et impose Node ≥ 26.13.0 en 26.
- Bloc `volta` supprimé du template simple ; le complet n'en a pas. Épingler une version de Node via Volta (ou `.nvmrc`, `.node-version`…) est une décision d'équipe que le générateur ne doit pas imposer ; `engines` suffit à exprimer la contrainte.
  *Alternative écartée* : le passer en `26.14.0` et l'ajouter au complet pour cohérence.

### Version plancher de vue-dsfr : 9.2.4

`@gouvminint/vue-dsfr` est requis en `^9.2.4`, et les `main.ts` gardent l'import `@gouvminint/vue-dsfr/styles`. Avec le bridge TypeScript, les imports à effet de bord sont vérifiés (TS2882) : jusqu'à 9.2.3, l'export `./styles` n'avait pas de types et faisait échouer le type-check. La 9.2.4 déclare ces types.
*Alternatives écartées* : importer `@gouvminint/vue-dsfr/dist/vue-dsfr.css` (contournement appliqué temporairement, abandonné une fois la correction publiée) ; `declare module` dans `env.d.ts` ; désactiver `noUncheckedSideEffectImports`.

### Imports avec extension `.ts`

`allowImportingTsExtensions: true` dans `tsconfig.node.json`, et `import viteConfig from './vite.config.ts'` dans `vitest.config.ts` (template complet), comme create-vue.

### Suppression de oxfmt et prettier (template simple)

Sont retirés : le script `format`, les dépendances `oxfmt` et `eslint-config-prettier`, le fichier `.oxfmtrc.json`, ainsi que l'import et l'usage de `skipFormatting` dans `eslint.config.ts`. Le fichier `eslint.config.ts` redevient alors celui de la référence, sans les blocs Vitest et Playwright.
Sont conservés :

- les commentaires `/* prettier-ignore */` et `/* oxfmt-ignore */` des `.d.ts`, qu'unplugin génère ;
- les motifs `.oxfmt*` et `.prettier*` du regroupement de fichiers VS Code, présents aussi dans la référence.

### VS Code et `.gitignore`

- `.vscode/settings.json` : ajouter `js/ts.tsdk.path` et `js/ts.tsdk.promptToUseWorkspaceVersion`, pour que l'éditeur utilise le TypeScript du projet, c'est-à-dire le bridge. Les réglages propres à VueDsfr restent.
- `_gitignore` : ajouter `__screenshots__/`, `*.timestamp-*-*.mjs` et `!.vscode/settings.json` dans les deux templates, ainsi que `test-results/` et `playwright-report/` dans le complet.

## Risks / Trade-offs

- **vue-dsfr 9 (majeure)** : changements cassants possibles sur les composants ou composables utilisés. → On le vérifie en générant chaque template, puis en lançant `build`, `type-check` et `test:unit`. Si ça casse, on adapte les sources des templates dans ce même changement.
- **Vitest 5 (majeure)** : le preset `'vitest'` d'`unplugin-auto-import` et `@vitest/eslint-plugin` pourraient être incompatibles. L'utilisateur a validé la version. → On le vérifie avec `test:unit` et `lint` sur le template complet.
- **Bridge figé** : il faudra le monter à la main lors des prochaines mises à jour. → C'est un compromis accepté au profit de la reproductibilité.
- **`.d.ts` générés** (`auto-imports.d.ts`, `components.d.ts`) : ils seront régénérés au premier `dev` ou `build`. → Commiter la version régénérée pour éviter un diff dès la première exécution dans un projet neuf.
- **Template simple sans formateur** : il ne reste que les règles de style d'ESLint et d'oxlint. → C'est le choix explicite de l'utilisateur.

## Migration Plan

Les projets déjà générés ne sont pas concernés. Seuls les nouveaux projets bénéficient du changement, à partir de la prochaine version du CLI publiée par release-please.
