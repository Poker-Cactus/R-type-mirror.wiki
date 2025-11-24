# Wiki R-Type

Bienvenue sur la documentation du projet R-Type - Un moteur de jeu multi-joueurs basé sur l'architecture ECS.

## 📚 Table des Matières

### Pour Commencer
- **[Guide de Démarrage](HOW_TO_START.md)** - Installation et compilation du projet
- **[Architecture](ARCHITECTURE.md)** - Structure détaillée du projet

### Documentation Technique

### Guides de Développement

## 🚀 Commandes Utiles

```bash
# Compilation
rm -rf build && mkdir build && cd build
conan install .. --output-folder=. --build=missing
cmake .. -DCMAKE_TOOLCHAIN_FILE=build/Release/generators/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

## 🎯 Structure du Projet

```
rtype/
├── engine_core/    # Moteur ECS générique
├── common/         # Composants et protocole partagés
├── server/         # Serveur de jeu
├── client/         # Client de jeu
└── docs/           # Documentation (ce wiki)
```

## 🛠️ Technologies

| Composant | Technologie |
|-----------|-------------|
| Langage   | C++20       |
| Build     | CMake + Conan |
| Graphisme | SDL2        |
| Réseau    | Asio        |

## 📖 Liens Utiles

- [Dépôt GitHub](https://github.com/Poker-Cactus/R-type-mirror)
- [Issues](https://github.com/Poker-Cactus/R-type-mirror/issues)
- [Pull Requests](https://github.com/Poker-Cactus/R-type-mirror/pulls)

---

**EPITECH PROJECT - 2025**
