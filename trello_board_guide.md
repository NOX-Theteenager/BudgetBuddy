# Guide de Configuration du Tableau Trello "BudgetBuddy - Gestion Agile"

Ce document vous guide dans la création et la structuration de votre tableau Trello pour le projet BudgetBuddy.

## 1. Listes (Colonnes) du Tableau

Créez les listes suivantes dans l'ordre :

1.  **Product Backlog** : Toutes les fonctionnalités futures, classées par priorité.
2.  **Sprint 1 - À Faire** : Tâches sélectionnées pour le sprint en cours.
3.  **En Cours** : Tâches sur lesquelles un développeur travaille activement.
4.  **Revue / Test** : Tâches terminées, en attente de revue de code et de tests.
5.  **Terminé (Done)** : Tâches validées et fusionnées dans la branche principale.

## 2. Étiquettes (Labels)

Créez les étiquettes suivantes pour faciliter le filtrage et la catégorisation :

| Couleur | Nom de l'Étiquette | Description |
| :--- | :--- | :--- |
| Bleu | Fonctionnalité | Nouvelle fonctionnalité à implémenter. |
| Rouge | Bug | Correction d'un défaut. |
| Vert | Amélioration UI/UX | Ajustement de l'interface utilisateur ou de l'expérience. |
| Gris | Technique | Tâche d'infrastructure, de configuration ou de refactoring. |
| Jaune | Sprint 1 | Tâche assignée au Sprint 1. |
| Orange | Sprint 2 | Tâche assignée au Sprint 2. |
| Violet | Sprint 3 | Tâche assignée au Sprint 3. |

## 3. Cartes Initiales

Voici une sélection de cartes à placer dans les listes initiales.

### Liste : Product Backlog (Priorité Basse/Moyenne)

#### Carte : Historique complet des opérations
- **Description :** En tant qu'utilisateur, je veux consulter un historique complet de toutes mes opérations (dépenses et revenus) pour avoir une vue d'ensemble de ma situation financière.
- **Critères d'Acceptation :**
    - L'historique affiche la date, le montant, la catégorie et la note de chaque opération.
    - Les opérations sont triées par date décroissante.
- **Étiquettes :** Fonctionnalité, Sprint 2

#### Carte : Graphique dépenses vs revenus
- **Description :** En tant qu'utilisateur, je veux un graphique comparant mes dépenses totales et mes revenus totaux sur le mois en cours pour évaluer ma balance budgétaire.
- **Critères d'Acceptation :**
    - Un graphique (ex: barres) est affiché sur l'écran des statistiques.
    - Le graphique montre clairement le total des dépenses et le total des revenus du mois.
- **Étiquettes :** Fonctionnalité, Sprint 2

#### Carte : Authentification utilisateur (Firebase)
- **Description :** En tant qu'utilisateur, je veux pouvoir créer un compte et me connecter (via email/mot de passe) pour sauvegarder mes données en ligne.
- **Critères d'Acceptation :**
    - Écran de connexion et d'inscription fonctionnels.
    - Utilisation de Firebase Authentication.
    - Gestion des erreurs de connexion/inscription.
- **Étiquettes :** Technique, Fonctionnalité, Sprint 3

#### Carte : Mode sombre
- **Description :** En tant qu'utilisateur, je veux pouvoir activer un mode sombre pour une meilleure lisibilité la nuit.
- **Critères d'Acceptation :**
    - Un interrupteur est disponible dans les paramètres.
    - L'interface entière bascule vers un thème sombre.
- **Étiquettes :** Amélioration UI/UX, Sprint 3

### Liste : Sprint 1 - À Faire (Priorité Haute)

#### Carte : Configuration de l'environnement de développement
- **Description :** En tant que développeur, je dois configurer l'environnement de développement Flutter, installer les dépendances initiales (Hive pour le local) et créer la structure de base du projet.
- **Critères d'Acceptation :**
    - Le projet Flutter est créé et compile sans erreur.
    - Les dépendances de base sont installées (`hive`, `flutter_bloc` ou autre gestion d'état).
    - La structure des dossiers est définie (`lib/screens`, `lib/models`, `lib/blocs`).
- **Étiquettes :** Technique, Sprint 1

#### Carte : Écran d'accueil et navigation de base
- **Description :** En tant qu'utilisateur, je veux un écran d'accueil simple avec une barre de navigation pour accéder aux sections principales (Accueil, Ajouter, Statistiques, Historique).
- **Critères d'Acceptation :**
    - L'application démarre sur l'écran d'accueil.
    - Une barre de navigation (BottomNavigationBar) est présente et fonctionnelle.
    - Les écrans vides correspondants sont créés.
- **Étiquettes :** Fonctionnalité, Amélioration UI/UX, Sprint 1

#### Carte : Saisie rapide d'une dépense
- **Description :** En tant qu'utilisateur, je veux un formulaire simple pour enregistrer rapidement une nouvelle dépense (montant, catégorie, date par défaut).
- **Critères d'Acceptation :**
    - Un bouton "Ajouter" ouvre un formulaire de saisie.
    - Le formulaire permet d'entrer un montant et de choisir une catégorie.
    - La date est automatiquement la date du jour.
    - L'opération est sauvegardée localement.
- **Étiquettes :** Fonctionnalité, Sprint 1 et 2

#### Carte : Affichage du budget restant
- **Description :** En tant qu'utilisateur, je veux voir clairement le montant de mon budget mensuel restant sur l'écran d'accueil.
- **Critères d'Acceptation :**
    - Un budget mensuel par défaut est défini (ex: 1500€).
    - Le montant restant est calculé : Budget - Total des dépenses du mois.
    - Le montant est affiché de manière proéminente sur l'écran d'accueil.
- **Étiquettes :** Fonctionnalité, Sprint 12
