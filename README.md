# Robot Supervisor

Tableau de supervision d'un robot simulé.

## Prérequis

- Windows x64 + **MSVC 2026** (Visual Studio ou Build Tools 2026)
- **CMake ≥ 3.22**
- **vcpkg**, avec la variable d'environnement `VCPKG_ROOT` qui pointe vers son dossier :

  ```powershell
  setx VCPKG_ROOT "C:\DevTools\vcpkg"   # puis rouvrir le terminal / VS Code
  ```

Les dépendances (Catch2…) sont déclarées dans [vcpkg.json](vcpkg.json) et installées
automatiquement au premier configure.

## Build et tests

Depuis la racine du dépôt :

```powershell
cmake --preset msvc            # configure (+ installation des dépendances vcpkg)
cmake --build --preset debug   # compile en Debug
ctest --preset debug           # lance les tests
```

## Documentation

- [Plan de route](docs/PLAN.md) · [Historique des avancées](docs/HISTORIQUE.md)
- [Décisions d'architecture (ADR)](docs/architecture/architecture-decisions.md)
