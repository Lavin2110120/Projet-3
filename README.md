# Projet 3 : consommation énergétique et émissions de CO2 des bâtiments de Seattle

Projet du parcours Data Scientist d'OpenClassrooms.

## Objectif

Prédire les émissions de gaz à effet de serre et la consommation d'énergie des bâtiments non résidentiels de Seattle, à partir de leurs caractéristiques (usage, surface, année de construction, localisation…).

## Données

`2016_Building_Energy_Benchmarking.csv` : relevés 2016 de la ville de Seattle, 3 376 bâtiments et 46 colonnes.

## Démarche

Tout se trouve dans `P3_template_modelisation_supervisee_data_scientist.ipynb` :

1. **Exploration** : valeurs manquantes, types de bâtiments, valeurs atypiques.
2. **Nettoyage** : bâtiments non résidentiels uniquement, retrait des colonnes inutiles, des valeurs atypiques et des relevés non conformes. Il reste 1 508 bâtiments.
3. **Variables** : surface, âge, étages, usage, quartier, énergies utilisées. Les consommations et l'ENERGY STAR Score sont exclus, car ils contiennent déjà la réponse.
4. **Modèles** : régression linéaire, SVR et forêt aléatoire, comparés par validation croisée à une simple médiane.
5. **Réglage et interprétation** : trois hyperparamètres, puis l'importance de chaque variable.

## Résultats

Forêt aléatoire, sur 302 bâtiments jamais utilisés pendant l'apprentissage :

| Cible | R² | Erreur moyenne | Gain face à la médiane |
| :--- | :---: | :---: | :---: |
| Consommation | 0,64 | 2,5 millions de kBtu | 48 % |
| Émissions | 0,52 | 65 t CO2e | 37 % |

Le modèle aide à repérer les bâtiments à examiner en priorité. Il ne remplace pas un relevé : pour un bâtiment sur deux, l'écart dépasse 37 % sur la consommation.

## Lancer le notebook

```bash
pip install "pandas<3" numpy matplotlib seaborn scikit-learn notebook
jupyter notebook P3_template_modelisation_supervisee_data_scientist.ipynb
```
