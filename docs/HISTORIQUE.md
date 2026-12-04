# Historique des avancées — Robot Supervisor

Journal chronologique (le plus récent en haut). Une entrée par séance de travail.
Plan de référence : [PLAN.md](PLAN.md).

Format d'une entrée :

```text
## AAAA-MM-JJ — Titre court

**Phase :** N · **Branche :** nom

- Fait : …
- Appris : …
- Problèmes / décisions : …
- Prochaine étape : …
```

---

## 2026-12-02 — Phase 0 : build reproductible

**Phase :** 0 · **Branche :** `chore/fix-build-setup`

- Fait :
  - `.vs/` retiré du suivi git (`git rm --cached`) ; `.gitignore` commenté, avec `CMakeUserPresets.json` ignoré.
  - `CMakeLists.txt` racine (`project`, C++20, `add_subdirectory(backend)`) ; `backend/CMakeLists.txt` ne contient plus que les cibles.
  - `vcpkg.json` (mode manifeste) ; preset basé sur `$env{VCPKG_ROOT}` ; `buildPresets` Debug et Release, plus `testPresets`.
  - Résultat : `cmake --preset msvc`, `cmake --build --preset debug` et `ctest --preset debug` passent (tests 100 % verts).
  - ADR-001 réécrite (vcpkg seul) ; nouvelle ADR-004 (MSVC 2026) ; index des ADR rempli ; README à jour.
  - `.vscode/settings.json` (local) pointe désormais sur la racine et utilise les presets.
- Appris :
  - `.gitignore` n'affecte pas les fichiers **déjà suivis** : il faut `git rm --cached`.
  - **ABI / toolset** : une bibliothèque compilée avec une STL plus récente (v145) ne se lie pas avec un projet compilé en v143 (`LNK2019 __std_…`). Toute la chaîne doit utiliser le même compilateur.
  - Changer de générateur CMake demande un cache neuf : `cmake --preset msvc --fresh`.
  - Générateur Visual Studio = multi-configuration : Debug ou Release se choisit au build (`"configuration"` dans le preset), pas au configure.
- Problèmes / décisions :
  - Décision (toi) : passage à **MSVC 2026**, voir ADR-004.
  - Décision (toi) : `builtin-baseline` retiré temporairement (vcpkg bloqué par un verrou de fichier, probablement l'antivirus). Dette notée pour la Phase 3.
  - Le dossier `build/` contient encore l'ancien build à sa racine : sans danger (ignoré par git), supprimable à la main.
- Suite (fait par toi) : `VCPKG_ROOT` défini avec `setx` ; cycle configure, build et test validé ; commit `build: …` ; **PR `chore/fix-build-setup` → `dev` mergée**.
- Appris (Git et GitHub) :
  - Chemin absolu propre à la machine : variable d'environnement (`setx`) ou fichier ignoré. Chemin dans le dépôt : relatif (`${sourceDir}`, `${CMAKE_CURRENT_SOURCE_DIR}`).
  - `git push <remote> <branche>` : le premier argument est le dépôt distant (`origin`), pas la branche cible. `push` copie, il ne fusionne jamais : la fusion passe par une PR.
  - `git config user.email` (identité dans les commits) ≠ compte GitHub connecté.
  - « must be a collaborator » : un reviewer ou assignee sans droits sur le dépôt.
- Décision (toi) : **Git Flow** (PR vers `dev`, puis `dev` → `master` aux releases) ; MVC et SOLID annoncés dans le README (ADR à rédiger).
- Prochaine étape : CI minimale (GitHub Actions), avancée avant la Phase 1.

## 2026-12-02 — Audit du projet et plan de route

**Phase :** 0 (préparation) · **Branche :** `feature`

- Fait : audit complet du dépôt ; création de `docs/PLAN.md` (7 phases) et de ce journal.
- Constats :
  - Tests verts (3 assertions / 3 test cases), mais avec un exécutable issu d'un ancien build.
  - Dernier configure CMake en échec : `Catch2_DIR-NOTFOUND` (générateur Visual Studio lancé sans le toolchain vcpkg).
  - `CMakePresets.json` à la racine alors que `CMakeLists.txt` est dans `backend/`.
  - `.vs/` versionné par erreur ; ADR-002, ADR-003 et l'index vides ; ADR-001 contient deux décisions.
- Prochaine étape : Phase 0, réparer le build reproductible (preset + vcpkg manifest) et nettoyer git.

## 2026-11-28 — Premier cycle TDD

**Phase :** 2 (amorce) · **Branche :** `feature` · commit `1d04daa`

- Fait : classe `Robot` (nom, batterie fixée à 100) ; 2 tests Catch2 ; CMake + preset ; ADR-001 (vcpkg, MSVC x64).

## 2026-11-25 — Initialisation du dépôt

**Branche :** `master` · commit `28deefb`
- Fait : `.gitattributes`, `.gitignore`, `README.md`.
