# Générer un rapport de vente dans Power BI Desktop

> Travaux pratiques Power BI --- version Markdown pour GitHub.

Dans ce tutoriel, on se propose de créer un rapport de bout en bout en
passant par toutes les étapes nécessaires de gestion d'un projet BI à
savoir :

-   Identification et importation des données depuis les sources.

-   La transformation et le nettoyage des données

-   La modélisation et l'enrichissement

-   La création de rapports.

Le rapport final qu'on se propose de réaliser devrait ressembler au
rapport de la figure suivante :

![Illustration Power BI](images/image1.png)

Vous travaillez pour une entreprise disposant d'une très grande quantité
de données dans son patrimoine data. Il devient alors indispensable de
traiter ces données pour pouvoir les visualiser et en tirer des
connaissances (insights). Votre responsable souhaite voir un rapport sur
les derniers chiffres de vente réalisés par les différentes équipes. Il
vous a alors demandé d'utiliser Power BI pour générer un rapport de
synthèse pour répondre aux questions suivantes :

-   En quel mois et quelle année les bénéfices ont-ils été les plus
    élevés ?

-   Où la société rencontre-t-elle le plus de succès (par pays/région) ?

-   Dans quel produit et quel segment l'entreprise doit-elle continuer à
    investir ?

Objectifs

Dans ce tutoriel, vous allez découvrir comment :

-   Utiliser l'interface graphique de l'outil Power BI Desktop et
    découvrir les différents composants.

-   Préparer vos données avec des transformations.

-   Créer un rapport composé de plusieurs pages avec un titre, des
    visuels et segment.

-   Publier votre rapport sur le service Power BI pour pouvoir le
    partager avec vos collègues.

# Prérequis

-   Avant de commencer, vous devez [télécharger Power BI
    Desktop](https://powerbi.microsoft.com/desktop/). Il s'agit d'une
    version gratuite de Power BI permettant de générer des rapports et
    exécuter tout le cycle de vie d'un projet BI.

-   Si vous envisagez de publier votre rapport sur le service Power BI,
    il faut avoir un compte avec accès payant. Ces comptes vous seront
    fournis par votre formateur.

-   C'est un compte payant pour envoyer toutes les données et les
    rapports crées sur le Power BI Desktop vers le cloud Azure (Power BI
    Service).

# Partie I : Obtenir et préparer des données dans Power Query

Vous pouvez obtenir les données à utiliser de ce tutoriel de votre
formateur. Vous allez ensuite créer un rapport avec plusieurs pages avec
Power BI Desktop.

# Obtenir des données dans Power BI Desktop

1.  Lancez le logiciel Power BI Desktop à partir de la barre de
    recherche Windows ou bien à partir du raccourci sur le bureau.

2.  Si la fenêtre suivante s'affiche, vous pouvez la fermer. Il s'agit
    d'une page de démarrage rapide qui contient l'historique de vos
    projets réalisés et des vidéos pour apprendre à démarrer avec Power
    BI.

![Illustration Power BI](images/image2.png)

3.  Sélectionnez une source de données de type Classeur Excel à partir
    du menu pour importer le fichier Excel de données source comme
    indiqué dans la figure suivant :

![Illustration Power BI](images/image3.png)

4.  Localisez ensuite le fichier Données de vente RAW.xlsx à importer
    sur votre machine en ajoutant le chemin d'accès.

5.  Les tableaux et les pages Excel disponibles dans le fichier
    s'affichent alors dans la fenêtre du Navigateur comme indiqué dans
    la figure suivante.

![Illustration Power BI](images/image4.png)

A ce niveau d'affichage de la fenêtre Navigateur, on peut remarquer ce
qui suit :

-   A droite de la page vous aurez vos sources de données. Notre fichier
    contient une seule source (un seul tableau) disponible dans une page
    Excel (sheet).

-   Power BI identifie effectivement à la fois la page Excel et le
    tableau qu'elle contient.

-   Pour avancer il faut sélectionner la source de données qui
    représente le tableau et non pas la feuille de calcul.

-   Remarquez que la sélection de la source permet d'afficher à droite
    un aperçu de ce que vous pouvez récupérer.

-   Les types de données numériques sont en italique.

-   Dans le Navigateur, vous avez la possibilité de transformer les
    données ou de les charger directement dans le Power BI Desktop.

-   Le Navigateur fournit un aperçu de vos données pour vous permettre
    de vérifier que vous disposez de la plage de données appropriée.

-   Si vous devez apporter des modifications, transformez vos données
    avant le chargement.

-   Pour faciliter la lecture des visualisations par la suite, nous
    voulons transformer les données maintenant.

6.  Sélectionnez la table Financials, puis choisissez Transformer les
    données comme indiqué dans la figure suivante.

![Capture d’écran du Navigateur Power BI avec des exemples de données financières.](images/image5.png)

7.  On bascule alors directement sur Power Query, comme indiqué dans la
    figure suivante. Power Query est l'ETL Power BI, il permet
    d'apporter les transformations nécessaires sur les données avant de
    commencer à créer les rapports.

![Illustration Power BI](images/image6.png)

8.  Sélectionner la colonne Country de la table Financials (ça devrait
    être la deuxième colonne).

9.  Déterminer les modalités pour la colonne Country comme indiqué dans
    la figure suivante. Il s'agit des valeurs distinctes prises par la
    colonne : Canada, France, Germany, Mexico et United states of
    America.

![Illustration Power BI](images/image7.png)

En effet, l'identification de ces modalités nous permet d'avoir une idée
sur les valeurs distinctes disponibles dans la colonne et donc
identifier rapidement les problèmes de qualité de données potentiels
dans le cas où par exemple le Canada avait été écrit de deux manières
différentes.

10. On peut également observer la qualité des données ajoutées à cette
    colonne en déterminant les valeurs vides ou les erreurs dans la
    colonne en utilisant l'option Qualité des données du menu Affichage
    comme indiqué dans la figure ci-dessous.

![Illustration Power BI](images/image8.png)

11. Déterminer pour les autres colonnes si on a des problèmes de qualité
    au niveau des données en inspectant les modalités.

12. Vérifier s'il y a des erreurs au niveau des colonnes du dataset
    importé.

13. Sélectionnez les deux autres options Distribution des colonnes et
    Profil de colonne et observer les informations apportées.

![Illustration Power BI](images/image9.png)

14. En utilisant le Profil de colonne pour Profit identifier le profit
    maximal qui a été réalisé comme indiqué dans la figure suivante.

![Illustration Power BI](images/image10.png)

15. Déterminer également le nombre de lignes de la table Financials.

16. Remarquez également que pour la colonne Country le type de données
    est défini sur Texte comme indiqué ci-dessous.

![Illustration Power BI](images/image11.png)

17. Essayez de modifier pour cette colonne le type de données vers le
    type Nombre entier comme indiqué dans la figure suivante.

![Illustration Power BI](images/image12.png)

18. Vérifier qu'une erreur a été générée pour toutes les cellules de la
    colonne. Cliquer sur une cellule pour récupérer le message d'erreur
    qui a été généré.

![Illustration Power BI](images/image13.png)

19. Pour annuler cette modification et revenir à l'état initial,
    supprimez les deux dernières étapes qui ont été ajoutées au niveau
    de la section Etapes appliquées à droite dans les Paramètres d'une
    requête.

![Illustration Power BI](images/image14.png)

20. Sélectionnez la colonne Units Sold (Unités vendues).

21. Sous l'onglet Transformer, sélectionnez Type de données, puis Nombre
    entier pour modifier le type de données.

![Illustration Power BI](images/image15.png)

22. Choisissez Remplacer l'actuelle pour changer le type de colonne
    comme indiqué ci-dessous.

![Illustration Power BI](images/image16.png)

L'étape de nettoyage des données effectuée par les utilisateurs consiste
à changer les types de données. Ici, les unités vendues sont au format
décimal. Cela n'a pas vraiment de sens d'avoir 0,2 ou 0,5 unité vendue,
d'où le besoin de remplacer cela par des nombres entiers (un
raisonnement à vérifier et valider de point de vue métier).

23. Sélectionnez la colonne Segment.

Nous voulons que les segments soient plus faciles à voir dans le
graphique : nous allons donc mettre en forme la colonne Segment.

24. Sous l'onglet Transformer, sélectionnez Format, puis MAJUSCULES.

![Capture d’écran de la modification des en-têtes minuscules en majuscules.](images/image17.png)

25. On peut effectuer cette même étape en utilisant le menu contextuel
    (bouton droit de la souris) qu'on place sur la colonne comme indiqué
    ci-dessous.

26. Refaire cette opération en utilisant cette technique pour la colonne
    Country.

![Illustration Power BI](images/image18.png)

27. Dans certains cas, et pour les grands dataset, le nombre de colonnes
    peut être important et donc il faut avoir une solution pour se
    positionner directement sur la colonne recherchée. Pour cela, dans
    le menu Accueil sélectionner Gérer les colonnes \> Choisir les
    colonnes \> Atteindre la colonne

![Illustration Power BI](images/image19.png)

28. On obtient alors la liste de toutes les colonnes disponibles dans
    notre table comme indiqué dans la figure suivante. Vous pouvez alors
    soit trier les noms de colonnes par nom soit chercher directement la
    colonne voulue.

![Illustration Power BI](images/image20.png)

29. Dans la barre de recherche en haut, tapez Month Name.

30. Double-cliquez sur la colonne Month Name, puis renommez-la Month.

![Capture d’écran du changement de nom de la colonne.](images/image21.png)

31. Dans la colonne Product, sélectionnez la liste déroulante et
    décochez la case en regard de Montana.

![Capture d’écran de la suppression des valeurs Montana.](images/image22.png)

Nous savons que le produit Montana a été abandonné le mois dernier. Nous
souhaitons donc filtrer et supprimer ces données de notre rapport pour
éviter toute confusion.

32. En utilisant les options de Qualité de la colonne, distribution de
    la colonne et profil de la colonne, répondez aux questions
    suivantes :

    -   Quel est le produit qui a enregistré le plus de ventes ?

    -   Déterminer le nombre de ventes réalisées dans notre dataset.

    -   Identifier le nombre de valeurs distinctes pour la colonne
        Product de trois manières différentes.

33. Vous constatez que chaque transformation a été ajoutée à une liste à
    droite sous Paramètres de requête dans Étapes appliquées. Ces étapes
    correspondent à toutes les transformations qui ont été appliquées à
    la table de données.

![Capture d’écran de la liste des étapes appliquées.](images/image23.png)

34. Dans la colonne Segment, on se propose de remplacer le mot MIDMARKET
    par MID- MARKET. Pour cela, utiliser l'option Remplacer les valeurs
    du menu contextuel de la colonne Segment.

![Illustration Power BI](images/image24.png)

35. ![Illustration Power BI](images/image25.png)Ensuite
    faire le remplacement nécessaire comme indiqué ci-dessous.

36. Localisez et supprimer les trois colonnes Year, Month et Month
    Number de la table Financials comme indique ci-dessous. Il s'agit
    des trois dernières colonnes du dataset. Vous pouvez utiliser le
    bouton CTRL pour les sélection multiples.

![Illustration Power BI](images/image26.png)

37. Sélectionner la colonne Date qui devrait être la dernière colonne
    disponible dans le tableau.

38. Dans le menu Ajouter une colonne, sélectionner Date \> Année pour
    extraire la valeur de l'année depuis la colonne Date et l'ajouter
    dans une colonne séparée.

![Illustration Power BI](images/image27.png)

39. En utilisant la même méthode, ajouter une colonne pour spécifier le
    nom du mois comme suit depuis la table Date:

![Illustration Power BI](images/image28.png)

40. Ajouter une colonne pour le numéro du mois depuis la table Date

![Illustration Power BI](images/image29.png)

41. Ajouter un colonne pour spécifier le jour de la semaine depuis la
    table Date

![Illustration Power BI](images/image30.png)

42. Ajouter une colonne pour spécifier le nom du jour de la semaine
    comme suit depuis la table Date.

![Illustration Power BI](images/image31.png)

43. Supprimer la colonne Profit de la table Financials (on se propose de
    la recalculer en utilisant une colonne personnalisée)

44. On se propose d'ajouter une nouvelle colonne pour calculer la valeur
    du profit des ventes dans la table Financials. Pour cela, on
    applique une opération de soustraction des deux colonnes Sales et
    COGS comme suit : Profit=Sales -- COGS en utilisant les opérations
    de calcul arithmétique dans le volet Ajouter une colonne comme
    indiqué dans la figure suivante. Il faut commencer par sélectionner
    les tables dans l'ordre de l'opération de soustraction.

![Illustration Power BI](images/image32.png)

45. Une nouvelle colonne Soustraction a été alors ajoutée à la fin du
    tableau. Renommer cette colonne Profit.

46. Déterminer, à ce stade, le nombre de lignes et de colonnes dans la
    table Financials.

47. Filtrer dans la table Financials les lignes pour ne garder que les
    ventes qui ont été réalisées avant le 01 décembre 2014 en utilisant
    les Filtres chronologiques appliqués à la colonne Date.

![Illustration Power BI](images/image33.png)

48. Ajouter la date du 01/12/2014 comme indiqué ci-dessous.

![Illustration Power BI](images/image34.png)

49. Ajoutez une colonne Manufacturing Cost à votre dataset pour calculer
    le coût de fabrication des produits vendus. Pour cela, on utilisera
    la formule de multiplication suivante : Manufacturing Cost=Units
    Sold x Manufacturing Price. Vous pouvez utiliser la même approche
    que Profit. Sinon, dans l'onglet Ajouter une colonne sélectionner
    Colonne personnalisée comme indiqué ci-dessous.

![Illustration Power BI](images/image35.png)

50. Ajouter la formule de calcul comme indiqué ci-dessous. Remarquer le
    message tout en bas qui indique qu'aucune erreur de syntaxe n'a été
    détectée et n'oubliez pas de renommer la colonne directement dans
    cette fenêtre. Vous avez également la possibilité d'ajouter des
    champs de données depuis la droite dans votre formule.

![Illustration Power BI](images/image36.png)

51. On se propose d'ajouter une colonne conditionnelle pour indiquer la
    région à laquelle appartient chaque pays. Pour cela, on commence par
    Ajouter une colonne conditionnelle comme indiqué ci-dessous.

![Illustration Power BI](images/image37.png)

52. On se propose par la suite d'ajouter les règles de transformation
    sous forme de clause comme indiqué dans la figure suivante :

![Illustration Power BI](images/image38.png)

53. Vérifier que la nouvelle colonne Région qui a été ajoutée et les
    valeurs qu'elle contient. Est-ce que les valeurs ont été
    correctement mappées ?

54. Cette erreur est due au non-respect de la casse lors de l'ajout des
    noms des pays. Pour corriger cette erreur, on va revenir à la
    section Etapes appliquées à droite et sélectionner l'icone des
    paramètres de l'étape Colonne Conditionnelle ajoutée comme indiqué
    dans la figure suivante

![Illustration Power BI](images/image39.png)

55. La fenêtre de la colonne conditionnelle s'ouvre alors pour permettre
    de modifier les noms des pays comme suit :

![Illustration Power BI](images/image40.png)

56. Vérifier que vous avez récupéré cet affichage pour les deux
    nouvelles colonnes :

![Illustration Power BI](images/image41.png)

57. On peut également observer les modalités qui ont été générées pour
    la colonne Région comme suit : Europe, North America et South
    America. On peut aussi remarquer qu'aucune modalité ne correspond à
    Autres dans le colonne Région pour le moment.

![Illustration Power BI](images/image42.png)

58. Modifier le type de données de la colonne Région sur Texte.

59. Renommer dans la section des étapes appliquées l'étape qui
    correspond à l'ajout de cette colonne conditionnelle en Ajout
    Region.

60. Ajouter aussi une description à cette étape dans les étapes
    appliquées en utilisant le menu contextuel.

On dispose également d'un autre fichier MAJ 01.xlsx qui contient les
données de ventes supplémentaires pour deux pays de l'Asie : Japan et
China. Ce fichier contient 50 lignes et on se propose d'ajouter son
contenu à la table Financials de départ.

61. Dans l'éditeur Power Query, dans l'onglet Accueil, sélectionner
    Nouvelle Source puis Classeur Excel comme indiqué ci-dessous.

![Illustration Power BI](images/image43.png)

62. Localisez le fichier MAJ 01.xlsx de mise à jour et importez le dans
    Power Query. Désormais vous avez deux tables qui ont été ajoutés.

63. Vérifier que dans la colonne Country vous avez bien les modalités
    Japan et China.

![Illustration Power BI](images/image44.png)

64. Sélectionner la première table Financials puis dans le menu Accueil
    sélectionnez Combiner\>Ajouter des requêtes. Cette option permet
    d'ajouter des lignes de données d'une table à une autre.

![Illustration Power BI](images/image45.png)

65. Dans la nouvelle boite qui s'ouvre on vous demande de choisir la
    table à partir de laquelle vous voulez ajouter des lignes à la table
    actuelle. Sélectionnez alors la deuxième table nouvellement importée
    et cliquez sur OK.

![Illustration Power BI](images/image46.png)

66. Vérifier que pour la colonne Country, on a bien les deux nouvelles
    modalités China et Japan qui ont été ajoutées comme indiqué
    ci-dessous.

![Illustration Power BI](images/image47.png)

67. Remarquer également que lorsque vous filtrez sur les valeur de Japan
    et China, vous récupérez des valeurs NULL dans la colonne Région ce
    qui indique que la colonne conditionnelle n'a pas été appliquée
    correctement. Expliquer pourquoi on a obtenu ce résultat.

![Illustration Power BI](images/image48.png)

68. Utiliser la technique du Drag&Drop des étapes dans la section des
    étapes appliquées pour corriger cette erreur.

69. Vérifier que le colonne Région affiche désormais les modalités
    Autres

70. Retournez à Power Query, on se propose de générer une deuxième
    colonne de date de la forme 9 Septembre 2013. Pour cela, on commence
    par sélectionner les trois colonnes Mois, Nom du mois et Année

71. Utiliser le menu contextuel (bouton droit de la souris) pour
    sélectionner la fonction Fusionner les colonnes comme indiqué
    ci-dessous.

![Illustration Power BI](images/image49.png)

72. Dans la nouvelle fenêtre qui s'affiche sélectionner un nouveau nom
    de la colonne DateComplète en utilisant le séparateur de l'Espace.

![Illustration Power BI](images/image50.png)

73. Vérifier que les trois colonnes ont été bien remplacées par la
    colonne DateComplète.

74. Utiliser la même approche pour créer la colonne DateComplète mais en
    conservant les colonnes initiales en utilisant le menu Ajouter une
    colonne

75. On considère un deuxième fichier de mise à jour MAJ 02.xlsx qui
    contient des données de la forme suivante qu'on se propose d'ajouter
    à nos données dans Power Query.

![Illustration Power BI](images/image51.png)

76. Ouvrir le fichier dans la source Excel et observer que les colonnes
    Country et Product contiennent des valeurs manquantes. Chaque
    cellule doit être remplie par la données disponible dans la cellule
    du dessus.

77. Copier les donner depuis le fichier MAJ 02.xlsx vers le fichier
    Excel initial.

78. En actualisant les données dans Power Query vous pouvez remarquer
    que des valeurs NULL viennent s'insérer dans les données pour les
    colonnes Country et Product.

![Illustration Power BI](images/image52.png)

79. Sélectionner la colonne Country et filtrer les données pour
    n'afficher que les valeurs NULL et INDONESIA comme indiqué dans la
    figure suivante.

![Illustration Power BI](images/image53.png)

80. Dans le menu contextuel de la colonne Country, sélectionner Remplir
    puis Vers le bas. Automatiquement toutes les cellules vides
    au-dessous de INDONESIA seront remplies par cette valeur.

![Illustration Power BI](images/image54.png)

81. Remarquer que le colonne Country ne contient plus de valeurs NULL

82. On reprend la même opération pour remplacer les valeurs NULL de la
    colonne Product par des valeurs de produit

83. Remarquer que les deux colonne Country et Product ne contiennent
    plus de valeurs vides.

84. Il est aussi possible de renommer une étape appliquée par exemple
    Rempli vers le bas pour la renommer Rempli Country et Product.

![Illustration Power BI](images/image55.png)

85. De retour sous l'onglet Accueil, sélectionnez Fermer et appliquer.

Nos données sont presque prêtes pour la création d'un rapport.

Vous voyez le symbole Sigma dans la liste Champs ? Power BI a détecté
que ces champs sont numériques. Power BI indique également le champ de
date avec un symbole de calendrier.

> ![Capture d’écran de la liste Champs avec des champs numériques et un champ de date.](images/image56.png)

# Partie II : Définir le modèle de données et écrire les expressions dans DAX

L'écriture de *mesures* et la création de *tables* dans le langage de
formule *DAX* sont très puissantes pour la modélisation des données. Il
y a beaucoup à apprendre sur DAX dans la documentation de Power BI. Pour
le moment, nous allons écrire une expression simple et joindre deux
tables.

86. Dans le ruban Accueil, sélectionnez Nouvelle mesure.

![Capture d’écran de l’icône Nouvelle mesure dans le ruban Accueil](images/image57.jpeg)

87. Tapez cette expression pour calculer le nombre total des unités
    vendues pour toutes les ventes effectuées. Pour cela, on utilisera
    la colonne Units Sold (Unités vendues) et la fonction DAX SUM.

Total Units Sold = SUM(financials\[Units Sold\])

88. Cochez la case pour valider votre formule.

![Illustration Power BI](images/image58.png)

89. Remarquez que la nouvelle mesure a été ajoutée dans la table
    Financials comme indique ci-dessous.

![Illustration Power BI](images/image59.png)

90. Sélectionnez maintenant la vue Données sur la gauche pour basculer
    vers la représentation tabulaire des données.

![Illustration Power BI](images/image60.png)

91. Pourquoi la nouvelle mesure n'apparait pas dans la table ?

92. Dans le ruban Modélisation, sélectionnez Nouvelle table.

![Illustration Power BI](images/image61.png)

93. Tapez cette expression pour générer une table Calendrier de toutes
    les dates comprises entre le 1er janvier 2013 et le 31 décembre
    2014.

> Calendar = CALENDAR(DATE(2013,01,01),Date(2014,12,31))

94. Cochez la case pour valider.

95. Vous pouvez consulter la documentation pour tous les détails
    concernant la fonction DAX Calendar en utilisant le lien suivant :
    <https://learn.microsoft.com/fr-fr/dax/>

96. Basculer à la vue Données dans Power BI Desktop et remarquez que la
    nouvelle table crée ne contient qu'une seule colonne Date.

![Illustration Power BI](images/image62.png)

97. Ajouter à la table Calendar une nouvelle colonne à partir des
    options disponibles en haut à droite comme indiqué ci-dessous :

![Illustration Power BI](images/image63.png)

98. Collez directement la formule DAX suivante pour générer le mois à
    partir de la colonne Date en utilisant la fonction DAX MONTH:

Mois = MONTH(Calendar\[Date\])

99. Ajouter à la table Calendar la colonne Semaine en utilisant la
    formule DAX suivante:

Semaine = WEEKNUM(Calendar\[Date\],2)

100. A quoi correspond la valeur de 2 que nous avons ajouté à la
     formule ? Vous pouvez consulter la documentation pour obtenir la
     réponse.

101. Ajouter à la table Calendar la colonne Jour en utilisant la formule
     DAX suivante:

jour = DAY(Calendar\[Date\])

102. Ajouter à la table Calendar la colonne Jour de la semaine en
     utilisant la formule DAX suivante:

Jour de la semaine = WEEKDAY(Calendar\[Date\],2)

103. Ajouter à la table Calendar la colonne Semestre en utilisant la
     formule DAX suivante:

Semestre = IF('Calendar'\[Mois\]\<= 6, "S1", "S2")

104. Ajouter à la table Calendar la colonne Libellé du jour en utilisant
     la formule DAX suivante:

Libellé jour = FORMAT(Calendar\[Date\],"DDDD")

105. Ajouter à la table Calendar la colonne WeekEnd en utilisant la
     formule DAX suivante:

WeekEnd = IF(Calendar\[Jour de la semaine\]=6 \|\| Calendar\[Jour de la
semaine\]=7, TRUE(), FALSE())

106. Ajouter à la table Calendar la colonne Mois fiscal en utilisant la
     formule DAX suivante:

Mois Fiscal = IF(Calendar\[Mois\]\>=4, Calendar\[Mois\]-(4-1),
Calendar\[Mois\]+(13-4))

107. Ajouter à la table Calendar la colonne Année en utilisant la
     formule DAX suivante:

Année = YEAR(Calendar\[Date\])

108. Ajouter à la table Calendar la colonne Année fiscale en utilisant
     la formule DAX suivante:

Année Fiscale = IF(Calendar\[Mois\]\>=4, Calendar\[Année\]+1,
Calendar\[Année\])

109. Utiliser la formule DAX suivante pour ajouter le libellé du Mois à
     la table Calendar

Libellé mois = FORMAT(Calendar\[Date\],"MMMM")

110. La dernière étape consiste à marquer cette nouvelle table comme
     table de date comme indiqué dans la figure suivante :

![Illustration Power BI](images/image64.png)

111. Sélectionner la colonne Date

![Illustration Power BI](images/image65.png)

112. À présent, sélectionnez la vue Modèle sur la gauche.

> ![Capture d’écran de l’icône Vue du modèle.](images/image66.png)

113. Observez déjà que nous avons deux tables dans notre modèle de
     données sans relation comme indiqué dans la figure suivante : la
     table Financials et Calendar

![Illustration Power BI](images/image67.png)

114. Basculer vers la vue rapport pour ajouter le visuel suivant où on
     représente la somme des ventes par mois en sélectionnant le champs
     Sales depuis la table Financials et le champs Mois de la table
     Calendar.

![Illustration Power BI](images/image68.png)

On remarque que le montant total des ventes affiché est de 92M pour tous
les mois et par conséquent aucun filtre n'a été appliqué sur les sommes
de ventes en considérant la table Calendar. Ce comportement est
prévisible puisque aucune relation n'existe entre les deux tables.

115. Pour corriger ce résultat, on peut utiliser le champs Nom du mois
     de la table Financials. A ce niveau on récupère alors des résultats
     correctes étant données qu'aucune relation n'est requise puisque
     les champs se trouvent tous dans la même table.

![Illustration Power BI](images/image69.png)

116. Pour créer la relation entre la table Financials et la table
     Calendar, faites glisser le champ Date de la table de données
     financials vers le champ Date de la table de Calendar pour joindre
     les tables, puis créez une *relation* entre elles comme indiqué
     dans la figure suivante. Cette opération se fait en utilisant
     directement la souris avec la technique du glisser déposer.

![Illustration Power BI](images/image70.png)

117. De retour à la vue rapport, on peut remarquer que les deux visuels
     représentant les Sales par Mois sont maintenant identiques.

![Illustration Power BI](images/image71.png)

118. La dernière étape consiste à marquer la table Calendar comme table
     de date de référence pour les analyses qu'on va effectuer
     ultérieurement.

# ![Illustration Power BI](images/image72.png)

# On se propose dans la suite de calculer le profit moyen.

119. Cocher dans le champs des données à droite la valeur du Profit pour
     l'ajouter à votre rapport comme indiqué sur la figure suivante.

# ![Illustration Power BI](images/image73.png)

120. Par défaut le visuel qui a été ajouté à la page du rapport est un
     histogramme qui n'est pas adapté pour représenter les valeurs des
     mesures. Pour cela, modifier votre visuel et sélectionner le visuel
     de Carte comme indiqué ci-dessous.

![Illustration Power BI](images/image74.png)

121. On récupère alors le visuel suivante sur la page du rapport.

![Illustration Power BI](images/image75.png)

122. Il est possible de redimensionner la taille du visuel pour qu'il
     occupe une place plus petite.

123. Par défaut le visuel récupéré affiche la somme des profits globaux
     sans aucun filtre. Il s'agit du comportement par défaut de toutes
     les mesures qui seront ajoutées à nos pages du rapport. Vous pouvez
     renommer le visuel en Profit pour cette page comme indiqué dans la
     figure suivante.

![Illustration Power BI](images/image76.png)

124. Sélectionner ensuite l'opération d'agrégation Moyenne pour calculer
     la valeur moyenne du profit comme indiqué dans la figure suivante.

# ![Illustration Power BI](images/image77.png)

125. Pour afficher la somme des profits par Produit, cocher dans les
     champs de données à droite les deux champs Profit et Product comme
     indiqué dans la figure suivante.

# ![Illustration Power BI](images/image78.png)

126. Par défaut le visuel qui sera affiché représente bien la somme des
     profits par produit comme indiqué ci-dessous.

# ![Illustration Power BI](images/image79.png)

127. Modifiez les données pour afficher la moyenne des profits par
     produit.

128. Utiliser la formule suivante pour calculer la valeur du profit
     moyen en utilisant DAX :

ProfitMoyen=AVERAGE(financials\[Profit\])

129. Modifier le format pour le champs Profit afin de faire apparaitre
     la devise

130. On veut représenter l'évolution des profits par année et par mois
     pour chaque produit et obtenir un affichage qui ressemble à la
     figure suivante. Paramétrez le visuel comme indiqué pour récupérer
     ce résultat.

![Illustration Power BI](images/image80.png)

# Une deuxième manière pour calculer la valeur moyenne du profit est d'appliquer directement la formule pour diviser la somme total du profit par le nombre de lignes total.

131. Pour calculer la somme des profits, on va créer une nouvelle mesure
     et utiliser la formule DAX suivante avec la fonction SUM.

SommeProfit= SUM(financials\[Profit\])

132. Remarquer que la valeur retournée par cette mesure est la même si
     on utilise directement la colonne Profit disponible dans la table
     Financials. En effet, la somme est le comportement par défaut des
     valeurs numériques au niveau de la table.

133. Formater la nouvelle mesure créée pour définir le type de données
     sur Nombre décimal et choisir deux chiffres après la virgule comme
     indiqué dans la figure suivante.

![Illustration Power BI](images/image81.png)

134. Basculer sur la vue de table pour déterminer le nombre de lignes au
     niveau de la table financials.

135. Pour déterminer cette valeur on ajoute une nouvelle mesure et on
     utilise une formule DAX qui permet de calculer le nombre de lignes.
     Pour cela, on utilisera la formule suivante avec la fonction
     COUNTROWS.

> NBLignes=COUNTROWS(financials)

136. Ajouter cette nouvelle mesure à votre rapport et vérifier le
     résultat.

137. Une autre manière d'afficher le nombre total de lignes au niveau de
     la table est d'utiliser les fonctions d'agrégation comme indiqué
     dans la figure suivante.

![Illustration Power BI](images/image82.png)

138. Pour calculer le profit moyen, il suffit de faire une opération de
     division comme indiqué dans la formule DAX suivante dans une
     nouvelle mesure en utilisant la fonction DIVIDE.

MoyenProfit = DIVIDE(\[SommeProfit\],\[NBLignes\])

139. On se propose ici de calculer le profit moyen en se basant sur les
     deux mesures Profit et NBVentes dans la table Financials en
     utilisant une mesure rapide. Pour ajouter une mesure rapide,
     sélectionnez la fonction correspondante dans le menu Modélisation
     comme indiqué dans la figure suivante :

![Illustration Power BI](images/image83.png)

140. Sélectionner ensuite l'opération de division dans la liste des
     Opération mathématiques disponibles.

![Illustration Power BI](images/image84.png)

141. Choisissez ensuite dans le numérateur le champs Sales et dans le
     dénominateur la mesure NBVentes depuis votre modèle de données.

![Une image contenant texte, capture d’écran, Police, nombre Description générée automatiquement](images/image85.png)

142. Cliqer sur OK pour valider le calcul.

143. Remarquer que la nouvelle mesure a été ajoutée dans votre modèle de
     données avec le nom Sales divisé par NBVentes.

144. Sélectionnez la nouvelle mesure et remarquez dans la barre de
     formule DAX correspondante que la formule suivante a été ajoutée :

> Sales divisé par %NBVentes = DIVIDE(SUM('financials'\[Sales\]),
> \[%NBVentes\])

145. Vous pouvez renommer la nouvelle mesure en VenteMoy

146. Ajouter un visuel pour représenter les ventes moyennes par produit
     comme indiqué dans la figure suivante :

![Illustration Power BI](images/image86.png)

147. Ajoutez des étiquettes aux colonnes du visuel pour afficher les
     valeurs des ventes par produit.

148. Modifiez les unités d'affiches en milliers.

149. Au lieu d'afficher dans les étiquettes les ventes réalisées, on se
     propose d'utiliser les profits en activant l'option Etiquettes
     personnalisées.

150. Vérifier qu'on récupère le visuel suivant :

![Illustration Power BI](images/image87.png)

151. Pour mieux organiser l'ensemble des mesures que nous avons ajoutées
     à notre modèle, on se propose de les ajouter à un dossier
     d'affichage. Pour cela, on commence par basculer vers la vue
     Modélisation.

152. Utilisez le bouton CTRL pour sélectionner toutes les mesures dans
     la table Financials.

153. Dans l'onglet Propriétés à gauche choisissez un nom de votre
     dossier d'affichage comme indiqué ci-dessous.

![Illustration Power BI](images/image88.png)

154. Utiliser la formule suivante pour calculer le nombre total de
     ventes où on a des profits négatifs

Profitnégatif = CALCULATE(count(financials\[Profit\]),
financials\[Profit\]\<0)

155. Rectifier la mesure Profitnégatif pour afficher seulement les
     ventes négatives pour le produit Paseo comme donné dans la fonction
     DAX suivante.

Profitnégatif = CALCULATE(count(financials\[Profit\]),
financials\[Profit\]\<0, financials\[Product\]="Paseo")

156. Pour déterminer le nombre de produits avec des ventes enregistrées
     dans la table des faits, on utilisera une nouvelle mesure avec la
     formule DAX suivante et la fonction DISTINCTCOUNT.

NBSoldProduct=DISTINCTCOUNT(financials\[Product\])

157. On considère la fonction DAX suivante. Ajouter une mesure pour
     afficher le nouveau profit dans votre rapport.

NouveauProfit = SUMX(

>    FILTER(financials, financials\[mois\]\>5), financials\[profit\] \*
> 0.01)

158. Afficher les nouvelles valeurs de profit selon le tableau suivant :

![Illustration Power BI](images/image89.png)

159. Utiliser la commande suivante pour calculer le prix de vente total
     pour les produits dont le nombre d'unité total vendu est
     strictement supérieur à 4000 unités.

%CA2 = SUMX(

>    FILTER(financials, financials\[Units Sold\]\>4000),
> financials\[Sale Price\] \* financials\[Units Sold\])

160. Utiliser la formule suivante pour calculer la somme des ventes pour
     le produit Paseo.

CAPaseo=CALCULATE(SUM(financials\[
Sales\]),financials\[Product\]="Paseo")

161. Ajoutez les mesures que vous avez créés à votre rapport et apportez
     la mise en forme nécessaire comme indiqué ci-dessous.

![Illustration Power BI](images/image90.png)

162. Utiliser l'affichage suivant pour vérifier et valider votre
     résultat.

![Illustration Power BI](images/image91.png)

163. Utiliser la formule DAX suivante pour calculer le chiffre d'affaire
     de l'année précédente avec la fonction SAMEPERIODLASTYEAR.

CALastYear = CALCULATE (SUM(financials\[ Sales\]), SAMEPERIODLASTYEAR
('Calendar'\[Date\]))

164. Afficher sur votre rapport le visuel qui permet d'afficher les
     ventes de l'année précédente comme indiqué dans la figure suivant.
     Ne pas oublier de faire le tri du libellé du mois par Mois comme
     indiqué dans la figure.

![Illustration Power BI](images/image92.png)

165. Utiliser la formule DAX suivante pour calculer les ventes pour le
     mois précédent en ajoutant une nouvelle mesure et en utilisant la
     fonction PARALLELPERIOD.

CA M-1 =

CALCULATE(

  SUM(financials\[ Sales\]),

  PARALLELPERIOD(Calendar\[Date\],-1,MONTH)

)

166. Reprenez le visuel suivant qui représente les ventes moyennes par
     produit

![Illustration Power BI](images/image93.png)

167. Dans l'onglet Filtres, à gauche de Visualisation, remarquez que
     vous avez trois configuration pour les filtres à ajouter : filtres
     sur le visuel, filtres sur la page et filtre sur toutes les pages
     comme indiqué dans la figure suivante.

![Illustration Power BI](images/image94.png)

168. Remarquez que deux champs de filtres sont disponibles dans la
     section Filtres sur ce visuel qui sont : la moyenne des ventes et
     les produit. Il s'agit des axes qui sont utilisés dans la visuel.

169. Dans le filtre Product, modifiez le type de filtres vers N
     premiers. Ce filtre nous permet de déterminer les Top N produits
     selon le ventes comme indiqué dans la figure suivante :

![Illustration Power BI](images/image95.png)

170. Ajouter 3 pour afficher les TOP 3 puis ajouter dans le champs Par
     valeur la mesure VenteMoy puis cliquez sur Appliquer le filtre

![Illustration Power BI](images/image96.png)

171. On récupère alors le visuel suivant où on peut trouver seulement
     trois produits qui correspondent aux TOP 3 des ventes :

![Illustration Power BI](images/image97.png)

172. On peut aussi utiliser le mesure TotalProfit pour identifier les
     TOP 3 en modifiant la valeur dans le champs Par valeur.

![Illustration Power BI](images/image98.png)

173. Ajouter des cas pour explorer les interactions entre les visuels

174. Ajouter à la page de votre rapport les données nécessaires pour
     obtenir le visuel suivant. Que faut-il faire pour que l'affichage
     soit par deux mois ?

![Illustration Power BI](images/image99.png)

175. Utiliser la formule DAX suivante pour calculer le total des ventes
     indépendamment de tous les filtres qui peuvent être appliqués sur
     la page. La fonction DAX ALL est utilisée pour annuler tous filtre
     qui doit être appliqué.

%TotalSales = SUMX(

   ALL( financials),

         financials\[Units Sold\] \* financials\[Sale Price\]

)

176. Ajoutez cette mesure à votre rapport en choisissant le visuel de
     carte et en formatant l'affichage pour le type décimal avec deux
     chiffres après la virgule.

177. Ajouter à la même page des filtres différents de votre choix :
     Product et Country par exemple et choisir le visuel Segment pour
     basculer vers les filtres.

178. Sélectionner des valeurs de filtres différentes et observez que la
     valeur de la mesure reste inchangée.

# Partie III : Créer votre rapport

Maintenant que vous avez transformé et chargé vos données, vous pouvez
créer votre rapport. Dans le volet Champs à droite figurent les champs
du modèle de données que vous avez créé. Nous allons créer le rapport
final, un visuel à la fois et qui devrait ressembler à la figure
suivante :

![Illustration Power BI](images/image1.png)

# Ajouter un titre au rapport

179. Dans le ruban Insertion, sélectionnez Zone de texte. Tapez «
     Rapport de synthèse -- Rapport financier ».

![Illustration Power BI](images/image100.png)

180. Sélectionnez le texte que vous avez tapé.

181. Affectez la valeur 20 à la taille de police et la police DIN et
     appliquez la mise en Gras.

182. Redimensionnez la zone pour qu'elle tienne sur une seule ligne.

183. Ajouter également une image à votre rapport depuis le menu
     Insérer\>Image

# Ajouter un visuel Bénéfices par date

À présent, nous allons créer un graphique en courbes pour voir le mois
et l'année où le bénéfice a été le plus élevé.

184. À partir du volet Champs, faites glisser le champ Profit vers une
     zone vide sur le canevas de rapport. Par défaut, Power BI affiche
     un histogramme avec une colonne, Profit comme indiqué dans la
     figure suivante :

![Illustration Power BI](images/image101.png)

185. Faites glisser le champ Date de la table de Calendar dans le même
     visuel. Power BI met à jour l'histogramme pour afficher le bénéfice
     des deux années.

![Illustration Power BI](images/image102.png)

186. Observer la hiérarchie au niveau du visuel.

187. Cliquer sur la flèche en haut pour Monter dans la hiérarchie et
     observer les données d'un niveau supérieur comme indiqué dans la
     figure suivante

![Illustration Power BI](images/image103.png)

188. Modifier le visuel pour passer à un affichage de matrice comme
     indiqué ci-dessous

![Illustration Power BI](images/image104.png)

189. Ajouter la disposition échelonnée

190. Ajouter les étiquettes de données à votre graphique pour identifier
     le mois ou on a eu le plus de profit. Vérifiez qu'il s'agit du mois
     de Juin de chaque année avec des profit pouvant atteindre 1,99M
     comme indiqué dans la figure suivante.

![Illustration Power BI](images/image105.png)

191. Modifier la couleur et la mise en forme de vos étiquettes de
     données.

192. Vous pouvez également basculer vers un visuel de matrice pour
     récupérer directement des valeurs numériques lisibles de vos
     données.

# Ajouter un visuel Bénéfices par pays/région

Créez une carte géographique pour voir dans quel pays/région les
bénéfices ont été les plus élevés.

193. À partir du volet Champs, faites glisser le champ Country dans une
     zone vide de votre canevas de rapport pour créer une carte.

194. Faites glisser le champ Profit sur la carte.

Power BI crée un élément visuel de type Carte dont les bulles
représentent les bénéfices relatifs de chaque emplacement.

![Illustration Power BI](images/image106.png)

L'Europe semble générer plus de bénéfices que l'Amérique du Nord.

# Créer un visuel pour les Ventes par produit et segment

Créez un graphique à barres pour déterminer dans quels segments et
sociétés il faut investir.

195. Faites glisser les deux graphiques que vous avez créés pour qu'ils
     soient côte à côte dans la moitié supérieure du canevas. Conservez
     un peu d'espace sur le côté gauche du canevas.

196. Sélectionnez une zone vide dans la moitié inférieure de votre
     canevas de rapport.

197. Dans le volet Champs, sélectionnez les champs Sales, Product et
     Segment.

198. Créer un histogramme groupé pour contenir ces données.

199. Faites glisser le graphique pour qu'il soit suffisamment large pour
     remplir l'espace sous les deux graphiques du haut.

![Illustration Power BI](images/image107.png)

Il semble que l'entreprise doit continuer à investir dans le produit
Paseo et à cibler les secteurs Small Business et Government.

200. On se propose d'ajouter un autre visuel Influenceurs Clés. On veut
     alors analyser les Sales en fonction de Product et Segment comme
     indiqué dans la figure suivante.

![Illustration Power BI](images/image108.png)

201. Remarquez que selon les résultats obtenus, on arrive à expliquer
     que lorsque Segment=Small Business alors la moyenne des ventes
     augmente de plus de 300K. C'est un résultat qu'on a bien trouvé
     dans la question précédente.

# Créer un Visuel pour le Segment d'année

Les segments sont un outil précieux pour filtrer les visuels d'une page
de rapport à une sélection spécifique. Dans ce cas, nous pouvons créer
deux segments différents pour examiner en détail les performances de
chaque mois et année. Un segment utilise le champ de date dans la table
d'origine. L'autre segment utilise la table de date.

202. Dans le volet Champs, sélectionnez le champ Date dans la table
     Financials et faites- le glisser vers la zone vide à gauche du
     canevas.

203. Dans le volet Visualisations, choisissez Segment.

204. Power BI crée automatiquement un segment de plages numériques.

![Capture d’écran du segment de plages numériques Date.](images/image109.png)

205. Vous pouvez faire glisser les extrémités pour filtrer ou
     sélectionner la flèche dans le coin supérieur droit pour changer le
     type de segment.

# Segment de date utilisant la table DAX

206. Dans le volet Champs, sélectionnez le champ Date dans la table
     Calendrier. Faites- le glisser vers la zone vide à gauche du
     canevas.

207. Dans le volet Visualisations, choisissez Segment.

208. Dans la section Champs du volet Visualisations, sélectionnez la
     liste déroulante dans Champs.

209. Supprimez Quarter et Day pour que seules Year et Month soient
     conservés.![Capture d’écran de la modification de la hiérarchie de dates.](images/image110.png)

210. Développez chaque année et redimensionnez le visuel afin que tous
     les mois soient visibles.

![Capture d’écran du segment de hiérarchie de dates.](images/image111.png)

211. Nous utiliserons ce segment dans le rapport final.

212. Maintenant, si votre responsable souhaite voir uniquement les
     données de 2013, vous pouvez utiliser l'un des segments pour
     sélectionner des années ou des mois spécifiques de chaque année.

# Mettre en forme le rapport

Si vous souhaitez appliquer une légère mise en forme à ce rapport pour
le rendre un peu plus attrayant, voici quelques étapes simples à
effectuer.

213. Dans le ruban Affichage, choisissez un des thèmes proposés.

![Illustration Power BI](images/image112.jpeg)

Apportez les modifications suivantes sous l'onglet Format dans le volet
Visualisations.

![Capture d’écran de l’onglet Format dans le volet Visualisations.](images/image113.png)

214. Sélectionnez le visuel 2 : Somme de profit par date

215. Dans la section Titre, remplacez Texte du titre par « Bénéfices par
     mois et par année » et choisissez une Taille du texte de 16 pt avec
     la police DIN.

216. Basculez Ombre dans l'onglet Effets sur Activé.

217. Sélectionnez le visuel 3 de la map.

218. Dans la section Paramètres de la carte \> Style, choisissez Nuances
     de gris comme Thème.

219. Dans la section Général\>Titre, choisissez une Taille du texte de
     16 pt.

220. Basculez Ombre sur Activé.

221. Sélectionnez le troisième visuel.

222. Dans la section Titre, choisissez une Taille du texte de 16 pt.

223. Basculez Ombre sur Activé.

224. Sélectionnez le visuel 5 du Segment.

225. Dans la section Paramètres du segment \> Options, basculez l'option
     Style sur Liste déroulante.

226. Afficher l'option « Tout sélectionner » sur Activé.

227. Dans la section En-tête de segment, augmentez la Taille du texte à
     16 pt.

> `<u>`{=html}Rapport terminé`</u>`{=html}

Voici à quoi ressemblera votre rapport finalisé :

![Illustration Power BI](images/image1.png)

En résumé, ce rapport répond aux principales questions de votre
responsable :

-   En quel mois et quelle année les bénéfices ont-ils été les plus
    élevés ? Décembre 2014

-   Dans quel pays/région la société rencontre-t-elle le plus de succès
    ? En Europe, plus précisément en France et en Allemagne.

-   Dans quel produit et quel segment l'entreprise doit-elle continuer à
    investir ?

L'entreprise doit continuer à investir dans le produit Paseo et à cibler
les secteurs Small Business et Government.

> `<u>`{=html}Enregistrer votre rapport`</u>`{=html}

228. Dans le menu Fichier, sélectionnez Enregistrer.

# Partie IV : Publier sur le service Power BI en vue du partage

Pour partager votre rapport avec votre responsable et vos collègues,
publiez-le sur le service Power BI. Quand vous partagez avec des
collègues disposant d'un compte Power BI, ils peuvent interagir avec
votre rapport, mais ne peuvent pas enregistrer les modifications.

229. Dans Power BI Desktop, sélectionnez Publier dans le ruban Accueil.

230. Vous devriez vous connecter au service Power BI.

231. Sélectionnez une destination, par exemple Mon espace de travail,
     dans le service Power BI \>Sélectionner. En effet, le compte auquel
     vous êtes connecté peut contenir plusieurs workspaces et donc cette
     étape vous permet de sélectionner celui où vous voulez publier
     votre rapport.

![Illustration Power BI](images/image114.png)

232. Sélectionnez Ouvrir « nom_de_votre_fichier » dans Power BI

![Capture d’écran de l’ouverture de votre rapport dans le service Power BI.](images/image115.jpeg)

233. Votre rapport s'ouvre dans le navigateur et vous pouvez y accéder
     directement comme indiqué ci-dessous.

![Illustration Power BI](images/image116.png)

234. Si vous cliquez sur l'icône de Espaces de travail, vous allez avoir
     toute la liste des espaces de travail disponible dans le compte
     comme indiqué ci-dessous. On a alors le workspace par défaut Mon
     espace de travail et trois workspaces supplémentaires qui ont été
     crées par la suite.

![Illustration Power BI](images/image117.png)

235. Dans la liste proposée, sélectionner Mon espace de travail

236. Remarquer les deux éléments Rapport et Modèle sémantique qui ont
     été ajoutés suite à la publication de votre rapport depuis le Power
     BI Desktop sur le Power BI Service.

![Illustration Power BI](images/image118.png)

237. Pour accéder de nouveau au rapport, il suffit de cliquer sur le nom
     du rapport TPSales.

238. On se propose d'ajouter une deuxième page à notre rapport sur le
     Power BI Service. Pour cela, sélectionner votre rapport depuis Mon
     espace de travail puis en haut à droite cliquez sur Modifier.

![Illustration Power BI](images/image119.png)

239. Ajoutez une autre page en sélectionnant l'option Dupliquer comme
     indiqué ci-dessous

![Illustration Power BI](images/image120.png)

240. Supprimez tous les visuels à l'exception de l'image, le titre de la
     page, les filtre en haut et les mesures à gauche.

241. Ajoutez d'autres visuels de votre choix pour remplir la deuxième
     page comme par exemple la page suivante.

![Illustration Power BI](images/image121.png)

242. Il faut savoir qu'à ce niveau, les modifications de l'ajout de la
     nouvelle page qu'on a réalisées dans le Power BI Service n'ont pas
     impacté le Power BI Desktop. Pour récupérer la nouvelle version
     complète du rapport avec les deux pages, utiliser l'option
     Télécharger ce fichier depuis le menu Fichier comme indiqué
     ci-dessous

![Illustration Power BI](images/image122.png)

243. Le workspace Mon espace de travail est l'espace de travail par
     défaut disponible dans votre abonnement. Cependant, on peut créer
     d'autres workspaces. Pour cela, sélectionnez Espaces de travail
     puis sélectionner Nouvel espace de travail comme indiqué dans la
     figure suivant.

![Illustration Power BI](images/image123.png)

244. Attribuez un nom au nouvel espace et validez.

245. Republier votre rapport dans ce nouvel espace de travail que vous
     venez d'ajouter.

246. Accédez au nouvel espace de travail que j'appelle Sales Reports
     Workspace dans mon cas et choisir l'option Gérer l'accès comme
     indiqué ci-dessous.

![Illustration Power BI](images/image124.png)

247. Cette action me ramène à une fenêtre ou je peux ajouter des
     personnes ou des groupes à mon espace de travail pour collaborer
     dabs l'espace. Pour cela sélectionner Ajouter des personnes ou des
     groupes.

![Illustration Power BI](images/image125.png)

248. On peut alors ajouter des adresses mail pour les personnes qu'on
     souhaite intégrer dans notre espace de travail et aussi définir les
     rôles qu'ils peuvent avoir : Administrateur, Membre, Collaborateur,
     Visionneuse.

![Illustration Power BI](images/image126.png)

249. On peut ajouter aussi un abonnement au rapport qui va notifier les
     utilisateurs de manière périodique par mail des dernières versions
     du rapport. Pour cela, choisir S'abonner au rapport comme indiqué
     ci-dessous.

![Illustration Power BI](images/image127.png)

250. Sélectionner ensuite Créer un abonnement

![Illustration Power BI](images/image128.png)

251. Spécifier un nom de l'abonnement puis ajoutez des destinataires qui
     recevront les notifications par mail. Vous pouvez ajouter mêmes des
     utilisateurs avec lesquels vous n'avez partagé votre rapport
     cependant lorsqu'ils vont recevoir l'email, ils ne pourront pas
     accéder au rapport.

![Illustration Power BI](images/image129.png)

252. Planifiez ensuite les dates d'envoi des mails

![Illustration Power BI](images/image130.png)

253. On peut aussi publier un lien pour accéder à votre rapport au grand
     public sans nécessiter des accès ou des compte PRO ou PREMIUM. Pour
     cela, il faut publier votre rapport dans un autre espace de travail
     que celui par défaut Mon espace de travail.

254. Choisir l'option Publier sur le web (public) comme indiqué dans la
     figure suivante :

![Illustration Power BI](images/image131.png)

255. Vous pouvez alors utiliser soit le lien à partager avec d'autres
     utilisateurs soit utiliser un code HTML à incorporer dans votre
     site web.

![Illustration Power BI](images/image132.png)

256. Sélectionnez Partager en haut du rapport pour le partager avec
     d'autres utilisateurs.

# Partie V : Les RLS

257. On va commencer par créer les rôles dans le Power BI Desktop. Pour
     cela, redez-vous au Power BI Desktop et dans le menu Modélisation
     sélectionner Gérer les rôles.

![Illustration Power BI](images/image133.png)

258. Pour créer un nouveau rôles, cliquer sur Créer.

![Illustration Power BI](images/image134.png)

259. On commence par créer un rôle User Germany qui correspond à tous
     les utilisateurs de l'Allemagne, c'est-à-dire les utilisateurs qui
     peuvent uniquement visualiser les données relatives au pays
     Germany. Par conséquent, les utilisateurs qui ont ce rôle ne
     peuvent pas voir les données de la France, etc.

![Illustration Power BI](images/image135.png)

260. On doit ensuite ajouter le filtre pour vérifier cette condition. Le
     filtre sera appliqué pour le champs Country de la table Financials.
     On sélectionne alors le champs en question comme indiqué dans la
     figure suivante.

![Illustration Power BI](images/image136.png)

261. Dans l'espace réservé à l'ajout du filtre pour créer la formule DAX
     on ajoute Germany. Ceci permet à tous les utilisateurs qui seront
     ajoutés à ce rôle de ne visualiser que les données relatives à
     Germany.

![Illustration Power BI](images/image137.png)

262. Cliquer sur Enregistrer.

263. Pour tester le nouveau rôle crée, revenir au menu Modélisation et
     sélectionner Voir comme.

![Illustration Power BI](images/image138.png)

264. Sélectionner ensuite le nom du rôle que vous avez ajouté User
     Germany.

![Illustration Power BI](images/image139.png)

265. Cliquez sur OK pour valider.

266. Vous remarquez alors que toutes les données ont été filtrées pour
     ne garder que celle relatives à Germany. Vous facilement voir ce
     résultat également sur la carte géographique qui pointe directement
     sur Germany.

![Illustration Power BI](images/image140.png)

267. Vérifier dans le filtre Country en haut de votre rapport que seule
     la modalité GERMANY est sélectionnée.

![Illustration Power BI](images/image141.png)

268. Publiez de nouveau votre rapport sur le Power BI service et
     remplacez le rapport existant si on vous le demande.

269. Pour ajouter un visuel à un dashboard, sélectionner l'icône
     Epingler un élément visuel depuis le visuel en question.

![Illustration Power BI](images/image142.png)

270. Vous aurez la possibilité soit de choisir un dashboard existant
     pour ajoute le visuel soit d'en créer un nouveau. Ajoutez le nom de
     votre tableau de bord et cliquez sur Epingler.

![Illustration Power BI](images/image143.png)

271. Cliquez sur la notification Accéder au tableau de bord comme
     indiqué ci-dessous.

![Illustration Power BI](images/image144.png)

272. Cliquez sur Mon espace de travail pour visualiser le nouvel élément
     SalesDashboard qui a été ajouté et qui correspond au tableau de
     bord.

![Illustration Power BI](images/image145.png)

273. Cliquez sur le nom du tableau de bord pour y accéder et visualiser
     le graphique que vous avez déjà ajouté.

274. Cliquez sur le visuel en question pour revenir au rapport d'origine
     qui représente les données sous-jacentes avec plus de détails sur
     l'analyse.

275. Cliquez dans l'espace Poser une question sur vos données comme
     indiqué dans la figure suivante. Cela vous permet de générer des
     visuels en utilisant le langage naturel.

![Illustration Power BI](images/image146.png)

276. Vous allez déjà avoir une liste de propositions que Power BI
     Service affiche automatiquement.

![Illustration Power BI](images/image147.png)

277. Choisissez l'une des propositions et observez le visuel qui a été
     généré pour vous. Vous pouvez également formuler vos propres
     questions aux données.

![Illustration Power BI](images/image148.png)

278. Vous pouvez également ajouter ce visuel à votre dashboard en
     sélectionnant Epingler un élément visuel à droite.

![Illustration Power BI](images/image149.png)

279. Choisissez ensuite le tableau de bord existant SalesDashboard et
     cliquez sur Epingler.

![Illustration Power BI](images/image150.png)

280. De retour au tableau de bord, on récupère alors les deux visuels
     comme indiqué ci-dessous.

![Illustration Power BI](images/image151.png)

281. Retournez à Mon espace de travail et sélectionnez votre Modèle
     sémantique TPSales que vous avez partagé depuis Power BI Destop.
     Ensuite, en utilisant les ... sélectionner Sécurité dans la menu
     qui s'affiche.

![Illustration Power BI](images/image152.png)

282. A ce niveau, vous aurez la possibilité d'attribuer des utilisateurs
     de votre organisation en utilisant leurs adresse mail au rôle User
     Germany que vous avez défini dans le Power BI Desktop comme indiqué
     dans la figure suivante.

![Illustration Power BI](images/image153.png)

# Partie VI : Création d'un deuxième rapport

# On se propose dans ce qui suit de créer un nouveau rapport formé par trois pages. La première page du rapport est donnée comme suit :

# ![Illustration Power BI](images/image154.png)

283. Renommer la première page Inventaire des profits.

284. On commence par ajouter une image et un titre Rapport de ventes à
     notre première page du rapport comme indiqué dans la figure
     suivante. L'image devrait correspondre au logo de votre
     organisation par exemple.

![Illustration Power BI](images/image155.png)

285. Formater le titre Rapport de ventes avec une police DIN de taille
     20 et une couleur rouge et le mettre en gras.

286. On ajoute en haut les filtres suivants à chercher directement à
     partir de l'onglet Données à droite de l'interface Power BI
     Desktop : Date, Product, Segment et Country. Les champs à ajouter
     pour ces filtres se trouvent dans la table Financials. Ne pas
     oublier de sélectionner le type de visuel Segment comme indiqué
     dans la figure suivante.

![Illustration Power BI](images/image156.png)

287. N'oubliez pas de mettre en forme le style de vos filtres en
     sélectionnant le Titre et changer la couleur et la taille de la
     police pour une meilleure lisibilité comme indiqué ci-dessous.

![Illustration Power BI](images/image157.png)

288. Ajouter à gauche les mesures comme indiqué dans la figure
     ci-dessous en se basant sur les mesures que vous avez déjà créés
     dans la modélisation.

![Illustration Power BI](images/image158.png)

289. Vérifier que pour ces mesures vous utilisez bien le Titre pour
     chaque visuel de carte et non le titre par défaut ajouté en bas de
     la carte ce qui vous permet de définir le titre souhaité pour
     chaque visuel.

On se propose d'ajouter le visuel suivant à cette page qui représente
les Sales, les Profits et les couts COGS en fonction de l'année et du
mois ajoutés sous forme d'une hiérarchie.

![Illustration Power BI](images/image159.png)

290. Pour cela, on commence par sélectionner le visuel Matrice dans la
     liste des graphiques disponibles dans l'onglet Visualisation comme
     indiqué ci-dessous.

![Illustration Power BI](images/image160.png)

291. Dans le champs lignes, ajouter Année fiscale et libellé du mois
     depuis la table Calendar comme indiqué ci-dessous.

![Illustration Power BI](images/image161.png)

292. Dans le champs valeurs, ajouter Sales, Profit et COGS à récupérer
     de la table Financial comme indiqué ci-dessous.

![Illustration Power BI](images/image162.png)

293. Appliquer la mise en forme suivante dans le Format visuel de la
     matrice pour mettre en gras les en-têtes du tableau.

![Illustration Power BI](images/image163.png)

On se propose d'ajouter un deuxième visuel de map pour afficher la somme
de profit par Country comme indiqué ci-dessous

> ![Illustration Power BI](images/image164.png)

294. Pour cela, on commence par sélectionner le visuel de maps et dans
     sa configuration vérifier que nous disposons des éléments
     suivants :

-   Emplacement : Country

-   Taille des bulles : Profit

295. On se propose d'appliquer un formatage conditionnel au champ Profit
     pour obtenir le style dégradé de la couleur des bulles. Pour cela,
     on se place au niveau de l'onglet Mettre en forme votre
     visuel\>Objet Visuel\>Bulles\>Couleurs comme indiqué dans la figure
     suivante :

> ![Illustration Power BI](images/image165.png)

296. En sélectionnant fx au niveau de la partie réservée aux couleurs,
     on récupère la fenêtre suivante à configurer avant de cliquer sur
     OK. Veuillez à bien choisir Dégradé pour le Style de mise en forme.

![Illustration Power BI](images/image166.png)

297. Si dans votre visuel

![Illustration Power BI](images/image167.png)

298. Ajouter un visuel de table pour afficher la somme des profits par
     Country comme indiqué dans la figure suivante.

![Illustration Power BI](images/image168.png)

La deuxième page de notre rapport ressemble à ce qui suit :

![Illustration Power BI](images/image169.png)

299. Pour obtenir cette page, on peut dupliquer la première page au
     niveau du rapport pour créer une copie comme suit :

![Illustration Power BI](images/image170.png)

300. Dans la nouvelle page obtenue, enlever tous les visuels et ne
     garder que le titre, l'image, les filtres et les mesures.

301. On se propose d'ajouter à cette page le visuel suivant qui
     représente la somme des ventes et profit par libellé du Mois:

![Illustration Power BI](images/image171.png)

302. Pour cela, on commence par sélectionner le visuel de type Graphique
     en courbes et histogramme groupé.

303. Au niveau de l'axe X on ajoute le champs Libellé du mois

304. Dans le champs Axe Y de la colonne, ajouter le champs Sales de la
     table Financials

305. Dans le champs Axe Y de la ligne, ajouter le champs Profit de la
     table Financials

306. La dernière étape consiste à activer l'axe des Y secondaire comme
     indiqué dans la figure suivante.

![Illustration Power BI](images/image172.png)

307. On se propose ensuite d'appliquer une mise en forme conditionnelle
     aux colonne du visuel comme indiqué dans la figure suivante et
     sélectionner fx pour passer à la fenêtre de la mise en forme
     conditionnelle:

![Illustration Power BI](images/image173.png)

308. Vérifier que vous avez la configuration suivante :

![Illustration Power BI](images/image174.png)
