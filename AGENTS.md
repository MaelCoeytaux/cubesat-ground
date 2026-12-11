# AGENTS.md — Station Sol CubeSat 3U (`cubesat-ground`)

Ce fichier définit les règles de développement, les conventions techniques et le workflow **ATDD** pour le dépôt `https://github.com/MaelCoeytaux/cubesat-ground`.

## 1. Vue d'ensemble du projet

Application web statique (**Vanilla JS / ES Modules**, HTML5, CSS3) simulant la station sol d'un CubeSat 3U (fenêtre de passage, décodage de trames `v1`/`v2`, alertes et journal de télémétrie) :

- `src/index.html`, `src/styles.css`, `src/app.js`, `src/telemetry.js` : code applicatif servi statiquement **sans bundler ni étape de compilation** (déployé tel quel sur GitHub Pages).
- `tests/unit/*.test.js` : tests unitaires natifs Node.js (`node:test` + `node:assert/strict`).
- `tests/e2e/*.spec.js` : tests fonctionnels de bout en bout avec **Playwright** (`@playwright/test`, `playwright.config.js`, serveur local `http-server src -p 4173 -c-1`).
- `.github/workflows/ci-cd.yml` : pipeline CI/CD GitHub Actions (`test-and-verify` puis `deploy-pages` sur `main`).

## 2. Outillage et environnement

### Stack du projet (`package.json` & CI)
- **Runtime requis** : Node.js `>= 22` (la CI exécute Node `24`) et `npm`.
  - Si `node`/`npm` n'est pas encore installé sur le poste Windows local, le signaler avant d'exécuter les scripts npm.
- **Commandes du projet** :
  - `npm ci` : installation reproductible des dépendances (`@playwright/test`, `http-server`).
  - `npm start` : démarre le serveur local sur `http://127.0.0.1:4173`.
  - `npm run test:unit` : exécute `node --test tests/unit/*.test.js`.
  - `npm run test:e2e` : exécute `playwright test` (démarre automatiquement `npx http-server src -p 4173 -c-1`).
  - `npm test` : enchaîne `test:unit` puis `test:e2e`.

### Poste local Windows & Git
- **Shell** : Windows PowerShell 5.1 (enchaîner les commandes avec `;`, ne pas utiliser `&&` ni `||` directement dans PowerShell).
- **Node.js local** : installé via `fnm` (`v24.24.0` dans `%APPDATA%\fnm\node-versions\v24.24.0\installation`). Sous PowerShell 5.1, préférer `npm.cmd` / `npx.cmd` si l'exécution de scripts `.ps1` est restreinte, et définir `$env:NODE_OPTIONS = "--use-system-ca"` pour les téléchargements HTTPS (`npm ci`, `npx playwright install`).
- **Git** : `Git.MinGit` avec Git Credential Manager (`origin` → `https://github.com/MaelCoeytaux/cubesat-ground.git`). Si `git` n'est pas dans le `PATH` d'une session déjà ouverte, utiliser `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Git.MinGit_Microsoft.Winget.Source_8wekyb3d8bbwe\cmd\git.exe`.

## 3. Méthodologie obligatoire : ATDD

Tout ajout de fonctionnalité ou correction de bug suit la boucle **ATDD (Acceptance Test-Driven Development)** en s'appuyant sur le skill `.agents/skills/atdd-cubesat/SKILL.md` :

1. **Spécifier (Discuss)** : Définir les critères d'acceptation en **Given / When / Then** du point de vue opérateur (UI, feedback, journal, alertes, fenêtre de passage) avant d'écrire du code.
2. **Test d'acceptation rouge d'abord (Distill — Red)** : Écrire le test fonctionnel dans `tests/e2e/*.spec.js` (Playwright) avant l'implémentation. L'exécuter et vérifier qu'il échoue sur le comportement manquant (et non sur un problème de sélecteur cassé ou d'environnement).
3. **Boucle interne TDD & Implémentation (Develop — Green)** :
   - Écrire/compléter les tests unitaires dans `tests/unit/*.test.js` pour toute logique pure (`src/telemetry.js`).
   - Implémenter le strict nécessaire dans `src/` en JavaScript ES Modules pur, compatible navigateur sans build.
4. **Refactorisation & Validation complète (Demo — Refactor)** :
   - Nettoyer le code et les tests sans dupliquer de logique.
   - Exécuter `npm run test:unit` et `npm run test:e2e` après la dernière modification : **100 % des tests doivent passer sans test ignoré ni assertion assouplie**.

## 4. Garde-fous d'architecture et CI/CD

- **Compatibilité GitHub Pages** : tout fichier importé par `src/index.html` ou `src/app.js` doit résider dans `src/` (chemins relatifs `./...`) et fonctionner en ES Modules natifs sans transpilateur.
- **Sélecteurs et accessibilité UI** : préserver les identifiants/rôles existants (`#elevation-input`, `#pass-status`, `#telemetry-form`, `#telemetry-input`, `#feedback`, `#telemetry-rows`) utilisés par les tests Playwright, sauf évolution explicite des critères d'acceptation.
- **Hygiène Git** : ne jamais commiter `node_modules/`, `playwright-report/`, `test-results/` ni de secrets. Ne pas contourner ni désactiver les vérifications de `.github/workflows/ci-cd.yml`.
