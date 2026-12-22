# TP 03 – Qualité et nettoyage des données

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M03** · 10h00 – 10h45 · 45 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 30 min (25 min guidées + 5 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M02.pbix` puis **Accueil > Transformer les données**. Sélectionnez la requête `Financials`.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Auditer les données grâce au profilage de colonnes.
- Identifier les types incorrects et les erreurs de conversion.
- Normaliser des valeurs textuelles, renommer et filtrer des colonnes.

## TP guidé – Auditer puis nettoyer (25 min)

### 1. Analyser les valeurs et la qualité

1. Sélectionnez `Country`, puis ouvrez le filtre de colonne.
2. Relevez les valeurs distinctes présentes (le TP source indique Canada, France, Germany, Mexico et United States of America ; vérifiez votre fichier). Fermez sans appliquer de filtre.
3. Dans **Affichage**, activez **Qualité de colonne**, **Distribution de colonne** et **Profil de colonne**.
4. Si le profilage indique « 1 000 premières lignes », choisissez le profilage sur l'ensemble du jeu de données si la taille du fichier le permet.
5. Sélectionnez `Profit`. Relevez la valeur maximale affichée et le nombre de lignes de la table.
6. Recherchez les cellules vides ou en erreur dans les colonnes principales et notez vos observations.

![Valeurs distinctes de Country](../../Resources/Images/image7.png)

![Options de profilage](../../Resources/Images/image9.png)

![Profil de la colonne Profit](../../Resources/Images/image10.png)

> Une ligne représente un enregistrement de vente agrégé selon la granularité du fichier ; le nombre de lignes n'est pas nécessairement le nombre de transactions commerciales.

### 2. Comprendre les types et les erreurs

1. Vérifiez que le type de `Country` est **Texte**.
2. Modifiez volontairement son type en **Nombre entier** en ajoutant une nouvelle étape (ne remplacez pas une étape existante).
3. Cliquez sur une cellule en erreur et lisez le détail.
4. Supprimez uniquement l'étape de test que vous venez d'ajouter dans **Étapes appliquées** ; si plusieurs étapes ont été ajoutées pendant le test, retirez-les en ordre inverse. Vérifiez que les pays redeviennent du texte.
5. Observez le type de `Units Sold`. Testez la conversion vers Nombre entier sur une nouvelle étape, comparez les valeurs avant/après, puis supprimez cette étape de test. Conservez un type numérique décimal pour le projet tant que l'arrondi des quantités n'est pas validé par le métier.

![Erreur de conversion de Country](../../Resources/Images/image13.png)

![Suppression d'une étape](../../Resources/Images/image14.png)

![Modification du type de données](../../Resources/Images/image15.png)

### 3. Normaliser et filtrer

| Colonne | Manipulation | Résultat attendu |
| --- | --- | --- |
| Segment | **Transformer > Format > MAJUSCULES** | Segments en majuscules |
| Country | **Transformer > Format > MAJUSCULES** | Pays en majuscules |
| Month Name (si présente) | Double-cliquer sur l'en-tête et renommer en `Month` | Nom de colonne simplifié |
| Product | Décocher `Montana` dans le filtre | Produit écarté du périmètre du rapport |
| Segment | **Remplacer les valeurs** : `MIDMARKET` par `MID-MARKET` | Libellé uniformisé |

![Mise en majuscules](../../Resources/Images/image17.png)

![Renommage de Month Name](../../Resources/Images/image21.png)

![Filtrage du produit Montana](../../Resources/Images/image22.png)

![Remplacement de valeurs](../../Resources/Images/image24.png)

Le filtre sur Montana est une règle métier du cas pratique ; il ne signifie pas que les données du produit sont incorrectes.

### 4. Relire les étapes

Dans les étapes appliquées, identifiez les étapes de mise en forme, renommage, filtrage et remplacement. Cliquez sur une étape avant le filtre du produit, puis sur la dernière étape, pour constater son effet.

![Étapes appliquées](../../Resources/Images/image23.png)

## Exercice en autonomie (5 min)

Utilisez le filtre de colonne, la distribution et le profil de colonne pour examiner `Product`. Complétez les résultats sans modifier la requête.

| Contrôle | Résultat observé |
| --- | --- |
| Nombre de produits distincts après filtrage | ... |
| Nombre de lignes avant filtrage de Montana | ... |
| Nombre de lignes après filtrage | ... |
| Profit maximal du périmètre nettoyé | ... |
| Valeurs en erreur sur Country, Product et Sales | ... |

## Validation des acquis

- [ ] Country et Segment sont en majuscules ; le libellé MID-MARKET est homogène.
- [ ] Montana n'apparaît plus dans les données filtrées.
- [ ] La colonne Country a retrouvé le type Texte après le test.
- [ ] Les unités vendues restent numériques ; aucune perte de précision non autorisée n'est introduite.
- [ ] Les valeurs manquantes ou erreurs restantes sont identifiées avec le formateur.


## Point de reprise

Cliquez sur **Fermer et appliquer** puis enregistrez sous `TPSales-M03.pbix`. La requête Financials est nettoyée, les filtres métier sont documentés et aucun test d'erreur volontaire ne subsiste.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 8–35 ; audit, test de type et règles de nettoyage conservés, avec une conversion d'unités non destructive.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 02](../02-Data-Import/TP02-Importation.md) | [TP 04 →](../04-Data-Transformation/TP04-Transformation.md)
