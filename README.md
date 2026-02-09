# Analyse de la productivité du télétravail avec Python

## Contexte du projet
Ce projet a été réalisé dans le cadre du Master 1 Economie de l'Entreprise et des Marchés Parcours Big data, Analyse et Business Intelligence (2024/2025).

L’objectif est d’analyser l’impact du télétravail sur plusieurs dimensions clés :
- la productivité perçue
- l’équilibre entre vie professionnelle et vie personnelle
- le bien-être des salariés
- la préférence de mode de travail (bureau, télétravail ou hybride)

L’analyse repose sur un jeu de données issu d’une enquête auprès de 207 participants, comprenant 19 variables liées aux conditions de travail et à la qualité de vie.

---

## Objectifs de l’analyse
L’étude s’articule autour de trois axes principaux :

1. **Productivité**  
   Les employés se sentent-ils plus productifs en télétravail ou au bureau ?

2. **Bien-être et équilibre de vie**  
   Le télétravail améliore-t-il l’équilibre entre vie personnelle et professionnelle ?

3. **Préférence de mode de travail**  
   Quels facteurs influencent la préférence pour le télétravail ou le présentiel ?

---

## Méthodologie

### 1. Exploration des données
- Analyse de la structure du dataset
- Vérification des valeurs manquantes et doublons

### 2. Nettoyage des données
- Suppression des doublons
- Renommage des colonnes
- Harmonisation des formats et modalités

### 3. Analyse descriptive
- Statistiques descriptives
- Comparaisons entre groupes
- Visualisations des tendances principales

### 4. Analyse statistique avancée
- Test t de Student (comparaison de productivité)
- Corrélation de Pearson
- Régression logistique pour prédire la préférence de mode de travail

---

## Résultats principaux
- Les personnes préférant le télétravail déclarent une **productivité plus élevée** (p = 0.005).
- Corrélation positive entre **équilibre vie pro/perso et productivité** (r = 0.35).
- Le modèle de régression logistique atteint une **accuracy de 67 %**.

---

## Structure du dépôt

```
python-telework-productivity-analysis/
│
├── data/
│   └── telework_survey_dataset.csv
│
├── notebook/
│   └── telework_productivity_analysis.ipynb
│
└── report/
    ├── telework_analysis_report.pdf
    └── telework_analysis_presentation.pdf
```

---

## Outils utilisés
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Conclusion
Les résultats suggèrent que le télétravail est associé à une productivité perçue plus élevée et à un meilleur équilibre de vie pour une partie des employés. Une politique de télétravail flexible pourrait constituer un levier de performance et de bien-être au travail.
