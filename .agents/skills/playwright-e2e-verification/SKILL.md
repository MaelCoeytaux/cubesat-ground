---
name: playwright-e2e-verification
description: >-
  Exécute, débogue et maintient les tests fonctionnels Playwright et le serveur
  statique local de cubesat-ground (http://127.0.0.1:4173). Utiliser ce skill
  pour lancer les tests E2E, diagnostiquer un échec Playwright ou préparer les
  sélecteurs des tests d'acceptation ATDD.
---

# Vérification E2E Playwright (`cubesat-ground`)

## 1. Prérequis locaux

1. Vérifier que Node.js `>= 22` et `npm` sont disponibles (`node -v; npm.cmd -v`).
   - Sur ce poste Windows, Node `v24.24.0` est installé via `fnm` (`%APPDATA%\fnm\node-versions\v24.24.0\installation`). Sous PowerShell 5.1, utiliser `npm.cmd` / `npx.cmd` si l'exécution des scripts `.ps1` est bloquée.
2. Si `node_modules/` n'existe pas encore, installer les dépendances exactes (avec le magasin de certificats système Windows si besoin) :
   `$env:NODE_OPTIONS = "--use-system-ca"; npm.cmd ci`
3. Si le navigateur Chromium de Playwright n'est pas installé localement :
   `$env:NODE_OPTIONS = "--use-system-ca"; npx.cmd playwright install --only-shell chromium`

## 2. Configuration et lancement

- Configuration dans `playwright.config.js` :
  - Dossier des specs : `./tests/e2e`
  - `baseURL` : `http://127.0.0.1:4173`
  - `webServer` : `npx http-server src -p 4173 -c-1` (`reuseExistingServer: !process.env.CI`)
- Lancer tous les E2E :
  `npm run test:e2e`
- Lancer un fichier ou test ciblé pendant la boucle ATDD :
  `npx playwright test tests/e2e/station.spec.js`

## 3. Conventions de sélecteurs dans `src/index.html`

Privilégier des sélecteurs stables et alignés avec l'existant :
- Rôles accessibles (`getByRole("heading", ...)`, `role="status"`)
- Identifiants métier existants : `#elevation-input`, `#pass-status`, `#telemetry-form`, `#telemetry-input`, `#feedback`, `#telemetry-rows`

## 4. Nettoyage après échec

- En cas d'échec, consulter `playwright-report/` ou `test-results/` pour le diagnostic, puis s'assurer qu'ils restent ignorés par Git (`.gitignore`).
