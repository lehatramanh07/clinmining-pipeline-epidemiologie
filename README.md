# Épidémiologie numérique : le pipeline ClinMining

Extraction d’associations médicaments–maladies par une approche symbolique de traitement automatique du langage naturel (TALN) et une inférence statistique appliquée aux récits cliniques.

---

## Présentation générale (Overview)

Afin de combler le fossé entre les récits cliniques non structurés et l’analyse épidémiologique quantitative, ce projet propose un cadre computationnel en deux phases combinant le traitement automatique du langage naturel fondé sur des règles et l’inférence biostatistique.

Ce pipeline illustre comment les données issues des dossiers médicaux électroniques (DME), collectées en routine, peuvent être transformées en variables structurées exploitables pour la surveillance épidémiologique à grande échelle, sans imposer de charge supplémentaire au personnel clinique.

---

## Architecture du pipeline

Récits cliniques non structurés  
→ Phase I : Extraction et phénotypage par TALN (Python)  
→ Données cliniques structurées (CSV)  
→ Phase II : Inférence statistique et analyse épidémiologique (R)  
→ Connaissances épidémiologiques exploitables

---

## Organisation du projet

### 🐍 Phase I – Ingénierie des données et phénotypage clinique (Python)

**Objectif :**  
Extraction d’informations cliniques pertinentes à partir de textes médicaux libres et structuration des données pour l’analyse statistique.

**Focalisation méthodologique :**
- Traitement automatique du langage naturel (TALN)
- Extraction symbolique fondée sur des règles
- Nettoyage et normalisation des données

**Données d’entrée :**
- Transcriptions cliniques non structurées issues des dossiers médicaux électroniques

**Méthodologie :**
- Reconnaissance d’entités cliniques à l’aide du modèle *scispaCy*
- Filtrage contextuel fondé sur des règles multi-niveaux, incluant notamment :
  - la négation,
  - l’historique familial,
  - la temporalité des événements cliniques,
  - le contexte hypothétique

**Données de sortie :**
- Jeu de données nettoyé et structuré contenant les maladies et les traitements médicamenteux identifiés

👉 Consulter la documentation de la Phase I : Notebook Python et méthodologie  
[Phase I – NLP et extraction des données]([phase_1_python_nlp/README.md](https://github.com/lehatramanh07/project3-ClinMining/tree/main/phase_1_python_nlp))

---

### 📊 Phase II – Inférence statistique et épidémiologie (R)

**Objectif :**  
Exploiter les données structurées produites en Phase I afin de quantifier des associations cliniques et d’en extraire des indicateurs épidémiologiques.

**Focalisation méthodologique :**
- Statistiques descriptives
- Tests d’hypothèses
- Analyse du risque et modélisation

**Données d’entrée :**
- Données cliniques structurées au format CSV issues de la Phase I

**Méthodologie :**
- Estimation de prévalence
- Tests du χ² pour l’étude des associations
- Modèles de régression logistique

**Données de sortie :**
- Résultats statistiques étayant des associations médicaments–maladies
- Indicateurs épidémiologiques interprétables

👉 Consulter la documentation de la Phase II : Analyses statistiques et résultats  
[Phase II – Analyse statistique en R](phase_2_r_stats/README.md)

---

## Technologies utilisées
- **Python** : scispaCy, pandas, expressions régulières
- **R** : tidyverse, stats
- **Données** : Dossiers médicaux électroniques (DME)
