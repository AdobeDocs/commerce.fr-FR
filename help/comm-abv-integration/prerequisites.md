---
title: Conditions préalables pour l'intégration [!DNL Adobe Brand Visibility]
description: Examinez les exigences en matière d’accès, d’environnement et de storefront pour connecter un catalogue de commerce à [!DNL Adobe Brand Visibility].
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# Conditions préalables pour l&#39;intégration [!DNL Adobe Brand Visibility]

Confirmez ces exigences avant de connecter un catalogue. Pour accéder à l’intégration du catalogue de commerce, contactez votre gestionnaire de compte technique.

## Toutes les sources de catalogue {#all-sources}

- **Approvisionnement :** votre organisation a reçu les privilèges d&#39;accès pour [!DNL Adobe Brand Visibility] et vous êtes autorisé à gérer les connexions de marque.
- **Portée :** Vous savez quel affichage de marque et de magasin se connecter, y compris l’URL du storefront et tout paramètre régional ou préfixe de chemin d’accès.
- **Environnement :** vous savez si vous configurez un sandbox ou un environnement de production. Ne connectez pas les projets sandbox aux données Commerce de production, sauf si cela est intentionnel.
- **Rôles :** les rôles utilisateur dans [!DNL Adobe Experience Cloud] et Commerce donnent aux personnes qui approuvent les déploiements les autorisations dont elles ont besoin dans les deux systèmes.
- **Explorabilité :** les robots orientés LLM et agentic peuvent explorer aux URL de storefront que vous souhaitez analyser. Les règles robotisées, l’authentification, le blocage géographique et une personnalisation poussée peuvent réduire la couverture. Voir [Limites et limites](boundaries-limits.md#crawling).

## Exigences spécifiques à Source {#source-specific}

| Source du catalogue | Exigences supplémentaires |
| --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, ou [!DNL Adobe Commerce as a Cloud Service] | Les services Commerce requis et la connectivité du catalogue sont activés et sains. Un administrateur Commerce peut fournir l’identifiant d’environnement, le site web, les codes d’affichage de magasin et de magasin, ainsi qu’une clé API. |
| [!DNL Adobe Commerce Optimizer] | Le catalogue est disponible et synchronisé dans [!DNL Adobe Commerce Optimizer]. Votre gestionnaire de compte technique est disponible pour établir la connexion du client. |
| Plateforme commerciale tierce | Un client [!DNL Adobe Commerce Optimizer], un projet [!DNL Adobe Developer Console] et les services d’API requis. Voir les [conditions préalables tierces](connect-to-abv/third-party/overview.md#prerequisites). |

## Étape suivante {#next-step}

[Choisissez un chemin de connexion](connect-to-abv/overview.md).
