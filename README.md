#  Ce que les données disent du marché de l'emploi tech

> Analyse exploratoire (EDA) du marché de l'emploi tech américain  
> à partir de 123 849 offres publiées sur LinkedIn en 2023–2024.

---
## 🌐 Dashboard en ligne

**Voir le dashboard interactif :**
https://tinhinaneba.github.io/linkedin-eda-emploi-tech/
---
##  Objectif

Explorer et visualiser les tendances du marché de l'emploi tech :
quels métiers recrutent, quels salaires sont proposés, quels profils
sont recherchés — et où se situent les opportunités pour un junior.

---

##  Questions d'analyse

1. Quels sont les métiers tech les plus demandés ?
2. Quelles entreprises recrutent le plus ?
3. Comment se répartissent les niveaux d'expérience ?
4. Quels états américains concentrent les offres tech ?
5. Quelle est la distribution des salaires en tech ?
6. Quel métier est le mieux rémunéré ?
7. L'expérience influence-t-elle vraiment le salaire ?

---

##  Dataset

- **Source :** [LinkedIn Job Postings 2023–2024](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings) — Kaggle
- **Volume initial :** 123 849 offres × 31 colonnes
- **Volume filtré (tech) :** 9 248 offres tech identifiées par mots-clés

---

##  Méthodologie

```
Chargement → Audit → Nettoyage → Filtrage tech → Analyse → Visualisation → Conclusions
```

**Filtrage tech :** sélection par mots-clés sur le titre du poste  
(data, software, developer, cloud, devops, cybersecurity, etc.)  
avec exclusion du bruit (electrical, financial analyst, manufacturing...)

---

##  Visualisations produites

| # | Visuel | Insight principal |
|---|---|---|
| 1 | Top 20 métiers tech | Software Engineer et Data dominent |
| 2 | Top 15 entreprises | Marché diversifié, peu de monopole |
| 3 | Répartition niveaux d'expérience | 68% des offres visent des confirmés |
| 4 | Top 10 états recruteurs | CA et TX concentrent ~20% des offres |
| 5 | Distribution des salaires | Médiane : $133 656/an |
| 6 | Salaire médian par famille | Data Scientist 1er (~$165k), Data Analyst dernier (~$100k) |
| 7 | Salaire × Expérience | +$30k médian entre Entry et Mid-Senior |

---

##  Conclusions clés

- **68%** des offres tech ciblent des profils confirmés (Mid-Senior)
- **Data Analyst** = point d'entrée le plus accessible pour un junior data
- **Salaire médian tech** : $133 656/an — fourchette réaliste : $80k–$180k
- **CA et TX** concentrent le plus d'offres, **VA** surprend en 3e position
- **Data Scientist** = famille la mieux rémunérée (~$165k médian)

---

##  Stack technique

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.x-lightblue)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

- **Pandas** — manipulation et nettoyage des données
- **Plotly Express** — visualisations interactives
- **Seaborn / Matplotlib** — visualisations statiques

---

## 📁 Structure du projet

```
linkedin-eda-emploi-tech/
├── data/
│   └── raw/
│       └── postings.csv          ← dataset Kaggle (non versionné)
├── notebooks/
│   └── eda_main.ipynb            ← notebook principal
├── visuals/                      ← exports PNG des graphiques
├── .gitignore
└── README.md
```

---

## 👩 Auteure

**Tinhinane B.** — Étudiante M2 IWOCS, Université Le Havre Normandie  
Orientée Data Science & Data Analysis  
[GitHub](https://github.com/TinhinaneBA)

---

*Projet réalisé dans le cadre de la construction d'un portfolio Data Science — été 2025*
