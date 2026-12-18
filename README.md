# 🩺 Épidémiologie Numérique : Le Pipeline ClinMining

![Pipeline](https://img.shields.io/badge/Pipeline-Hybride_Python_/_R-purple) ![Expertise](https://img.shields.io/badge/Expertise-TALN_Clinique-blue) ![Discipline](https://img.shields.io/badge/Discipline-Épidémiologie_Digitale-red) ![Données](https://img.shields.io/badge/Données-Dossiers_Médicaux-green)

## 📌 Présentation du Projet

Ce projet propose un cadre computationnel en deux phases pour combler le fossé entre les récits cliniques non structurés issus des dossiers médicaux électroniques (DME) et l'analyse épidémiologique quantitative.

**L'objectif :** Transformer les notes médicales brutes en variables structurées exploitables pour la surveillance épidémiologique à grande échelle, en s'appuyant sur un corpus de **4 999 transcriptions médicales**.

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

* **Outils :** `scispaCy` (modèle `en_ner_bc5cdr_md`), `pandas`, expressions régulières.
* **Méthodologie :**
  * Reconnaissance d'entités nommées (NER) biomédicales — maladies et médicaments — via un modèle entraîné sur le corpus gold-standard BC5CDR.
  * **Phénotypage contextuel fondé sur des règles (7 filtres séquentiels)** adaptés des algorithmes NegEx et ConText : détection de la négation, des antécédents familiaux, de la temporalité, de l'incertitude et des conditions hypothétiques.
* **Output :** Jeu de données structuré contenant les maladies et les traitements identifiés par patient.

### 📊 Phase II : Inférence Statistique (R)

* **Outils :** `tidyverse`, `stats`.
* **Méthodologie :** Estimation de prévalence, tests du $\chi^{2}$ pour les associations médicament–maladie et modèles de régression logistique.
* **Output :** Indicateurs épidémiologiques interprétables étayant des associations médicaments–maladies.

---

## 📊 Analyses Clés & Impact

* **Extraction Symbolique :** L'approche TALN fondée sur des règles garantit la transparence du phénotypage et la minimisation des faux positifs — un prérequis en contexte épidémiologique où l'explicabilité est primordiale.
* **Étude de cas :** Sur la phrase *"Patient denies diabetes but complains of severe migraine"*, le pipeline extrait correctement uniquement `migraine`, en excluant `diabetes` (nié) grâce à la logique d'interruption contextuelle.
* **Valeur Ajoutée :** Permet une surveillance épidémiologique automatisée sans imposer de charge supplémentaire au personnel clinique.

---

## 📂 Structure du Repository

* `script/phase_1_python_nlp/` : Notebook Jupyter pour l'extraction et le phénotypage des données.
* `archive/` : Version antérieure du notebook.
* `data/` : Données d'entrée du pipeline (`nlp_data.csv`) et jeu de données structuré issu de la Phase I (`data_final_for_R.csv`).
* `doc/` : Rapport de la Phase I (PDF).
* Phase II (script R) : **[En cours]**, à venir.

---

*Réalisé par **Lê, H. T. A** — 2025/2026*
