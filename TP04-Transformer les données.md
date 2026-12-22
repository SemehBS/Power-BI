# TP 04 – Transformation et enrichissement des données

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M04** · 11h00 – 12h30 · 1h30 (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 65 min (55 min guidées + 10 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M03.pbix`, puis l'éditeur Power Query. Vérifiez que `Données de vente RAW.xlsx` et `MAJ 01.xlsx` sont disponibles localement. `MAJ 02.xlsx` est réservé au bonus.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Extraire des attributs de date et créer des colonnes calculées dans Power Query.
- Définir une règle de classification géographique.
- Ajouter des lignes d'une nouvelle source et comprendre l'ordre des étapes.
- Charger un jeu de données prêt à être modélisé.

## TP guidé – Enrichir les ventes (55 min)

### Atelier 4.1 – Préparer les attributs temporels (10 min)

1. Dans `Financials`, vérifiez que `Date` est de type **Date** (pas Texte).
2. Supprimez les colonnes `Year`, `Month` et `Month Number` si elles existent. Elles seront recalculées depuis la date source.
3. Sélectionnez `Date`, puis utilisez le ruban **Ajouter une colonne > Date** pour créer trois nouvelles colonnes, en les renommant si nécessaire :

   | Colonne à créer | Transformation |
   | --- | --- |
   | Year | Année |
   | Month | Nom du mois |
   | Month Number | Numéro du mois |

4. Vérifiez les types : Year et Month Number en nombres entiers, Month en texte. Conservez la colonne Date d'origine.

![Suppression des anciennes colonnes](../../Resources/Images/image26.png)

![Extraction de l'année](../../Resources/Images/image27.png)

![Extraction du nom du mois](../../Resources/Images/image28.png)

![Extraction du numéro du mois](../../Resources/Images/image29.png)

### Atelier 4.2 – Calculer les indicateurs ligne à ligne (10 min)

1. Relevez le montant du Profit, des Sales et du COGS sur une ou deux lignes afin de pouvoir les comparer.
2. Supprimez la colonne `Profit` d'origine.
3. Sélectionnez **Ajouter une colonne > Colonne personnalisée**, nommez-la `Profit` et saisissez cette expression Power Query (langage M) :

   ```powerquery
   [Sales] - [COGS]
   ```

4. Définissez le type de la colonne sur un type numérique adapté aux montants (par exemple Nombre décimal fixe si compatible avec la précision de la source). Vérifiez la formule sur les lignes relevées.
5. Créez une autre colonne personnalisée `Manufacturing Cost` :

   ```powerquery
   [Units Sold] * [Manufacturing Price]
   ```

6. Vérifiez le type numérique et quelques valeurs calculées.

![Calcul de Profit par soustraction](../../Resources/Images/image32.png)

![Ajout d'une colonne personnalisée](../../Resources/Images/image35.png)

![Fenêtre de calcul Manufacturing Cost](../../Resources/Images/image36.png)

**Attention :** Manufacturing Cost est une estimation des coûts de fabrication à partir des données disponibles. Ce n'est pas forcément le coût comptable COGS.

### Atelier 4.3 – Définir le périmètre temporel (5 min)

1. Ouvrez le filtre de la colonne `Date`.
2. Choisissez **Filtres chronologiques > Avant** et saisissez le 1er décembre 2014.
3. Vérifiez que la borne est strictement antérieure à cette date, par exemple en contrôlant la date maximale du résultat.
4. Notez cette règle métier : décembre 2014 est exclu du périmètre. Le rapport final devra en tenir compte.

![Filtre chronologique](../../Resources/Images/image33.png)

![Saisie de la date limite](../../Resources/Images/image34.png)

### Atelier 4.4 – Classer les pays par région (10 min)

1. Ouvrez **Ajouter une colonne > Colonne conditionnelle**.
2. Nommez la colonne `Région`.
3. Choisissez `Country` comme colonne de test, l'opérateur **est égal à**, et ajoutez les clauses ci-dessous (une clause par pays).

   | Valeur de Country | Résultat Région |
   | --- | --- |
   | FRANCE | Europe |
   | GERMANY | Europe |
   | CANADA | North America |
   | MEXICO | North America |
   | UNITED STATES OF AMERICA | North America |
   | CHINA | Asia |
   | JAPAN | Asia |
   | Sinon | Autres |

   Vérifiez les libellés exacts du fichier : s'ils diffèrent, adaptez les clauses en respectant les majuscules. Les règles Asia anticipent l'ajout du nouveau fichier.

4. Validez, définissez le type Texte, puis renommez l'étape **Ajout Région**. Ajoutez une description de la règle dans ses propriétés si votre interface le permet.
5. Vérifiez les pays et les régions associés. Ouvrez les paramètres de l'étape pour corriger une règle si nécessaire.

![Ajout d'une colonne conditionnelle](../../Resources/Images/image37.png)

![Exemple de configuration des conditions (source à adapter à la table ci-dessus)](../../Resources/Images/image38.png)

![Modification d'une étape appliquée](../../Resources/Images/image39.png)

> Les pays sont classés d'après les règles de ce TP. Le Mexique appartient à l'Amérique du Nord ; les règles de l'ancien TP doivent être ajustées en conséquence.

### Atelier 4.5 – Ajouter les nouvelles ventes (20 min)

Le fichier `MAJ 01.xlsx` apporte des ventes pour la Chine et le Japon. Le TP initial annonce 50 lignes : vérifiez ce volume dans le fichier réellement fourni.

1. Dans Power Query, sélectionnez **Accueil > Nouvelle source > Classeur Excel**, puis ouvrez le fichier `MAJ 01.xlsx`.
2. Sélectionnez la table de données correspondante. Renommez cette requête `MAJ01`.
3. Inspectez les en-têtes et les types ; ils doivent correspondre aux colonnes de la table source Financials avant les enrichissements. Si nécessaire, renommez les champs de MAJ01 pour aligner les noms (les ajouts se font par nom de colonne, non par position). Vérifiez la présence de Country, Product, Segment, Date, Sales, COGS, Units Sold et Manufacturing Price. Ne créez pas de données manquantes arbitrairement : demandez validation au formateur si les schémas diffèrent.

![Connexion au fichier de mise à jour](../../Resources/Images/image43.png)

![Nouveaux pays du fichier MAJ 01](../../Resources/Images/image44.png)

4. Sélectionnez la requête `Financials` et sa dernière étape appliquée.
5. Utilisez **Accueil > Combiner > Ajouter des requêtes** (et non Fusionner les requêtes) puis choisissez MAJ01.
6. Observez le résultat : les champs ajoutés auparavant, tels que Région et Manufacturing Cost, peuvent contenir des valeurs nulles sur les nouvelles lignes ; les règles de nettoyage et de filtrage n'ont pas été rejouées sur MAJ01 si l'ajout est placé à la fin.

![Choix Ajouter des requêtes](../../Resources/Images/image45.png)

![Sélection de la deuxième requête](../../Resources/Images/image46.png)

![Exemple de valeurs nulles après ajout tardif](../../Resources/Images/image48.png)

7. Corrigez l'ordre des étapes : déplacez l'étape d'ajout de requêtes juste après la navigation de la source Financials, avant les étapes de typage/nettoyage/enrichissement. Utilisez le menu de déplacement ou le glisser-déposer si disponible. Si le déplacement est impossible, supprimez uniquement l'ajout tardif, sélectionnez l'étape Navigation et insérez l'ajout à cet endroit (confirmez l'insertion si Power Query vous le demande). Une seule étape d'ajout doit subsister.
8. Sélectionnez la dernière étape de Financials. Vérifiez qu'aucune étape n'est en erreur. Assurez-vous que les nouvelles lignes ont subi les mêmes transformations : uppercase, filtre Montana, date limite, Profit, Manufacturing Cost et Région. Si une transformation référence un champ inexistant, vérifiez l'alignement du schéma et la position de l'ajout.
9. Dans la liste des requêtes, faites un clic droit sur `MAJ01` et désactivez **Activer le chargement** pour éviter de charger séparément les mêmes ventes dans le modèle. Conservez la requête utilisée par Financials.
10. Vérifiez les propriétés et le nombre de lignes après ajout. Il peut être inférieur à la somme brute des deux sources à cause des filtres métier.

## Exercice en autonomie (10 min)

Effectuez les contrôles ci-dessous sur la dernière étape de Financials. Utilisez les filtres temporaires pour examiner les nouvelles lignes, puis supprimez ces filtres de contrôle.

| Contrôle | Résultat observé |
| --- | --- |
| Nombre de lignes de MAJ01 | ... |
| Nombre de lignes de Financials avant / après ajout et filtres | ... |
| Pays CHINA et JAPAN présents parmi les lignes conservées ? | ... |
| Région des lignes asiatiques conservées | ... |
| Profit et Manufacturing Cost renseignés sur ces lignes (ou anomalie justifiée) | ... |
| Date maximale du périmètre | ... |

Expliquez en une phrase pourquoi la position de l'étape d'ajout est déterminante.

## Bonus – À traiter selon le rythme du groupe (hors temps prévu)

- Depuis Date, ajoutez les colonnes Jour de la semaine et Nom du jour (captures `image30.png` et `image31.png` du TP source).
- Sur une requête de test, créez un libellé de date avec **Ajouter une colonne > Fusionner les colonnes** en conservant les colonnes sources. Pour une date complète réelle, utilisez **Date** comme origine ; le jour de semaine n'est pas le jour du mois. Voir [image49](../../Resources/Images/image49.png) et [image50](../../Resources/Images/image50.png) pour le geste de fusion.
- Si MAJ02 est disponible, dupliquez le projet avant le bonus. Importez `MAJ 02.xlsx` dans une requête distincte. Si les valeurs vides de Country et Product signifient réellement « même valeur que la ligne précédente », utilisez **Remplir > Vers le bas** dans cette requête, avant tout regroupement ou réordonnancement, puis vérifiez les lignes de début de groupe. N'écrasez pas le fichier RAW et ne remplissez pas à travers deux groupes non liés. Ajoutez cette requête au projet de test uniquement.

![Exemple de fichier comportant des valeurs manquantes](../../Resources/Images/image51.png)

![Remplissage vers le bas](../../Resources/Images/image54.png)

## Validation des acquis

- [ ] Financials contient Date, Year, Month, Month Number, Profit, Manufacturing Cost et Région.
- [ ] Les transformations s'appliquent aux deux sources de données.
- [ ] MAJ01 reste une requête de préparation sans chargement autonome.
- [ ] Les calculs ligne à ligne ont été vérifiés et les pays sont correctement classés.
- [ ] Les filtres métier (Montana et dates avant le 01/12/2014) sont toujours présents.
- [ ] Les étapes appliquées ne présentent pas d'erreur.


## Point de reprise

Cliquez sur **Fermer et appliquer** puis enregistrez sous `TPSales-M04.pbix`. La table de faits unique chargée se nomme Financials et contient les champs enrichis, la mise à jour asiatique filtrée selon les mêmes règles et des dates valides.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 36–69 et 85 pour le tronc commun ; étapes 41–42 et 70–84 adaptées en bonus. L'ordre des transformations est sécurisé.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 03](../03-Data-Cleaning/TP03-Nettoyage.md) | [TP 05 →](../05-Data-Modeling/TP05-Modelisation.md)
