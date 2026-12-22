# TP 08 – Publication sur Power BI Service

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M08** · 16h30 – 17h00 · 30 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 20 min (15 min guidées + 5 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Ouvrez `TPSales-M07.pbix`. Utilisez uniquement des données de formation autorisées à être publiées et le compte/espace de travail indiqué par le formateur. Si les accès ou autorisations manquent, suivez le TP en démonstration.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Comprendre le lien entre Power BI Desktop et Power BI Service.
- Publier un rapport dans un espace de travail autorisé.
- Identifier le rapport et le modèle sémantique, puis consulter le résultat.

> Ne sélectionnez pas **Publier sur le web (public)** et ne partagez pas le rapport avec d'autres utilisateurs sans accord du formateur. Les capacités de publication, de collaboration et de partage dépendent notamment de la licence, des droits et des paramètres de l'organisation.

## TP guidé – Publier son rapport (15 min)

### 1. Préparer la publication

1. Vérifiez que les pages Tests ont été masquées ou supprimées et que les filtres de la synthèse sont réinitialisés.
2. Enregistrez sous `TPSales-M08.pbix`.
3. Dans **Accueil**, cliquez sur **Publier** et connectez-vous au compte professionnel de formation quand cela vous est demandé.
4. Sélectionnez l'espace de travail autorisé par le formateur (par exemple un espace de formation ou Mon espace de travail si autorisé).
5. Lancez la publication. Si un rapport de même nom existe, ne le remplacez pas sans vérifier qu'il vous appartient et que le formateur l'autorise.

![Sélection de l'espace de travail](../../Resources/Images/image114.png)

### 2. Consulter le rapport

1. À partir du message de confirmation, cliquez sur le lien d'ouverture du rapport.
2. Dans le navigateur, vérifiez que les deux pages du rapport sont présentes.
3. Naviguez vers **Synthèse financière**, puis **Analyse des produits**.
4. Testez le segment Année, observez les variations et réinitialisez les filtres.

![Ouverture du rapport dans Power BI Service](../../Resources/Images/image115.jpeg)

![Rapport dans le navigateur](../../Resources/Images/image116.png)

### 3. Retrouver les éléments publiés

1. Dans Power BI Service, ouvrez **Espaces de travail**.
2. Sélectionnez l'espace de travail dans lequel vous venez de publier.
3. Identifiez les éléments liés à votre rapport : le **rapport** (pages/visuels) et le **modèle sémantique** (tables, relations, mesures).
4. Rouvrez le rapport depuis la liste.

![Liste des espaces de travail](../../Resources/Images/image117.png)

![Rapport et modèle sémantique dans le Service](../../Resources/Images/image118.png)

## Exercice en autonomie (5 min)

| Vérification | Réponse |
| --- | --- |
| Nom du rapport publié | ... |
| Nom de l'espace de travail | ... |
| Les deux pages sont-elles consultables ? | ... |
| Le filtre Année a-t-il l'effet attendu ? | ... |
| Quelle est la différence entre un rapport et un modèle sémantique ? | ... |

Si vous suivez la démonstration faute d'accès, indiquez-le et décrivez les deux éléments observés dans la démonstration.

## Validation des acquis

- [ ] Le fichier local est enregistré.
- [ ] Le rapport a été publié dans l'espace autorisé, ou la démonstration a été suivie.
- [ ] Les visuels et les filtres fonctionnent après publication.
- [ ] Je sais retrouver le rapport et le modèle sémantique.
- [ ] Aucun accès public ou partage non autorisé n'a été créé.


## Point de reprise

Enregistrez localement une copie `TPSales-M08.pbix` (idéalement avant publication) et gardez le nom de l'espace de travail ainsi que le statut de publication dans vos notes. Un fichier PBIX ne contient pas l'état des autorisations ni la configuration de l'espace cloud.

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : étapes 229–237 ; contrôle des filtres et distinction entre rapport et modèle sémantique ajoutés.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[← TP 07](../07-Data-Visualization/TP07-Visualisation.md) | [TP 09 →](../09-Final-Assessment/TP09-Challenge-Final.md)
