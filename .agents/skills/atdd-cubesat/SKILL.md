---
name: atdd-cubesat
description: >-
  Procédure ATDD (Acceptance Test-Driven Development) spécifique au projet Station Sol
  CubeSat 3U (Playwright E2E + tests unitaires node --test + Vanilla JS ES Modules).
  Utiliser ce skill dès que l'utilisateur demande une nouvelle fonctionnalité, une
  évolution du parseur/UI de télémétrie, un critère d'acceptation ou une correction de bug.
---

# Workflow ATDD — Station Sol CubeSat 3U

Appliquer systématiquement la double boucle ATDD (tests d'acceptation Playwright à l'extérieur, tests unitaires `node --test` à l'intérieur).

## Étape 1 — Discuss : Spécifier les critères d'acceptation

1. Reformuler le besoin en scénarios **Given / When / Then** à l'aide du modèle [acceptance-spec-template.md](./references/acceptance-spec-template.md).
2. Couvrir :
   - Le comportement observable côté opérateur (`#pass-status`, `#feedback`, `#telemetry-rows`).
   - Les cas nominaux (trames `v1`/`v2`, élévation `>= 15°`) et les cas limites/erreurs (`BAT < 20`, `TEMP > 45`, trames mal formées ou incomplètes, élévation `< 15°`).
3. En cas d'ambiguïté fonctionnelle (ex. format de trame, message d'alerte ou règle métier), clarifier avec l'utilisateur avant d'écrire les tests.

## Étape 2 — Distill (Red) : Écrire le test d'acceptation Playwright

1. Ajouter ou mettre à jour un scénario dans `tests/e2e/station.spec.js` (ou un nouveau `tests/e2e/*.spec.js`).
2. Exécuter les tests E2E avant toute modification applicative dans `src/` :
   `npm run test:e2e`
3. Vérifier que le nouveau scénario échoue bien sur l'assertion fonctionnelle attendue.

## Étape 3 — Develop (Green) : Boucle interne unitaires + implémentation

1. Pour toute règle métier ou fonction pure (`parseTelemetryFrame`, `evaluatePassWindow`, nouvelles fonctions dans `src/telemetry.js`), ajouter d'abord des tests unitaires dans `tests/unit/*.test.js` avec `node:test` et `node:assert/strict`, puis exécuter :
   `npm run test:unit`
2. Implémenter le code minimal dans `src/` (ES Modules natifs, aucun bundler, imports relatifs dans `src/`).
3. Réexécuter `npm run test:unit` puis `npm run test:e2e` jusqu'au passage au vert.

## Étape 4 — Refactor & Demo : Validation finale

1. Refactoriser la duplication éventuelle dans `src/` et `tests/` en gardant des fonctions courtes et lisibles.
2. Lancer la suite complète après la dernière édition :
   `npm run test:unit; npm run test:e2e` (ou `npm test`)
3. Vérifier que tous les tests passent sans `test.skip` ni `.only`, et vérifier `git status` pour ne laisser aucun artefact (`playwright-report/`, `test-results/`).
