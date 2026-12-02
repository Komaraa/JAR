# Historique des avancées — Robot Supervisor

Journal chronologique (le plus récent en haut). Une entrée par séance de travail.
Plan de référence : [PLAN.md](PLAN.md).

Format d'une entrée :
```
## AAAA-MM-JJ — Titre court
**Phase :** N · **Branche :** nom
- Fait : …
- Appris : …
- Problèmes / décisions : …
- Prochaine étape : …
```

---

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
