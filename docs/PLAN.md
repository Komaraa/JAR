# Plan de route — Robot Supervisor

> Objectif : construire une application web de supervision d'un robot simulé
> (backend C++20 + API HTTP + persistance + petit frontend), en apprenant les
> pratiques d'une équipe professionnelle : TDD, CMake moderne, dépendances
> reproductibles, CI, revues de code, ADR, versionnage propre.

Suivi des avancées : voir [HISTORIQUE.md](HISTORIQUE.md).

---

## 1. État des lieux (audit du 2026-12-02)

### Ce qui existe

| Élément | État |
| --- | --- |
| `backend/` : classe `Robot` (nom + batterie) | ✅ 2 tests Catch2 verts (TDD démarré) |
| `backend/CMakeLists.txt` | ✅ fonctionne, mais une seule cible mélange code et tests |
| `CMakePresets.json` | ⚠️ à la racine alors que le `CMakeLists.txt` est dans `backend/`, donc le preset ne peut pas fonctionner |
| vcpkg | ⚠️ chemin du toolchain codé en dur, pas de manifeste `vcpkg.json` (mode classique) |
| `build/` | ⚠️ dernier configure en échec (`Catch2_DIR-NOTFOUND`) : générateur VS sans toolchain vcpkg. L'exe présent est un ancien build |
| ADR | ⚠️ ADR-001 contient **deux** décisions (dépendances + compilateur) ; ADR-002, ADR-003 et l'index sont vides |
| Git | ⚠️ `.vs/` est versionné (fichiers d'IDE, dont une base `.sqlite`) ; branche nommée `feature` (trop vague) |
| Qualité | ❌ pas de warnings stricts, pas de formatage automatique, pas de CI |
| Web (Drogon), SQLite, frontend | ❌ seulement envisagés dans l'ADR-001 |

### Points de code à discuter (pour apprendre, pas urgent)

- `Robot(const std::string&)` : rendre le constructeur `explicit` (évite les conversions implicites `"R2D2"` → `Robot`).
- `getBatteryLevel()` retourne `100` en dur. C'est correct en TDD (« fake it till you make it »), mais le prochain test doit forcer une vraie implémentation.
- `std::int64_t` pour un pourcentage : un type plus expressif (`int` borné, ou un type `BatteryLevel`) documente mieux l'intention.
- `sample_test.cpp` (1 + 1 == 2) n'est plus utile depuis que de vrais tests existent.

---

## 2. Principes de travail (comme en entreprise)

1. **Une branche par sujet** : `feat/robot-battery-drain`, `chore/fix-cmake-presets`, `docs/adr-002`…
2. **Petits commits** au format [Conventional Commits](https://www.conventionalcommits.org/) : `feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `build:`, `ci:`.
3. **TDD** : Red (test qui échoue), puis Green (code minimal), puis Refactor. Jamais de code de prod sans test qui le justifie.
4. **Git Flow** (choisi le 2026-12-02) : chaque branche de travail passe par une **Pull Request vers `dev`** (relire son diff, laisser la CI valider, puis merger) ; `dev` est fusionnée dans `master` uniquement lors d'une release taguée (`v0.1.0`…).
5. **ADR** pour toute décision structurante (une décision par fichier, numérotée, avec un statut).
6. **Definition of Done** d'une tâche : tests verts, build sans warning, code formaté, doc à jour, entrée dans `HISTORIQUE.md`.

---

## 3. Feuille de route par phases

Chaque phase se termine par un livrable vérifiable. Cocher au fur et à mesure.

### Phase 0 — Assainir les fondations *(1 à 2 séances)*

Concepts : CMake presets, toolchain, `.gitignore`, reproductibilité.

- [x] Retirer `.vs/` du dépôt (`git rm -r --cached .vs`) et l'ajouter au `.gitignore`
- [x] `CMakeLists.txt` racine qui fait `add_subdirectory(backend)`, pour que le preset fonctionne
- [x] Remplacer le chemin vcpkg codé en dur par `$env{VCPKG_ROOT}` dans le preset
- [x] Ajouter un manifeste `vcpkg.json` (Catch2 déclaré). ⚠️ `builtin-baseline` reporté à la Phase 3 (blocage antivirus)
- [x] Ajouter `buildPresets` et `testPresets`, puis valider le cycle : `cmake --preset msvc`, `cmake --build --preset debug`, `ctest --preset debug`
- [x] Mettre à jour le README avec ces commandes
- [x] Scinder ADR-001 en ADR-001 (vcpkg) et ADR-004 (MSVC **2026** x64) ; remplir l'index `architecture-decisions.md`
- [ ] **Toi :** `setx VCPKG_ROOT "C:\DevTools\vcpkg"`, rouvrir VS Code et vérifier que le build marche depuis l'extension CMake
- [ ] **Toi :** commit, push, puis Pull Request `chore/fix-build-setup` vers `master`

**Livrable :** un clone neuf se configure, compile et passe les tests avec 3 commandes.

### Phase 1 — Structure CMake professionnelle *(1 séance)*

Concepts : cibles, `PUBLIC`/`PRIVATE`, bibliothèque statique, séparation prod/tests.

- [ ] Créer une bibliothèque `robot_core` (src + include) ; `robot_tests` la lie
- [ ] Déplacer les tests dans `backend/tests/CMakeLists.txt` ; utiliser `catch_discover_tests()` (un test CTest par `TEST_CASE`)
- [ ] Activer les warnings stricts sur nos cibles (`/W4 /permissive-` sous MSVC, `/WX` ensuite)
- [ ] Rédiger **ADR-002 : structure des cibles CMake**

**Livrable :** `robot_core` compilable indépendamment, 0 warning.

### Phase 2 — Domaine métier en TDD *(4 à 6 séances, le cœur de l'apprentissage C++)*

Concepts : classes, `const`, `explicit`, enums, exceptions, invariants, value objects, `std::chrono`, composition.

Écrire **le test d'abord** pour chaque comportement :

- [ ] La batterie diminue quand le robot se déplace / travaille
- [ ] La batterie ne descend jamais sous 0 % et ne dépasse jamais 100 % (invariant)
- [ ] Le robot a un état : `Idle`, `Moving`, `Charging`, `Error` (`enum class`)
- [ ] Transitions d'état interdites, signalées par une exception ou un `std::expected` (C++23) / code d'erreur : **à décider dans un ADR**
- [ ] Position (x, y) et commande `moveTo` : value object `Position`
- [ ] Recharge à la station
- [ ] Simulation dans le temps : `tick(duration)` avec `std::chrono`
- [ ] `RobotFleet` : gérer plusieurs robots (conteneurs, recherche par id, `std::unordered_map`)
- [ ] Supprimer `sample_test.cpp`

**Livrable :** un modèle métier riche, ~20 tests ou plus, aucune dépendance web.

### Phase 3 — Qualité automatisée *(1 à 2 séances)*

Concepts : intégration continue, analyse statique, formatage.

- [ ] Réintroduire le `builtin-baseline` dans `vcpkg.json` (dette de la Phase 0)
- [ ] `.clang-format` + `.editorconfig` ; formater tout le code
- [ ] GitHub Actions : configure, build et test sur Windows (MSVC + vcpkg avec cache) à chaque push/PR
- [ ] Badge CI dans le README
- [ ] (Bonus) `clang-tidy`, couverture de code, build Linux/GCC

**Livrable :** chaque PR affiche un check vert ou rouge.

### Phase 4 — API HTTP *(3 à 4 séances)*

Concepts : architecture en couches, injection de dépendances, JSON, REST, tests d'intégration.

- [ ] **ADR-003 : choix du framework web** (Drogon vs Crow vs cpp-httplib : comparer puis décider)
- [ ] Nouvelle cible `robot_api` (exécutable) qui dépend de `robot_core` ; le domaine ne connaît pas HTTP
- [ ] Endpoints : `GET /robots`, `GET /robots/{id}`, `POST /robots`, `POST /robots/{id}/commands`
- [ ] Sérialisation JSON isolée dans une couche « adapter »
- [ ] Tests : unitaires sur les handlers, plus quelques tests d'intégration HTTP

**Livrable :** `curl http://localhost:8080/robots` renvoie l'état de la flotte.

### Phase 5 — Persistance *(2 séances)*

Concepts : interface abstraite (`IRobotRepository`), RAII, polymorphisme, test doubles.

- [ ] Interface de repository + implémentation en mémoire (pour les tests)
- [ ] Implémentation SQLite (RAII sur la connexion, requêtes préparées)
- [ ] ADR sur le schéma et les migrations

**Livrable :** l'état survit au redémarrage du serveur.

### Phase 6 — Frontend de supervision *(2 à 3 séances)*

- [ ] Page HTML/JS (vanilla au départ) servie par le backend : liste des robots, batterie, état
- [ ] Rafraîchissement périodique (polling, puis WebSocket en bonus)
- [ ] Boutons de commande (déplacer, recharger)

**Livrable :** un tableau de bord fonctionnel dans le navigateur.

### Phase 7 — Mise en production (bonus)

- [ ] Logs structurés, configuration par fichier ou variables d'environnement
- [ ] Dockerfile (build Linux), release taguée `v1.0.0` + CHANGELOG

---

## 4. Prochaine action concrète

**Phase 0, première tâche :** créer la branche `chore/fix-build-setup`, retirer `.vs/` du suivi git, puis faire fonctionner `cmake --preset debug` depuis la racine.
