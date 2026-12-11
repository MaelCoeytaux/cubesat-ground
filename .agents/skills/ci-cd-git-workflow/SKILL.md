---
name: ci-cd-git-workflow
description: >-
  Procédure Git, GitHub et vérification CI/CD pour le dépôt MaelCoeytaux/cubesat-ground
  (.github/workflows/ci-cd.yml, MinGit sous Windows, déploiement GitHub Pages de src/).
  Utiliser ce skill pour commiter, synchroniser avec origin/main ou vérifier la
  compatibilité avec la pipeline GitHub Actions.
---

# Workflow Git & CI/CD (`MaelCoeytaux/cubesat-ground`)

## 1. Outil Git sous Windows

- Utiliser `git`, ou si `git` n'est pas encore dans le `PATH` de la session :
  `& "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Git.MinGit_Microsoft.Winget.Source_8wekyb3d8bbwe\cmd\git.exe"`
- Vérifier que `origin` pointe vers `https://github.com/MaelCoeytaux/cubesat-ground.git`.
- Avant un premier commit sur ce poste, vérifier `git config user.name` et `git config user.email`.

## 2. Contrôles avant commit / push

1. Vérifier que les tests unitaires et E2E passent localement (`npm run test:unit; npm run test:e2e`), car tout échec dans `test-and-verify` bloque `deploy-pages` sur `main`.
2. Vérifier que l'application dans `src/` reste 100 % statique : le job `deploy-pages` empaquette uniquement le dossier `src/` (`actions/upload-pages-artifact`).
3. Inspecter `git status` pour exclure tout artefact local (`node_modules/`, `playwright-report/`, `test-results/`).

## 3. Synchronisation avec `origin/main`

1. Récupérer les mises à jour : `git fetch origin`
2. Intégrer sans merge inutile : `git pull --rebase origin main`
3. Pousser les commits validés : `git push origin main`
4. En cas d'expiration d'authentification GitHub : `git credential-manager github login --device --no-ui`.
