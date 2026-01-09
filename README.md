# 🩺 Épidémiologie Numérique : Le Pipeline ClinMining

![Pipeline](https://img.shields.io/badge/Pipeline-Hybride_Python_/_R-purple) ![Expertise](https://img.shields.io/badge/Expertise-TALN_Clinique-blue) ![Discipline](https://img.shields.io/badge/Discipline-Épidémiologie_Digitale-red) ![Données](https://img.shields.io/badge/Données-Dossiers_Médicaux-green)

## 📌 Présentation du Projet

Ce projet propose một khung tính toán (cadre computationnel) chia làm hai giai đoạn nhằm combler le fossé giữa các ghi chép lâm sàng không cấu trúc (récits cliniques) và phân tích dịch tễ học định lượng. 

**L'objectif :** Transformer les données issues des dossiers médicaux électroniques (DME) en variables structurées exploitables pour la surveillance épidémiologique à grande échelle.

---

## 🚀 Architecture du Pipeline

Le flux de travail est structuré de manière séquentielle :
1. **Récits cliniques non structurés**
2. ➡️ **Phase I :** Extraction et phénotypage par TALN (**Python**)
3. ➡️ **Données cliniques structurées** (CSV)
4. ➡️ **Phase II :** Inférence statistique et analyse épidémiologique (**R**)
5. **Connaissances épidémiologiques exploitables**

---

## 🛠️ Stack Technique & Méthodologie

### 🐍 Phase I : Ingénierie & Phénotypage (Python)
* **Outils :** `scispaCy`, `pandas`, `Regular Expressions`.
* **Méthodologie :** 
    * Reconnaissance d'entités nommées (NER) pour les maladies et médicaments.
    * **Application de filtres contextuels pour exclure la négation et les antécédents familiaux (Rule-based Contextual Filtering).**

* **Output :** Jeu de données structuré contenant les maladies et les * **Output :** Jeu de données structuré contenant les maladies và les traitements identifiés.

### 📊 Phase II : Inférence Statistique (R)
* **Outils :** `tidyverse`, `stats`.
* **Méthodologie :** Estimation de prévalence, tests du $\chi^{2}$ pour les associations và modèles de régression logistique.
* **Output :** Indicateurs épidémiologiques interprétables étayant des associations médicaments–maladies.

---

## 📊 Analyses Clés & Impact
* **Extraction Symbolique :** Approche TALN fondé sur des règles pour garantir la transparence du phénotypage.
* **Valeur Ajoutée :** Permet une surveillance épidémiologique automatisée sans imposer de charge supplémentaire au personnel clinique.

---

## 📂 Structure du Repository

* `script/phase_1_python_nlp/` : Contient le Notebook Jupyter pour l'extraction des données.
* `phase_2_r_stats/` : **[En cours]** Script R pour les analyses biostatistiques.
* `data/` : Jeu de données structuré issu de la Phase I.
* `doc/` : Documentation méthodologique et références.

---
*Réalisé par **Lê, H. T. A** - 2025/2026*
