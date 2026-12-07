---
title: Solutions de produits Commerce
description: Découvrez comment utiliser des badges pour identifier la documentation qui s’applique à différentes solutions Adobe Commerce (SaaS, PaaS, On-premise).
feature: Paas, Saas
recommendations: noDisplay, noCatalog
hide: true
exl-id: 5ba1fa65-391f-4af7-8c40-d8314ec9d3e5
TQID: 'https://experienceleague.adobe.com/oZhTlFfL9a27vwbBhbSVS2NYptl13DDkYJZcuV0cM5U'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0361b1e5a37dc34cedd49d78c3efe196d6b0d3ca
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 0%
---
# Solutions de produits Adobe Commerce

Adobe propose plusieurs solutions pour répondre aux exigences de votre activité e-commerce. La documentation d’Adobe Commerce sur [Experience League](https://experienceleague.adobe.com/fr/docs/commerce) et le site [Adobe Developer](https://developer.adobe.com/commerce/docs/) fournit aux clients des ressources en libre-service qui prennent en charge toutes les solutions. Toutefois, la navigation dans un volume de contenu aussi important peut s’avérer difficile sans conseils.

>[!NOTE]
>
>Pour plus d’informations sur les fonctionnalités disponibles dans [!DNL Adobe Commerce as a Cloud Service] (SaaS) et sur la manière dont ces fonctionnalités s’alignent sur d’autres versions d’Adobe Commerce, telles que [!DNL Adobe Commerce on Cloud] et [!DNL Adobe Commerce on Premises] (PaaS), consultez la [comparaison des fonctionnalités](../cloud-service/feature-comparison.md).

## Badges

Les badges vous aident à identifier rapidement la pertinence de la documentation Commerce pour votre solution de produit spécifique. Ce système de badge s’avère particulièrement utile lorsque le contenu ne s’applique qu’à une seule solution.

Si un badge s’affiche, cela signifie que le contenu s’applique uniquement à la solution spécifiée. Si aucun badge n&#39;est affiché, cela signifie que le contenu s&#39;applique à toutes les solutions Adobe Commerce.

Par exemple, si vous utilisez Adobe Commerce as a Cloud Service, vous devez ignorer le contenu concernant [l’installation](../product-recommendations/install-configure.md#install-product-recommendations) de l’extension Product Recommendations et [la configuration](../product-recommendations/install-configure.md#configure-product-recommendations) du connecteur Commerce Services. Adobe effectue automatiquement ces étapes lors de la création d’une instance.

### Définitions

Le tableau suivant définit les badges qui s’affichent dans la documentation d’Adobe Commerce :

>[!BEGINSHADEBOX]

![info](../cloud-service/assets/Smock_InfoOutline_18_N.svg) Les badges décrits ici s’appliquent spécifiquement à la documentation d’Adobe Commerce. Ils ne représentent pas la manière dont les badges sont utilisés dans la documentation pour d’autres produits Adobe Experience Cloud.

>[!ENDSHADEBOX]

#### [!BADGE SaaS uniquement]{type=Positive tooltip="S’applique uniquement aux projets Adobe Commerce as a Cloud Service et Adobe Commerce Optimizer (infrastructure SaaS gérée par Adobe)."}

Ce badge identifie uniquement la documentation pour les projets [Adobe Commerce as a Cloud Service](../cloud-service/overview.md) et [Adobe Commerce Optimizer](../optimizer/overview.md). Ces projets s’exécutent sur une plateforme SaaS entièrement gérée, avec Adobe qui gère les mises à jour, la sécurité et l’évolutivité afin que les clients puissent se concentrer sur leur activité.

#### [!BADGE PaaS uniquement]{type=Informative tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}

Ce badge identifie uniquement la documentation relative à [Adobe Commerce sur le cloud](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/overview) et aux projets On-premise. Les projets Adobe Commerce on Cloud sont hébergés sur une solution PaaS (platform-as-a-service) native cloud entièrement gérée avec toutes les fonctionnalités principales d’Adobe Commerce dans un environnement préconfiguré. Les projets sur site sont hébergés sur une infrastructure gérée par le client.

>[!NOTE]
>
>Sauf indication contraire, cette définition inclut également les projets auto-hébergés basés sur la base de code Magento Open Source.

#### [!BADGE Feuille de route]{type=Neutral tooltip="Prochainement"}

Ce badge identifie la documentation des fonctionnalités prévues pour une version ultérieure. Ces fonctionnalités sont actuellement en phase de développement ou de planification et ne sont pas encore disponibles pour une utilisation générale. Le badge de la feuille de route permet aux clients de comprendre les fonctionnalités à venir et de planifier en conséquence les implémentations futures.

### Règles

Utilisez ces règles pour comprendre le contenu qui s’applique à chaque solution Adobe Commerce :

- **Badges au niveau de la page** : ces badges sont affichés en haut d’une page (au-dessus du titre de la page). Elles indiquent que le contenu _all_ de la page s’applique uniquement à la solution spécifiée.

- **Badges de niveau section** : ces badges s’affichent immédiatement sous tous les autres en-têtes d’une page (à l’exception du titre de la page). Elles indiquent que le contenu de cette section s’applique uniquement à la solution spécifiée.

- **Badges intégrés** : ces badges s’affichent dans tous les éléments de page qui ne sont pas des en-têtes, tels que les tableaux, les paragraphes et les listes. Elles indiquent que le contenu de cet élément s’applique uniquement à la solution spécifiée.

>[!NOTE]
>
>Les badges sont conçus pour s’exclure mutuellement. Cela signifie que vous ne verrez pas plus d’un badge au niveau de la page ou de la section sur la même page ou section. Cependant, plusieurs badges intégrés sur la même page ou dans la même section sont possibles.
