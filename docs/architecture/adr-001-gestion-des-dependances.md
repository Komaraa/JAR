# ADR-001 — Gestion des dépendances

- **Date :** 2026-11-25 (révisée le 2026-12-02)
- **Statut :** Acceptée

## Contexte

Le projet Robot Supervisor utilise, ou utilisera, plusieurs bibliothèques externes :

- Catch2 (tests)
- un framework web (voir ADR-003)
- SQLite (persistance)

Nous souhaitons éviter de gérer les dépendances à la main et obtenir des builds
reproductibles, sur le poste du développeur comme en CI.

## Décision

Utiliser **vcpkg en mode manifeste** :

- les dépendances sont déclarées dans `vcpkg.json` à la racine du dépôt ;
- vcpkg est localisé via la variable d'environnement `VCPKG_ROOT` (aucun chemin
  écrit en dur dans `CMakePresets.json`) ;
- les paquets sont installés automatiquement au configure CMake, dans
  `build/<preset>/vcpkg_installed`.

## Conséquences

Positives :

- intégration simple avec CMake (`toolchainFile` dans le preset) ;
- liste des dépendances versionnée avec le code ;
- compatible GitHub Actions.

Négatives :

- chaque développeur doit installer vcpkg et définir `VCPKG_ROOT` ;
- premier configure plus long (compilation des dépendances).

## Dette technique connue

Le `builtin-baseline`, qui fige les versions des dépendances, est **retiré pour
l'instant** : sur le poste de développement, vcpkg échoue à extraire l'historique
des versions (`rename_or_delete … being used by another process`, probablement
l'antivirus). À réintroduire en Phase 3 (CI).
