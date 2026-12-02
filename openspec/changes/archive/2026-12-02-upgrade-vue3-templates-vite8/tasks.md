# Tasks

## 1. Template simple — dépendances

- [x] 1.1 Dans `template-vue3-ts-simple/package.json`, aligner chaque dépendance commune sur la version exacte de `vue-init-vite8` (vue, vue-router, vite, `@vitejs/plugin-vue`, `@tsconfig/node26`, `@types/node`, eslint, `eslint-plugin-oxlint`, `eslint-plugin-vue`, `vue-eslint-parser`, oxlint, vue-tsc, `npm-run-all2`, `@vue/eslint-config-typescript`, `@vue/tsconfig`, jiti, `vite-plugin-vue-devtools`) ; vérifier en comparant avec `vue-init-vite8/package.json` que plus aucun range commun ne diffère
- [x] 1.2 Passer `@gouvminint/vue-dsfr` à `^9.2.4` et `@iconify/vue` à `^5.0.5`, garder `@gouvfr/dsfr` en `~1.14.4` ; vérifier avec `npm view` que ce sont les dernières versions
- [x] 1.3 Remplacer `typescript` par `npm:typescript-native-bridge@6.0.3-bridge.19.tsgo.7.0.2` et ajouter `"overrides": { "typescript": "$typescript" }` ; vérifier qu'aucun `@latest` ne figure dans le fichier
- [x] 1.4 Passer `engines.node` à `^24.22.1 || >=26.13.0` et supprimer le bloc `volta` ; vérifier que `grep -rn volta template-vue3-ts-*` ne renvoie plus rien

## 2. Template simple — suppression de oxfmt/prettier et configuration

- [x] 2.1 Retirer le script `format` ainsi que les dépendances `oxfmt` et `eslint-config-prettier`, supprimer `.oxfmtrc.json`, retirer `skipFormatting` de `eslint.config.ts` ; vérifier que `grep -rn "oxfmt\|prettier" template-vue3-ts-simple --exclude-dir=node_modules` ne remonte plus que les commentaires des `.d.ts` et les motifs de `.vscode/settings.json`
- [x] 2.2 Dans `tsconfig.node.json`, étendre `@tsconfig/node26/tsconfig.json` et ajouter `allowImportingTsExtensions: true` ; vérifier en comparant avec `vue-init-vite8/tsconfig.node.json` (diff vide)
- [x] 2.3 Ajouter `js/ts.tsdk.path` et `js/ts.tsdk.promptToUseWorkspaceVersion` dans `.vscode/settings.json`, et `__screenshots__/`, `*.timestamp-*-*.mjs` et `!.vscode/settings.json` dans `_gitignore` ; vérifier que le JSON reste valide et que les entrées sont présentes

## 3. Template complet — dépendances et configuration

- [x] 3.1 Dans `template-vue3-ts-complet/package.json`, aligner chaque dépendance commune sur `vue-init-vite8`, y compris `vitest ^5.1.2`, pinia, `@playwright/test`, `eslint-plugin-playwright`, `@vitest/eslint-plugin`, jsdom, `@vue/test-utils`, `@tsconfig/node26` et `@types/node` ; vérifier en comparant avec `vue-init-vite8/package.json` que plus aucun range commun ne diffère
- [x] 3.2 Appliquer les mêmes versions DSFR (`vue-dsfr ^9.2.4`, `@iconify/vue ^5.0.5`, `@gouvfr/dsfr ~1.14.4`), le bridge TypeScript figé avec son `overrides` et le nouvel `engines.node` ; vérifier qu'aucun `@latest` ne figure dans le fichier
- [x] 3.3 Mettre à jour `tsconfig.node.json` (node26 et `allowImportingTsExtensions`) et importer `./vite.config.ts` dans `vitest.config.ts` ; vérifier que `tsconfig.node.json` est identique à la référence
- [x] 3.4 Mettre à jour `.vscode/settings.json` (`js/ts.tsdk.*`) et `_gitignore` (`__screenshots__/`, `*.timestamp-*-*.mjs`, `test-results/`, `playwright-report/`, `!.vscode/settings.json`) ; vérifier que le JSON reste valide et que les entrées sont présentes

## 4. Vérification sur projets générés

- [x] 4.1 Générer un projet `vue3-ts-simple` avec le CLI local dans le scratchpad, puis lancer `npm i`, `npm run build` et `npm run lint` ; tout doit passer sans erreur. En cas de rupture due à vue-dsfr 9, corriger les sources du template et relancer
- [x] 4.2 Générer un projet `vue3-ts-complet`, puis lancer `npm i`, `npm run build`, `npm run lint`, `npm run test:unit -- --run` et `npm run test:e2e` (chromium au minimum) ; tout doit passer. Corriger le template si vue-dsfr 9 ou Vitest 5 cassent quelque chose
- [x] 4.3 Recopier dans les templates les `src/auto-imports.d.ts`, `src/components.d.ts` et `.eslintrc-auto-import.json` régénérés par les builds ; vérifier qu'un second `build` dans un projet neuf ne modifie plus ces fichiers

## Workflow follow-up

- Créer la branche depuis `develop`, commiter selon les conventions (`chore: ⬆️ …`) et ouvrir la PR vers `develop`.
- Archiver le change une fois la PR fusionnée.
