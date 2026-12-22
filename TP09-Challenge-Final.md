# TP 09 – Challenge final et évaluation

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M09** · 17h00 – 17h30 · 30 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 30 min (20 min de challenge + 5 min de quiz + 5 min de restitution). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M08.pbix` (ou M07 si vous n'avez pas publié). Travaillez dans une copie locale sans modifier la version publiée.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Réutiliser les données, relations et mesures sans suivre pas à pas une démonstration.
- Créer une page d'analyse répondant à une demande métier.
- Vérifier les acquis fondamentaux avant de clôturer la formation.

## Challenge en autonomie (20 min)

### Demande métier

Votre responsable souhaite comparer les performances commerciales de la France et de l'Allemagne, identifier les produits les plus rentables et suivre les ventes dans le temps. Il veut pouvoir changer d'année sans modifier le modèle.

Créez une nouvelle page de rapport nommée `Challenge – France & Allemagne`. Utilisez les données préparées et les mesures déjà disponibles ; n'importez pas de nouvelle source.

### Livrables attendus

Votre page doit comporter :

1. Un titre explicite.
2. Trois cartes : Total Ventes, Total Profit et Taux Marge.
3. Un filtre limité à cette page qui conserve uniquement `FRANCE` et `GERMANY`.
4. Un segment Année issu de Calendar.
5. Un graphique de l'évolution mensuelle de Total Ventes (mois/année).
6. Un graphique par produit trié par Total Profit décroissant, permettant d'identifier le produit le plus rentable. Si possible, ajoutez la comparaison par pays ou utilisez un tableau complémentaire de comparaison.
7. Une présentation lisible et des filtres fonctionnels.

Ne modifiez pas les autres pages pour les limiter à France et Allemagne.

### Questions à restituer

Sans filtre d'année, relevez les résultats de la page, puis vérifiez l'effet d'une sélection d'année :

| Question | Réponse observée |
| --- | --- |
| Quel pays présente le bénéfice total le plus élevé parmi les deux ? | ... |
| Quel produit est le plus rentable sur les deux pays ? | ... |
| Quel est le mois/année avec le plus de ventes sur ce périmètre ? | ... |
| Le taux de marge change-t-il lorsque vous filtrez sur une année ? Pourquoi ? | ... |

Si une donnée est absente, indiquez-le au lieu de choisir un résultat arbitraire. N'utilisez pas les valeurs des captures d'écran comme corrigé numérique.

## Quiz de validation (5 min)

Pour chaque question, choisissez une seule réponse.

1. Quel composant permet de nettoyer les données avant chargement ?
   - A. DAX
   - B. Power Query
   - C. Power BI Service
2. Quelle fonction DAX calcule une somme de valeurs numériques ?
   - A. SUM
   - B. COUNTROWS
   - C. AVERAGE
3. Quelle relation doit relier Calendar à Financials en partant de Calendar ?
   - A. Plusieurs-à-plusieurs
   - B. Un-à-un
   - C. Un-à-plusieurs
4. Quel type de visuel permet à l'utilisateur de sélectionner interactivement les valeurs à filtrer ?
   - A. Carte KPI
   - B. Segment
   - C. Zone de texte
5. Où peut-on publier un rapport pour le mettre à disposition d'utilisateurs autorisés ?
   - A. Power Query
   - B. Vue Modèle
   - C. Power BI Service

## Restitution avec le formateur (5 min)

Présentez brièvement votre page et expliquez une conclusion métier issue des données. Le formateur compare le rapport à la grille ci-dessous et corrige le quiz avec le groupe.

| Critère | Points |
| --- | ---: |
| Page dédiée et titre clair | 1 |
| Trois KPI utilisant les bonnes mesures | 2 |
| Filtre France/Allemagne au bon niveau et segment Année fonctionnel | 2 |
| Graphique mensuel correct (chronologie et ventes) | 2 |
| Graphique de rentabilité par produit correctement trié | 2 |
| Conclusion métier cohérente et justifiée | 1 |
| **Challenge** | **10** |
| **Quiz (1 point par réponse correcte)** | **5** |
| **Total** | **15** |

Repère pédagogique proposé : 11/15 ou plus, puis retour ciblé sur les erreurs. Cette grille est un outil d'évaluation des acquis, pas une certification officielle.

## Validation des acquis

- [ ] Je sais créer un rapport en autonomie à partir d'un modèle existant.
- [ ] Je peux justifier les mesures, filtres et types de visuels choisis.
- [ ] J'ai comparé mes résultats métier avec les données et le périmètre filtré.
- [ ] J'ai sauvegardé ma production finale et participé à la restitution.


## Point de reprise

Enregistrez sous `TPSales-M09.pbix`. Ce fichier contient la page Challenge – France & Allemagne, en plus des deux pages précédentes. La version publiée au M08 n'est pas mise à jour automatiquement ; toute republication relève d'une validation du formateur.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : nouveau challenge pédagogique ; réinvestissement des manipulations de visualisation des parties III et VI.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 08](../08-PowerBI-Service/TP08-Publication.md)
