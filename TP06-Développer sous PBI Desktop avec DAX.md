# TP 06 – Introduction au langage DAX

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M06** · 14h15 – 15h00 · 45 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 30 min (22 min guidées + 8 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M05.pbix`. Les tables Financials et Calendar sont reliées et les données ont été chargées.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Distinguer une colonne calculée d'une mesure.
- Créer des mesures explicites pour les principaux indicateurs de vente.
- Observer le contexte de filtre et formater les résultats.

> Créez chaque mesure séparément. Nommez-les exactement comme indiqué afin que les modules suivants puissent les réutiliser. Utilisez des points-virgules à la place des virgules entre arguments si votre configuration régionale DAX le demande.

## TP guidé – Calculer les indicateurs (22 min)

### 1. Créer les mesures d'agrégation (8 min)

1. Sélectionnez la table Financials dans le volet Données.
2. Cliquez sur **Nouvelle mesure** (ruban Accueil ou Modélisation, selon l'interface).
3. Saisissez et validez la première mesure :

   ```dax
   Total Unités Vendues = SUM(Financials[Units Sold])
   ```

4. Créez de la même façon les mesures suivantes :

   ```dax
   Total Ventes = SUM(Financials[Sales])
   ```

   ```dax
   Total Profit = SUM(Financials[Profit])
   ```

   ```dax
   Profit Moyen = AVERAGE(Financials[Profit])
   ```

   ```dax
   Nombre Lignes = COUNTROWS(Financials)
   ```

5. Repérez l'icône de calculatrice devant chaque mesure. En vue Table/Données, observez que ces mesures ne deviennent pas des colonnes contenant des valeurs par ligne.

![Bouton Nouvelle mesure](../../Resources/Images/image57.jpeg)

![Mesure ajoutée à Financials](../../Resources/Images/image59.png)

### 2. Comparer les agrégations et formater (7 min)

1. En vue Rapport, sur une page `Tests` (créez-la si nécessaire), ajoutez une **Carte** et faites-y glisser Total Profit.
2. Créez une deuxième carte avec la colonne Profit, puis vérifiez que l'agrégation Somme renvoie la même valeur que Total Profit dans le même contexte de filtre.
3. Modifiez l'agrégation de la deuxième carte de Somme vers Moyenne. Comparez avec Profit Moyen (placez la mesure dans une autre carte).
4. Ajoutez une carte Nombre Lignes. Comparez avec le nombre d'enregistrements dans la vue Table à filtres identiques.
5. Dans les outils de mesure, choisissez un format monétaire cohérent avec le fichier pour Total Ventes, Total Profit et Profit Moyen (par exemple deux décimales si pertinent). Formatez Nombre Lignes en entier, et Total Unités Vendues selon la précision source. N'inventez pas une devise si elle n'a pas été confirmée.

![Visuel Carte](../../Resources/Images/image74.png)

![Modification de l'agrégation vers Moyenne](../../Resources/Images/image77.png)

![Formatage d'une mesure](../../Resources/Images/image81.png)

### 3. Calculer le taux de marge et observer les filtres (7 min)

1. Créez cette mesure :

   ```dax
   Taux Marge = DIVIDE([Total Profit], [Total Ventes])
   ```

2. Définissez son format sur Pourcentage avec une ou deux décimales. `DIVIDE` renvoie une valeur vide si le dénominateur est nul ou vide, en l'absence de résultat alternatif.
3. Créez un tableau de test contenant `Financials[Product]`, Total Ventes, Total Profit et Taux Marge.
4. Ajoutez un segment avec Country. Sélectionnez un pays puis réinitialisez le filtre.
5. Observez la variation des indicateurs par produit/pays : une mesure est évaluée dans le contexte défini par les filtres et le visuel. Le taux de marge total est recalculé à partir des totaux ; ce n'est pas la moyenne simple des taux par produit.

## Exercice en autonomie (8 min)

Créez deux nouvelles mesures :

- `Nombre Produits` : nombre de produits distincts ayant des lignes dans Financials (fonction DISTINCTCOUNT).
- `Ventes Moyennes` : ventes moyennes par ligne (utilisez DIVIDE et les mesures Total Ventes et Nombre Lignes).

Affichez-les dans deux cartes puis filtrez sur un produit. Notez le résultat, comparez le nombre de produits avec le profilage du module 03 en tenant compte des nouvelles lignes du module 04, puis réinitialisez les segments. Si Product présente une valeur vide, DISTINCTCOUNT peut la compter : traitez ce cas avant de conclure.

| Indicateur | Valeur globale | Valeur pour le produit choisi |
| --- | --- | --- |
| Nombre Produits | ... | ... |
| Ventes Moyennes | ... | ... |
| Taux Marge | ... | ... |

## Bonus – Comprendre une moyenne (hors temps prévu)

Comparez `Profit Moyen` avec `DIVIDE([Total Profit], [Nombre Lignes])`. Si Profit contient des valeurs vides, AVERAGE exclut ces valeurs alors que COUNTROWS compte toutes les lignes ; un écart est donc possible. Les fonctions de filtrage avancé et de Time Intelligence seront étudiées au niveau intermédiaire.

## Validation des acquis

- [ ] Les mesures explicites fonctionnent et sont présentes dans Financials.
- [ ] Les agrégations implicites et explicites équivalentes donnent le même résultat à filtres égaux.
- [ ] Nombre Lignes ne doit pas être interprété comme un nombre de transactions si le grain des données ne le permet pas.
- [ ] Taux Marge est formaté en pourcentage.
- [ ] Les mesures réagissent aux filtres, et les segments de test sont réinitialisés.


## Point de reprise

Enregistrez sous `TPSales-M06.pbix`. Les huit mesures nommées dans ce module restent dans Financials, prêtes à être réutilisées pour les prochains rapports.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 86–91, 119–138 et 156. Nommage harmonisé ; mesures Total Ventes, Ventes Moyennes et Taux Marge ajoutées ou adaptées.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 05](../05-Data-Modeling/TP05-Modelisation.md) | [TP 07 →](../07-Data-Visualization/TP07-Visualisation.md)
