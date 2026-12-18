# ClinMining : du texte clinique libre à des données analysables

![Python](https://img.shields.io/badge/Python-scispaCy-3776AB?logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-phase_2_en_cours-276DC3?logo=r&logoColor=white)
![Documents](https://img.shields.io/badge/documents-4_999-555)

Une grande partie de l'information médicale est écrite en texte libre, que les méthodes statistiques ne savent pas lire. Ce projet personnel construit une chaîne de traitement qui repère les maladies et les médicaments mentionnés dans des comptes rendus médicaux et les transforme en un tableau exploitable sous R.

```mermaid
flowchart LR
    A["4 999 comptes rendus<br/>(texte libre, anglais)"] --> B["Normalisation<br/>du texte"]
    B --> C["Reconnaissance d'entités<br/>scispaCy en_ner_bc5cdr_md"]
    C --> D["Filtrage contextuel<br/>(7 règles, NegEx / ConText)"]
    D --> E["Tableau structuré<br/>maladies × médicaments"]
    E --> F["Analyse sous R<br/>(phase 2, en cours)"]
```

## Données

[MTSamples](https://www.mtsamples.com), version Kaggle *Medical Transcriptions* : 4 999 comptes rendus médicaux anonymisés et publics, répartis sur 40 spécialités (chirurgie : 1 103 ; consultations : 516 ; cardio-pneumologie : 372…).

## Méthodes

**Phase 1 — Python (terminée)**

1. **Normalisation** du texte et découpage en sections.
2. **Reconnaissance d'entités** (maladies, substances chimiques) avec le modèle scispaCy `en_ner_bc5cdr_md`, entraîné sur le corpus BC5CDR.
3. **Filtrage contextuel** par règles, adapté de NegEx (Chapman et al., 2001) et ConText (Harkema et al., 2009) : bruit (anatomie, termes temporels, mots vides cliniques), négation, incertitude, antécédents familiaux, antécédents personnels, situations hypothétiques et conditionnelles. Chaque déclencheur agit jusqu'à un terme de fin de portée (« but », « however »…).

Exemple : dans *« Patient denies diabetes but complains of severe migraine »*, seule `migraine` est retenue.

**Phase 2 — R (en cours)** : filtrage des termes fréquents (n ≥ 10), validation des termes par l'API BioPortal (types sémantiques UMLS), puis matrice de cooccurrence médicament × maladie.

## Résultats préliminaires

Paires médicament–maladie les plus fréquentes dans un même document :

| Paire | Documents |
|---|---|
| lidocaïne – perte de sang | 123 |
| marcaïne – perte de sang | 114 |
| épinéphrine – perte de sang | 96 |
| lidocaïne – saignement | 78 |
| marcaïne – saignement | 75 |

Ces paires reflètent surtout la **structure des comptes rendus opératoires** (anesthésiques locaux et pertes sanguines y sont systématiquement mentionnés), pas une association clinique. C'est un exemple de confusion par le type de document : toute analyse d'association devra en tenir compte.

## Limites

- Les règles de filtrage n'ont pas été évaluées sur un échantillon annoté à la main : la précision et le rappel sont inconnus.
- MTSamples est un corpus d'exemples de comptes rendus, pas une population de patients : aucune prévalence ne peut en être tirée.
- Une cooccurrence dans un même document n'est ni une prescription ni une association.

## Ce que je ferais autrement

- Annoter à la main un échantillon (par exemple 200 phrases) pour mesurer précision et rappel du filtrage.
- Stratifier les analyses par spécialité, ou exclure les comptes rendus opératoires.

## Reproduire

```bash
pip install -r requirements.txt   # installe aussi le modèle en_ner_bc5cdr_md
```

Ouvrir `script/phase_1_python_nlp/project3-ClinMining.ipynb` depuis son dossier et exécuter les cellules.

## Contenu du dépôt

```
data/      nlp_data.csv (corpus MTSamples), data_final_for_R.csv (sortie de la phase 1)
script/    phase_1_python_nlp/ (notebook de la phase 1)
archive/   version antérieure du notebook
doc/       rapport de la phase 1 (PDF)
```

*LE Ha Tram Anh — projet personnel, 2025–2026*
