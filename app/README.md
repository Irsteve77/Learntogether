# LearnTogether 📱

Application Android de démonstration réalisée dans le cadre de l'apprentissage de **Jetpack Compose**, le toolkit moderne de Google pour créer des interfaces natives Android en Kotlin.

## 📋 Description

`LearnTogether` est une application simple qui affiche :
- une image d'en-tête,
- un titre,
- deux paragraphes explicatifs sur Jetpack Compose,

le tout construit avec des fonctions **Composable** déclaratives, sans XML de layout.

## ✨ Fonctionnalités

- Affichage d'une image via `painterResource`
- Textes récupérés depuis les ressources (`strings.xml`) avec `stringResource`
- Mise en page verticale avec `Column`
- Alignement de texte justifié (`TextAlign.Justify`)
- Aperçu Compose (`@Preview`) avec fond et UI système visibles
- Support de l'edge-to-edge (`enableEdgeToEdge`)
- Thème personnalisé via `LearnTogetherTheme`

## 🛠️ Stack technique

| Élément | Détail |
|---|---|
| Langage | Kotlin |
| UI Toolkit | Jetpack Compose |
| Composants | Material 3 (`Scaffold`, `Surface`, `MaterialTheme`) |
| Package | `ci.emu.learntogether` |

## 📁 Structure du projet

```
ci.emu.learntogether/
├── MainActivity.kt          # Point d'entrée, contient les Composables
│   ├── GreetingText()       # Affiche titre + paragraphes
│   ├── GreetingImage()      # Assemble image + GreetingText
│   └── LearnTogetherPreview # Aperçu de l'UI
├── ui/theme/
│   └── LearnTogetherTheme
└── res/
    ├── values/strings.xml   # Textes de l'application
    └── drawable/bg_compose_background
```

## 🎯 Composants clés

### `GreetingText`
Affiche un titre (24sp) suivi de deux paragraphes justifiés, avec padding.

### `GreetingImage`
Combine une image de fond (`bg_compose_background`) et le composant `GreetingText` dans une `Column`.

## 🚀 Installation

1. Cloner le projet
2. Ouvrir avec **Android Studio** (version récente recommandée)
3. Laisser Gradle synchroniser les dépendances
4. Lancer sur un émulateur ou un appareil physique (API 24+)

## 📝 Ressources (strings.xml)

Les textes affichés sont centralisés dans `res/values/strings.xml` :
- `jetpack_compose_tutorial` — titre
- `jetpack_compose_is_a_text` — premier paragraphe
- `Compose_text` — second paragraphe

## 📚 Objectif pédagogique

Ce projet sert de support d'apprentissage pour comprendre :
- la programmation déclarative avec Compose,
- l'annotation `@Composable`,
- la séparation UI / données via les ressources Android,
- l'assemblage de composants réutilisables.

## 👤 Auteur

Steve — Étudiant en Réseaux et Génie Logiciel (L3 RGL), Pigier Plateau, Abidjan.