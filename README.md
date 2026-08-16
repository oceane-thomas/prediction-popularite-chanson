# Prédiction de la popularité d'une chanson

L'objectif du projet est de **prédire la popularité d'une chanson** à partir de ses caractéristiques audio et métadonnées issues de Spotify.

Ceci s'effectue sous la forme d'une tâche de **classification multiclasse** : le score continu de popularité ($0$ à $100$) a été discrétisé en **9 classes** (tranches de 10 points, avec regroupement de 80 à 100).



## Algorithmes Implémentés

Plusieurs modèles de classification supervisée avec validation croisée et standardisation :

1. **k-Plus Proches Voisins**
2. **Classifieur Euclidien**
3. **Classifieur de Bayes Naïf**
4. **Analyse Discriminante Quadratique (QDA)**
5. **Analyse Discriminante Linéaire (LDA)**
6. **Régression Logistique**
7. **Régression Logistique pénalisée LASSO ($\ell_1$)**
8. **Arbres de Décision**
9. **Random Forest**
