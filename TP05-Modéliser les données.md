# TP 05 – Modélisation des données

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M05** · 13h30 – 14h15 · 45 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 30 min (25 min guidées + 5 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M04.pbix`. La requête Financials est chargée ; la colonne Date est de type Date. Vérifiez que le périmètre des ventes est compris entre 2013 et 2014.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Créer une table calendrier avec une expression DAX simple.
- Distinguer une table de faits d'une dimension et comprendre le sens de filtrage.
- Créer une relation et constater son impact sur les visualisations.

## TP guidé – Modéliser les ventes (25 min)

### 1. Créer la table Calendar (10 min)

1. Dans Power BI Desktop, sélectionnez **Modélisation > Nouvelle table**.
2. Saisissez :

   ```dax
   Calendar =
   CALENDAR(DATE(2013, 1, 1), DATE(2014, 12, 31))
   ```

3. Validez. Dans la vue Table/Données, sélectionnez Calendar. Observez la colonne Date.
4. Si les années de vos données étendent le périmètre initial, adaptez les deux bornes de CALENDAR pour couvrir complètement les ventes (en années civiles entières).
5. Sélectionnez Calendar et créez les colonnes suivantes, une à la fois, avec **Nouvelle colonne** :

   ```dax
   Année = YEAR(Calendar[Date])
   ```

   ```dax
   Mois = MONTH(Calendar[Date])
   ```

   ```dax
   Libellé mois = FORMAT(Calendar[Date], "MMMM")
   ```

   ```dax
   Début mois = DATE(YEAR(Calendar[Date]), MONTH(Calendar[Date]), 1)
   ```

   Si votre installation de Power BI utilise le point-virgule comme séparateur DAX, remplacez les virgules séparant les arguments par des points-virgules.

6. Vérifiez que Date et Début mois sont typées Date. `Début mois` permettra d'afficher une chronologie mensuelle qui distingue les années ; choisissez un format d'affichage mois/année si souhaité.
7. Marquez Calendar comme **table de dates** en choisissant la colonne Date (menu Outils de table ou menu contextuel).
8. Dans la table Calendar, sélectionnez Libellé mois et choisissez **Trier par colonne > Mois**.

![Création d'une table](../../Resources/Images/image61.png)

![Table Calendar créée](../../Resources/Images/image62.png)

![Ajout d'une colonne calculée](../../Resources/Images/image63.png)

![Marquage en tant que table de dates](../../Resources/Images/image64.png)

### 2. Observer un modèle sans relation (5 min)

1. Ouvrez la vue Modèle et repérez Financials (table de faits) et Calendar (dimension).
2. Si une relation a été créée automatiquement, ouvrez ses propriétés et désactivez-la temporairement pour le test ; ne créez pas de deuxième relation.
3. En vue Rapport, ajoutez un histogramme sur une page de test :

   - Axe : `Calendar[Mois]`
   - Valeur : somme de `Financials[Sales]`

4. Observez la forme du graphique. En l'absence de relation, un mois du calendrier ne filtre pas les ventes : un même total peut se répéter.
5. Pour comparer, créez un deuxième histogramme avec `Financials[Month Number]` en axe et la somme de Sales en valeur.

![Vue Modèle avec deux tables](../../Resources/Images/image67.png)

![Ventes par mois sans relation](../../Resources/Images/image68.png)

![Ventes par mois en utilisant Financials](../../Resources/Images/image69.png)

### 3. Créer la relation (10 min)

1. Revenez en vue Modèle.
2. S'il n'existe pas de relation, faites glisser `Calendar[Date]` vers `Financials[Date]`, ou utilisez **Gérer les relations > Nouveau**. Si vous avez désactivé une relation existante, réactivez-la après vérification.
3. Vérifiez les paramètres suivants :

   | Propriété | Valeur |
   | --- | --- |
   | Côté dimension (1) | Calendar[Date] |
   | Côté faits (*) | Financials[Date] |
   | Cardinalité | Un-à-plusieurs (ou plusieurs-à-un selon l'ordre des tables) |
   | Direction du filtre croisé | Unique, de Calendar vers Financials |
   | Relation active | Oui |

4. Validez. Si Power BI indique une erreur, contrôlez le type Date des deux clés et l'unicité de Calendar[Date].
5. Revenez à la page de test et vérifiez que les ventes par mois réagissent désormais à Calendar. Comparez les valeurs pour les mois où Financials contient des ventes.

![Création de la relation](../../Resources/Images/image70.png)

![Comparaison des visuels après création de la relation](../../Resources/Images/image71.png)

## Exercice en autonomie (5 min)

1. Ajoutez à Calendar la colonne calculée Jour :

   ```dax
   Jour = DAY(Calendar[Date])
   ```

2. Créez un graphique avec `Calendar[Libellé mois]` et la somme de Sales ; vérifiez l'ordre chronologique.
3. Sélectionnez une date dans un segment de test et constatez son effet sur les ventes.
4. Expliquez pourquoi Calendar a une ligne par date alors que Financials peut présenter plusieurs lignes pour une même date.

## Validation des acquis

- [ ] Calendar contient une ligne par date, sans trou ni doublon, et couvre toutes les dates de Financials.
- [ ] La relation active est matérialisée par les symboles 1 et * et filtre Financials depuis Calendar.
- [ ] Les mois sont triés chronologiquement.
- [ ] Le filtre Calendar modifie les visuels portant sur Financials.


## Point de reprise

Enregistrez sous `TPSales-M05.pbix`. Le modèle contient Financials et Calendar, reliées par une relation active de type un-à-plusieurs. Supprimez les visuels de test ou conservez-les sur une page distincte nommée Tests.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 92–118, sélection des attributs de date ; simplification du calendrier et ajout de Début mois.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 04](../04-Data-Transformation/TP04-Transformation.md) | [TP 06 →](../06-DAX-Fundamentals/TP06-DAX.md)
