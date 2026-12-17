---
title: Notes De Mise À Jour De [!DNL SaaS Data Export Extension]
description: Dernières informations de mise à jour pour [!DNL Data Export Extension] pour Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: f87a3d1cd1e8c0923fcf2dc5a763a5c1da4f1251
workflow-type: tm+mt
source-wordcount: '3867'
ht-degree: 0%
---
# Notes De Mise À Jour De [!DNL SaaS Data Export Extension]

Ces notes de mise à jour décrivent les dernières versions de l’extension [!DNL SaaS data export]. La prise en charge est assurée pour la version majeure publiée actuelle. Les notes de mise à jour des anciennes versions sont fournies à titre de référence.

Les mises à jour incluent :

![Nouvelles](../assets/new.svg) Nouvelles fonctionnalités
![Correctifs](../assets/fix.svg) et améliorations
![Bogue](../assets/bug.svg) Problèmes connus

>[!NOTE]
>
>L’extension [!DNL SaaS data export] est une collection de modules installés automatiquement avec [!DNL Live Search], [!DNL Product Recommendations] et [!DNL Catalog Service]. Vous pouvez vérifier la version installée sur votre système à l’aide de [!DNL Composer]. Dans certains cas, vous souhaiterez peut-être mettre à niveau l’extension d’exportation de données sur votre système pour relever les correctifs ou les nouvelles fonctionnalités sans mettre à jour la version du service Commerce.

## Versions de 2026 {#release-notes-2026}

### Version 103.6.4

_16 Décembre 2026_

![Correction](../assets/fix.svg) d&#39;une condition qui entraînait l&#39;échec de la compilation de l&#39;injection de dépendance. <!--MDEE-1501-->

### Version 103.6.3

_9 Décembre 2026_

![Correctif](../assets/fix.svg) Ajout de la possibilité de définir et de gérer des attributs de catégorie personnalisés à partir de l’administrateur. <!--MDEE-1463-->
![Corriger](../assets/fix.svg) la gestion des prix de niveau corrigée lorsque différents types de remise sont appliqués. <!--MDEE-1494-->
![Correction](../assets/fix.svg) des mises à jour de disponibilité des produits fixes lors du changement de stock. <!--MDEE-729-->

### Version 103.6.2

_4 Décembre 2026_

![Correctif](../assets/fix.svg) **Amélioration de la validation de l’URL pour les requêtes API.** Ce correctif réduit le risque d’exposition des informations d’identification à des destinations inattendues. <!--MDEE-1495-->

### Version 103.6.1

_16 Novembre 2026_

![Correctif](../assets/fix.svg) Supprimé les modules `InventoryDataExporter` et `SaaSInventory`. Par conséquent, certaines données liées aux stocks ne sont plus exportées. <!--MDEE-1482-->
![Correctif](../assets/fix.svg) Pour supprimer les métapaquets obsolètes. <!--MDEE-1197-->

### Version 103.6.0

_21 Octobre 2026_

![Nouveaux](../assets/new.svg) **Attributs de résumé de l&#39;examen du produit**-Ajoutés aux attributs de produit gérés par le système pour le nombre d&#39;examens approuvés (`ac_review_count`) et l&#39;évaluation moyenne (`ac_rating_summary`). Lorsque la synchronisation du résumé de révision est activée, ces valeurs sont exportées vers Catalog Service afin que les storefronts puissent afficher le nombre de révisions et les évaluations des étoiles. <!--MDEE-1414-->

### Version 103.5.2

_19 Octobre 2026_

![Correction](../assets/fix.svg) **Identification cohérente des catégories**—Restauration de l&#39;identification des flux de catégories à l&#39;aide de l&#39;ID de catégorie et du code d&#39;affichage de magasin dans l&#39;[API GraphQL du service de catalogue pour les services Storefront](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"} pris en charge sur Adobe Commerce as a Cloud Service, Adobe Commerce on Cloud et On-Premise. Cette mise à jour empêche les déplacements de catégorie de marquer les catégories comme supprimées de manière incorrecte. <!--MDEE-1473-->

![Correction](../assets/fix.svg) **Traitement fiable des options d&#39;attribut sur PHP 8.5**—Gestion fixe des valeurs d&#39;option d&#39;attribut pour éviter les erreurs d&#39;exportation de flux de produit lorsque les libellés d&#39;option font référence à un magasin manquant. <!--MDEE-1472-->

![Correction](../assets/fix.svg) **La synchronisation fiable des produits configurables sur PHP 8.5**—Correction d&#39;un problème en raison duquel les valeurs d&#39;attribut enfant nulles empêchaient la synchronisation correcte des produits configurables. <!--MDEE-1474-->

### Version 103.5.1

_14 Octobre 2026_

![Correctif](../assets/fix.svg) **Le type d’attribut numérique est désormais disponible lors de la création d’attributs de produit dans l’interface utilisateur d’administration**. Cet attribut permet le tri numérique et le filtrage des plages dans la recherche en direct. <!--MDEE-1416 -->

### Version 103.5.0

_13 Octobre 2026_

![Correction](../assets/fix.svg) **De la visibilité précise des attributs dans les métadonnées exportées**-Correction d’un problème où le champ de visibilité des attributs exportait le paramètre de visibilité de l’administrateur au lieu du paramètre de visibilité du storefront. Les services Commerce connectés bénéficient désormais de la visibilité correcte pour chaque attribut. <!--MDEE-932-->

![Nouveaux](../assets/new.svg) **Filtres de plage pour les attributs de produit numériques**-Mise à jour des attributs de produit pour la prise en charge du type d’entrée **Nombre**. Ce type d’entrée s’applique aux attributs qui stockent des valeurs décimales, y compris des nombres négatifs, sans afficher de symbole de devise. Ils sont exportés avec des métadonnées qui permettent à [!DNL Live Search] de générer des facettes de plage, de sorte que les acheteurs puissent filtrer selon des mesures telles que la température de fonctionnement. <!--MDEE-1416-->

![Correction](../assets/fix.svg) **Les valeurs d’attribut de prix personnalisé cohérentes**-Les valeurs d’attribut de prix personnalisé sont désormais exportées avec deux décimales, dans la devise par défaut du magasin. Par conséquent, le formatage du prix sur le storefront correspond au format des données de prix.<!--MDEE-1459-->

### Version 103.4.35

_17 Septembre 2026_

![Corriger](../assets/fix.svg) les mises à jour pour prendre en charge l&#39;intégration de Adobe Commerce Optimizer avec Adobe Commerce.<!--MDEE-1464-->

### Version 103.4.34

_2 Septembre 2026_

![Corriger](../assets/fix.svg) les mises à jour pour prendre en charge l&#39;intégration de Adobe Commerce Optimizer avec Adobe Commerce.<!--MDEE-1417-->

### Version 103.4.33

_1Er Septembre 2026_

![Correction](../assets/fix.svg) **Des resynchronisations plus rapides pour les catalogues à vues multiples**-Les flux de produits et de catégories filtrent désormais par vue de magasin avant d’extraire les données, au lieu d’extraire chaque vue de magasin et d’ignorer les résultats non pertinents par la suite. Cette mise à jour améliore considérablement les performances de resynchronisation des catalogues avec de nombreuses vues de magasin, en particulier lors de l’utilisation de Adobe Commerce Optimizer. <!--MDEE-1441-->

### Version 103.4.32

_25 Août 2026_

![Nouvelles](../assets/new.svg) **Les options personnalisables incluses dans le flux de produits**-Les options personnalisables du produit, telles que les échantillons de couleurs, les sélections de taille ou les champs de personnalisation, sont désormais exportées en tant qu’attribut de produit `customizable_options`. L’attribut inclut le titre de chaque option, si elle est requise, et ses valeurs disponibles, de sorte que les services Commerce connectés puissent afficher des données d’option personnalisables précises sur le storefront. <!--MDEE-1029-->

![Correction](../assets/fix.svg) **La synchronisation des autorisations de catégorie fiable**-Correction d’un problème où le flux des autorisations de catégorie ne se resynchronisait pas complètement pour les configurations sans identifiant de site web, ce qui entraînait des erreurs de synchronisation. <!--MDEE-1411-->

### Version 103.4.31

_7 Août 2026_

![Correctif](../assets/fix.svg) **Réduire les traitements inutiles**-L’extension d’exportation de données SaaS ignore désormais l’indexation afin de réduire les traitements inutiles si le connecteur de services Commerce n’est pas configuré. <!--MDEE-1413-->
![Correctif](../assets/fix.svg) N’utilisez pas row_id. <!--MDEE-830-->

### Version 103.4.30

_10 Juillet 2026_

![Correction](../assets/fix.svg) de la fonctionnalité de filtrage par ID de la grille de statut du flux sur la page Statut de synchronisation des flux de données dans l’administration Commerce, de sorte que les enregistrements de flux correspondants s’affichent correctement lorsque vous filtrez par ID de flux. <!--MDEE-1396-->
![Nouveau](../assets/new.svg) Ajout d’une option `--force` à la commande `bin/magento saas:resync` pour resynchroniser tous les flux de données sélectionnés même s’ils s’affichent déjà comme synchronisés, ce qui facilite la resynchronisation complète et les scénarios de récupération. <!--MDEE-1334-->

### Version 103.4.29

_6 Juillet 2026_

![Correction](../assets/fix.svg) d’un problème en raison duquel l’ordre des liens de produits associés, de vente incitative et de vente croisée dans le flux de produits pouvait varier d’une exécution à l’autre, ce qui entraînait la renvoi de produits inchangés à chaque exécution `bin/magento saas:resync --feed products`. Ces liens sont désormais exportés dans un ordre cohérent, de sorte que les produits ne sont resynchronisés que lorsqu’ils sont réellement modifiés. <!--MDEE-1391-->
![Correction](../assets/fix.svg) d’un problème en raison duquel les prix des flux envoyaient des prix de base complets au lieu des prix des règles de catalogue pour les sites web situés dans des fuseaux horaires situés derrière UTC (par exemple, États-Unis et Canada) au petit matin en UTC. La tarification des règles de catalogue est désormais correctement diffusée, quel que soit le fuseau horaire d’un site web. <!--MDEE-1401-->

### Version 103.4.28

_11 Juin 2026_

![Correction](../assets/fix.svg) **Des URL de catégorie précises après les mises à jour planifiées**-Correction d’un problème où les modifications d’URL de catégorie planifiées pouvaient laisser des slugs en double ou obsolètes dans les services Commerce connectés. Les liens de navigation de catégorie et de catégorie de produit affichent désormais l’URL mise à jour une fois la modification appliquée.

### Version 103.4.27

_4 Juin 2026_

![Correction](../assets/fix.svg) **Les produits groupés restent visibles après les mises à jour simultanées des catalogues**-Correction d’un problème en raison duquel les produits groupés n’apparaissaient pas sur le storefront lorsque les produits configurables et les produits groupés étaient mis à jour en même temps. Après la mise à niveau de `magento/module-data-exporter` vers la version 103.4.27, le flux de produits est automatiquement planifié pour resynchronisation afin de corriger les incohérences de données de lot existantes dans [!DNL Catalog Service], [!DNL Live Search] et d’autres services Commerce connectés.
<!--MDEE-1379-->

### Version 103.4.26

_2 Juin 2026_

![Correction](../assets/fix.svg) **Mises à jour du flux de produits après des modifications de devise**-Lorsque vous modifiez les paramètres de devise du magasin, les produits concernés sont de nouveau mis en file d’attente pour l’exportation. Par conséquent, Live Search, le service de catalogue, les recommandations de produits et d’autres services Commerce connectés affichent les prix mis à jour. <!--MDEE-1376-->

![Correction](../assets/fix.svg) **Les catégories enfants reflètent le statut parent désactivé**-Lorsque vous désactivez une catégorie de niveau supérieur, les catégories enfants sont désormais exportées comme inactives, de sorte que les services Commerce connectés ne traitent pas les produits de ces catégories comme détectables. <!--MDEE-1369-->

### Version 103.4.25

_19 Mai 2026_

![Correction](../assets/fix.svg) **Le nettoyage optimisé des enregistrements de flux obsolètes** laissés par les entités supprimées est désormais supprimé plus efficacement, ce qui réduit l’utilisation de l’espace de stockage dans la base de données.<!--MDEE-1355-->

### Version 103.4.24

_5 Mai 2026_

![Correction](../assets/fix.svg) **La résolution plus facile des problèmes grâce aux journaux d’exportation**-De nombreuses erreurs et avertissements liés à l’exportation incluent désormais des codes de journal cohérents. Ces codes vous permettent de suivre plus rapidement les problèmes liés à l’assistance ou à la documentation. Pour plus de détails, consultez la [Référence des codes journaux](troubleshooting/log-codes-reference.md).
<!--MDEE-1276-->

![Corriger](../assets/fix.svg) **La resynchronisation automatique lorsque les libellés d’option d’attribut changent**-La modification des libellés d’option d’attribut de produit pour une vue de magasin (y compris les attributs à sélection multiple) met désormais en file d’attente les produits affectés pour l’exportation à nouveau, de sorte que Live Search, les recommandations de produits, le service de catalogue et d’autres services Commerce connectés affichent les libellés de facettes et de filtres mis à jour dans les vues d’acheteur. Auparavant, les modifications apportées uniquement aux libellés pouvaient laisser les catalogues SaaS affichant un libellé obsolète jusqu’à ce qu’une modification plus large du produit déclenche une synchronisation.
<!--MDEE-1337-->

![Corriger](../assets/fix.svg) **Le statut fiable et la visibilité lorsque les données de l&#39;étendue par défaut sont manquantes**-L&#39;exportation de produits gère les écarts sur l&#39;étendue d&#39;administration par défaut afin que les services connectés soient correctement activés, désactivés et que le comportement de visibilité soit correct. Les valeurs spécifiques à la boutique que vous définissez sont toujours prioritaires.

<!--MDEE-1341-->

![Correction](../assets/fix.svg) **Les autorisations de catalogue sont respectées dans plusieurs groupes de boutique**-Sur les configurations de boutique complexes, les produits autorisés restent détectables dans Live Search et les expériences associées pour les groupes de clients appropriés au lieu d’être masqués lorsque les règles d’autorisation entrent en conflit.

<!--MDEE-1334-->

![Correction](../assets/fix.svg) **Un avertissement plus clair avant la réinitialisation complète du flux**-Utilisation de `saas:resync` avec l’option `--cleanup-feed` explique désormais que l’état d’exportation local est réinitialisé et que les SaaS peuvent ne pas être synchronisés avec votre catalogue. Utilisez cette option uniquement pour les reconstructions complètes de l’environnement, et non pour le dépannage de routine.


### Version 103.4.23

_20 Avril 2026_

![Correction](../assets/fix.svg) **Des erreurs SQL ont été résolues lors de la suppression d’attributs EAV statiques**-Le plug-in ProductAttributeDelete ne génère plus d’erreurs SQL lors de la suppression d’attributs EAV statiques, ce qui garantit une gestion plus fluide des attributs et une meilleure fiabilité du système. <!--MDEE-1336-->
![Corriger](../assets/fix.svg) **L’exportation de chemins de catégorie fixe après les déplacements de catégorie**- Garantit que le flux de catégories met correctement à jour le `url_path` lorsqu’une catégorie est déplacée vers un autre parent, empêchant les chemins de catégorie manquants ou obsolètes dans les services Commerce connectés.<!--MDEE-1331-->
![Correction](../assets/fix.svg) **Amélioration des mises à jour planifiées des catégories de produits associés** Les mises à jour planifiées des URL des catégories n’affectent désormais que les catégories prévues, préservant l’intégrité des données et empêchant les modifications involontaires des produits associés. Désormais, les modifications d’URL de catégorie planifiées sont correctement répercutées dans les données exportées, ce qui permet d’aligner la navigation du storefront et les services liés sur votre catalogue actuel.
<!--MDEE-1321-->

### Version 103.4.22

_13 Avril 2026_

![Correctif](../assets/fix.svg) **Amélioration de la synchronisation des données**

- Correction d’un problème en raison duquel les produits supprimés n’étaient pas correctement supprimés des services Commerce connectés si le service d’exportation n’était pas disponible lors de la suppression. Les opérations de reprise et de resynchronisation s’assurent désormais que les produits supprimés sont correctement répercutés dans SaaS. <!--MDEE-1319-->
- Les entités de catalogue (produits et catégories) peuvent désormais être exportées vers les services Commerce connectés même si les valeurs d’attribut sont manquantes pour la vue de magasin d’administration. Cela améliore la compatibilité avec les extensions tierces et réduit les erreurs d’exportation dues à des valeurs par défaut manquantes. <!--MDEE-1333-->

![Correction](../assets/fix.svg) Correction d&#39;une erreur sur la page État de synchronisation des flux de données qui pouvait se produire lorsque les enregistrements de flux contenaient des données inattendues ou manquantes. Le système gère désormais ces cas avec élégance, améliorant ainsi la stabilité et prévenant les accidents. Si vous utilisez le connecteur Adobe Commerce Optimizer pour synchroniser les données d’Adobe Commerce avec Adobe Commerce Optimizer, mettez à jour vers [Adobe Commerce Optimizer Connector version 1.0.11](https://experienceleague.adobe.com/fr/docs/commerce/aco-optimizer-connector/release-notes) ou ultérieure pour le correctif.<!--MDEE-1327-->

### Version 103.4.21

_2 Avril 2026_

![Correction](../assets/fix.svg) **Amélioration de la fiabilité de la resynchronisation manuelle de l’indexeur d’autorisations de catégorie**-Correction d’un problème en raison duquel l’exécution d’indexeurs dans un certain ordre pouvait rendre certains produits temporairement invisibles. Le système applique désormais l’ordre correct et déclenche automatiquement une resynchronisation complète si nécessaire, en s’assurant que tous les produits restent visibles après les opérations de réindexation manuelle. <!--MDEE-1332-->

### Version 103.4.20

_5 Mars 2026_

![Correctif](../assets/fix.svg) Garantit la compatibilité avec les futures versions de PHP en mettant à jour le processus d&#39;index de flux de produits afin d&#39;éviter l&#39;utilisation obsolète de la valeur null comme décalage de tableau. Cela améliore la stabilité pendant l&#39;indexation.<!--MDEE-1306-->

![Correction](../assets/fix.svg) Amélioration de la synchronisation des flux de produits pour les données de catégorie : désormais, lorsque vous mettez à jour une URL de catégorie dans l’interface utilisateur d’administration de Commerce, le flux de produits s’actualise automatiquement pour refléter le nouveau chemin d’accès de catégorie. Aucune action manuelle n&#39;est requise et vos résultats de recherche de produits sont toujours à jour après un changement d&#39;URL de catégorie.<!--MDEE-1294-->

### Version 103.4.19

_6 Février 2026_

![Correction](../assets/fix.svg) d&#39;un problème en raison duquel la commande `di:compile` échouait sur PHP 8.5. Le processus de compilation se termine maintenant correctement, assurant la compatibilité avec la dernière version de PHP.<!--MDEE-1299-->

### Version 103.4.18

_2 Février 2026_

![Correction](../assets/fix.svg) d’un problème en raison duquel les lots d’éléments pouvaient dépasser la limite autorisée lors des mises à jour, provoquant `items_limit_exceeded` erreurs lors de la synchronisation des données avec [les services Commerce](https://experienceleague.adobe.com/fr/docs/commerce/user-guides/home) ou [Adobe Commerce Optimizer](https://experienceleague.adobe.com/fr/docs/commerce/optimizer/setup/data-sync). <!--MDEE-1264-->

![Correctif](../assets/fix.svg) Amélioration de la fiabilité des exportations de données de produit en ajoutant une logique pour enregistrer les éléments ayant échoué lors de la collecte des options de produit groupées. <!--CCSAAS-4458-->

### Version 103.4.17

_5 Janvier 2026_

![Correctif](../assets/fix.svg) Mise à jour de l’extension d’exportation de données (`magento/module-data-exporter`) pour supprimer la dépendance `magento/module-analytics`, qui n’est plus nécessaire.<!--MDEE-1260-->

![Correction](../assets/fix.svg) d&#39;un problème en raison duquel la mise à jour des prix de niveau d&#39;un produit ne supprimait pas les anciennes valeurs, entraînant des entrées de prix de niveau en double ou obsolètes. Désormais, seuls les prix de niveau actuel s’affichent après les mises à jour. <!--MDEE-1157-->

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel les produits au prix de 0 $ ou à 100 % de remise n’étaient pas affichés comme gratuits sur le storefront. Les prix de la vitrine et du panier sont désormais cohérents. <!--MDEE-1159-->

![Correction](../assets/fix.svg) de la compatibilité LTS Symfony 7.4 ajoutée aux extensions d&#39;exportation de données pour prendre en charge les futures mises à niveau et intégrations. <!--MDEE-1272-->

## Anciennes versions

### Version 103.4.16

_24 Novembre 2025_

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel certains indexeurs ne basculaient pas en mode `Update On Schedule` lors de la configuration ou de la mise à niveau en raison d’implémentations ActionInterface manquantes dans plusieurs indexeurs. Ce correctif garantit la réussite de l’installation et de la mise à niveau des extensions sans rencontrer d’erreurs liées à l’indexeur. <!--MDEE-1235-->

### Version 103.4.15

_22 Octobre 2025_

![Nouveau](../assets/new.svg) Ajout de la prise en charge de l’extension Statut de synchronisation des flux de données pour surveiller et résoudre les problèmes de transfert de données de [!DNL Adobe Commerce] vers les services connectés ([!DNL Catalog Service], [!DNL Live Search] et [!DNL Product Recommendations]). Pour plus d’informations sur l’installation et l’utilisation de cette extension, consultez [Surveillance de l’état de synchronisation des flux de données](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status) dans le *Guide d’administration de Commerce*. <!--MDEE-954-->

### Version 103.4.14

_10 Octobre 2025_

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel la tâche d’indexation [mview](https://developer.adobe.com/commerce/php/development/components/indexing/#mview) pouvait échouer si la table `cde_product_overrides_feed_cl` était manquante. Le correctif garantit une réindexation stable et empêche les échecs de tâche liés à cette table dans des environnements à plusieurs clients. <!--MDEE-1175-->

### Version 103.4.13

_24 Septembre 2025_

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel la modification des paramètres de configuration web entraînait la réinitialisation de l’index de flux de produit. <!--MDEE-1154-->

![Correctif](../assets/fix.svg) Correction d’un problème où les options et variantes de produits groupés pouvaient apparaître plusieurs fois dans la réponse du service de catalogue, en particulier pour les produits affectés à plusieurs magasins ou sites web. Grâce à ce correctif, chaque option/variante de lot n’est désormais renvoyée qu’une seule fois par produit, ce qui garantit des affichages de storefront précis et cohérents pour les commerçants et les clients. <!--MDEE-1167-->

### Version 103.4.12

_18 Septembre 2025_

![Correction](../assets/fix.svg) d&#39;un problème en raison duquel la page Détails du produit (PDP) n&#39;affichait pas les remises de la règle de prix de catalogue lorsque la tarification du groupe client était présente. Le PDP affiche désormais correctement le prix le plus bas.<!--MDEE-1158-->

### Version 103.4.11

_29 Août 2025_

![Nouveau](../assets/new.svg) [!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}
Ajout de la prise en charge d’attributs de produit supplémentaires pour inclure la classe de taxe, le jeu d’attributs et les données d’inventaire des configurations de produit Commerce dans le flux de produits. Les clients qui souhaitent inclure ces attributs dans les flux d’exportation de produits doivent ajouter le module Attributs de produit supplémentaires à leur projet Adobe Commerce. Voir [Ajouter une classe de taxe, un jeu d&#39;attributs et des attributs d&#39;inventaire](add-tax-attribute-set-inventory-attributes.md).<!--MDEE-1135-->

![Correctif](../assets/fix.svg) Correction d&#39;un problème qui entraînait une synchronisation incorrecte des mises à jour de produits supprimées si une erreur se produisait pendant un index de produit complet. Désormais, toutes les suppressions de produits sont correctement synchronisées, même si une erreur se produit pendant le processus d’indexation. <!--MDEE-1144-->

### Version 103.4.10

_18 Août 2025_

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel un type incorrect (`text` au lieu de `OBJECT`) était renvoyé pour certains attributs créés dynamiquement . Désormais, les informations de type correctes sont systématiquement renvoyées, ce qui élimine la nécessité de resynchronisations manuelles ou de solutions de contournement.<!--MDEE-1131-->

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel la collecte de données de produit lors des synchronisations partielles pouvait échouer en raison d’erreurs dans le fournisseur d’inventaire LowStock. Ce correctif garantit que les données de produit sont exportées de manière fiable et qu&#39;aucun ID de produit n&#39;est ignoré en raison d&#39;erreurs liées à LowStock.<!--MDEE-1132-->

### Version 103.4.9

_13 Août 2025_

![Correctif](../assets/fix.svg) Correction d’un problème où les flux de prix de produit n’étaient pas régénérés lorsqu’un produit était supprimé ou que le SKU du produit était modifié.<!--MDEE-1125-->

![Correction](../assets/fix.svg) Amélioration du traitement de la mise à jour des produits afin de garantir que les modifications sont reflétées avec précision lors de la mise à jour d&#39;un produit nouvellement créé avec le même SKU qu&#39;un produit précédemment supprimé. La synchronisation des produits utilise désormais correctement les ID de produit mis à jour, ce qui garantit une exportation des données précise et fiable.<!--MDEE-1126-->

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel le service de catalogue pouvait renvoyer des données de variante obsolètes pour les produits configurables en s’assurant que les événements de mise à jour du produit étaient publiés après les suppressions d’attributs.<!--MDEE-1127-->

### Version 103.4.8

_6 Août 2025_

![Nouveau](../assets/new.svg) Ajout d’informations sur les prix de niveau au flux de prix. <!--MDEE-1070-->

![Correction](../assets/fix.svg) L’extension de l’exportateur de données exporte désormais correctement les prix de sélection de bundle à l’échelle du site web, en s’assurant que les prix de storefront reflètent des valeurs précises en fonction de la configuration « Étendue du prix du catalogue ».<!--MDEE-1115-->

![Correctif](../assets/fix.svg) Auparavant, les produits étaient synchronisés avec un statut `lowStock=true` incorrect lors de l’utilisation d’Inventory management (Inventory management multi-sources) avec une configuration de seuil. Ce problème a été corrigé afin de garantir la précision des rapports de stock faible.<!--MDEE-1113-->

### Version 103.4.7

_22 Juillet 2025_

![Correction](../assets/fix.svg) des tables obsolètes qui stockaient les autorisations de catégorie pour les produits, qui ont été supprimées. <!--MDEE-1065-->

### Version 103.4.6

_20 Juin 2025_

![Corriger](../assets/fix.svg) l’exportation de données de produit téléchargeables Adobe Commerce à l’aide de l’attribut `ac_downloadable` à utiliser avec Adobe Commerce Optimizer. <!--MDEE-1043-->

![Correctif](../assets/fix.svg) Correctif d’erreur d’installation critique pour Adobe Commerce version 2.4.4. <!--MDEE-1074-->

### Version 103.4.5

_27 Mai 2025_

![L&#39;exportation de données SaaS &#x200B;](../assets/new.svg) prend désormais en charge le type de produit Adobe Commerce `giftcard`. Dans le flux de données, les produits de carte cadeau sont exportés en tant que produits simples avec le type d’attribut de produit `ac_giftcard`. <!--MDEE-1042-->

![Correctif](../assets/fix.svg) Amélioration des rapports d’erreur d’exportation de données. Les journaux incluent désormais des messages d’erreur plus détaillés, y compris des détails techniques d’origine, pour faciliter le débogage et le suivi des erreurs. <!--MDEE-1064-->

### Version 103.4.4

_15 Mai 2025_

![Nouveau](../assets/new.svg) Ajout d’un message d’avertissement qui s’affiche lorsque l’argument `cleanup-feed` est ajouté à la commande de l’interface de ligne de commande `saas:resync`. L’option `--cleanup-feed` doit être utilisée avec précaution et uniquement dans des scénarios spécifiques, comme après le nettoyage de l’environnement ou avec l’option `--dry-run`. Son utilisation dans d’autres cas peut entraîner une perte de données et des problèmes de synchronisation. <!--MDEE-1047-->

![Correctif](../assets/fix.svg) Ajout de `x-request-id` à partir de la réponse du serveur pour une meilleure traçabilité. <!--MDEE-1041-->

![Correction](../assets/fix.svg) d’un problème en raison duquel l’état de synchronisation n’était pas enregistré pour l’ensemble du lot de flux, ce qui entraînait une resynchronisation inutile. <!--MDEE-1049-->

![Correction](../assets/fix.svg) d’un problème en raison duquel tous les flux du lot de flux étaient ignorés lors de la synchronisation si un flux contenait une erreur. <!--MDEE-976-->

![Correctif](../assets/fix.svg) Ajout de la prise en charge des dimensions dans l’indexeur des autorisations de catégorie. <!--MDEE-654-->

### Version 103.4.3

_22 Avril 2025_

![Correctif](../assets/fix.svg) Correction d’un problème où les produits étaient ignorés pendant le processus d’exportation des données en raison d’attributs EAV manquants. <!--MDEE-970-->

### Version 103.4.2

_16 Avril 2025_

![Correctif](../assets/fix.svg) Ajout de la possibilité de collecter les payloads des entités dans `saas-export.log` lors de l’exécution de la resynchronisation de test à l’aide de la commande `saas:resync --dry-run` avec la variable d’environnement `EXPORTER_EXTENDED_LOG=1`. <!--MDEE-1023-->

### Version 103.4.1

_10 Avril 2025_

![Correctif](../assets/fix.svg) Ajout d&#39;un préfixe aux clés de cache QueryXml pour éviter les conflits de noms avec d&#39;autres modules. <!--MDEE-1019-->

### Version 103.4.0

_31 Mars 2025_

![Correctif](../assets/fix.svg) Le flux des remplacements de produit n’envoie plus d’autorisations si le produit n’est pas affecté à une catégorie.<!--MDEE-449-->

### Version 103.3.21

_11 Mars 2025_

![Nouveau](../assets/new.svg) Ajout d’une fonctionnalité permettant de synchroniser partiellement les flux `products`, `productOverrides` et `productAttributes` en fonction d’une liste spécifiée de SKU de produit. Utilisez la nouvelle fonctionnalité en ajoutant l’option `--by-ids` à la commande resynchroniser l’interface de ligne de commande : <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![Correction](../assets/fix.svg) de problèmes de compatibilité potentiels avec PHP 8.4 en remédiant à des fonctionnalités obsolètes. <!--MDEE-1002-->

### Version 103.3.20

_28 Février 2025_

![Correction](../assets/fix.svg) des erreurs `BulkException` non traçables dans le `cron.log` en améliorant la messagerie pour les erreurs liées aux échecs de tâche cron d’exportation des données de catalogue.<!--MDEE-966-->

![Correction](../assets/fix.svg) Amélioration des performances du processus de resynchronisation du produit sur les instances comportant un grand nombre de vues de magasin. <!--MDEE-974-->

### Version 103.3.19

_13 Février 2025_

![Correctif](../assets/fix.svg) Mise à jour de l’extension d’exportation des données pour améliorer l’extensibilité des flux. <!--MDEE-936-->

![Correction](../assets/fix.svg) Le processeur d’exportation de données vérifie désormais le statut de l’indexeur avant une resynchronisation complète afin d’éviter toute perte accidentelle de données dans la table de flux.

### Version 103.3.18

_28 Janvier 2025_

![Les mises à jour intermédiaires &#x200B;](../assets/fix.svg) pour les entités de produit et de catégorie sont désormais correctement déclenchées lors des mises à jour des données d&#39;exportation de données.<!--MDEE-963-->

### Version 103.3.17

_20 Janvier 2025_

![Correctif](../assets/fix.svg) Ajout de la compatibilité pour PHP 8.4. <!--MDEE-941-->

### Version 103.3.16

_6 Janvier 2025_

![Corriger](../assets/fix.svg) Les valeurs d&#39;option peuvent être vides pour les produits configurables pour plusieurs vues de magasin. <!--MDEE-926-->

### Version 103.3.15

_12 Décembre 2024_

![Correctif](../assets/fix.svg) Opération stable assurée des tests d&#39;intégration sur les anciennes configurations. <!--MDEE-869-->

![Correctif](../assets/fix.svg) Arrêtez la propagation des options d’attribut inutiles. <!--MDEE-882-->

![Correction](../assets/fix.svg) du message d’erreur envoyé au journal d’exportation de données lorsque la sérialisation des données échoue. <!--MDEE-913-->

![Correctif](../assets/fix.svg) Fiabilité améliorée des mises à jour simples de produits avec une couverture de test supplémentaire. <!--MDEE-886-->

### Version 103.3.14

_8 Octobre 2024_

![Correctif](../assets/fix.svg) L’indexeur de l’exportateur conserve désormais le statut correct pour les indexeurs dépendants. Auparavant, ces index étaient incorrectement invalidés et nécessitaient des vérifications et une validation supplémentaires qui ralentissaient les performances de l’indexation. <!--MDEE-866-->

### Version 103.3.13

_1Er Octobre 2024_

![Correction](../assets/fix.svg) Amélioration des performances du processus de synchronisation des données en ajoutant un cache local pour les données d’options d’attribut.<!--MDEE-864-->

### Version 103.3.12

_25 Septembre 2024_

![Correctif](../assets/fix.svg) Correction d&#39;un problème qui augmentait le temps de synchronisation pour les produits simples et virtuels. <!--MDEE-861-->

### Version 103.3.11

_9 Septembre 2024_

![Correctif](../assets/fix.svg) Le service d’exportation de données envoie désormais des données de prix spéciales pour les produits groupés sous la forme d’un pourcentage, corrigeant un problème précédent en raison duquel elles ont été envoyées sous la forme d’un prix final. <!--MDEE-854-->

![Correctif](../assets/fix.svg) Mise à jour de l’implémentation de monolog pour la compatibilité avec Monolog 3. <!--MDEE-858-->

### Version 103.3.10

_26 Août 2024_

![Correctif](../assets/fix.svg) Correction de plusieurs filtres storeview pour le flux d’options personnalisées du produit. <!--MDEE-842-->

![Correction](../assets/fix.svg) Les flux non valides ne sont pas renvoyés tant que la valeur de hachage du flux n’a pas changé.<!--MDEE-848-->

### Version 103.3.9

_22 Juillet 2024_

![Correction](../assets/fix.svg) Lorsqu’une entité est supprimée, l’indicateur `deleted` est désormais propagé pour les flux du service de définition de la portée pour le site web (`scopesWebsite`) et le groupe de clients (`scopesCustomerGroup`).<!--MDEE-839-->

### Version 103.3.8

_17 Juillet 2024_

![Correction](../assets/fix.svg) Les options de configuration désactivées ne sont plus exportées en tant qu&#39;options actives.<!--MDEE-812-->

![Correction](../assets/fix.svg) Les options et les valeurs sont désormais mises à jour sur un produit configurable lorsque des modifications sont apportées à un produit enfant. <!--MDEE-835-->

![Nouveau](../assets/new.svg) Ajout de la possibilité d’inclure des données d’attributs système supplémentaires dans le flux d’attributs de produit.

### Version 103.3.7

_25 Juin 2024_

![Correctif](../assets/fix.svg) Suppression des dépendances inutiles du module InventoryDataExporter.

![Correctif](../assets/fix.svg) Modification des versions requises des modules d’inventaire inclus dans le module CatalogInventoryDataExporter afin de prendre en charge Adobe Commerce version 2.4.4.

### Version 103.3.6

_20 Juin 2024_

![Correction](../assets/fix.svg) des blocages qui se produisaient lors de la réindexation des flux en mode multi-thread. Les requêtes sont désormais séparées dans les opérations Insérer et Mettre à jour .

![Correction](../assets/fix.svg) Optimisation de la requête de prix pour les catalogues volumineux avec de nombreux sites web.

![Nouveau](../assets/new.svg) Ajout d’une logique de reprise pour réexécuter les transactions ayant échoué lorsque des blocages se produisent.

### Version 103.3.5

_5 Juin 2024_

![Correction](../assets/fix.svg) de la dernière version d&#39;exportation de données compatible du module commun SaaS. Définissez une dépendance.

![Correction](../assets/fix.svg) de l’instance `ScopeConfig` remplacée par `ServiceConfigInterface` pour prendre en charge différentes configurations de service.

### Version 103.3.4

_31 Mai 2024_

![Correctif](../assets/fix.svg) Ajout de la prise en charge de la journalisation d’audit du transfert de données en ajoutant un mécanisme pour distribuer un événement `data_sent_outside` chaque fois que des données sont transmises de l’instance Commerce à un service Commerce. <!--MDEE-785-->

### Version 103.3.3

_21 Mai 2024_

![L&#39;exportation de données SaaS &#x200B;](../assets/new.svg) met désormais en cache les attributs Entity-Attribute-Value (EAV) pour la requête de métadonnées d&#39;attribut.

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel le flux `InventoryStockStatus` n’était pas enregistré lors de la nouvelle tentative si le produit était supprimé.

### Version 103.3.2

_14 Mai 2024_

![Correctif](../assets/fix.svg) Correction d’un problème en raison duquel le champ `modifiedAt` était absent des flux d’entités supprimés.

### Version 103.3.1

_8 Mai 2024_

![Correction](../assets/fix.svg) d’un problème en raison duquel un message `Invalid Template File` s’affichait lors de la réindexation du flux de produits lors de l’installation de Page Builder.

### Version 103.3.0

_30 Avril 2024_

![Nouveau](../assets/new.svg) Tables de flux d&#39;exportation immédiates migrées vers la structure unifiée :
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![Nouveau](../assets/new.svg) Flux de catalogue et d’inventaire migrés vers la solution d’exportation immédiate.

![Nouveaux](../assets/new.svg) tâches cron de flux d’exportation immédiate renommées `*_feed_resend_failed_items`.

![Nouveau](../assets/new.svg) Renommage des flux d&#39;exportation immédiats, des ID de vue d&#39;indexeur et des tables de journaux des modifications.

- tables de flux (et ID de vue de l’indexeur) :

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- modifier les noms des tables de logs : suit le même modèle de dénomination que les tables de flux, mais la modification des noms des tables de logs ajoute un suffixe `_cl`. Par exemple `catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

Si du code personnalisé fait référence à l’une de ces entités, mettez à jour les références avec les nouveaux noms pour vous assurer que votre code continue à fonctionner correctement.

![Correction](../assets/fix.svg) du champ `modified_at` défini dans les données de flux uniquement pour les flux qui le nécessitent.

![Correctif](../assets/fix.svg) Modifiez la requête `productAttributes` pour récupérer uniquement les attributs de produit.

### Version 103.2.6

_23 Avril 2024_

![Correctif](../assets/fix.svg) Correction d’un problème qui empêchait la réindexation des flux lorsque les tables avaient un préfixe.

### Version 103.2.5

_19 Avril 2024_

![Correctif](../assets/fix.svg) Optimisation de la requête de prix.

### Version 103.2.4

_12 Avril 2024_

![Correctif](../assets/fix.svg) Correction d’un statut Stock incorrect qui s’affichait pour un produit lorsque Commerce Inventory management était activé.

### Version 103.2.3

_3 Avril 2024_

![Correctif](../assets/fix.svg) Tarification spéciale fixe au niveau du site web.

![Correction](../assets/fix.svg) Ajout d’un mutex pour tous les flux traités.

### Version 103.2.2

_14 Mars 2024_

![Correction](../assets/fix.svg) de la stratégie de traitement par lots des flux pour les catalogues volumineux. Le tableau des lots est maintenant rempli avec un nombre limité d’identifiants afin de réduire l’utilisation de la mémoire.

![Correction](../assets/fix.svg) de la dépendance matérielle de CommerceInventoryDataExporter aux modules MSI.

![Correction](../assets/fix.svg) des journaux `commerce-data-exporter` améliorés afin de collecter plus d’informations et de les organiser par différentes étapes d’exportation.

### Version 103.2.1

_5 Mars 2024_

- Version mise à jour publiée.

### Version 103.2.0

_21 Février 2024_

- Ajout de la synchronisation des données multithread pour les produits et les prix.



