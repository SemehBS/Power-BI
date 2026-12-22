# TP 01 – Introduction à Power BI

> **Devoteam | Power BI Fundamentals – Niveau débutant**  
> **Module M01** · 09h00 – 09h30 · 30 min (cours, démonstration et pratique)  
> **Temps indicatif du TP :** 15 min (10 min guidées + 5 min en autonomie). Les durées sont des repères ; les bonus ne sont pas inclus.

## Point de départ

- Power BI Desktop est installé sur votre ordinateur Windows. Aucun rapport n'est nécessaire pour démarrer.
- Conservez les fichiers sources d'origine inchangés.
- Créez un dossier de travail local pour vos fichiers Power BI. Utilisez **Fichier > Enregistrer sous** pour conserver chaque point de reprise sans écraser le précédent.
- Le formateur peut fournir un fichier corrigé du module précédent si vous n'avez pas terminé celui-ci.

> Les captures du TP d'origine sont référencées dans le dossier `Resources/Images/` à la racine du dépôt. Elles seront visibles après ajout des images au dépôt ; les étapes ci-dessous restent réalisables sans ces captures. Les libellés de l'interface peuvent varier selon la langue et la version de Power BI Desktop.

## Objectifs du TP

- Identifier les composants de Power BI Desktop et leurs rôles.
- Comprendre le besoin métier du cas pratique.
- Repérer les étapes du projet que vous allez construire pendant la journée.

## Contexte métier

Vous êtes chargé d'aider la direction commerciale d'une entreprise à analyser les ventes de ses produits. Votre responsable souhaite un rapport qui l'aide à répondre à trois questions :

1. En quel mois et quelle année le bénéfice total a-t-il été le plus élevé ?
2. Dans quels pays ou régions l'entreprise obtient-elle les meilleurs résultats ?
3. Quels produits et segments présentent les meilleures performances, et pourraient faire l'objet d'une analyse d'investissement ?

Le rapport final sera construit progressivement au fil des modules. La capture ci-dessous en illustre l'esprit (la maquette finale du parcours débutant pourra être différente).

![Exemple de rapport de synthèse financière du TP initial](../../Resources/Images/image1.png)

## TP guidé – Découvrir l'environnement (10 min)

### 1. Démarrer Power BI Desktop

1. Lancez Power BI Desktop depuis le menu Windows.
2. Fermez la fenêtre d'accueil si elle apparaît et créez un rapport vierge.
3. Identifiez les rubans **Accueil**, **Insertion**, **Modélisation** et **Affichage**.

![Fenêtre de démarrage de Power BI Desktop](../../Resources/Images/image2.png)

### 2. Explorer les vues

1. Sélectionnez tour à tour la vue **Rapport**, la vue **Table/Données** et la vue **Modèle** (si elles sont disponibles sans données ; sinon, repérez leurs icônes).
2. Revenez en vue **Rapport**. Identifiez le canevas, la liste des données/champs, les visualisations et le volet des filtres. Certaines zones pourront apparaître seulement après le chargement de données.
3. Repérez le bouton **Transformer les données** dans le ruban Accueil. Vous l'utiliserez au module suivant.

### 3. Identifier le cycle de vie d'un projet BI

Associez chaque tâche à un composant de l'écosystème :

| Tâche | Composant à identifier |
| --- | --- |
| Connecter un classeur Excel | ... |
| Nettoyer et transformer les colonnes | ... |
| Relier des tables et calculer des indicateurs | ... |
| Composer les pages du rapport | ... |
| Mettre un rapport à disposition d'utilisateurs autorisés | ... |

## Exercice en autonomie (5 min)

Pour chacune des trois questions métier, proposez un indicateur (par exemple somme des ventes ou bénéfice total) et une dimension d'analyse (par exemple mois, pays, produit).

| Question | Indicateur | Dimension |
| --- | --- | --- |
| Période la plus rentable | ... | ... |
| Zone la plus performante | ... | ... |
| Produits et segments à analyser | ... | ... |

## Validation des acquis

- [ ] Je sais distinguer la préparation des données, la modélisation et la visualisation.
- [ ] Je sais retrouver les vues principales de Power BI Desktop.
- [ ] Je peux expliquer l'objectif du rapport en une phrase.


## Point de reprise

Enregistrez le projet vide sous `TPSales-M01.pbix` (si votre version de Desktop accepte l'enregistrement d'un rapport vide ; sinon, enregistrez-le dès le module 02).

## Traçabilité

Ce TP s'appuie sur le document initial `Instructions TPN°1.md` : introduction, prérequis, étapes 1–2 ; atelier de prise en main ajouté.. Les étapes sont reformulées et sélectionnées pour le parcours débutant.

---

[TP 02 →](../02-Data-Import/TP02-Importation.md)
