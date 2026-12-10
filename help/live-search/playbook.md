---
title: Résolution Des Problèmes [!DNL Live Search]
description: Résolvez les problèmes courants [!DNL Live Search], y compris le classement, les résultats en double, les codes d'erreur, les facettes et la synchronisation.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# Résolution Des Problèmes [!DNL Live Search]

Cette rubrique aborde les problèmes rencontrés le plus souvent par les commerçants avec [!DNL Live Search], pourquoi ils se produisent et comment les résoudre. Utilisez-le avec [Bonnes pratiques](best-practice.md) lorsque vous étudiez un problème de pertinence et avec [Ajouter des règles](rules-add.md) pour la configuration du marchandisage.

Chaque problème suit le même modèle : le symptôme, sa cause et comment le résoudre.

## Pertinence de la recherche et classement {#relevance}

Ces problèmes se produisent lorsque la recherche renvoie les bons produits dans le mauvais ordre ou renvoie des produits plus ou moins liés.

### Un produit principal se classe sous ses propres accessoires {#primary-below-accessories}

**Symptôme :** Un acheteur recherche un produit spécifique, souvent par SKU ou nom de modèle, mais les accessoires associés ou les variantes de moindre valeur le dépassent.

**Exemple :** Un commerçant vend une barre lumineuse à DEL de marque sous le numéro de modèle `LH2569`. La recherche `LH2569` renvoie un couvercle de barre lumineuse, puis un modèle de barre lumineuse différent, avant le `LH2569` lui-même.

**Cause :** Par défaut, [!DNL Live Search] classe le texte en fonction de sa pertinence par mot-clé, et non de l’intention de l’acheteur. Plusieurs facteurs se combinent généralement pour provoquer cela :

- **Normalisation de la longueur du champ :** Les noms de produits plus courts, typiques des accessoires, peuvent avoir une note aussi élevée ou supérieure aux noms descriptifs plus longs, même si le nom plus long est le mieux adapté.
- **Fréquence des mots-clés :** Si le terme de recherche apparaît plus souvent dans les noms et descriptions des accessoires que dans le produit principal, la notation par fréquence favorise l&#39;accessoire.
- **Données comportementales fines :** Si les signaux de classement intelligents, tels que *Les plus achetés* et *Les plus consultés*, ne se sont pas encore accumulés pour le SKU principal, rien ne compense la pertinence du texte.
- **Aucun attribut qui distingue les produits principaux des accessoires :** Sans un boost, une règle ou un attribut dédié, [!DNL Live Search] n&#39;a aucun signal pour préférer l&#39;un à l&#39;autre.

La pertinence du texte domine souvent le classement, car son score est illimité, tandis que l’influence comportementale est limitée. Voir [Augmentation intelligente du classement](rules-add.md#intelligent-ranking-boost).

**Résolution :**

1. Exécutez la requête dans le volet **[!UICONTROL Test your rule]** pour afficher le classement des meilleurs résultats. Voir [Ajouter des règles](rules-add.md).

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. Réduisez la duplication des mots-clés. Assurez-vous que les noms et descriptions des accessoires ne répètent pas inutilement le numéro de modèle du produit parent.
1. Créez une [règle de marchandisage de recherche](rules-add.md) ciblée pour épingler ou améliorer le SKU principal pour sa propre requête.
1. Vérifiez que le classement et les événements intelligents sont correctement configurés, de sorte que les signaux comportementaux puissent s’accumuler. Voir [Utilisation des métadonnées du produit](best-practice.md#leverage-product-metadata) et [[!DNL Live Search] événements](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Testez à nouveau dans le volet **[!UICONTROL Test your rule]** et surveillez **[!UICONTROL Avg. click position]** dans l’espace de travail [Performances](performance.md).

### Les correspondances de mots partiels et de termes associés renvoient des produits plus ou moins proches {#partial-word-stemming}

**Symptôme :** les recherches renvoient des produits qui ne correspondent qu&#39;à une partie d&#39;un mot ou à une forme différente du mot.

**Exemples :**

- **Termes composés :** La recherche de « glaces » renvoie des produits qui contiennent uniquement de la « glace » ou seulement de la « crème », même s&#39;il ne s&#39;agit pas de glaces.
- **Encadrement :** [!DNL Live Search] réduit les mots à leur forme racine, de sorte que « marcher » et « marcher » correspondent tous deux à « marcher ». Parfois, un mot provient d’un fragment court qui correspond également à un produit sans rapport.

**Cause :** [!DNL Live Search] divise les mots composés en plusieurs parties et enchaîne les mots à leur forme racine pour prendre en charge les correspondances partielles. Pour certains termes, cela fait apparaître des produits sans rapport.

**Résolution :**

1. Confirmez le comportement avec le terme de recherche exact et les produits concernés.
1. Lorsqu’un terme spécifique se déclenche de manière incorrecte de manière systématique, ajoutez un [synonyme](synonyms-add.md) qui mappe les formulaires fractionnés et combinés, ou ajustez une règle de recherche, pour réduire l’impact.
1. Si le problème affecte un terme de recherche à forte valeur ajoutée, ouvrez un ticket d’assistance avec la requête exacte et les résultats actuels et attendus. La prise en charge peut appliquer une exception de chaîne ciblée pour des termes spécifiques.

### Les variations de nom et de numéro de modèle renvoient des résultats inattendus {#model-variations}

**Symptôme :** les recherches renvoient des résultats non pertinents lorsque les acheteurs saisissent des noms ou des identifiants de modèle dans un format différent de celui des données du catalogue.

**Exemple :** Un acheteur recherche `1855pro2`, mais le produit est stocké sous la forme `18-55 Pro II`.

**Cause :** Les différences d&#39;espacement, de ponctuation et de chiffres romains peuvent empêcher la requête de correspondre à l&#39;identifiant tel qu&#39;il apparaît dans le catalogue. Par conséquent, la recherche peut renvoyer des produits non liés ou omettre le produit prévu.

**Résolution :**

- Ajoutez [les synonymes](synonyms-add.md) qui mappent les formats, par exemple `1855pro2` à `18-55 Pro II`.
- Lorsque de nombreux produits nécessitent des variations, créez un attribut de produit consultable qui contient des alias communs, tels que `1855pro2`, `18-55 Pro II` et `18 55 Pro 2` :

  1. Sous **[!UICONTROL Storefront Properties]** pour l’attribut, définissez **[!UICONTROL Use in Search]** sur **[!UICONTROL Yes]**.
  1. Sur les produits appropriés, ajoutez les termes de recherche que vous souhaitez faire correspondre.
  1. Attendez le prochain cycle de synchronisation et d’indexation.

  Le produit s’affiche désormais pour les conditions supplémentaires.

## Précision des résultats de recherche {#accuracy}

Ces problèmes se produisent lorsque les résultats incluent des produits en double, excluent des produits ou diffèrent entre les surfaces de storefront.

### Le même produit apparaît plusieurs fois {#duplicate-results}

**Symptôme :** Le même produit apparaît plusieurs fois dans les résultats.

**Cause :** Le plus souvent, le SKU d’un produit a été modifié alors que le produit était activé.

**Résolution :**

1. Redéfinissez le SKU à sa valeur d’origine.
1. Désactivez le produit et enregistrez-le.
1. Patientez jusqu’à ce que le produit n’apparaisse plus dans les résultats de recherche.
1. Mettez à jour le SKU avec la nouvelle valeur .
1. Réactivez le produit et enregistrez-le.

Pour éviter cela, désactivez toujours un produit avant de modifier son SKU, attendez la synchronisation, puis mettez-le à jour et activez-le.

### Les produits sont absents des pages de recherche, de catégorie ou de liste {#missing-products}

**Symptôme :** Moins de produits apparaissent que prévu. Par exemple, une taille de page de 12 renvoie uniquement 11 produits.

**Causes et résolutions :**

- **Incompatibilité de configuration de rupture de stock :** Si **[!UICONTROL Enable Product Listing Widgets]** est défini sur **[!UICONTROL No]** et **[!UICONTROL Display Out of Stock Products]** sur **[!UICONTROL No]**, l’API [!DNL Live Search] renvoie des produits en rupture de stock, mais le storefront les supprime lorsqu’il effectue le rendu de la page. Vérifiez que les modifications du statut du stock sont synchronisées, puis videz le cache de page de Commerce. Les résultats sont également mis en cache pendant 15 minutes maximum. **[!UICONTROL Display Out of Stock Products]** n’est pas disponible dans l’administrateur [!DNL Adobe Commerce as a Cloud Service]. Voir [Gérer les produits en rupture de stock](manage-out-of-stock-products.md).
- **Un SKU a été modifié sans désactiver le produit au préalable :** Voir [Le même produit apparaît plusieurs fois](#duplicate-results).

Pour résoudre le problème, exécutez une requête GraphQL directement sur l’index de catalogue et comparez les résultats avec ceux de la page storefront. Voir [GraphQL](graphql.md).

### La fenêtre contextuelle et la page de résultats affichent des résultats différents {#popover-mismatch}

**Symptôme :** La fenêtre contextuelle et la page des résultats de la recherche renvoient des résultats différents pour la même requête.

**Cause :** La fenêtre contextuelle et la page de résultats utilisent des configurations ou des caches différents. Dans les déploiements hybrides ou personnalisés, ils peuvent également utiliser différentes technologies de recherche. Voir [Widgets Storefront](storefront-widgets.md).

**Résolution :** Vérifiez que les deux appels [!DNL Live Search] s’effectuent de la même manière et qu’aucune implémentation de recherche héritée ou de secours n’est encore partiellement active.

## Erreurs lors de l’interrogation {#errors}

Ces erreurs sont renvoyées lorsque vous interrogez [!DNL Live Search], à partir du storefront ou directement via l’API.

### Code d&#39;erreur 1001 : index introuvable {#error-1001}

**Cause :** L&#39;index de produit pour la requête n&#39;a pas encore été créé ou le droit ou la synchronisation n&#39;est pas terminé.

**Résolution :**

1. Vérifiez que les droits de votre compte sont actifs.
1. Vérifiez que les données du catalogue et les métadonnées d’attributs ont bien été synchronisées.
1. Si le problème persiste après l’heure de synchronisation prévue, contactez l’assistance avec l’identifiant d’environnement et la requête exacte. Pour connaître les heures de synchronisation, consultez [Indexation](indexing.md).

### Code d’erreur 1002 : erreur d’exécution de la recherche {#error-1002}

**Cause :** Les métadonnées d&#39;attribut ne correspondent pas à la configuration de facette pour cet attribut. Par exemple, le type de données ou le type de filtre est différent.

**Résolution :**

1. Dans l’administration, accédez à **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**.
1. Comparez la configuration de facettes avec les métadonnées d’attribut pour les attributs impliqués.
1. Si vous constatez une incohérence, telle qu’une valeur numérique, une sélection multiple, une entrée front-end ou un type de données, supprimez l’attribut des facettes, ajoutez-le à nouveau et publiez.
1. Patientez au moins 15 minutes avant de relancer la requête.
1. Si le problème affecte des affichages de magasin spécifiques, répétez ces étapes pour chaque affichage de magasin.

### Erreurs « ID client non valide » ou clé API {#api-key-errors}

**Cause :** La clé API (`x-api-key`) ne correspond pas à l&#39;environnement que vous appelez.

**Résolution :**

- Pour le point d’entrée de production (`catalog-service.adobe.io/graphql`), utilisez votre **[!UICONTROL Production Public Key]** à partir du connecteur de services Commerce.
- Pour le point d’entrée de sandbox (`catalog-service-sandbox.adobe.io/graphql`), utilisez **[!UICONTROL Sandbox Public Key]**.

Vérifiez que la clé correspond à l’environnement, puis testez à nouveau.

## Facettes et filtrage {#facets}

Ces problèmes affectent les facettes qui apparaissent et le nombre d’options qu’elles renvoient.

### Un attribut n’apparaît pas dans la liste des facettes {#attribute-missing-from-facets}

**Cause :** L’attribut ne peut pas être filtré ou ses métadonnées ne sont pas synchronisées.

**Résolution :**

- Vérifiez que l’attribut possède les propriétés storefront suivantes. Pour obtenir des instructions,
voir [Ajouter une facette](facets-add.md).
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- Vérifiez que les métadonnées d&#39;attribut ont bien été synchronisées avec [!DNL Catalog Service].

### Une requête de facette ne renvoie aucune facette {#no-facets}

**Cause :** facettes ne sont pas configurées pour l’affichage du magasin ou les métadonnées d’attribut ne sont pas synchronisées.

**Résolution :**

- Vérifiez que les facettes sont configurées pour la vue de magasin.
- Vérifiez que les métadonnées d’attribut sont synchronisées avec le service d’indexation.

### Les options de facettes sont limitées à 100 {#facet-cap}

**Cause :** Par défaut, une facette renvoie jusqu’à 100 options.

**Résolution :** Pour augmenter la limite, ouvrez un ticket d’assistance qui décrit la taille de votre catalogue et le cas d’utilisation. Adobe évalue l’impact sur les performances avant de l’augmenter pour votre environnement. Voir [Limites](boundaries-limits.md#facets).

## Types de produits {#product-types}

Certains types de produits nécessitent une version minimale du module d’exportation des données.

### Les produits groupés n’apparaissent pas correctement {#bundle-grouped}

**Cause :** Les produits groupés et groupés sont pris en charge, mais nécessitent la version 101.3.1 de `commerce-data-export` ou une version ultérieure.

**Résolution :** confirmez votre version de module et mettez-la à jour si nécessaire, avant d’effectuer d’autres opérations de dépannage.

## Modifications de configuration et synchronisation du minutage {#sync-timing}

Les modifications apportées à l’administrateur ou au catalogue prennent du temps pour atteindre les résultats de la recherche. Utilisez cette section lorsqu’une modification n’apparaît pas comme prévu.

### Une modification ne se reflète pas encore dans les résultats de recherche {#change-not-reflected}

**Cause :**

- Les résultats de la recherche sont mis en cache pendant 15 minutes maximum.
- Les modifications apportées aux métadonnées des attributs de produit, telles que les paramètres pouvant faire l’objet de recherches, de tri ou de filtrage, ainsi que les modifications apportées aux synonymes nécessitent une réindexation.

Pour connaître la durée de chaque type de modification, consultez [Indexation](indexing.md).

**Résolution :** Pour contourner le cache pendant le test, effectuez l&#39;une des opérations suivantes :

- Dans l’administration [!DNL Live Search], utilisez le volet **[!UICONTROL Test your rule]** lorsque vous ajoutez une règle.
- Transmettez l’en-tête HTTP `Magento-Is-Preview: true`.

## Limites de marchandisage et de synonymes {#limits}

[!DNL Live Search] limite le nombre de règles, synonymes et attributs que vous pouvez configurer.

### Vous avez atteint une limite de marchandisage, de synonyme ou d’attribut {#limit-reached}

**Cause :** [!DNL Live Search] applique des limites par défaut pour protéger les performances à grande échelle, par exemple 50 règles de marchandisage de recherche et 200 synonymes par affichage de magasin. D’autres limites s’appliquent aux événements de classement manuel par règle, aux attributs triables, filtrables et consultables, ainsi qu’aux valeurs de facette.

**Résolution :** Si la taille de votre catalogue ou votre cas d’utilisation nécessite une limite supérieure, ouvrez un ticket d’assistance qui décrit votre catalogue et votre configuration. Adobe évalue les augmentations au cas par cas. Voir [Limites](boundaries-limits.md).

## Questions fréquentes {#faq}

+++Puis-je combiner une stratégie de classement intelligente, telle que Les plus achetés, avec une option de tri manuel ?

Non. Les stratégies de classement intelligentes ne peuvent pas être combinées avec les options de tri standard.

+++

+++Puis-je créer un ordre de tri manuel sur un attribut, par exemple pour afficher les principales marques en premier au lieu de les afficher par ordre alphabétique ?

Non. L’ordre de tri manuel sur un attribut n’est actuellement pas pris en charge.

+++

+++Puis-je désactiver [!DNL Live Search] sur les pages de catégorie et l&#39;utiliser uniquement pour la page de recherche ?

Non. [!DNL Live Search] applique le marchandisage de catégorie par défaut partout où il est activé. Voir [Marchandisage de catégorie](category-merch.md).

+++

+++[!DNL Live Search] prend-il en charge l’inventaire multi-source ?

Oui. [!DNL Live Search] version 4.0.0 et ultérieure prend en charge Inventory management (anciennement appelé Multi-Source Inventory, ou MSI) lorsque `commerce-data-export` est la version 102.2.0 ou ultérieure. Voir les [notes de mise à jour](release-notes.md).

+++

+++Le widget PLP et la fenêtre contextuelle utilisent-ils la même source de données ?

Non. La fenêtre contextuelle utilise directement le service de recherche. Le widget PLP utilise le service Catalog Storefront Service, qui fournit davantage de données, telles que des noms de catégorie et des informations de variante, au prix d’une latence légèrement plus élevée. Voir [Widgets Storefront](storefront-widgets.md).

+++

+++Combien de temps le classement intelligent prend-il pour refléter le nouveau comportement de l’acheteur ?

Les signaux de classement intelligents, tels que *Les plus achetés* et *Les plus consultés*, dépendent de l’activité de l’acheteur collectée par le biais d’événements et traitée plusieurs fois par jour. Comptez plusieurs jours ou semaines de trafic représentatif avant d’évaluer l’impact.

+++

## Plus d’aide {#more-help}

Pour plus d’informations sur le dépannage, consultez les articles suivants de la base de connaissances :

- [[!DNL Live Search] catalogue non synchronisé](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [Le classement du tableau de bord et des résultats de recherche [!DNL Live Search] est incorrect](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] facettes ne sont pas triées par ordre alphabétique](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

Si vous avez besoin d&#39;aide supplémentaire, contactez [l&#39;assistance Adobe Commerce](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
