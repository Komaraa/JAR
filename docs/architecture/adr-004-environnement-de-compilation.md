# ADR-004 — Environnement de compilation

- **Date :** 2026-12-02
- **Statut :** Acceptée. Remplace la décision « MSVC 2022 x64 » initialement
  rédigée dans ADR-001 le 2026-11-25.

## Contexte

La décision initiale était de compiler en x64 avec MSVC 2022. Le poste de
développement dispose de **Build Tools 2022 (v143)** et de **Build Tools 2026 (v145)**.

vcpkg compile les dépendances avec la chaîne la plus récente qu'il trouve (v145).
Le projet, généré avec « Visual Studio 17 2022 », compilait en v143. Résultat :
erreurs de link `LNK2019` (symboles internes de la STL, comme
`__std_find_last_not_ch_pos_1`, absents de la STL v143).

**Règle :** les dépendances et le projet doivent être compilés avec la même chaîne
de compilation, ou une chaîne compatible.

## Décision

- Compilateur : **MSVC 2026 (toolset v145), x64**.
- Générateur CMake : **« Visual Studio 18 2026 »** (multi-configuration :
  Debug et Release dans le même dossier de build).
- Triplet vcpkg : `x64-windows`.

Option écartée : rester sur MSVC 2022 en forçant vcpkg en v143 avec un
« overlay triplet ». Cette option demande plus de configuration et recompile
toutes les dépendances, sans bénéfice pour un projet neuf.

## Conséquences

- Le générateur Visual Studio ne nécessite **pas** de console « Developer Command
  Prompt » (contrairement à Ninja).
- La CI devra utiliser une image Windows disposant de MSVC v145.
