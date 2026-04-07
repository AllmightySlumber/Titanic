# 🚢 Titanic - Prédiction de survie

Projet de machine learning visant à prédire la survie des passagers du Titanic
à partir de leurs caractéristiques (âge, classe, sexe, etc.).

## 🔧 Étapes du projet

- **Nettoyage des données** : gestion des valeurs manquantes et encodage des variables
- **Visualisations** : exploration des corrélations et distribution des données
- **Modélisation** : comparaison de plusieurs modèles de classification

## 🛠️ Technologies utilisées

- Python
- Pandas / NumPy
- Scikit-Learn
- Matplotlib / Seaborn

## 📊 Résultats

| Modèle | Précision |
|---|---|
| KNN | 46% |
| MLP (identity) | ~80% |
| MLP (logistic) | ~80% |
| MLP (tangente) | ~80% |

> Le MLPClassifier surpasse nettement le KNN, avec ~80% de précision
> quelle que soit la fonction d'activation utilisée.
