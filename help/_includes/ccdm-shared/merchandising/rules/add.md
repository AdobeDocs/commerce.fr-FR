---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '5284'
ht-degree: 0%
---
La création d’une règle nécessite la sélection de la vue de catalogue à laquelle la règle s’applique, la configuration de la description et du type de la règle (recherche, suppression de la recherche, recherche par défaut, catégorie ou catégorie par défaut), la définition de ses conditions et de son classement, le cas échéant, le test des résultats si un aperçu est disponible et la publication de la règle. Les règles de suppression de la recherche n’affichent pas d’aperçu.

## Créer une règle {#create-a-rule}

1. Dans le menu, accédez à _Marchandisage_ > **Règles de marchandisage**.
1. (Facultatif) Select la vue du catalogue à laquelle la règle s’applique à l’aide de la liste déroulante **Vue du catalogue**.
La règle que vous créez est étendue à la vue sélectionnée (ou à toutes les vues de catalogue si **Toutes les vues** est sélectionnée). Voir [Vue Catalogue Select](workspace.md#select-catalog-view) pour savoir comment fonctionne la portée de la vue Catalogue.

1. Cliquez sur **[!UICONTROL Create rule]** pour lancer l’éditeur de règles.

   ![Créer Une Règle](/help/assets/ccdm-shared/rules/create-rule.png){zoomable="yes"}

### Types de règle

Chaque type de règle comporte une icône d’information dans l’éditeur, accompagnée d’une brève explication. Utilisez le type correspondant à l’endroit où les acheteurs voient la logique de marchandisage :

| Type de règle | Objectif |
| --- | --- |
| **Règle de recherche par défaut** | Classement et marchandisage par défaut pour la recherche lorsqu’aucune règle de recherche plus spécifique ne s’applique. Vous ne pouvez créer qu’une seule règle de ce type. Elle ne peut pas contenir de conditions. |
| **Règle de catégorie par défaut** | Applique le classement et le marchandisage par défaut à toutes les catégories sans règle de catégorie spécifique. Vous pouvez définir une règle de catégorie par défaut unique. Aucun sélecteur de catégorie ou condition de requête de recherche n’est requis. |
| **Règle de catégorie** | Applique le marchandisage et le classement aux catégories sélectionnées, en contrôlant l’ordre des produits sur ces pages de catégorie. Est prioritaire sur la règle de catégorie par défaut sans combiner les deux règles. |
| **Règle de recherche** | Applique le marchandisage et le classement lorsque les acheteurs exécutent une recherche correspondant aux conditions de requête de la règle. |
| **Règle de suppression de la recherche** | Empêche les requêtes de recherche correspondantes de renvoyer des produits, de sorte que le storefront affiche une page de résultats de recherche sans produits. La visibilité des produits via la navigation par catégorie, les pages de marchandisage, les recommandations et les URL de produits directes n’est pas affectée. |

Dans la section **Créer votre règle**, définissez le nom, le planning, le type de règle, ainsi que les conditions et le classement applicables. Les règles de suppression de la recherche bloquent les requêtes correspondantes au lieu de classer les produits.

1. Dans le champ **[!UICONTROL Name]**, saisissez un nom pour la règle. Tous les noms de règle doivent être uniques.
1. Dans le champ **[!UICONTROL Description]**, saisissez une description pour la règle.
1. Dans le champ **[!UICONTROL Date range]**, spécifiez la date ou la plage de dates à laquelle la règle doit être active.
1. Dans la section **[!UICONTROL Rule type & conditions]**, sélectionnez le [type de règle](#rule-types) à utiliser.

>[!BEGINTABS]

>[!TAB Règle de recherche]

Une règle de recherche applique la logique de marchandisage et de classement lorsque les acheteurs effectuent une recherche correspondant aux conditions définies.

Les conditions sont les conditions requises pour déclencher un événement. Une règle peut contenir jusqu’à dix conditions et 25 événements. Une règle par défaut ne peut pas contenir de conditions.

![Condition De Règle Select](/help/assets/ccdm-shared/rules/rule-set-condition.png){zoomable="yes"}

**Condition unique**

1. Sous *Créer votre règle*, sélectionnez la **Condition** à remplir, puis suivez les instructions pour terminer l’instruction.

   - La requête de recherche contient : entrez la chaîne de texte qui doit se trouver dans la requête de l&#39;acheteur. Le paramètre Correspondance détermine le degré auquel la requête de l’acheteur correspond au catalogue. Options :<br /> Any—Toute partie du texte de requête de l&#39;acheteur peut correspondre à la condition.<br />All—Toute la requête de l&#39;acheteur doit correspondre à la condition.
   - Requête de recherche : saisissez une chaîne de texte qui correspond exactement à la requête de l&#39;acheteur. Par exemple : « pantalon de yoga ». Les règles avec `Search query is` et Correspondance `All` ne peuvent avoir qu’une seule condition.
   - La requête de recherche commence par : saisissez un caractère ou une chaîne de texte qui doit se trouver au début de la requête de l&#39;acheteur.
   - La requête de recherche se termine par : entrez un caractère ou une chaîne de texte qui doit se trouver à la fin de la requête de l&#39;acheteur.

   Le volet *Tester votre règle* affiche immédiatement les résultats, numérotés par priorité. Vous pouvez utiliser le curseur *Résultats par ligne* en haut à droite pour modifier le nombre de produits dans chaque ligne.

1. Pour tester d’autres requêtes, modifiez le texte de la requête dans la zone de recherche *Tester votre règle* et appuyez sur **Retour**.
Au départ, le volet de test effectue le rendu de la requête à partir de la zone de recherche Conditions . Cependant, elle effectue désormais le rendu de la requête à partir de la zone de requête de test. Le volet de test effectue le rendu d’une seule requête à la fois.
1. Si le résultat vous convient, mettez à jour le texte dans la zone de recherche *Conditions*. Cliquez ensuite n’importe où sur la page pour mettre à jour les résultats dans le volet de test.
1. Vous pouvez éventuellement définir [le classement intelligent](#intelligent-ranking), [le classement manuel](#manual-ranking) ou [le classement des attributs](#attribute-ranking) comme décrit dans les sections suivantes. Les mêmes commandes s’appliquent aux pages de catégorie, avec les différences signalées.

**Conditions multiples**

1. Pour créer une règle comportant plusieurs conditions, cliquez sur **Ajouter une condition**.
Une règle peut contenir jusqu’à dix conditions. L’opérateur logique qui joint deux conditions est basé sur le paramètre *Correspondance* actuel. Par défaut, *Correspondance* est `All` et l’opérateur logique est `AND`.

1. Select la deuxième condition et saisissez le texte de requête requis.

1. Pour modifier la logique de la règle, modifiez le paramètre **Correspondance** afin de déterminer dans quelle mesure les critères de recherche de l’acheteur doivent correspondre à la condition de requête. Définissez **Correspondance** sur l&#39;une des valeurs suivantes :

   - Any—(Par défaut) Tous les opérateurs logiques de la règle sont définis sur `OR` et les résultats apparaissent dans le volet de test.
   - Tous : tous les opérateurs logiques de la règle sont définis sur `AND` et les résultats apparaissent dans le volet de test.

   La valeur *Correspondance* détermine l’opérateur logique utilisé pour joindre plusieurs conditions. La modification du paramètre *Correspondance* modifie tous les opérateurs logiques de la règle. Il n’est pas possible de combiner `AND` et `OR` dans la même règle.

   Dans cet exemple, plutôt que de rechercher « pantalon de yoga », il existe deux requêtes distinctes qui recherchent « yoga » ou « pantalon ». Cette règle est moins spécifique et est déclenchée plus fréquemment dans le storefront que l’autre règle.

1. Pour ajouter une autre condition, cliquez sur **Ajouter une condition** et répétez le processus.
1. Vous pouvez éventuellement définir [le classement intelligent](#intelligent-ranking), [le classement manuel](#manual-ranking) ou [le classement des attributs](#attribute-ranking) comme décrit dans les sections suivantes. Les mêmes commandes s’appliquent aux pages de catégorie, avec les différences signalées.

>[!TAB Règle de suppression de la recherche]

Une règle de suppression de la recherche bloque les résultats des requêtes qui correspondent à ses conditions. Il ne nécessite pas d’actions de classement au niveau du produit. Les requêtes correspondantes ne renvoient aucun produit et le storefront affiche une page de résultats de recherche sans produit.

>[!NOTE]
>
>Un aperçu n’est pas affiché pour les règles de suppression de la recherche. Passez en revue les conditions de la requête avant la publication, puis vérifiez les recherches correspondantes et non correspondantes sur le storefront une fois que la règle est active.

1. Dans **[!UICONTROL Rule type & conditions]**, sélectionnez **Règle de suppression de la recherche**.
1. Select une condition de requête et saisissez le texte correspondant :

   | Condition | Lorsque la requête est bloquée | Exemple |
   | --- | --- | --- |
   | **Requête est** | La requête entière correspond au texte spécifié. | `restricted item` bloque cette requête exacte. |
   | **La requête contient** | La requête inclut le texte spécifié. | `restricted brand` blocs `buy restricted brand shoes`. |
   | **La requête commence par** | La requête commence par le texte spécifié. | `restricted brand` blocs `restricted brand accessories`. |
   | **La requête se termine par** | La requête se termine par le texte spécifié. | `restricted item` blocs `discount restricted item`. |

1. Suivez les [étapes de planification et de publication](#schedule-publish-search-suppression).

Pour la portée et les interactions avec d’autres règles, consultez [Règles de suppression de la recherche](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules).

>[!TAB Règle de catégorie]

Les règles de catégorie contrôlent la manière dont les produits sont triés sur les **pages de catégorie**. Combinez **les règles de catégorie** avec **le classement intelligent** et **les actions manuelles** pour traiter la découverte, exécuter des promotions et aligner les pages de catégorie sur votre stratégie.

**Catégories Select**

Sous **Catégories**, sélectionnez une ou plusieurs catégories pour la règle. Les catégories sélectionnées s’affichent sous le contrôle afin que vous puissiez confirmer la portée. Catégories Select de l’une des manières suivantes :

- **Parcourir l&#39;arborescence des catégories** : pour charger des catégories enfants immédiates, développez une catégorie. Pour accéder à un niveau plus profond, développez la catégorie enfant . L’arborescence charge un niveau à la fois.
- **Rechercher par nom de catégorie**—Saisissez un nom de catégorie dans le champ **Rechercher et sélectionner des catégories**. Les résultats de recherche incluent les noms de catégorie correspondants de l’ensemble du catalogue, y compris les catégories en dehors de la branche actuellement développée. La recherche ne correspond pas au texte du chemin d’accès à la catégorie.

Lorsque plusieurs catégories portent des noms similaires, utilisez le chemin d’accès à la catégorie affiché avec chaque résultat (par exemple, `brakes/aurora`) pour sélectionner la catégorie appropriée.

>[!NOTE]
>
>Le développement d’une catégorie ne charge que ses catégories enfants pour la navigation. Elle ne sélectionne pas la catégorie et n’applique pas la règle à ses sous-catégories. Select une catégorie pour l’ajouter à la règle. Pour appliquer la règle aux sous-catégories d&#39;une catégorie, utilisez **Appliquer aux sous-catégories** à partir du menu d&#39;action de la catégorie, comme décrit ci-dessous.

>[!TIP]
>
>Si une catégorie enfant n’est pas visible, développez sa catégorie parent pour charger le niveau suivant. Si vous connaissez le nom de la catégorie, utilisez le champ de recherche au lieu de parcourir l’arborescence. Ce comportement est utile pour les catalogues volumineux, car les niveaux de catégorie se chargent à la demande.

1. Dans la liste des catégories sélectionnées, cliquez sur les trois points en regard d’une catégorie et sélectionnez pour :

   - **Supprimer** : supprime la catégorie de la règle.
   - **Appliquer aux sous-catégories** : applique la règle aux sous-catégories pour lesquelles aucune règle de marchandisage active n&#39;est définie.
   - **Aperçu** : affiche la façon dont la page de catégorie apparaît sur votre storefront.

1. Vous pouvez éventuellement définir [le classement intelligent](#intelligent-ranking), [le classement manuel](#manual-ranking) ou [le classement des attributs](#attribute-ranking) comme décrit dans les sections suivantes. Les mêmes contrôles s’appliquent aux règles de recherche, les différences étant signalées.

   ![Menu D&#39;Actions De Catégorie](/help/assets/ccdm-shared/rules/category-action-menu.png){zoomable="yes"}

>[!TAB Règle de catégorie par défaut]

Une règle de catégorie par défaut fournit une logique de classement et de marchandisage pour toutes les catégories sans règle de catégorie spécifique. Contrairement à une règle spécifique à une catégorie, elle n’affiche pas de sélecteur de catégorie. Il n’est pas nécessaire de sélectionner une catégorie racine ou d’appliquer la règle aux sous-catégories.

Sous **[!UICONTROL Rule type & conditions]**, sélectionnez **Règle de catégorie par défaut**, puis configurez la logique de classement et de marchandisage. Suivez [Créer et gérer une règle de catégorie par défaut](#default-category-rule) pour publier et vérifier la règle.

Une seule règle s’applique par catégorie. Une règle de catégorie explicite remplace la règle de catégorie par défaut pour cette catégorie ; ses actions ne s’empilent pas avec celles de la règle par défaut.

>[!ENDTABS]

### Créer et gérer une règle de catégorie par défaut {#default-category-rule}

Utilisez une **règle de catégorie par défaut** unique pour établir une stratégie de marchandisage partagée sans conserver de règle pour chaque catégorie. L’info-bulle du type de règle indique : « Applique une logique de classement et de marchandisage globale par défaut à toutes les catégories lorsqu’aucune règle de catégorie plus spécifique ne correspond. »

1. Ouvrez **Marchandisage** > **Règles De Marchandisage**.
1. Select **Toutes les vues** ou la **vue de catalogue** spécifique à laquelle la règle doit s’appliquer.
1. Cliquez sur **[!UICONTROL Create rule]**.
1. Saisissez un **Nom** unique et une **Description** qui identifie la règle comme valeur par défaut de la catégorie.
1. Sous **[!UICONTROL Rule type & conditions]**, sélectionnez **Règle de catégorie par défaut**.

   Aucun sélecteur de catégorie ne s’affiche. La règle couvre automatiquement les catégories sans règle de catégorie spécifique ; aucune sélection ou exportation de catégorie racine n’est requise.

1. Configurez la logique de classement et de marchandisage, par exemple une stratégie de [classement intelligent](#intelligent-ranking) ou des actions de [classement manuel](#manual-ranking) pour améliorer les produits dans toutes les catégories.
1. Définissez la **période**, vérifiez la configuration, puis cliquez sur **Enregistrer et publier**.
1. Une fois la règle activée, vérifiez une catégorie sans règle explicite et une catégorie avec sa propre règle sur le storefront. La première utilise la règle de catégorie par défaut, la seconde utilise uniquement sa règle spécifique à la catégorie. Patientez 15 minutes maximum pour que les résultats mis en cache s’actualisent.

Par exemple, utilisez la règle de catégorie par défaut pour classer les produits par **Les plus consultés**, tandis qu’une catégorie saisonnière utilise sa propre règle pour promouvoir les produits de la campagne. La catégorie saisonnière ne reçoit pas non plus les actions de classement ou de marchandisage de la règle par défaut.

Pour mettre à jour la règle de catégorie par défaut, localisez-la dans l&#39;espace de travail et sélectionnez **Plus** (...) > **Modifier**. Modifiez son classement, ses actions de marchandisage ou ses détails, puis cliquez sur **Enregistrer et publier**. Modifiez la valeur par défaut existante plutôt que d’en créer une autre. Les règles existantes spécifiques à une catégorie et leur comportement ne sont pas affectés.

### Créer et gérer des règles de suppression de recherche {#search-suppression-rules}

Utilisez ce workflow pour bloquer les termes de recherche sans modifier la visibilité des produits ailleurs sur le storefront.

1. Ouvrez **Marchandisage** > **Règles De Marchandisage**.
1. Select **Toutes les vues** ou la **vue de catalogue** spécifique où la restriction est requise.
1. Cliquez sur **[!UICONTROL Create rule]**.
1. Saisissez un **Nom** unique et une **Description** qui explique la restriction.
1. Sous **[!UICONTROL Rule type & conditions]**, sélectionnez **Règle de suppression de la recherche**.
1. Configurez **La requête est**, **La requête contient**, **La requête commence par** ou **La requête se termine par**, comme décrit dans l’onglet **Règle de suppression de la recherche** ci-dessus.
1. Suivez les [étapes de planification et de publication](#schedule-publish-search-suppression).

#### Planifier et publier une règle de suppression de recherche {#schedule-publish-search-suppression}

1. Dans **[!UICONTROL Date range]**, définissez la date de début et, si nécessaire, la date de fin de la restriction. Utiliser une date de début ultérieure pour planifier la règle.
1. Examinez les conditions de la requête.
1. Cliquez sur **Enregistrer et publier**.
1. Recherchez la règle dans l’espace de travail *Règles de marchandisage* et confirmez son statut et ses dates. Une règle planifiée prend effet pendant sa période configurée lorsqu’elle est activée.
1. Une fois la règle activée, vérifiez qu’une recherche storefront correspondante affiche une page de résultats de recherche sans produits. L’actualisation des résultats de la requête mise en cache peut prendre jusqu’à 15 minutes.

#### Modification d’une règle de suppression de recherche

1. Dans l’espace de travail *Règles de marchandisage*, recherchez la règle et ouvrez **Plus** (...) > **Modifier**.
1. Mettez à jour ses conditions de requête, son nom, sa description ou sa période selon vos besoins.
1. Passez en revue les conditions de requête mises à jour.
1. Cliquez sur **Enregistrer et publier** pour publier les modifications.
1. Une fois la règle mise à jour activée, vérifiez les recherches correspondantes et non correspondantes sur le storefront. L’actualisation des résultats de la requête mise en cache peut prendre jusqu’à 15 minutes.

L’étendue de la vue du catalogue ne peut pas être modifiée après la création. Pour appliquer la restriction à une autre portée, créez une règle dans cette vue de catalogue.

#### Activation ou désactivation d’une règle de suppression de recherche

1. Dans l’espace de travail *Règles de marchandisage*, recherchez la règle et ouvrez le **Plus** (...) menu.
1. Select **Désactivez la règle** pour arrêter l’application de la restriction de recherche ou **Activez la règle** pour l’appliquer en fonction de ses dates configurées.
1. Confirmez le statut de la règle dans l’espace de travail.

La désactivation d’une règle conserve sa configuration. Pour modifier ses conditions ou son planning, modifiez et publiez la règle. Voir [Workspace des règles de marchandisage](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/workspace) pour plus d’informations.

### Classement intelligent {#intelligent-ranking}

Classement intelligent des produits à l&#39;aide de **signaux comportementaux** et, le cas échéant, de l&#39;IA. Elle s’applique aux **règles de recherche**, **règles de recherche par défaut**, **règles de catégorie** et à la **règle de catégorie par défaut** (pages de catégorie). Pour les **recherches** de l’acheteur, le classement pèse également **la pertinence textuelle** pour la requête ; les **pages de catégorie** n’utilisent pas le texte de la requête de la même manière ; l’éditeur se concentre sur les stratégies comportementales.

Les propriétaires de magasin peuvent définir des stratégies telles que les suivantes. Les libellés exacts et les fenêtres temporelles correspondent à l’éditeur de règles et diffèrent légèrement en fonction du type de règle.

![Classements intelligents](/help/assets/ccdm-shared/rules/rule-intelligent-ranking.png){zoomable="yes"}

- **Les plus achetés** / **Les plus achetés** : classe par fréquence d’achat par SKU dans une fenêtre récente (par exemple, les 7 jours précédents pour les contextes de recherche).
- **Les plus ajoutés au panier** : classe par activité totale d’ajout au panier dans une fenêtre récente (par exemple, les 7 jours précédents pour les contextes de recherche).
- **Les plus consultés** : classe les vues par SKU dans une fenêtre récente (par exemple, les 7 jours précédents pour les contextes de recherche).
- **Recommandé**—Utilise le signal `viewed-viewed` : les acheteurs qui ont consulté ce SKU ont également consulté d’autres SKU ; prend en charge la commande personnalisée sur les pages de catégorie, le cas échéant.
- **Tendance** : souligne la popularité récente (pour la recherche, les pages vues au cours des 72 dernières heures pour les événements d’arrière-plan et des 24 dernières heures pour les événements de premier plan).
- **Aucun** : pour les listes de recherche et par défaut, les produits sont triés par **Pertinence**. Pour les **règles de catégorie**, utilise l&#39;ordre de marchandisage par défaut de la catégorie lorsque vous ne choisissez pas une autre stratégie intelligente.

Select stratégie de votre règle. Le volet **[!UICONTROL Test your rule]** affiche les résultats attendus pour les règles orientées recherche ; **les règles de catégorie** utilisent l’aperçu de catégorie.

#### Signaux comportementaux pour les produits configurables et leurs variantes {#behavioral-signals-variants}

Le classement intelligent collecte des signaux comportementaux par rapport au produit spécifique avec lequel un acheteur interagit. Pour un produit configurable, cela signifie que les signaux sont enregistrés au niveau de la **variante** (produit simple), et non par rapport au parent configurable.

Lors du classement d’un produit configurable, le classement intelligent agrège les signaux comportementaux collectés de toutes ses variantes et les inclut dans le parent configurable. Le score de classement d’un produit configurable reflète les signaux combinés de chaque variante.

Cette agrégation se produit dans la portée de la catégorie parcourue. Une variante ne fournit ses signaux comportementaux qu&#39;au score de classement du parent configurable pour les catégories auxquelles cette **variante** est attribuée. Si une variante est manquante dans une catégorie, ses signaux ne sont pas pris en compte dans le classement du parent dans cette catégorie, même lorsque le parent configurable lui-même y est affecté.

**Bonne pratique :** vérifiez les affectations de catégorie pour toutes les variantes de produit. Vérifiez que chaque variante est affectée à chaque catégorie dans laquelle elle influence le classement.

**Exemple :**

Un marchandiseur organise un catalogue en sous-catégories spécifiques à la taille, telles que **200g** et **500g**. Un produit configurable comporte deux variantes, une pour chaque taille. Si seule la variante 200g est affectée à la catégorie 200g, les achats et les vues de la variante 500g ne contribuent pas au score de classement du produit configurable sur cette page. Ce comportement est vrai même si la variante 500g se vend bien ailleurs. Le produit configurable peut alors être classé plus bas que prévu ou incohérent par rapport aux performances de vente réelles, sur la page de catégorie 200g. L’affectation des deux variantes à leurs catégories respectives résout l’incohérence.

#### Amplification intelligente du classement {#intelligent-ranking-boost}

Pour **Recommandé**, **Les plus consultés**, **Les plus achetés**, **Les plus ajoutés au panier** et **En tendance**, l’éditeur affiche **[!UICONTROL Intelligent Ranking Boost]** (le facteur d’amplification). Il n’est pas utilisé lorsque vous sélectionnez **Aucun**.

Utilisez ce contrôle pour équilibrer la manière dont les **signaux comportementaux** influencent l&#39;ordre par rapport à la **pertinence textuelle** sur la recherche et par rapport aux autres signaux de classement sur les **pages de catégorie** et les **listes par défaut**. L’amplification est disponible pour les **règles de recherche**, la **règle Tous les produits** et les **règles de catégorie** ; chaque règle stocke sa propre valeur.

| Comportement | Détail |
| --- | --- |
| Par défaut | `50`. |
| Plage | De `1` (influence comportementale plus douce) à `1000` (influence plus forte). |
| Portée | S&#39;applique uniquement aux requêtes ou aux listes ciblées par la règle. D&#39;autres règles conservent leurs propres valeurs de surenchère. |
| Prévisualiser | L’aperçu de la règle utilise le même amplification que les résultats en direct pour cette règle. |
| Indexation | Appliqué à **l&#39;heure de la requête** ; vous n&#39;avez pas besoin d&#39;une resynchronisation du catalogue ou d&#39;une réindexation complète uniquement parce que vous avez modifié ce paramètre. |

**Quand augmenter ou diminuer l&#39;augmentation**

- **Augmentez** l’augmentation lorsque des stratégies telles que **Les plus consultés** doivent faire apparaître les SKU à engagement élevé de manière plus agressive pour les requêtes ambiguës ou larges, sans épingler manuellement chaque emplacement.
- **Diminuez** l’augmentation lorsque vous souhaitez que la qualité de la correspondance textuelle oriente la liste plus strictement et que les données comportementales décalent légèrement l’ordre.

**Quand utiliser plutôt le classement manuel**

Utilisez **pin**, **boost** ou **bury** pour placer les produits dans des positions exactes ou garantir leur visibilité indépendamment des signaux à l&#39;échelle du catalogue. **[!UICONTROL Intelligent Ranking Boost]** ajuste un poids comportemental **global** pour cette règle, mais ne remplace pas le contrôle au niveau du SKU.

>[!NOTE]
>
> Un **[!UICONTROL Intelligent Ranking Boost]** élevé peut l&#39;emporter sur un **coup de pouce manuel** sur le même produit. Si un SKU boosté est inférieur à ce que vous attendiez dans l’aperçu de la règle ou sur le storefront, réduisez **[!UICONTROL Intelligent Ranking Boost]** ou **épinglez** le produit à une position spécifique. La modification permet de déplacer le produit classé manuellement plus haut dans la liste.

#### Fonctionnement de la notation intelligente (recherche)

Pour les **résultats de recherche** (et la requête de test dans l’éditeur de règles), le classement intelligent détermine l’ordre final du produit en combinant deux facteurs clés : **pertinence textuelle** et **signaux comportementaux**. Comprendre l’interaction de ces facteurs vous permet de définir des attentes réalistes pour vos résultats de recherche.

**Composants de score :**

- **Pertinence textuelle** : le facteur dominant dans la notation. Cela permet de mesurer la correspondance entre le nom, la description et les attributs d’un produit et la requête de recherche. Le score de pertinence du texte est illimité (il n’a pas de limite supérieure spécifique) et des facteurs tels que ceux-ci l’influencent :

  - Fréquence d&#39;occurrence des mots correspondants.
  - Longueur (en mots) des noms/descriptions des produits.

- **Signaux comportementaux** : un coup de pouce limité a été appliqué en plus du score de pertinence du texte. Lorsque vous sélectionnez une stratégie de classement intelligente telle que « Les plus consultés » ou « Les plus achetés », les produits présentant des signaux comportementaux plus élevés reçoivent un poids relatif plus important. L&#39;intensité de ce poids est contrôlée par **[!UICONTROL Intelligent Ranking Boost]** (voir [Amplification de classement intelligente](#intelligent-ranking-boost)). Le coup de pouce reste limité, mais vous pouvez augmenter la quantité de transfert d&#39;ordre.

**Pourquoi le produit le plus consulté n&#39;apparaît-il pas en premier :**

La pertinence textuelle domine souvent le classement parce que son score est illimité, tandis que le modèle boost limite l&#39;influence comportementale. Les produits avec des correspondances de texte très fortes peuvent toujours devancer les SKU avec un engagement plus élevé, sauf si vous augmentez **[!UICONTROL Intelligent Ranking Boost]** pour cette règle. Même avec des valeurs Amplifier plus élevées, un écart de pertinence extrême du texte peut ne pas entièrement inverser la liste ; la qualité de correspondance du texte reste un facteur principal. Confirmez toujours dans **[!UICONTROL Test your rule]** pour les requêtes qui vous intéressent.

**Exemple :**

Un commerçant utilise la stratégie de classement intelligent « Les plus consultés » et recherche **bougie**. Ils s’attendent à ce que le SKU de produit YAN-K-E-512 apparaisse en haut des résultats, car il possède le nombre de vues le plus élevé. Cependant, d’autres produits se classent plus haut :

- **Texas Candle** (1ère position) : a un nom de produit plus court et plus propre qui crée un score de pertinence du texte élevé. Même s&#39;il a moins de vues que **YAN-K-E-512**, sa correspondance textuelle supérieure l&#39;emporte sur l&#39;amplification comportementale.

- **YAN-K-E-512** (position inférieure) : bien que disposant du centile d’affichage le plus élevé dans les données comportementales « Les plus consultés », son nom complexe basé sur un SKU génère un score de pertinence du texte inférieur. À la valeur **[!UICONTROL Intelligent Ranking Boost]** par défaut (`50`), l&#39;influence comportementale peut ne pas suffire à surmonter cet écart de texte. L’augmentation peut déplacer **YAN-K-E-512** plus haut parmi les produits qui correspondent déjà à la requête. **YAN-K-E-512** doit également correspondre à la requête : au moins un attribut consultable pour ce SKU doit inclure **candle**, ou il n’apparaît pas dans les résultats et l’amplification ne peut pas s’appliquer.

**Exemple (requête large) :**

Pour une requête telle que **wood**, plusieurs produits peuvent partager la même pertinence textuelle, tandis que le nombre d&#39;affichages diffère. Avec **Les plus consultés** sélectionnés, l’augmentation de **[!UICONTROL Intelligent Ranking Boost]** rend le SKU pertinent historiquement le plus consulté plus susceptible de faire surface au-dessus de correspondances plus légères. La réduction de l’amplification permet de se rapprocher de l’ordre textuel pur.

Pour améliorer la recherche de produit à l’aide de règles, consultez [règles de recherche](best-practice.md#tips-to-optimize-search-rules).

#### Avertissements

- Les apostrophes et les guillemets dans les requêtes peuvent entraîner des problèmes mineurs de classement et de pertinence dans certaines langues.
- Si les résultats de classement intelligent ne sont pas corrélés avec les ventes réelles ou ne visualisent pas les performances, vérifiez que toutes les variantes de produit pertinentes sont affectées à la catégorie en cours de révision. Les affectations de catégorie de variante manquantes sont une cause courante et facilement ignorée du comportement de classement inattendu. Voir [Signaux comportementaux pour les produits et variantes configurables](#behavioral-signals-variants).
- Pour garantir le bon fonctionnement du classement intelligent pour la **recherche**, assurez-vous que la valeur **Poids de la recherche** pour les attributs utilisés pour la recherche ou le filtrage (facettes) est inférieure ou égale à `5`. (Ces conseils s’appliquent à l’indexation de la recherche et non aux flux de marchandisage de catégorie uniquement.)

Pour plus d’informations sur la définition des poids de recherche :

- Pour tous les déploiements d’Adobe Commerce, consultez [Résultats de la recherche](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-results) dans le _Guide de gestion des catalogues_.
- Pour les déploiements Adobe Commerce Optimizer autonomes, consultez la section [API REST de métadonnées](https://developer.adobe.com/commerce/services/reference/rest/#operation/createProductMetadata) dans le _Guide du développeur des services de marchandisage_.

### Classement manuel {#manual-ranking}

**Classement manuel** les événements ajustent l’ordre des produits pour **résultats de recherche** (lorsque les conditions de votre règle sont remplies), pour **listes de produits par défaut** et pour **pages de catégories**. Une seule règle peut contenir jusqu’à 25 événements.

- **[!UICONTROL Boost]** : déplace un SKU vers le haut de la liste.
- **[!UICONTROL Bury]** : déplace un SKU vers le bas de la liste.
- **[!UICONTROL Pin a product]** : corrige un SKU à la position sélectionnée dans la liste.
- **[!UICONTROL Hide a product]** : exclut un SKU des résultats (orienté recherche ; confirmer le comportement pour les règles de catégorie dans l’éditeur).

Le moyen le plus simple d’épingler un produit est de le faire glisser et de le déposer.

1. Cliquez sur un produit et faites-le glisser dans le volet Test. Faites-la glisser et déposez-la à l’emplacement souhaité. Les champs Produit et Position sont automatiquement renseignés dans le volet Événements.

   Cliquez sur l’icône d’épingle pour épingler un produit à son emplacement actuel. Utilisez le menu contextuel représentant des points de suspension pour effectuer l’opération « Épingler en haut » ou « Épingler en bas ».

>[!NOTE]
>
>**Règles de recherche** : vous pouvez uniquement épingler les produits qui apparaissent dans les résultats de recherche pour les conditions de requête et de règle configurées. Les produits doivent être indexés, visibles, en stock et respecter tous les filtres de règle pour pouvoir être épinglés. Si un produit n’apparaît pas dans l’aperçu ou dans les résultats de votre règle, l’épinglage n’a aucun effet.
>
>**Tri par défaut** : les positions manuelles s’appliquent lorsque l’acheteur utilise le tri par défaut : **Tri par : le plus pertinent** pour la recherche, ou **pertinence** / **position** pour les listes de catégories. Si le tri de l’acheteur change, par exemple par nom, épinglé, amplifié, enterré ou le comportement masqué peut ne plus correspondre à l’aperçu.

Les événements ou peuvent être définis manuellement :

1. Sous *Événements*, choisissez l’**Événement** à avoir lieu lorsque les conditions associées sont remplies.

   Par exemple, choisissez **[!UICONTROL Hide a product]**. Ensuite, saisissez l’expression qui correspond à une partie ou à l’ensemble du nom ou du SKU du produit que vous souhaitez masquer.

1. Pour plusieurs événements, choisissez tous les autres événements que vous souhaitez déclencher lorsque les conditions sont remplies.

Lorsque **[!UICONTROL Hide a product]** est configuré dans la **règle de recherche par défaut**, les produits exclus sont également supprimés des **suggestions de recherche et remplis automatiquement**. Pour bloquer une requête entière plutôt que des produits sélectionnés, utilisez une [règle de suppression de recherche](#search-suppression-rules).

### Classement des attributs {#attribute-ranking}

>[!AVAILABILITY]
>
>Cette fonctionnalité est disponible dans la version [bêta](https://experienceleague.adobe.com/en/docs/commerce-operations/release/beta#attribute-ranking-public-beta).

**Le classement des attributs** applique automatiquement une action **[!UICONTROL Boost]**, **[!UICONTROL Bury]** ou **[!UICONTROL Hide]** à chaque produit qui correspond à une ou plusieurs conditions d’attribut, sans que vous ayez à sélectionner des SKU individuels. Le classement des attributs apparaît dans l’éditeur de règles aux côtés du [classement intelligent](#intelligent-ranking) et du [classement manuel](#manual-ranking), et est disponible pour les **règles de tous les produits**, **règles de recherche** et **règles de catégorie**. Utilisez-le pour adapter le merchandising à de grands catalogues, par exemple pour booster chaque produit d’une marque donnée ou pour enterrer chaque produit dans une couleur inhabituelle.

![Classement Des Attributs](/help/assets/ccdm-shared/rules/attribute-rank-rule.png){zoomable="yes"}

1. Dans l’éditeur de règles, développez **[!UICONTROL Attribute ranking]**.
1. Cliquez sur **[!UICONTROL Add attribute]** pour ajouter une condition d’attribut.
1. Dans la liste déroulante en haut de la condition, sélectionnez l&#39;action à appliquer aux produits correspondants : **[!UICONTROL Boost]**, **[!UICONTROL Bury]** ou **[!UICONTROL Hide]**.
1. Sous **[!UICONTROL Attribute]**, sélectionnez l’attribut de produit à faire correspondre, par exemple **Marque**, **Catégorie**, **Pays**, **Fabricant** ou **Modèle**. Seuls les attributs textuels filtrables sont disponibles.
1. Sous **[!UICONTROL Value]**, saisissez une valeur et appuyez sur **Retour** pour l’ajouter. Pour ajouter d’autres valeurs, répétez le processus. Chaque valeur apparaît sous la forme d’une balise amovible sous **[!UICONTROL Selected values]**. Un produit correspond à la condition s’il possède l’une des valeurs répertoriées.

   >[!NOTE]
   >
   >Le champ **[!UICONTROL Value]** accepte le texte libre et respecte la casse. Après avoir ajouté une valeur, vérifiez le volet de test pour vous assurer qu’il correspond aux produits attendus.

1. Pour définir la force avec laquelle l’action déplace les produits correspondants, faites glisser le curseur **[!UICONTROL Boost strength]** pour **[!UICONTROL Boost]** et **[!UICONTROL Bury]**.
1. Pour ajouter une autre condition, cliquez sur **[!UICONTROL Add attribute]** et répétez les étapes précédentes.

L’épinglage n’est pas disponible dans le classement des attributs, car il affecte un produit à une position exacte, tandis qu’une condition d’attribut peut correspondre à de nombreux produits à la fois. Pour épingler un produit spécifique, utilisez [le classement manuel](#manual-ranking) sur ce SKU directement.

Les conditions de classement des attributs sont également appelées **Événements de marchandisage basés sur les attributs**. Les produits exclus par une action **[!UICONTROL Hide]** dans la **règle de recherche par défaut** sont également exclus des **suggestions de recherche et de la saisie semi-automatique**, tout comme les exclusions manuelles dans cette règle. Ces exclusions au niveau du produit diffèrent de la [suppression de la recherche](#search-suppression-rules), qui bloque tous les résultats pour une requête correspondante.

#### Comment le classement des attributs interagit avec le classement intelligent

Lorsqu’une règle combine une stratégie de classement intelligente avec une ou plusieurs conditions d’attribut, l’action d’attribut est prioritaire pour tous les produits correspondants. Le classement intelligent continue de classer les autres produits inégalés.

#### Lorsque les conditions d’attribut entrent en conflit les unes avec les autres

Un seul produit peut correspondre à plusieurs conditions d’attribut, que ce soit dans la même règle ou entre différentes règles. Lorsque les conditions correspondantes spécifient des actions en conflit pour le même produit, **[!UICONTROL Hide]** a la priorité sur **[!UICONTROL Boost]** et **[!UICONTROL Bury]**.

Par exemple, une condition booste tous les produits avec `season = Christmas` et une autre masque tous les produits avec `brand = Nike`. Un produit avec `season = Christmas` et `brand = Nike` est masqué, car **[!UICONTROL Hide]** a la priorité sur **[!UICONTROL Boost]**.

#### Limites

Une seule règle peut contenir jusqu’à 25 conditions d’attribut, la même limite que les événements de classement manuel.

### Finalisation de la règle {#finalizing-the-rule}

Pour les règles de suppression de la recherche, suivez [Planifier et publiez une règle de suppression de la recherche](#schedule-publish-search-suppression) à la place. Ces règles n’affichent pas d’aperçu.

Pour la règle de catégorie par défaut, suivez [Créer et gérer une règle de catégorie par défaut](#default-category-rule), y compris la vérification sur les pages de catégorie avec et sans règle spécifique.

1. Examinez les résultats de la règle dans le volet de test.
1. Si la règle comporte plusieurs requêtes, testez chacune d’elles qui peut être affectée par la règle.
1. Une fois l’opération terminée, cliquez sur **Enregistrer et publier**.

   La règle est ajoutée à la liste dans l’espace de travail *Règles*.

1. Bien que les règles actives prennent immédiatement effet, vous devrez peut-être attendre jusqu’à 15 minutes pour que les résultats de la requête mise en cache dans le storefront soient actualisés.

>[!NOTE]
>
>Les règles de classement et les produits classés manuellement sont appliqués aux résultats de **recherche** lorsque l’ordre de tri par défaut « Trier par : les plus pertinents » est sélectionné. Si un acheteur modifie l’ordre de tri pour qu’il ressemble à un tri par nom, les règles de classement et les classements manuels ne sont plus en vigueur. Ce comportement de classement ne permet pas à une requête bloquée de contourner la suppression de la recherche. Pour les listes de **catégorie**, le comportement de tri par défaut est décrit dans le [classement manuel](#manual-ranking).

## Modifier, afficher et supprimer des règles {#edit-view-and-delete-rules}

Pour mettre à jour les propriétés des règles existantes, suivez ces instructions. Vous ne pouvez pas modifier la vue de catalogue (portée) d’une règle après sa création ; la portée est définie lorsque vous créez la règle. Voir [Vue catalogue Select](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/workspace#select-catalog-view).

### Modifier la règle

1. Dans l’espace de travail *Règles de marchandisage*, recherchez la règle de la grille à modifier et cliquez sur **Plus** (...) options.
1. Cliquez sur **Modifier** pour accéder à l’éditeur de règles.
1. Mettez à jour les conditions, les opérateurs et les événements en fonction du type de règle. Les règles de suppression de recherche utilisent des conditions de requête plutôt que des événements de classement.
1. Mettez à jour le nom, la date de début et de fin, ainsi que les champs de description selon les besoins. Tous les noms de règle doivent être uniques.
1. Tester la règle si un aperçu est disponible Pour les règles de suppression de recherche, passez plutôt en revue les conditions de requête et vérifiez les recherches storefront une fois que la règle mise à jour est active.
1. Publiez les modifications.
La règle est ajoutée à la liste dans l’espace de travail *Règles*. Bien que les règles actives entrent en vigueur immédiatement, l’actualisation des résultats des requêtes mises en cache dans le storefront peut prendre jusqu’à 15 minutes.

### Afficher les détails

Cette option permet d&#39;afficher rapidement tous les paramètres de règle, tout en restant sur la table *Règles*.

1. Dans l’espace de travail *Règles de marchandisage*, recherchez la règle de la grille à modifier et cliquez sur **Plus** (...) options.
1. Cliquez sur **Afficher les détails** pour afficher les paramètres de la règle.
1. Choisissez **Modifier** ou **Supprimer**, ou cliquez sur le X pour fermer le panneau.

### Supprimer la règle

1. Dans l’espace de travail *Règles*, recherchez la règle de la grille à modifier, puis cliquez sur **Plus** (...) options.
1. Cliquez sur **Supprimer**.

## Descriptions des champs {#field-descriptions}

### Conditions (le cas échéant)

| Condition | Description |
| --- | --- |
| La requête de recherche contient | Caractère ou chaîne de texte inclus dans la requête de l’acheteur. La requête de l’acheteur ne doit correspondre qu’à un seul caractère pour remplir cette condition. |
| La requête de recherche est | Caractère ou chaîne de texte correspondant exactement à la requête de l’acheteur. Les requêtes complexes avec plusieurs conditions ne peuvent pas être composées lorsque cette condition est utilisée. |
| La requête de recherche commence par | La requête de l’acheteur commence par ce caractère ou cette chaîne de texte. |
| La requête de recherche se termine par | La requête de l’acheteur se termine par ce caractère ou cette chaîne de texte. |

### Opérateurs logiques

| Opérateur | Description |
| --- | --- |
| SOIT | (Par défaut) L’opérateur logique `OR` compare deux conditions et répond aux exigences pour déclencher un événement si au moins une condition est vraie. |
| ET | L&#39;opérateur logique `AND` compare deux conditions et répond aux exigences pour déclencher un événement si les deux conditions sont vraies. |

### Faire correspondre les opérateurs

| Opérateur | Description |
| --- | --- |
| N’importe lequel | Remplace tous les opérateurs logiques de la règle par `OR` et renvoie l&#39;ensemble des produits correspondants. |
| Tous | Remplace tous les opérateurs logiques de la règle par `AND` et renvoie l&#39;ensemble des produits correspondants. |

### Événements de classement manuels

| Événement | Description |
| --- | --- |
| [!UICONTROL Boost] | Déplace un SKU ou une plage de SKU vers le haut dans la liste (recherche ou catégorie). Chaque est marqué d’un badge d’aperçu « boosté » dans les résultats du test. |
| [!UICONTROL Bury] | Déplace un SKU ou une plage de SKU plus bas dans la liste. Chaque est marqué d’un badge d’aperçu « enterré » dans les résultats du test. |
| [!UICONTROL Pin a product] | Associe un seul SKU à une position spécifique dans la liste. Le produit est marqué d’un badge d’aperçu « épinglé » dans les résultats du test. |
| [!UICONTROL Hide a product] | Exclut un SKU, ou une plage de SKU, des résultats (orienté recherche ; confirmer pour les règles de catégorie dans l’éditeur). |

### Conditions de classement des attributs

| Champ | Description |
| --- | --- |
| Action | L’action appliquée à chaque produit correspondant à la condition : **[!UICONTROL Boost]**, **[!UICONTROL Bury]** ou **[!UICONTROL Hide]**. |
| [!UICONTROL Attribute] | Attribut de produit textuel filtrable ciblé par la condition, tel que **Marque**, **Catégorie**, **Pays**, **Fabricant** ou **Modèle**. |
| [!UICONTROL Value] | Une ou plusieurs valeurs d’attribut dont un produit doit disposer pour correspondre à la condition. Saisissez une valeur et appuyez sur Entrée pour l’ajouter en tant que balise ; un produit correspond s’il possède l’une des valeurs répertoriées. |
| [!UICONTROL Boost strength] | Pour **[!UICONTROL Boost]** et **[!UICONTROL Bury]**, un curseur qui contrôle la force avec laquelle l’action déplace les produits correspondants. Affiché uniquement pour **[!UICONTROL Boost]** et **[!UICONTROL Bury]**, et non **[!UICONTROL Hide]**. |

### Contrôles de classement intelligents

| Champ | Description |
| --- | --- |
| [!UICONTROL Intelligent Ranking Boost] | Lorsqu&#39;une stratégie intelligente autre que **Aucune** est sélectionnée, ce paramètre contrôle l&#39;importance de l&#39;influence des signaux comportementaux sur le classement de cette règle. `50` par défaut ; plage autorisée `1`-`1000`. Appliqué au moment de la requête ; l’aperçu des règles correspond au comportement en direct de la règle configurée. |

### Détails

| Champ | Description |
| --- | --- |
| Nom | Nom de la règle. Les noms des règles doivent être uniques. |
| Type de règle | **Règle de recherche par défaut**, **Règle de catégorie par défaut** (catégories sans règle spécifique), **Règle de recherche** (conditions de recherche spécifiques), **Règle de suppression de la recherche** (blocs correspondant aux requêtes) ou **Règle de catégorie** (pages de catégorie sélectionnées), sélectionnée sous **Type et conditions de règle**. |
| Date de début | Date de début de la règle, le cas échéant. |
| Date de fin | Date de fin de la règle, le cas échéant. |
| Description | Brève description de la règle. |
