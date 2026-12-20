# P01 — Découvrez votre formation de Data Engineer

**Auteur : NEJJAM Wahid** · OpenClassrooms  
**Parcours : Expert Data Engineer et Sciences des Données**  
**Projet de formation · Validé** · Fiche portfolio

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## 1. Contexte et objectif

Première étape du parcours Data Engineer : prendre en main les outils et les fondamentaux de la manipulation de données avec Python. Les deux notebooks présents illustrent la création de tableaux NumPy, la sélection d'informations et les transformations sur un jeu de données pédagogique de petite taille.

## 2. Compétences mises en pratique

| Domaine | Mise en pratique |
| --- | --- |
| Python | Manipuler des listes, des variables et des expressions |
| NumPy | Convertir des listes en tableaux, utiliser des masques et des index |
| Analyse de données | Filtrer des valeurs, calculer une somme et une moyenne |
| Données multidimensionnelles | Sélectionner des lignes et colonnes, ajouter une observation |
| Documentation | Organiser les opérations dans des notebooks Jupyter |

## 3. Démarche

```mermaid
flowchart LR
    A[Listes Python] --> B[Tableaux NumPy]
    B --> C[Filtrage et sélection]
    C --> D[Calcul des indicateurs]
    B --> E[Transformation et ajout]
    D --> F[Vérification des résultats]
    E --> F
```

## 4. Travaux disponibles

| Notebook | Contenu |
| --- | --- |
| [Création de tableaux NumPy](notebooks/P1/P1C3%20-%20Cr%C3%A9ez%20vos%20premiers%20arrays%20avec%20Numpy.ipynb) | Création d'un tableau 1D, filtrage conditionnel, somme annualisée et moyenne |
| [Transformation de données en tableaux](notebooks/P1/P1C4%20-%20Transformez%20vos%20donn%C3%A9es%20en%20tableaux.ipynb) | Construction d'un tableau 2D, indexation, calcul sur une observation, ajout d'une ligne et sélection d'une colonne |

## 5. Résultats et vérifications

Les résultats ci-dessous ont été vérifiés à partir des valeurs présentes dans les notebooks. Il s'agit d'exercices pédagogiques, et non de données bancaires de production.

| Indicateur | Résultat |
| --- | ---: |
| Observations initiales | 10 |
| Observations respectant le seuil de 3 000 € par mois | 2 |
| Somme annualisée des revenus de l'échantillon initial | 248 064 € |
| Moyenne mensuelle de l'échantillon initial | 2 067,2 € |
| Tableau multidimensionnel initial | 10 × 3 |
| Après ajout d'une observation | 11 × 3 |

**Point d'amélioration identifié :** une opération vectorisée du premier notebook augmente toutes les valeurs au lieu de cibler une seule observation. Pour modifier uniquement le revenu concerné, utiliser un index identifié ou un masque dont l'unicité a été vérifiée. Les notebooks d'origine sont conservés sans modification.

## 6. Reproduire les exercices

Prérequis : Python, NumPy et JupyterLab. Une fois le dépôt récupéré :

```bash
python -m pip install numpy jupyterlab
python -m jupyterlab
```

Ouvrir les deux notebooks dans `notebooks/P1/`. Les exemples contiennent leurs propres données pédagogiques. Les cellules n'ont pas été réexécutées lors de la rédaction de cette fiche.

## 7. Conclusion

Ce premier projet constitue un socle pour la poursuite du parcours : structurer, sélectionner, transformer et contrôler des données avant de mener des analyses plus complexes.

**Projet suivant :** [P02 — Academy · EdStats](https://github.com/wahid-nejjam/P02-academy-analyse-education)

[Retour au portfolio Data Engineer](https://github.com/wahid-nejjam/wahid-nejjam/tree/main/02-Informatique/Data-Engineer)

---

Cette fiche portfolio décrit les travaux disponibles dans ce dépôt. Elle ne remplace pas la fiche pédagogique officielle d'OpenClassrooms.
