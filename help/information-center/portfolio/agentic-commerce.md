---
title: Fonctionnalités d’Agentic Commerce
description: Explorez les fonctionnalités de commerce agentic [!DNL Adobe Commerce] pour la découverte de produits par IA, l’achat conversationnel, l’enrichissement des données de produits et la visibilité des marques.
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Fonctionnalités de commerce d’agence

Le commerce avec les agences utilise des agents d’IA pour aider les acheteurs à découvrir et à évaluer les produits et à passer à un achat. Les acheteurs peuvent déléguer des parties d’une tâche et prendre le contrôle lorsqu’ils doivent prendre une décision. Les fonctionnalités [!DNL Adobe Commerce] prennent en charge différentes parties de ce parcours par le biais de connexions d&#39;agent, d&#39;achats conversationnels, d&#39;enrichissement des données de produit et de visibilité des marques. Les actions disponibles dépendent du produit et du déploiement.

## Connecter des agents AI

Le serveur MCP Shopper [!DNL Adobe Commerce], basé sur le protocole MCP (Model Context Protocol), expose les fonctions de catalogue et de storefront [!DNL Adobe Commerce] en tant qu’outils pour les clients d’IA compatibles. Les agents peuvent utiliser ces outils pour rechercher des produits, récupérer les détails des produits et gérer les paniers lorsqu’ils sont pris en charge. Cela permet aux clients d&#39;utiliser [!DNL Adobe Commerce] sans appeler directement ses API REST ou GraphQL. Les outils disponibles dépendent du déploiement et de la configuration du client.

En savoir plus sur le serveur [Shopper MCP](../../shopper-mcp/overview.md).

## Prise en charge des achats conversationnels

[!DNL Brand Concierge] peut utiliser les outils du serveur Shopper MCP pour la découverte et la comparaison de produits. L&#39;ingestion du catalogue met les informations sur les produits à la disposition de [!DNL Brand Concierge], tandis que le serveur Shopper MCP fournit des outils pour rechercher le catalogue et récupérer les détails des produits. Dans l’intégration [!DNL Adobe Commerce] actuelle, les acheteurs continuent vers le storefront pour ajouter des produits à un panier et terminer le passage en caisse.

En savoir plus sur l&#39;intégration de [[!DNL Brand Concierge] à Commerce](../../comm-bc-integration/overview.md).

## Améliorer la visibilité des marques

[!DNL AI Product Discovery] est une fonctionnalité native de [!DNL Adobe Commerce] qui enrichit les informations produit pour la découverte d’IA. L’enrichissement de la page Détails du produit (PDP) prépare des faits produits structurés, tels que les attributs, les variantes, les options, les relations entre les catégories, le prix et la disponibilité, pour les robots d&#39;exploration d’IA. Il utilise [!DNL Optimize at Edge] sans modifier le storefront face à l’acheteur. L’enrichissement du catalogue améliore les noms et descriptions des produits pour s’aligner sur les intentions des acheteurs. Les commerçants peuvent examiner et approuver les suggestions avant de les appliquer au catalogue [!DNL Adobe Commerce], et les règles de gouvernance de marque peuvent guider la copie suggérée. En savoir plus sur [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/guide-overview).

[!DNL Adobe Brand Visibility] est une intégration de à [!DNL Adobe Commerce] qui aide les commerçants à examiner les opportunités de visibilité de la marque et des produits à travers les expériences de découverte de l’IA. L’intégration varie en fonction de l’architecture du catalogue. Les commerçants peuvent connecter directement un catalogue [!DNL Adobe Commerce] ou utiliser [!DNL Adobe Commerce Optimizer] comme intermédiaire pour des catalogues tiers. En savoir plus sur l&#39;intégration de [[!DNL Adobe Brand Visibility] à Commerce](../../comm-abv-integration/overview.md).

## Adaptation des fonctionnalités

Ces fonctionnalités prennent en charge différentes étapes du parcours client. La découverte de produits par IA et [!DNL Adobe Brand Visibility] aident les commerçants à préparer des informations sur les produits et à améliorer la visibilité des produits dans les expériences de découverte par IA. Le serveur MCP Shopper expose les fonctions [!DNL Adobe Commerce] prises en charge aux agents, et [!DNL Brand Concierge] utilise les données de produit et les outils du serveur MCP Shopper pour prendre en charge la découverte de produits par conversation. Ensemble, ils prennent en charge la découverte et l’engagement pour aider les clients à trouver et à acheter des produits sur votre storefront.

Pour des conseils d’architecture plus larges, consultez [Concevoir une plateforme commerciale pour les acheteurs et les agents d’IA](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md).
