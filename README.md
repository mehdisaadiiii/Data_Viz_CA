# Data Viz – Analyse Factorielle des Correspondances (CA)

Projet de **Data Visualization** (EFREI M1 Data) : application de l’**Analyse Factorielle des Correspondances (AFC)** sur un jeu de données des élections présidentielles françaises 2022, avec la bibliothèque [prince](https://github.com/MaxHalford/prince).

## Objectif

- Appliquer l’AFC pour explorer et visualiser les relations entre variables catégorielles.
- Comprendre les **valeurs propres**, la **variance expliquée** et les **contributions** des lignes et colonnes aux dimensions du modèle.
- Interpréter une **carte factorielle** (régions × candidats) pour évaluer la qualité de la représentation.

## Contenu

- **Données** : tableau de contingence (régions × candidats) chargé via `prince.datasets.load_french_elections()`.
- **Modèle** : CA avec 2 composantes (valeurs propres, inertie, coordonnées lignes/colonnes).
- **Visualisations** : cartes factorielles (matplotlib / seaborn).

## Prérequis

- Python 3.x
- Jupyter (recommandé)
- Dépendances :
  - `prince`
  - `pandas`
  - `matplotlib`
  - `seaborn`

Installation des dépendances :

```bash
pip install prince pandas matplotlib seaborn
```

## Utilisation

1. Cloner le dépôt et ouvrir le notebook :
   ```bash
   git clone https://github.com/mehdisaadiiii/Data_Viz_CA.git
   cd Data_Viz_CA
   jupyter notebook Data_Viz_CA_Mehdi_SAADI.ipynb
   ```
2. Exécuter les cellules dans l’ordre (chargement des données → ajustement du modèle CA → visualisations).

## Structure du projet

```
Data_Viz_CA/
├── README.md
└── Data_Viz_CA_Mehdi_SAADI.ipynb   # Notebook principal (CA + visualisations)
```

## Auteur

Mehdi SAADI – EFREI M1 Data, S1.

## Licence

Projet académique – usage pédagogique.
