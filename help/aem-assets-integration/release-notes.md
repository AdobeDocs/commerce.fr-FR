---
title: Notes de mise à jour de l’intégration AEM Assets
description: Consultez les notes de mise à jour pour plus d’informations sur toutes les versions de l’intégration AEM Assets.
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# Notes de mise à jour de l’intégration AEM Assets

Ces notes de mise à jour décrivent toutes les versions de l’intégration AEM Assets et incluent :

![Nouvelles](../assets/new.svg) Nouvelles fonctionnalités
![Correctif](../assets/fix.svg) et améliorations
![Problème connu](../assets/bug.svg) Problèmes connus

Pour les modifications et correctifs de fonctionnalités publiés en dehors de la version standard de mise à jour des fonctionnalités, passez en revue les sections _Mises à jour de service hébergées_.

Pour en savoir plus sur les prochaines versions, la prise en charge des produits et les versions d’Adobe Commerce qui prennent en charge l’extension d’intégration d’AEM Assets, consultez le [Calendrier des versions](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/planning/schedule) et la [Disponibilité des produits](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/product-availability) d’Adobe Commerce.

## Mises à jour des services hébergés

Ces notes de mise à jour décrivent les modifications et correctifs de fonctionnalités qui se sont produits et ont été publiés en dehors des versions standard des fonctionnalités pour le service hébergé.

+++Mises à jour des services hébergés

_11 Septembre 2025_

![Nouveau problème](../assets/new.svg) Mise à jour des [points d’entrée de correspondance automatique personnalisée](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} avec un nouvel attribut `asset_matches`.

_11 Février 2025_

![Nouvel événement](../assets/new.svg) Désormais, les commerçants peuvent synchroniser les images des produits et des catégories.

+++

## v1.4.13

_14 Décembre 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.6 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1368 --> Correction d’un problème en raison duquel la suppression d’une image de [!DNL AEM Assets] ne la supprimait pas de [!DNL Catalog Service] si le rôle d’image n’était pas affecté à l’image. Ces suppressions sont désormais synchronisées avec [!DNL Catalog Service], de sorte que l’image n’apparaît plus sur le storefront.

## v1.4.12

_28 Octobre 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.6 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1335 --> Correction de la gestion des images de catégorie lors du changement de propriété de la visualisation entre Adobe Commerce et AEM Assets. Les sélections de ressources AEM sont désormais stockées dans un attribut `asset_role_image` dédié, ce qui les préserve en cas de changement de propriété. Les lectures et exportations d’images de catégorie utilisent la valeur asset-role d’AEM lorsqu’AEM Assets possède la visualisation, y compris les valeurs spécifiques à la vue du magasin lors de l’exportation. Les URL de diffusion de ressources HTTP/HTTPS AEM existantes dans l’attribut de catégorie `image` sont migrées vers le nouvel attribut sans remplacer les valeurs de rôle de ressource existantes.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-2180 --> Correction du champ GraphQL de catégorie `asset_role_image` en vue de renvoyer la valeur `null` lorsqu’Adobe Commerce possède la visualisation et la valeur asset-role de catégorie lorsque AEM Assets possède la visualisation.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-2180 --> Correction d’un problème en raison duquel les rôles de ressources AEM n’étaient pas exportés correctement dans le flux de produits. Désormais, les rôles de ressources AEM sont correctement exportés.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1338 --> Mise à jour des dépendances de package, y compris la restauration d’exigences explicites pour les packages Adobe IMS, Commerce eventing et Services ID et la suppression de l’exigence explicite `magento/framework`.

## v1.4.9

_7 Octobre 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> Correction d’un problème intermittent en raison duquel la création d’une catégorie dans l’Administration affichait une erreur `Deprecated Functionality`, car `null` était utilisé comme décalage de tableau. Désormais, le formulaire **Nouvelle catégorie** se charge sans l’avis d’obsolescence, et les catégories peuvent être créées avec succès.

## v1.4.8

_5 Octobre 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1339 --> Correction d’un problème où les images de catégorie d’AEM Assets n’étaient pas exportées vers le catalogue ou renvoyées dans les réponses de GraphQL lorsqu’AEM Assets était le propriétaire de la visualisation. Pour exporter l’image, réaffectez la ressource AEM à la catégorie après avoir appliqué le correctif.

## v1.4.7

_18 Septembre 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1317 --> en raison duquel l’enregistrement de la configuration **[!UICONTROL AEM Assets Integration]**, y compris son chargement `workspace.json`, avec le `Commerce Async Config Save` (introduit dans Adobe Commerce 2.4.7) activé, ne permettait pas d’enregistrer ou de mettre à jour le client avec ARES. La configuration semblait s’enregistrer correctement, mais les valeurs OAuth d’App Builder sont restées inchangées. Les informations d’identification chargées sont désormais traitées correctement par le client asynchrone.

>[!IMPORTANT]
>
>Si vous utilisez un mappeur personnalisé avec l’option Enregistrer la configuration asynchrone activée, chargez à nouveau votre fichier `workspace.json` après la mise à niveau. Pour obtenir des instructions, voir [Enregistrement de la configuration asynchrone](synchronize/custom-match.md#async-config-save).

## v1.4.6

_8 Septembre 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-1272 --> Les rôles d’image AEM personnalisés sont désormais conservés pendant la synchronisation. Les valeurs personnalisées du champ de métadonnées AEM `commerce:roles` sont ingérées et mappées aux données de la galerie de médias du produit Commerce, en plus des quatre rôles standard (`image`, `small_image`, `thumbnail` et `swatch_image`). Pour plus d&#39;informations, voir [Correspondance automatique personnalisée](synchronize/custom-match.md).

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce peut désormais rechercher les mises à jour de l’extension d’intégration AEM Assets de manière asynchrone et informer les administrateurs dans l’administration lorsqu’une nouvelle version est disponible. Les administrateurs peuvent également exécuter une vérification manuelle à l’aide de `bin/magento aem:assets:check-update`. Pour plus de détails, consultez [Rechercher les mises à jour d’extension](get-started/check-for-updates.md).

## v1.4.5

_3 Août 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1321 --> de rétrocompatibilité avec la visibilité des ressources dans la vue du magasin. Les demandes de synchronisation de ressources existantes qui ne spécifient pas de vues de magasin masquées continuent à fonctionner sans modifications.

## v1.4.4

_30 Juillet 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouvel événement](../assets/new.svg) Désormais, les commerçants peuvent masquer les affichages de magasin spécifiques pour une ressource AEM. Lorsqu’AEM Assets marque une image comme masquée pour une ou plusieurs vues de magasin, Commerce l’exclut du storefront sur ces vues de magasin. La galerie de médias du produit d’administration comprend désormais un champ **[!UICONTROL Store View Visibility]** qui indique quelles vues de magasin masquent l’image. <!-- Issue ACAP-1308 -->

![Correction d’un problème](../assets/fix.svg) Correction d’un problème en raison duquel le package d’intégration de Page Builder nécessitait incorrectement le package `magento/module-page-builder`, ce qui empêchait son installation indépendante.

## v1.4.2

_10 Juillet 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg) Correction d’un problème où les attributs de rôle de la ressource (image, petite image, miniature et image d’échantillon) pouvaient accumuler des valeurs vides au niveau de la vue de la boutique, ce qui entraînait l’absence d’images sur les vues de la boutique autres que celles par défaut. Désormais, ces attributs ont une portée globale et les lignes d’affichage du magasin vides existantes sont supprimées, de sorte que les images héritent correctement de l’affichage du magasin par défaut. <!-- Issue ACCS-1401 -->

## v1.4.1

_15 Juin 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg) Correction d’un problème en raison duquel l’en-tête de section **[!UICONTROL OBSERVABILITY]** était absent du menu Admin **[!UICONTROL System]** lorsque l’intégration AEM Assets était activée, ce qui laissait le lien **[!UICONTROL Subscription List]** affiché sans son en-tête. <!-- Issue ACAP-1302 -->

![Correction d’un problème](../assets/fix.svg) Correction d’un problème en raison duquel l’enregistrement de la configuration de l’intégration AEM Assets affichait un avertissement PHP brut au lieu d’un message clair sur les instances où l’API Dynamic Media Open n’est pas activée. Un message d’erreur clair et générique s’affiche désormais. <!-- ACAP-1298 -->

## v1.4.0

_12 Juin 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-1101 --> Amélioration de la stabilité globale et des performances de traitement des événements par le biais d’appels de mise à jour de ressources par lots.

## v1.3.7

_2 Juin 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouvel événement](../assets/new.svg)<!-- Issue ACAP-1246 --> L’administrateur Commerce comprend une liste [!UICONTROL Sync Status] centrée sur les ressources pour rechercher, filtrer, trier et passer en revue les AEM Assets synchronisées par attributs de ressources au lieu des associations de produits. Voir [Affichage de l’état de synchronisation d’AEM Assets](get-started/sync-status.md){target=_blank}.

## v1.3.6

_14 Mai 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouvel événement](../assets/new.svg)<!-- Issue ACAP-1268 --> Lorsque des images ou des ressources sont importées depuis AEM dans une galerie de médias de produit Commerce, le texte de remplacement est désormais transféré dans le cadre de la synchronisation. Le texte de remplacement peut être défini par vue de magasin dans AEM Assets. Voir [Texte secondaire localisé dans les métadonnées AEM Assets](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}.

## v1.3.5

_1Er Avril 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1223 --> Correction d’un problème en raison duquel des ensembles en double de rôles d’image de produit apparaissaient dans l’interface d’administration pour les produits configurables.

![Correction d’un problème](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> dans `UpdateAssetImageRolesDataPatch` qui provoquait une violation de contrainte d’intégrité lors des mises à niveau ou des correctifs de données.

## v1.3.4

_11 Mars 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouveau problème](../assets/new.svg)<!-- Issue PAY-1041 --> Ajout de la prise en charge d’Adobe Commerce 2.4.9-beta1 et de PHP 8.5.

![Nouvel événement](../assets/new.svg)<!-- Issue ACCS-169 --> Les champs **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]** et [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} sont désormais renseignés automatiquement sous forme de listes déroulantes en fonction de la session IMS de l’utilisateur [&#128279;](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}.

## v1.2.14

_13 Février 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACCS-171 --> de [correspondance personnalisée](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/synchronize/custom-match) en raison duquel la liste déroulante des actions d’exécution affichait les données d’espace de travail non enregistrées après le rechargement de la page.

## v1.2.13

_10 Février 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouvel événement](../assets/new.svg)<!-- Issue ACCS-171 --> Ajout d’un champ **[!UICONTROL Adobe I/O Workspace Configuration]** qui simplifie la configuration [de la correspondance personnalisée](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}. Les commerçants peuvent désormais charger leur fichier App Builder `workspace.json` pour renseigner automatiquement les informations d’identification OAuth et les points d’entrée d’action d’exécution.

## v1.2.12

_29 Janvier 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1206 --> Correction d’un problème en raison duquel les valeurs `no_selection` obsolètes dans les attributs personnalisés pour les rôles de ressources n’étaient pas supprimées lors de la synchronisation des ressources, ce qui empêchait l’affichage correct de certaines images dans Edge Delivery Services.

## v1.2.11

_15 Janvier 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1180 --> Amélioration de la page de modification du produit en masquant la taille et les dimensions des fichiers pour les ressources AEM, car elles sont optimisées dynamiquement par le réseau CDN. Désormais, les pages s’affichent correctement lorsque l’intégration d’AEM Assets est activée.

## v1.2.10

_12 Janvier 2026_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1178 --> Correction d’un problème en raison duquel les attributs personnalisés du produit ne pouvaient pas être mis à jour via l’API REST lorsque le produit avait une image et que l’intégration d’AEM Assets était activée. Désormais, les attributs personnalisés du produit se mettent correctement à jour via l’API REST.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1172 --> Correction d’un problème en raison duquel les images de produit masquées n’étaient pas affichées comme masquées dans l’interface utilisateur d’administration sur la page de modification du produit. Désormais, le statut de visibilité des images s’affiche correctement.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1170 --> Correction d’un problème en raison duquel les images de produit d’AEM Assets n’étaient pas synchronisées avec Adobe Commerce en raison d’une erreur de désérialisation. Désormais, tous les attributs d’image (`image`, `small_image` et `swatch_image`) se synchronisent correctement.

## v1.2.7

_6 Novembre 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1169 --> Correction d’un problème en raison duquel les images miniatures du produit s’affichaient de manière incohérente après l’activation de l’intégration d’AEM Assets sur les pages **Mini panier**, **Panier** et **Passage en caisse**. Désormais, les images du produit s’affichent de manière cohérente sur toutes les pages, même après actualisation de la page.

## v1.2.6

_24 Octobre 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1163 --> qui empêchait le traitement correct des mises à jour ultérieures en raison de demandes consécutives de mise à jour en masse de produits pour lequel l’indicateur de suivi de statut était bloqué. Désormais, le statut est réinitialisé même si une erreur se produit.

## v1.2.5

_22 Octobre 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1161 --> Correction d’un problème en raison duquel la mise à jour de la position d’un mapping d’image existant dans l’administration Adobe Commerce entraînait une erreur de type PHP.

## v1.2.4

_17 Octobre 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1155 --> Amélioration de la stabilité globale des attributs personnalisés. Les attributs personnalisés se mettent désormais correctement à jour lors de l’utilisation d’API asynchrones.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1074 --> Désormais, la [synchronisation produit-ressource](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank} n’échoue pas lorsqu’une URL de lien de base est définie.

## v1.2.3

_2 Octobre 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1135 --> Correction d’un problème lié à la mise à jour des attributs de produit. Les attributs de produit se mettent désormais à jour comme prévu et une erreur appropriée est renvoyée au lieu d’une réponse 200 en cas d’échec des mises à jour.

## v1.2.2

_18 Septembre 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-1110 --> Amélioration de la stabilité globale des images sur les pages de mini-panier, de panier et de passage en caisse. Les images de ces pages se chargent désormais correctement.

## v1.2.0

_7 Août 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-1018 --> Désormais, les commerçants peuvent choisir la source des ressources d’images et de médias en sélectionnant un [Propriétaire de la visualisation](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank} lors de la configuration de l’intégration Assets à partir de l’administration.

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-1078 --> Mise à jour des [points d’entrée de correspondance automatique personnalisée](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} avec un nouvel attribut `asset_matches`. Cette modification vous permet d’implémenter votre propre logique de correspondance pour renvoyer toutes les ressources associées à un `productSku` spécifique.

## v1.1.2

_11 Juin 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-1041 --> Ajout de la prise en charge d’Adobe Commerce 2.4.8 et de PHP 8.4.

## v1.1.0

_23 Avril 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouveau problème](../assets/new.svg)<!-- Issue ACAP-955 --> Désormais, une [URL de domaine personnalisée](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url) peut être utilisée à la place de l’URL de diffusion AEM. Si un commerçant définit un **nom de domaine personnalisé** dans son tableau de bord AEM, il est nécessaire d’ajouter cette **URL de domaine personnalisé** dans Commerce.

![Correction d’un problème](../assets/fix.svg)<!-- Issue ACAP-987 --> Amélioration des journaux globaux pour les processus de synchronisation AEM Assets.

## v1.0.22

_12 Mars 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouvel événement](../assets/new.svg)<!-- Issue ACAP-xx --> Désormais, l’[identifiant du client IMS du sélecteur Assets](https://experienceleague.adobe.com/fr/docs/commerce/aem-assets-integration/get-started/setup-synchronization) est requis par le sélecteur Assets pour permettre le mappage des images AEM Assets avec les catégories de produits et le contenu généré par Page Builder.

## v1.0.20

_11 Février 2025_

[!BADGE Prise en charge]{type=Informative tooltip="Pris en charge"} d’Adobe Commerce version 2.4.5 et versions ultérieures.

![Nouvelle version](../assets/new.svg)<!-- Issue ACAP-xx --> de disponibilité générale.
