---
title: Limites et limites
description: Découvrez les limites et les limites de [!DNL Live Search] pour vous assurer qu’il répond aux besoins de votre entreprise.
role: Admin, Developer
exl-id: 28b8d98f-0784-4c4d-b382-81c01838e0de
TQID: https://experienceleague.adobe.com/QIKvaTUGLWd6yw6cEAyDkP9tCgEcJHLdiwpZDtx1-p4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '1471'
ht-degree: 0%
---
# Limites et limites

En ce qui concerne la recherche de site, Adobe Commerce vous propose des options. Pour vous assurer que [!DNL Live Search] et [!DNL Catalog Service] répondent aux besoins de votre entreprise, passez en revue les limites suivantes. Si vous avez besoin de fonctionnalités de recherche avancées telles que la recherche de contenu, l’algorithme Bring-your-own-algorithm (BYOA) ou le marchandisage basé sur les attributs, pensez à une solution de recherche tierce.

## Général

- L&#39;adaptateur de recherche est [obsolète](release-notes.md#live-search-400) depuis le [!DNL Live Search] 4.0.0. Le widget de page de liste de produits (PLP) est la solution prise en charge pour toutes les implémentations [!DNL Live Search] à l’avenir. La carte de recherche ne reçoit que les mises à jour liées à la sécurité. Consultez le [guide de migration](migrate-to-plp.md) pour plus d’informations sur la migration vers le widget PLP.
- Le module [Recherche avancée](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search) est désactivé lorsque [!DNL Live Search] est installé et que le lien Recherche avancée du pied de page du storefront est supprimé.
- [La tarification de niveau](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/products/pricing/product-price-tier) n&#39;est pas prise en charge dans le champ [!DNL Live Search] et le widget de page de liste de produits.
- Les prix des produits incluent la taxe sur la valeur ajoutée (TVA), mais [!DNL Live Search] ne peut pas afficher la TVA comme une valeur distincte.
- La recherche de contenu (pages et blocs CMS) n’est pas prise en charge.
- Le nombre maximal de résultats pouvant être paginés est de 10 000. Pour vous assurer que les acheteurs n’ont pas à utiliser une pagination profonde lorsqu’une catégorie ou un résultat de recherche inclut un grand nombre de produits, fournissez des moyens significatifs de filtrer les produits.
- La limite stricte est de 1 Mo par attribut, y compris la description et les attributs personnalisés.
- L’adaptateur de recherche ne prend pas en charge les attributs de produit créés avec un modèle source personnalisé et utilisés comme facettes. Pour prendre en charge cette fonctionnalité, vous devez utiliser le widget [Page de liste de produits](plp-styling.md).
- Les types de produits personnalisés ne sont pas pris en charge.
- Les attributs personnalisés créés par programmation avec `"is_user_defined": false` ne sont pas pris en charge.
- Vous pouvez filtrer les résultats à l’aide des conditions « commence par » ou « contient » avec certaines limitations, comme décrit dans la [documentation pour les développeurs](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#limitations).
- Vous ne pouvez effectuer le suivi des mesures de performances que l’année dernière.
- Si une requête de recherche contient plusieurs mots, l’espace vide entre les mots les traite comme des termes de recherche distincts. Utilisez [synonymes](./synonyms.md) si vous souhaitez tenir compte des requêtes de recherche à plusieurs mots.
- [!DNL Live Search] ne prend pas en charge les [redirections de termes de recherche](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-terms) en mode natif. Implémentez des redirections à l’aide de Fastly ou d’une autre configuration personnalisée.

## Indexation

- [!DNL Live Search] [index](indexing.md) jusqu’à un total de 450 attributs de produit par vue de magasin. Ces attributs sont répartis comme suit :
  - 50 attributs triables
  - 200 attributs filtrables
  - 200 attributs interrogeables
- [!DNL Live Search] indexe uniquement les produits de la base de données Adobe Commerce.
- Les pages CMS ne sont pas indexées.
- Les attributs SKU, name et category peuvent être recherchés par défaut et ne peuvent pas être exclus de la recherche. Veillez à annuler l’affectation des produits des catégories s’ils ne sont pas censés s’y trouver.

## Facettes

- Par défaut, vous pouvez configurer jusqu’à 100 attributs filtrables en tant que facettes. Les commerçants éligibles peuvent demander une augmentation jusqu&#39;à un maximum de 500 facettes par le biais de [l&#39;assistance Adobe](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"} ; l&#39;approbation est soumise à une évaluation de l&#39;éligibilité et des performances.
- Dans une facette, 100 intervalles au maximum peuvent être renvoyés. Si vous devez renvoyer plus de 100 compartiments, [créez un ticket d’assistance](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) afin qu’Adobe puisse analyser l’impact sur les performances et déterminer s’il est possible d’augmenter cette limite pour votre environnement.
- Les facettes dynamiques peuvent entraîner des problèmes de performances dans les index volumineux et les index de haute ordinalité. Si vous avez créé des facettes dynamiques et que vous constatez une dégradation des performances ou que la page ne se charge pas avec des erreurs de délai d’expiration, essayez de remplacer vos facettes par épinglées afin de déterminer si cela résout votre problème de performances.
- L&#39;état des stocks (`quantity_and_stock_status`) n&#39;est pas pris en charge en tant que facette. Sur [!DNL Adobe Commerce] dans l’infrastructure cloud et sur site, vous pouvez définir [!UICONTROL Display Out of Stock Products] = [!UICONTROL No] dans l’administrateur pour filtrer les produits en rupture de stock. Cette fonctionnalité est prise en charge de manière native dans le module [Widget PLP](plp-styling.md). Le paramètre n’est pas disponible dans l’administration [!DNL Adobe Commerce as a Cloud Service]. Utilisez donc un filtre API `inStock` à la place. Pour plus d&#39;informations, consultez [Gestion des produits en rupture de stock](manage-out-of-stock-products.md).
- Les attributs de type date ne sont pas pris en charge sous la forme d’une facette.
- Les modifications apportées aux métadonnées d’attribut après l’ajout de cet attribut en tant que facette ne sont pas répercutées dans la facette .
- Vous pouvez avoir jusqu’à 50 attributs triables et 200 attributs consultables.

## Requête

- [!DNL Live Search] utilise un point d’entrée [GraphQL unique](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) pour les requêtes afin de prendre en charge des fonctionnalités telles que la facettisation dynamique et la recherche en cours de saisie. Bien que similaire à l’[API GraphQL](https://developer.adobe.com/commerce/webapi/graphql/), il existe quelques différences et certains champs ne sont pas entièrement compatibles.
- Le nombre maximal de résultats pouvant être renvoyés dans une requête de recherche est de 10 000.
- Le nombre maximal de résultats par page est de 100.
- Il n’est pas possible de filtrer les résultats à l’aide d’un attribut de type date.

>[!NOTE]
>
>Le tri par position nécessite un filtre `categoryPath` ou `categoryIds` valide pour être actif. [En savoir plus](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#error-handling-for-categorypath-and-categoryids).

## Recherche de marchandisage

- Le nombre maximal de [règles](rules.md) de marchandisage de recherche par vue de magasin est de 50.
- Le nombre maximal de conditions par règle est de 10.
- Le nombre maximal d’événements par règle est de 25.
- Les règles et les produits classés manuellement sont appliqués aux résultats de la recherche lorsque l’ordre de tri par défaut « Trier par : les plus pertinents » est sélectionné. Si un acheteur modifie l’ordre de tri, les règles et les classements manuels ne sont plus en vigueur.
- Pour éviter des résultats imprévisibles dans les réponses paginées, le nombre de produits épinglés ne doit pas dépasser la taille de page demandée.

## Synonymes

- [!DNL Live Search] peut gérer jusqu&#39;à 200 [synonymes](synonyms.md) par affichage de magasin.

## Marchandisage de catégorie

- Vous pouvez créer une règle par catégorie pour chaque vue de magasin.
- Le nombre maximal de conditions par règle est de 10.
- Le nombre maximal d’événements par règle est de 25.
- Les règles sont appliquées lorsqu’une catégorie spécifique est ouverte sur le storefront et qu’il existe une règle pour cette catégorie. Pour les règles de marchandisage de catégorie, l’ordre de tri par défaut est « Trier par : position ». Si un acheteur modifie l’ordre de tri, tous les produits masqués, épinglés et enfouis ne sont plus triés.

## Autorisations B2B et de catégorie

- Les produits ne s’affichent pas s’ils ne sont pas ajoutés à un catalogue partagé par défaut.
- Pour restreindre les groupes de clients à l’aide d’autorisations de [catégorie](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/categories/category-permissions) :
  - Les produits doivent être affectés à la catégorie racine. (**Remarque :** Vous pouvez supprimer cette limitation en mettant à jour l&#39;extension d&#39;exportation de données SaaS vers la version 103.4.0+. Voir [Gérer l’extension d’exportation des données](../data-export/manage-extension.md).
  - Le groupe de clients « Non connecté » doit se voir attribuer des autorisations de navigation « Autoriser ».
  - Pour limiter les produits au groupe de clients « Non connectés », accédez à chaque catégorie et définissez des autorisations pour chaque [groupe de clients](https://experienceleague.adobe.com/en/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage).
- La prise en charge prête à l’emploi du B2B avec le widget PLP sur PWA Studio n’est pas prise en charge à ce stade. Cependant, vous pouvez [utiliser l’API](install.md#pwa-support) pour implémenter cette fonctionnalité.
- Les facettes de catégorie dans [!DNL Live Search] peuvent afficher des catégories qui ne sont pas affichables pour un [groupe de clients](https://experienceleague.adobe.com/en/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage) spécifique.
- [!DNL Live Search] peut prendre en charge jusqu&#39;à 1 000 groupes de clients.

## [!DNL Storefront popover]

- [[!DNL popover]](storefront-popover.md) est disponible uniquement pour les magasins qui utilisent le thème *Luma* ou un thème personnalisé basé sur *Luma*. Les chemins de navigation de la page des résultats de recherche n’ont pas de style *Luma*.
- Le [!DNL popover] ne prend pas en charge le thème *vierge*.
- [!DNL popover] n&#39;est pas pris en charge sur le formulaire de commande rapide.
- Les listes de souhaits et les comparaisons de produits ne sont pas prises en charge.
- Le symbole monétaire du sol péruvien (PEN) n&#39;est pas pris en charge.

## Dépannage

Pour obtenir de l’aide sur la résolution des problèmes courants dans [!DNL Live Search], consultez les articles de la base de connaissances suivants :

- [[!DNL Live Search] catalogue non synchronisé](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) - Fournit des solutions pour les cas où les données de catalogue de produits ne se synchronisent pas correctement entre votre boutique Adobe Commerce et le service Live Search. Cet article explique comment vérifier le statut de la synchronisation, identifier les erreurs de synchronisation et résoudre les problèmes de synchronisation des données.
- [[!DNL Live Search] Le tableau de bord et le classement des résultats de recherche sont incorrects](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect) - Résout les problèmes où les résultats de recherche ou les mesures de performances affichés dans le tableau de bord de la recherche en direct ne s’affichent pas comme prévu. Cet article explique comment résoudre les incohérences de classement et les incohérences des données du tableau de bord.
- [[!DNL Live Search] les facettes ne sont pas triées par ordre alphabétique](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted) - Résout le problème où les valeurs des facettes apparaissent dans un ordre inattendu plutôt que par ordre alphabétique. Cet article décrit les étapes à suivre pour configurer et corriger le comportement de tri à facettes sur votre storefront.

Si vous avez besoin d&#39;aide supplémentaire, contactez [l&#39;assistance](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
