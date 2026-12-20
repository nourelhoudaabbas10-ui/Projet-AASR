# Projet IDS - CIC-IDS2017
# Système de détection d'intrusions (IDS) - CIC-IDS2017

Module : Machine Learning pour la sécurité des réseaux (M1 ASR, Univ. A. Mira de Béjaïa)
Sujet 1 : IDS multi-classes
## Objectif
Détecter 14 familles d'attaques et le trafic normal (BENIGN) à partir des flux réseau du dataset CIC-IDS2017.

## Dataset
CIC-IDS2017, fichiers MachineLearningCSV (non inclus dans le dépôt : trop volumineux).
Lien de téléchargement : [lien officiel]
Emplacement attendu : data/MachineLearningCSV/MachineLearningCVE/

## Ordre d'exécution
1. notebooks/01_exploration.ipynb : chargement des 8 fichiers, échantillonnage
2. notebooks/02_visualisation.ipynb : graphiques
3. notebooks/03_pretraitement.ipynb : nettoyage, split 80/20, imputation, standardisation
4. notebooks/04_gestion_du_desequilibre.ipynb : poids, sous-échantillonnage, SMOTE
5. notebooks/05_selection_variables.ipynb : corrélations, importance Random Forest
6. notebooks/06_comparaison_modeles.ipynb : 4 algorithmes, validation croisée
7. notebooks/07_evaluation.ipynb : évaluation sur le test, analyse critique

## Résultats principaux (jeu de test, Random Forest)
- F1 macro : 0,913 | PR-AUC macro : 0,934
- Fausses alertes : 0,19 % des flux normaux
- Temps d'inférence : 7,6 ms pour 1 000 flux

## Installation
pip install -r requirements.txt
