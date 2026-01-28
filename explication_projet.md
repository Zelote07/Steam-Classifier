# Guide du Projet : Analyse des Jeux Steam

Ce document explique étape par étape le fonctionnement du Notebook Jupyter `steam_analysis.ipynb`. L'objectif est de comprendre ce qui fait le succès d'un jeu vidéo sur Steam en utilisant des techniques de Data Science.

## Prérequis
Assurez-vous d'avoir le fichier `steam.csv` dans le même dossier que votre notebook.

---

## Structure du Notebook

### 0. Préparation & Exploration des Données
**Objectif** : Charger et nettoyer les données pour qu'elles soient utilisables par nos algorithmes.

1.  **Chargement** : On utilise `pandas` pour lire le fichier CSV.
2.  **Nettoyage** :
    *   On vérifie les valeurs manquantes.
    *   On convertit les dates (`release_date`) en format compréhensible par l'ordinateur.
3.  **Ingénierie des fonctionnalités (Feature Engineering)** :
    *   C'est l'étape la plus importante. On crée une nouvelle colonne cible : `is_successful` (Est un succès).
    *   **Définition du succès** : Nous avons défini arbitrairement qu'un jeu est un "succès" s'il a **plus de 80% d'avis positifs** ET **plus de 50 avis au total**. Cela permet d'éviter les jeux obscures avec 1 seul avis positif.

### 1. PARTIE 1 : Techniques Fondamentales (Exigences du Cours)
Cette partie utilise des méthodes classiques pour analyser les données numériques (Prix, Temps de jeu, Nombre de succès à débloquer).

#### 1.1 Réduction de Dimensionnalité (ACP / PCA)
*   **Quoi ?** L'Analyse en Composantes Principales (ACP).
*   **Pourquoi ?** Nos données ont plusieurs dimensions (prix, temps de jeu, etc.). Il est difficile de visualiser 4 dimensions sur un écran. L'ACP "écrase" ces informations en 2 nouvelles dimensions (PC1 et PC2) tout en gardant le maximum d'information.
*   **Résultat** : Un graphique 2D où chaque point est un jeu. Les couleurs indiquent si le jeu est un succès ou non.
*   **Nouveau : Scree Plot** : Ce graphique montre le pourcentage d'information conservé. Plus les barres sont hautes, plus l'ACP est fiable.

#### 1.2 Clustering (K-Means) - *NOUVEAU*
*   **Objectif** : Demander à l'ordinateur de regrouper les jeux en familles (Clusters) qui se ressemblent, sans lui dire qui est un succès ou non.
*   **Méthode du Coude (Elbow)** : Un graphique qui aide à choisir le bon nombre de groupes (K). On cherche le point où la courbe "plie" comme un coude.
*   **Analyse** : Une fois les groupes créés, on regarde leurs moyennes. Par exemple, le Cluster 0 peut être les "Jeux Indés bon marché" et le Cluster 1 les "Gros jeux chers". On regarde ensuite si un cluster a plus de succès que les autres.

#### 1.3 Classification (SVM)
*   **Quoi ?** Support Vector Machine (Machine à Vecteurs de Support).
*   **Objectif** : Prédire automatiquement si un jeu sera un succès ou non, en se basant uniquement sur les chiffres (prix, temps de jeu...).
*   **Étapes** :
    1.  **Séparation** : On coupe les données en deux : 80% pour l'entraînement (le modèle apprend), 20% pour le test (on vérifie s'il a bien appris).
    2.  **Mise à l'échelle (StandardScaler)** : Le SVM est très sensible aux échelles. On ramène toutes les valeurs (prix, temps) sur une même échelle comparable.
    3.  **Matrice de Confusion** : Un tableau qui montre les erreurs du modèle :
        *   **Faux Positifs** : Le modèle prédit un succès, mais c'est un échec.
        *   **Faux Négatifs** : Le modèle prédit un échec, mais c'est un succès (le pire cas pour un développeur qui ignore un bon jeu !).

### 2. PARTIE 2 : Analyse Avancée (Innovation)
Ici, nous allons plus loin en analysant le **texte** (la description du jeu). C'est du NLP (Traitement Automatique du Langage Naturel).

#### 2.1 Analyse NLP (TF-IDF)
*   **Nettoyage du texte** : On enlève la ponctuation et les "stop words" (mots inutiles comme "le", "et", "the").
*   **TF-IDF** : Cette technique transforme les mots en chiffres. Elle donne de l'importance aux mots rares et spécifiques (comme "Zombie", "Puzzle") et ignore les mots trop courants.
*   **Mots-clés** : Nous affichons les mots qui reviennent le plus souvent dans les jeux à succès comparés aux échecs.

#### 2.2 Modélisation Avancée (Random Forest)
*   **Quoi ?** Forêt Aléatoire. C'est un modèle plus puissant que le SVM pour ce genre de données mixtes.
*   **Innovation** : On combine les données numériques (Prix...) ET les données textuelles (les vecteurs TF-IDF de la description) pour entraîner ce modèle.
*   **Hypothèse** : Ajouter le texte devrait améliorer la prédiction, car le genre et le thème du jeu (contenus dans la description) sont cruciaux pour le succès.

#### 2.3 Comparaison
*   On compare la précision (Accuracy) du **SVM simple** (Partie 1) contre le **Random Forest avancé** (Partie 2).
*   Si le modèle avancé est meilleur, cela prouve que l'analyse du texte apporte de la valeur !

---

## Comment lancer le projet ?
1.  Ouvrez VS Code ou Jupyter.
2.  Assurez-vous que `steam.csv` est présent.
3.  Ouvrez `steam_analysis.ipynb`.
4.  Cliquez sur "Run All" (Exécuter tout).
5.  Lisez les commentaires et les graphiques !
