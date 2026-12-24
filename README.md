# Système de détection d'intrusions (IDS) - CIC-IDS2017

- **Module** : Machine Learning pour la sécurité des réseaux (M1 ASR, Univ. A. Mira de Béjaïa)
- **Sujet** : 1, IDS multi-classes
- **Binôme** : Nour El Houda Abbas, Basma Bouadjil
- **Encadrante** : Mme Feriel Cherifi
- **Livrables** : rapport `reports/projet_AASR.pdf`, support de soutenance `reports/Soutenance IDS sans notes.pptx`, code dans `notebooks/`

## Objectif
Détecter 14 classes d'attaques (DoS, DDoS, PortScan, Bot, force brute FTP et SSH, attaques web, Infiltration, Heartbleed) et le trafic normal (BENIGN) à partir des flux réseau du dataset CIC-IDS2017.

## Dataset
CIC-IDS2017, fichiers MachineLearningCSV (non inclus dans le dépôt : trop volumineux).

- Téléchargement : https://www.unb.ca/cic/datasets/ids-2017.html
- Emplacement attendu : `data/MachineLearningCSV/MachineLearningCVE/` (les 8 fichiers CSV, avec leurs noms d'origine)
- Le dossier `data/` n'est pas versionné : il contient le dataset (à télécharger) et les fichiers intermédiaires (`.pkl`, `.joblib`) créés par les notebooks.

## Prérequis
- Python 3.11 ou plus récent (testé avec Python 3.13)

## Installation
```
pip install -r requirements.txt
```

## Ordre d'exécution
Exécuter les notebooks dans cet ordre (chacun utilise les fichiers produits par le précédent) :

1. `notebooks/01_exploration.ipynb` : chargement des 8 fichiers, échantillonnage
2. `notebooks/02_visualisation.ipynb` : graphiques
3. `notebooks/03_pretraitement.ipynb` : nettoyage, split 80/20, imputation, standardisation
4. `notebooks/04_gestion_du_desequilibre.ipynb` : poids, sous-échantillonnage, SMOTE
5. `notebooks/05_selection_variables.ipynb` : corrélations, importance Random Forest
6. `notebooks/06_comparaison_modeles.ipynb` : 4 algorithmes, validation croisée (le plus long : plusieurs minutes)
7. `notebooks/07_evaluation.ipynb` : évaluation sur le test, contrôle de fuite

Les figures sont dans `reports/figures/` et les tableaux de résultats dans `reports/`.

## Fichiers générés par les notebooks
Ces fichiers ne sont pas sur GitHub (trop lourds) : ils sont créés automatiquement dans `data/propres/`.

- `echantillons.pkl` : notebook 01 (échantillon de 249 616 flux)
- `donnees_pretraitees.joblib`, `imputer.joblib`, `scaler.joblib` : notebook 03
- `desequilibre.joblib` : notebook 04
- `variables_finales.joblib` : notebook 05
- `modeles_finaux.joblib` : notebook 06

## Contrôles de reproductibilité
- Fin du notebook 01 : 249 616 lignes.
- Fin du notebook 07 : Random Forest, F1 macro = 0,913 (voir `reports/evaluation_globale.csv`).
- Tous les tirages aléatoires utilisent `random_state=42` : les résultats doivent être identiques. Ne pas renommer les fichiers CSV d'origine.

## Résultats principaux (jeu de test, Random Forest, 30 variables)
- F1 macro : 0,913 | PR-AUC macro : 0,934
- Fausses alertes : 0,19 % des flux normaux
- Temps d'inférence : 7,6 ms pour 1 000 flux (hors extraction des flux)

Ces scores sont probablement optimistes (données de laboratoire, découpage aléatoire) : voir l'analyse critique dans le rapport.

## Sources externes
- Sharafaldin, I., Lashkari, A. H., Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*. ICISSP.
- Bibliothèques : scikit-learn, imbalanced-learn, pandas, NumPy, matplotlib, seaborn.
