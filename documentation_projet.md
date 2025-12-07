# Documentation du Projet BudgetBuddy : Méthodologie et DevOps

**Auteur :** Manus AI
**Date :** 7 Décembre 2025
**Projet :** Application Mobile de Gestion de Budget Personnel (BudgetBuddy)

## 1. Introduction et Objectifs

Le projet BudgetBuddy vise à développer une application mobile simple et efficace pour la gestion des dépenses et des revenus personnels. L'objectif principal de cette documentation est de détailler la méthodologie de travail adoptée (Agile/Scrum) et, surtout, d'expliquer en profondeur la mise en place des outils de gestion de projet et d'automatisation, à savoir **Trello** et **GitHub Actions**.

## 2. Méthodologie de Gestion de Projet : Agile (Scrum/Kanban)

Le développement de BudgetBuddy suit une approche **Agile** inspirée de Scrum, avec une forte composante de visualisation **Kanban** via Trello.

### 2.1. Artefacts Clés

| Artefact | Description | Outil de Gestion |
| :--- | :--- | :--- |
| **Product Backlog** | Liste priorisée de toutes les fonctionnalités, améliorations et corrections de bugs du projet. Il est dynamique et évolue avec le projet. | Trello (Liste dédiée) |
| **Sprint Backlog** | Sous-ensemble du *Product Backlog* sélectionné pour être réalisé pendant un sprint donné. | Trello (Liste "Sprint X - À Faire") |
| **Definition of Done (DoD)** | Ensemble de critères que chaque tâche doit satisfaire pour être considérée comme "Terminée". Pour BudgetBuddy, la DoD inclut : code écrit, revue de code effectuée, tests unitaires passés, et *workflow* GitHub Actions CI/CD **vert**. | Document de référence |

### 2.2. Flux de Travail et Rôles

Le flux de travail est visualisé sur le tableau Trello, permettant une transparence totale sur l'état d'avancement du projet.

| Liste Trello | Description de l'État |
| :--- | :--- |
| **Product Backlog** | Idées et fonctionnalités futures. |
| **Sprint X - À Faire** | Tâches prêtes à être commencées pour le sprint en cours. |
| **En Cours** | Tâche assignée à un développeur, le travail a commencé. |
| **Revue / Test** | Code soumis via *Pull Request* (PR) sur GitHub, en attente de validation par un pair et de tests fonctionnels. |
| **Terminé (Done)** | Tâche validée, fusionnée dans la branche principale et respectant la DoD. |

## 3. Explication Détaillée : Trello (Gestion du Backlog et Kanban)

Trello est l'outil central pour la gestion visuelle du projet. Il permet de lier la planification à l'exécution du code via son intégration avec GitHub.

### 3.1. Structure du Tableau

Le tableau Trello est structuré autour des cinq listes (colonnes) décrites ci-dessus. L'utilisation des **Étiquettes (Labels)** est cruciale pour la catégorisation (Fonctionnalité, Bug, Technique) et l'identification du sprint (Sprint 1, Sprint 2, etc.).

### 3.2. La Carte Trello : Unité de Travail

Chaque carte Trello représente une unité de travail complète. Il est impératif que chaque carte contienne :

1.  **Titre clair** : Souvent formulé comme une *User Story* (ex: "En tant qu'utilisateur, je veux...").
2.  **Description** : Contexte, objectifs, et surtout les **Critères d'Acceptation** (liste des conditions à remplir pour que la fonctionnalité soit jugée complète).
3.  **Checklist** : Pour les étapes techniques de réalisation (ex: "Implémenter l'UI", "Écrire les tests", "Mettre à jour la documentation").

### 3.3. Intégration Trello et GitHub

L'intégration entre Trello et GitHub est réalisée via le **Power-Up GitHub** de Trello.

**Procédure de Liaison :**

1.  **Activation :** Activer le Power-Up GitHub sur le tableau Trello.
2.  **Développement :** Le développeur crée une branche de travail sur GitHub pour la carte (ex: `feature/BB-123-ajout-depense`).
3.  **Soumission :** Lorsque le travail est prêt pour la revue, le développeur crée une *Pull Request* (PR) sur GitHub.
4.  **Lien Automatique :** Le développeur doit inclure l'identifiant de la carte Trello dans le titre de la PR (ex: `[BB-123] Implémentation de la saisie rapide d'une dépense`).
5.  **Visualisation :** Le Power-Up GitHub affiche automatiquement le statut de la PR (Ouverte, Fusionnée) directement sur la carte Trello. Le déplacement de la carte de "En Cours" à "**Revue / Test**" est synchronisé avec la création de la PR.

## 4. Explication Détaillée : GitHub Actions (Automatisation CI/CD)

GitHub Actions est utilisé pour mettre en place une chaîne d'intégration continue (CI) et de livraison continue (CD) légère. L'objectif est de garantir la qualité du code avant toute fusion dans la branche principale (`main`).

### 4.1. Le Fichier de Workflow (`flutter_ci.yml`)

Le workflow est défini dans le fichier `.github/workflows/flutter_ci.yml`.

```yaml
name: Flutter CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    # ... (Étapes de configuration et de dépendances)

    - name: Analyze code
      run: flutter analyze

    - name: Run tests
      run: flutter test

    - name: Build Android APK
      run: flutter build apk --release
      
    - name: Upload Artifact (APK)
      uses: actions/upload-artifact@v4
      with:
        name: budgetbuddy-apk
        path: build/app/outputs/flutter-apk/app-release.apk
        retention-days: 5
```

### 4.2. Rôle de l'Automatisation dans le Flux de Travail

Le workflow se déclenche automatiquement sur chaque *push* et chaque *pull request* ciblant la branche `main`.

| Étape du Workflow | Objectif | Impact sur la Qualité |
| :--- | :--- | :--- |
| **`flutter analyze`** | Vérification de la syntaxe et du style du code (linting). | Assure la cohérence et le respect des standards de codage. |
| **`flutter test`** | Exécution des tests unitaires et widgets. | Garantit la **non-régression** : les nouvelles modifications ne cassent pas les fonctionnalités existantes. |
| **`flutter build apk`** | Compilation de l'application Android. | Vérifie que le code est compilable et produit un livrable. |
| **`Upload Artifact`** | Sauvegarde du fichier APK généré. | Permet de télécharger et de tester la version compilée directement depuis GitHub, facilitant le processus de **Continuous Delivery**. |

### 4.3. Sécurité et Intégration

Pour garantir que seule du code validé est fusionné, il est recommandé de configurer des **Règles de Protection de Branche** sur GitHub pour la branche `main`. Ces règles doivent exiger :

1.  Le succès du *workflow* `Flutter CI`.
2.  Une revue de code par au moins un autre développeur.

Si le *workflow* échoue (par exemple, un test ne passe pas), la *Pull Request* ne pourra pas être fusionnée, forçant le développeur à corriger le problème.

## 5. Livrables du Projet

Les livrables produits dans le cadre de ce projet sont :

1.  **Structure de Projet Flutter** : Fichiers de base (`pubspec.yaml`, `lib/main.dart`, `.gitignore`).
2.  **Guide de Configuration Trello** : Le fichier `trello_board_guide.md` détaillant les listes, étiquettes et cartes initiales.
3.  **Workflow GitHub Actions** : Le fichier `.github/workflows/flutter_ci.yml` pour l'automatisation CI/CD.
4.  **Documentation Technique et Méthodologique** : Ce présent document.

---

## Annexe : Fichiers Générés

Les fichiers suivants ont été créés dans le répertoire `BudgetBuddy/` :

*   `pubspec.yaml` : Fichier de configuration des dépendances Flutter.
*   `.github/workflows/flutter_ci.yml` : Le workflow GitHub Actions.
*   `trello_board_guide.md` : Le guide pour la création du tableau Trello.
*   `documentation_projet.md` : Ce document.
