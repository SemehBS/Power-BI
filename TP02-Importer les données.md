# TP 02 – Connexion aux sources de données

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M02** · 09h30 – 10h00 · 30 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 20 min (15 min guidées + 5 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M01.pbix` ou un rapport vierge. Le classeur `Données de vente RAW.xlsx` doit être disponible localement (dossier `Datasets/` du dépôt ou dossier fourni par le formateur).
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Se connecter à une source Excel et identifier une table de données.
- Utiliser le Navigateur pour prévisualiser les données.
- Ouvrir Power Query et repérer les étapes d'importation.

## TP guidé – Importer les ventes (15 min)

### 1. Sélectionner la source

1. Dans Power BI Desktop, ouvrez **Accueil > Obtenir des données > Classeur Excel**.
2. Parcourez votre dossier de travail et sélectionnez `Données de vente RAW.xlsx`.
3. Cliquez sur **Ouvrir**.

![Sélection du connecteur Excel](../../Resources/Images/image3.png)

### 2. Explorer le Navigateur

1. Dans la liste du Navigateur, observez les objets proposés : feuille de calcul et tableau Excel, selon le contenu du classeur.
2. Cliquez sur l'objet de type **table** nommé `Financials` (et non la feuille qui le contient).
3. Dans l'aperçu, repérez les colonnes `Country`, `Product`, `Segment`, `Units Sold`, `Sales`, `COGS`, `Profit` et `Date`.
4. Identifiez la différence entre les boutons **Charger** et **Transformer les données**. Choisissez **Transformer les données**, car les transformations seront effectuées avant la finalisation du modèle.

![Présentation du Navigateur](../../Resources/Images/image4.png)

![Sélection de la table Financials](../../Resources/Images/image5.png)

### 3. Découvrir l'éditeur Power Query

Dans l'éditeur :

1. Repérez le volet des requêtes à gauche, l'aperçu des données au centre et les paramètres de la requête à droite.
2. Sélectionnez la requête `Financials`. Renommez-la si nécessaire pour obtenir exactement ce nom.
3. Dans **Étapes appliquées**, cliquez sur les étapes `Source`, `Navigation` et `Type modifié` si elles existent. Observez le résultat sans supprimer d'étape.
4. Cliquez de nouveau sur la dernière étape pour retrouver l'aperçu complet.
5. Pour disposer d'un fichier de reprise, sélectionnez **Accueil > Fermer et appliquer**. Attendez la fin du chargement.

![Interface de Power Query](../../Resources/Images/image6.png)

## Exercice en autonomie (5 min)

Dans Desktop ou Power Query, classez les colonnes suivantes par type attendu. Ne modifiez pas encore les types.

| Colonne | Type de données attendu |
| --- | --- |
| Country | ... |
| Product | ... |
| Units Sold | ... |
| Sales | ... |
| Date | ... |

Question : pourquoi sélectionner une table Excel structurée plutôt qu'une feuille entière ?

## Validation des acquis

- [ ] La source est le bon classeur Excel, et seule la table Financials est importée.
- [ ] Je sais expliquer quand utiliser Transformer les données plutôt que Charger.
- [ ] Je sais retrouver la requête Financials et sa liste d'étapes appliquées.
- [ ] Je retrouve Financials dans le volet Données de Power BI Desktop.


## Point de reprise

Enregistrez sous `TPSales-M02.pbix`. Le modèle contient une table `Financials` issue du classeur Excel et sa requête est accessible dans Power Query.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 3–7 ; chargement et point de reprise ajoutés pour rendre le module autonome.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 01](../01-Introduction/TP01-Introduction.md) | [TP 03 →](../03-Data-Cleaning/TP03-Nettoyage.md)
