# TP 07 – Création d'un rapport interactif

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M07** · 15h15 – 16h30 · 1h15 (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 55 min (40 min guidées + 15 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M06.pbix`. Les mesures Total Ventes, Total Profit, Total Unités Vendues, Profit Moyen, Nombre Lignes, Nombre Produits, Ventes Moyennes et Taux Marge sont disponibles.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Concevoir un rapport visuel répondant aux trois questions métier.
- Utiliser des cartes d'indicateurs, des graphiques, des segments et des filtres.
- Configurer les interactions et formater le rapport pour la lecture.

## TP guidé – Page Synthèse financière (40 min)

### 1. Initier la page et les KPI (8 min)

1. Créez une page nommée `Synthèse financière`.
2. Utilisez **Insertion > Zone de texte** pour ajouter le titre « Rapport de synthèse – Rapport financier ». Appliquez une taille et un style lisibles.
3. Créez quatre visuels de type **Carte** pour présenter :

   | Indicateur | Mesure |
   | --- | --- |
   | Ventes | Total Ventes |
   | Bénéfice | Total Profit |
   | Unités vendues | Total Unités Vendues |
   | Taux de marge | Taux Marge |

4. Alignez les cartes en haut du canevas et donnez à chacune un titre explicite. Vous pouvez ajouter un logo uniquement s'il est fourni et autorisé.

![Insertion du titre](../../Resources/Images/image100.png)

![Exemple de cartes d'indicateurs du TP initial](../../Resources/Images/image158.png)

### 2. Visualiser l'évolution des bénéfices (8 min)

1. Ajoutez un **graphique en courbes**.
2. Placez `Calendar[Début mois]` en axe X (champ Date brut, et non hiérarchie automatique) et `[Total Profit]` en axe Y.
3. Affichez les mois dans l'ordre chronologique et formatez les dates en mois/année pour distinguer 2013 et 2014.
4. Donnez au graphique le titre « Bénéfices par mois et par année ».
5. Activez les étiquettes si elles restent lisibles. Identifiez la période la plus rentable en consultant les valeurs affichées.
6. Pour tester la navigation hiérarchique, créez temporairement un histogramme avec Année puis Libellé mois en axe et Total Profit en valeur. Utilisez les commandes de descente/remontée du niveau de détail. Vous pouvez supprimer ce visuel de test ensuite.

![Exemples de navigation hiérarchique sur les dates](../../Resources/Images/image103.png)

![Exemple de bénéfices par période](../../Resources/Images/image105.png)

### 3. Visualiser les performances géographiques (6 min)

1. Dans les propriétés du champ `Financials[Country]`, définissez la catégorie de données Pays/Région si disponible.
2. Ajoutez un visuel cartographique autorisé par votre environnement (Carte ou Azure Maps selon votre version). Placez Country dans Emplacement et Total Profit dans Taille des bulles.
3. Vérifiez que les pays sont correctement géolocalisés. Si le visuel cartographique est indisponible ou interdit, utilisez à la place un **graphique à barres** : axe Country, valeur Total Profit, tri décroissant.
4. Ajoutez le titre « Bénéfices par pays ». Identifiez le pays ayant le Total Profit le plus élevé.

![Exemple de carte des bénéfices par pays](../../Resources/Images/image106.png)

### 4. Analyser les ventes par produit et segment (6 min)

1. Ajoutez un **histogramme groupé**.
2. Configurez-le comme suit :

   | Zone | Champ |
   | --- | --- |
   | Axe X | Financials[Product] |
   | Axe Y | Total Ventes |
   | Légende | Financials[Segment] |

3. Donnez-lui le titre « Ventes par produit et segment ». Comparez les barres et utilisez les infobulles pour identifier les combinaisons performantes.
4. Disposez-le sous le graphique temporel et le visuel géographique.

![Exemple d'histogramme groupé](../../Resources/Images/image107.png)

### 5. Rendre le rapport interactif (8 min)

1. Ajoutez un segment `Calendar[Année]` (et éventuellement Libellé mois).
2. Ajoutez deux segments `Financials[Country]` et `Financials[Product]` ; ajoutez Segment si l'espace le permet.
3. Sélectionnez 2013 dans le segment Année. Vérifiez l'évolution des quatre KPI et des graphiques, puis sélectionnez un pays.
4. Sélectionnez un produit dans l'histogramme : observez le filtrage ou la mise en surbrillance des autres visuels. Utilisez **Modifier les interactions** si nécessaire pour contrôler le comportement.
5. Dans le volet Filtres, repérez les filtres du visuel, de la page et de toutes les pages. Ne les appliquez pas simultanément pour ce test.
6. Effacez les sélections et vérifiez que le rapport revient à l'ensemble du périmètre.

![Exemple de segment de date](../../Resources/Images/image109.png)

![Exemple de hiérarchie de dates](../../Resources/Images/image111.png)

![Les trois niveaux de filtres](../../Resources/Images/image94.png)

### 6. Appliquer une mise en forme cohérente (4 min)

1. Choisissez un thème dans **Affichage**.
2. Utilisez le volet Format pour harmoniser les titres, unités d'affichage, couleurs et formats de nombres.
3. Alignez les visuels et évitez les chevauchements. Assurez-vous que les titres décrivent exactement les données présentées.

![Choix d'un thème](../../Resources/Images/image112.jpeg)

![Volet Format](../../Resources/Images/image113.png)

![Exemple de rapport source, à adapter aux mesures et données de votre projet](../../Resources/Images/image1.png)

## Exercice en autonomie – Page Analyse des produits (15 min)

1. Créez une deuxième page intitulée `Analyse des produits`.
2. Ajoutez un tableau avec Product, Total Ventes, Total Profit et Taux Marge.
3. Ajoutez un graphique à barres avec Product et Ventes Moyennes.
4. Dans le filtre Product de **ce visuel seulement**, choisissez **N premiers**, saisissez 3 et déposez Ventes Moyennes dans **Par valeur**. Appliquez le filtre et triez le graphique par valeur décroissante.
5. Ajoutez un segment Année et un segment Segment.
6. Identifiez les trois produits ayant les ventes moyennes par ligne les plus élevées. Remplacez temporairement le critère Top 3 par Total Profit et comparez les résultats, puis revenez au critère initial.
7. Contrôlez que le Top 3 ne filtre pas automatiquement l'ensemble de la page via un filtre de page. Selon le nombre de produits disponibles ou les ex æquo, le nombre de valeurs affichées peut différer.

![Configuration du filtre N premiers](../../Resources/Images/image95.png)

![Application du filtre Top 3](../../Resources/Images/image96.png)

![Exemple de résultat Top 3](../../Resources/Images/image97.png)

## Questions métier et restitution

À partir de votre rapport, complétez le tableau avec les résultats réellement observés, après réinitialisation de vos filtres.

| Question | Résultat et justification |
| --- | --- |
| Quel mois et quelle année ont le bénéfice total le plus élevé ? | ... |
| Quel pays a le bénéfice total le plus élevé ? | ... |
| Quels produit et segment ont les ventes les plus élevées ? Quelle est leur rentabilité ? | ... |

> Ne recopiez pas les montants des captures du TP d'origine : les transformations et le périmètre temporel retenus peuvent différer. Décembre 2014 a été exclu au module 04. Les ventes et les bénéfices apportent des informations utiles, mais ne suffisent pas à eux seuls pour prendre une décision d'investissement.

## Validation des acquis

- [ ] Deux pages de rapport clairement nommées sont présentes.
- [ ] Les KPI, le graphique temporel et les graphiques par pays et produit/segment sont cohérents.
- [ ] Les mois sont présentés chronologiquement, sans confusion entre années.
- [ ] Les segments modifient les indicateurs attendus.
- [ ] Le filtre Top 3 de la deuxième page utilise la mesure voulue.
- [ ] Les trois questions métier sont documentées avec les résultats du projet, et non ceux des captures.


## Point de reprise

Enregistrez sous `TPSales-M07.pbix`. Le rapport comprend une page Synthèse financière et une page Analyse des produits. Masquez ou supprimez la page Tests avant publication ; réinitialisez les filtres.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 166–173, 179–199, 202–228 et sélection des étapes 283–308. Les cartes KPI et l'exercice Top 3 sont adaptés aux mesures du parcours.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 06](../06-DAX-Fundamentals/TP06-DAX.md) | [TP 08 →](../08-PowerBI-Service/TP08-Publication.md)
