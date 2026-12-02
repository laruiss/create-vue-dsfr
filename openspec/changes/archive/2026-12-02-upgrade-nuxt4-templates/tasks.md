# Tasks

## 1. Template simple

- [x] 1.1 Dans `template-nuxt4-ts-simple/package.json`, passer `nuxt` à ^4.7.1, `vue` à ^3.5.46, `vue-router` à ^5.6.1, `@gouvminint/vue-dsfr` à ^9.2.4, `@iconify/vue` à ^5.0.5, `chalk` à ^6.0.1, `commander` à ^15.1.0 (`@gouvfr/dsfr` reste en ~1.14.4) ; vérifier que les versions communes sont identiques à `nuxt-init-4/package.json` et que les autres correspondent à `npm view <paquet> version`
- [x] 1.2 Ajouter `engines.node` `^24.22.1 || >=26.13.0` ; vérifier que le JSON est valide et qu'il n'y a pas de bloc `volta`

## 2. Template complet

- [x] 2.1 Appliquer les mêmes versions qu'en 1.1, plus `@nuxt/test-utils` ^4.4.0, `@playwright/test` ^1.65.2 et `eslint` ^10.16.0, et le même `engines.node` ; vérifier comme en 1.1
- [x] 2.2 Mettre `setups.@nuxt/test-utils` à `4.4.0` dans `.nuxtrc` ; vérifier qu'il correspond à la version de `@nuxt/test-utils` installée dans un projet généré
- [x] 2.3 Ajouter `vitest` ^5.1.2, `@vue/test-utils` ^2.6.0, `happy-dom` ^21.0.4 et les scripts `test:unit` (`vitest`), `test:e2e` (`playwright test`) et `lint` (`eslint . --fix --cache`) ; vérifier que le JSON est valide et que les scripts sont présents

## 3. Vérification sur projets générés

- [x] 3.1 Générer un projet `nuxt4-ts-simple` avec le CLI local dans le scratchpad, puis lancer `npm i` et `npm run build` ; les deux doivent passer sans `EBADENGINE` sous Node 26.14. En cas de rupture due à vue-dsfr 9, corriger les sources du template et relancer
- [x] 3.2 Générer un projet `nuxt4-ts-complet`, puis lancer `npm i`, `npm run build`, `npm run lint`, `npm run test:unit -- --run` et `npm run test:e2e` ; tout doit passer. Corriger les sources du template en cas de rupture (vue-dsfr 9, Vitest 5, erreurs de lint légitimes) et relancer
- [x] 3.3 Vérifier qu'aucune des commandes de 3.1 et 3.2 ne modifie de fichier suivi dans les projets générés (`git status` propre, hors `package-lock.json`)

## Workflow follow-up

- Commiter selon les conventions, pousser `chore/upgrade-nuxt4-templates-48` et ouvrir la PR vers `develop` (`closes #48`).
- Archiver le change.
