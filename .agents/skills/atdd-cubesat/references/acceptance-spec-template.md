# Modèle de spécification ATDD — CubeSat Ground

## Fonctionnalité : <Nom de la fonctionnalité>

### Scénario 1 : <Cas nominal>
- **Given** la station sol est ouverte sur `/` (élévation par défaut `22°`)
- **When** l'opérateur saisit `<trame ou action>` et soumet le formulaire
- **Then** `#feedback` affiche `<message attendu>` et `#telemetry-rows` contient `<lignes/valeurs attendues>`

### Scénario 2 : <Cas d'alerte / erreur / limite>
- **Given** <état initial de l'interface ou de la fenêtre de passage>
- **When** <action ou trame invalide/critique>
- **Then** <comportement observable attendu sur #feedback, #pass-status ou #telemetry-rows>

## Vérification ATDD
- [ ] Scénario Playwright ajouté dans `tests/e2e/` et observé en échec (Red)
- [ ] Tests unitaires `node:test` ajoutés dans `tests/unit/` si logique métier dans `src/telemetry.js`
- [ ] Implémentation statique ES Modules dans `src/` (compatible GitHub Pages)
- [ ] `npm run test:unit` et `npm run test:e2e` verts après la dernière modification
