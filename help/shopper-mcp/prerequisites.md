---
title: Conditions préalables pour Shopper MCP Server
description: Examinez les services Commerce, les données de catalogue et les conditions d’accès requises pour connecter votre déploiement [!DNL Adobe Commerce] à Shopper MCP Server.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# Conditions préalables

Le serveur MCP Shopper répond aux demandes avec les services Commerce, tels que les services de catalogue, de recherche et de recommandations. Les services que vous configurez et la manière dont ils le sont dépendent de votre déploiement. Pour chaque déploiement d’, les services dont vos cas d’utilisation ont besoin doivent être configurés et en cours d’utilisation. L’installation ou l’inclusion d’un service ne suffit pas.

Effectuez les étapes suivantes dans l’ordre.

## Étape 1 : identifier votre type de déploiement {#deployment}

| Déploiement | Services Commerce | Ce que vous avez configuré |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Inclus | Ignorer [Étape 2](#catalog-data). [Configurez les services](#services) dont vos cas d’utilisation ont besoin. |
| [!DNL Adobe Commerce Optimizer] | Inclus | Ignorer [Étape 2](#catalog-data). [Configurez les services](#services) dont vos cas d’utilisation ont besoin. |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site | Installé séparément | [Rendez les données du catalogue disponibles](#catalog-data), puis [configurez les services](#services) dont vos cas d’utilisation ont besoin. |

## Étape 2 : rendre les données du catalogue disponibles {#catalog-data}

Cette étape s&#39;applique uniquement à [!DNL Adobe Commerce] sur l&#39;infrastructure cloud ou sur site. Choisir une option :

| Option | Quand l’utiliser |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Vous utilisez déjà [!DNL Catalog Service] ou envisagez d&#39;en utiliser un. |
| [Module d&#39;activation du catalogue Shopper MCP](install-enablement-module.md) | Vous souhaitez exporter des données de catalogue vers les services SaaS [!DNL Adobe Commerce] sans configurer [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>Le module d’activation du catalogue Shopper MCP partage des informations de catalogue, notamment les produits, les attributs, les prix et les catégories, avec les services SaaS d’Adobe. Avant de l’installer, vérifiez que votre organisation approuve ce partage de données.

## Étape 3 : configurer les services dont vous avez besoin {#services}

Demandez à votre administrateur Commerce de configurer chaque service dont vos cas d’utilisation ont besoin :

| Service | Ce qu’il active | Utilisé par |
| --- | --- | --- |
| Données de catalogue : [[!DNL Catalog Service]](/help/catalog-service/overview.md) ou le [module d’activation du catalogue MCP Shopper](#catalog-data) ([!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site). Inclus dans [!DNL Adobe Commerce as a Cloud Service] et [!DNL Adobe Commerce Optimizer]. | Données de produit, de catégorie et de variante | Tous les outils de découverte de produits |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce]) ou [Découverte de produits](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Recherche de produits, facettes de recherche et recherche par catégorie | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. Voir [Étape 4](#live-search). |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce]) ou [Recommendations](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Recommandations de produit | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ([!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, [!DNL Adobe Commerce as a Cloud Service]) | Paiements par portefeuille, par exemple [!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. Voir [Configurer [!DNL Google Pay]](payments-integration.md). |

## Étape 4 : Configurer la recherche {#live-search}

Le comportement des outils de recherche dépend de votre configuration de recherche :

| Votre configuration de recherche | Résultat |
| --- | --- |
| [!DNL Live Search] ou la découverte de produit est configurée | Le serveur MCP Shopper utilise votre configuration de recherche, y compris les facettes, le classement et les règles de marchandisage. Les agents d’IA renvoient les mêmes résultats que ceux affichés sur votre vitrine pour les acheteurs. |
| Aucun service de recherche n’est configuré. | Le serveur MCP Shopper retourne à une recherche de base. Les résultats peuvent différer de votre storefront. |
| Vous utilisez un autre moteur de recherche, tel que [!DNL Algolia] | Vous n&#39;avez pas besoin de configurer [!DNL Live Search]. Insérez les API de votre fournisseur dans le serveur de MCP Shopper avec [outils personnalisés](custom-tools/create-server.md), qui sont en [accès anticipé](early-access.md). |

Pour des résultats cohérents, configurez [!DNL Live Search] dans l’administrateur Commerce même si votre storefront ne l’utilise pas.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## Étape 5 (facultatif) : installer le module d’activation de l’authentification Shopper MCP {#authentication}

Installez ce module uniquement si les agents doivent agir pour les acheteurs connectés, par exemple pour un passage en caisse authentifié, et uniquement sur [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site. Le module ne fournit pas de données de catalogue. Voir [Lorsque vous avez besoin de ce module](authentication/install-module.md#when-needed).

- [!DNL Adobe Commerce as a Cloud Service] inclut les fonctionnalités du module. Accédez à [Configurer l’authentification de l’acheteur](authentication.md).
- [!DNL Adobe Commerce Optimizer] n&#39;utilise pas le module. Voir [Configurer l’authentification de l’acheteur pour Adobe Commerce Optimizer](authentication/aco-merchant.md).

## Obtenir l’accès {#request-access}

La découverte de produits et la gestion des paniers sont généralement disponibles. Des outils de paiement et personnalisés sont disponibles pour les clients participant au programme d’accès anticipé. Pour rejoindre, voir [Accès anticipé](early-access.md).

Adobe attribue un point d’entrée et des détails de connexion pour votre client et votre environnement. Pour les obtenir, contactez votre représentant [!DNL Adobe Commerce]. Effectuez des tests dans un environnement hors production avant d’utiliser la production.

## Étapes suivantes {#next-step}

| Déploiement | Étape suivante |
| --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site | Si vous avez choisi le module à l’étape 2, [installez le module d’activation du catalogue Shopper MCP](install-enablement-module.md). Pour les acheteurs connectés, [installez le module d’activation de l’authentification MCP des acheteurs](authentication/install-module.md). Ensuite, [connectez-vous au serveur MCP de l&#39;acheteur](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | Pour les acheteurs connectés, [configurez l&#39;authentification des acheteurs](authentication.md). Ensuite, [connectez-vous au serveur MCP de l&#39;acheteur](connect.md). |
| [!DNL Adobe Commerce Optimizer] | [Se connecter au serveur MCP de l&#39;acheteur](connect.md). |
