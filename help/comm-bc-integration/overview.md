---
title: Présentation De L’Intégration [!DNL Adobe Brand Concierge]
description: Découvrez comment [!DNL Adobe Brand Concierge] utilise le serveur Shopper MCP pour intégrer votre catalogue [!DNL Adobe Commerce] dans la découverte et la comparaison de produits conversationnels.
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# Présentation de l’intégration [!DNL Adobe Brand Concierge]

[!DNL Adobe Brand Concierge] est une application Adobe permettant de créer des expériences de conversation sur la marque de votre site web. Les acheteurs posent des questions en langage naturel et [!DNL Adobe Brand Concierge] y répond avec le contenu et les produits de votre marque. Pour plus d’informations, consultez la [[!DNL Adobe Brand Concierge] documentation](https://experienceleague.adobe.com/en/docs/brand-concierge/content/home).

[!DNL Adobe Commerce] s&#39;intègre à [!DNL Adobe Brand Concierge] pour :

- Mettez à disposition des catalogues de produits complexes et volumineux pour une découverte et un engagement personnalisés.
- Fournissez des données de prix et d’inventaire précises en temps réel afin que les acheteurs puissent prendre des décisions d’achat éclairées.
- Effectuez une conversion fluide avec la récupération en contexte ([à venir](#upcoming)).
- Fidélisez-vous à la marque à long terme grâce à l’assistance après achat et aux recommandations futures ([à venir](#upcoming)).

Grâce à cette intégration, les acheteurs peuvent rechercher des produits dans votre catalogue et les comparer dans la conversation, à l’aide de vos données de produits en direct.

>[!IMPORTANT]
>
>L’interface utilisateur du compositeur [!DNL Adobe Brand Concierge] ne peut configurer la connexion que pour [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site. Si vous utilisez [!DNL Adobe Commerce as a Cloud Service] ou [!DNL Adobe Commerce Optimizer], ne configurez pas la connexion vous-même. Contactez votre gestionnaire de compte [!DNL Adobe Commerce] et l’équipe d’implémentation d’Adobe configurera la connexion pour vous.

## Fonctionnement de l’intégration {#how-it-works}

[!DNL Adobe Brand Concierge] se connecte à [!DNL Adobe Commerce] via [Shopper MCP Server](/help/shopper-mcp/overview.md). Brand Concierge utilise les outils MCP (Model Context Protocol) du serveur pour récupérer les données du catalogue. Il n’appelle pas directement les API REST ou GraphQL sous-jacentes.

[!DNL Adobe Brand Concierge] organise ce que son agent peut faire en *compétences*. Chaque compétence Commerce utilise un ou plusieurs outils de serveur Shopper MCP.

![[!DNL Adobe Commerce] se connecte à [!DNL Adobe Brand Concierge] via le serveur MCP Shopper](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## Compétences disponibles {#skills}

| Compétence | Ce qu’il fait pour les acheteurs | Outils de serveur MCP Shopper |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Recherche les produits par mot-clé ou attribut, recherche les variantes et renvoie les détails complets d’un produit. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Compare deux produits ou plus côte à côte. | `product_data` |

La découverte de catalogue utilise des outils de recherche. Par conséquent, [!DNL Live Search] doit être configuré. Consultez les [conditions préalables requises pour Shopper MCP Server](/help/shopper-mcp/prerequisites.md#live-search).

La compétence Découverte de catalogue utilise des outils de recherche pour rechercher des produits dans votre catalogue Commerce. Ces outils reposent sur [!DNL Live Search], qui doit être configuré avant que vous n’utilisiez la compétence. Consultez les [conditions préalables requises pour Shopper MCP Server](/help/shopper-mcp/prerequisites.md#live-search).

## Fonctionnalités à venir {#upcoming}

Adobe prévoit d’ajouter ces fonctionnalités à l’intégration de Commerce pour [!DNL Adobe Brand Concierge] :

- Panier et passage en caisse dans la conversation
- Assistance après achat
- Recommandations de produit

Pour l’instant, les acheteurs effectuent leurs achats sur votre storefront. Lorsqu&#39;ils sont prêts à acheter, [!DNL Adobe Brand Concierge] les lie à la page produit, où ils peuvent ajouter l&#39;article à leur panier et passer en caisse.

## Étape suivante {#next-step}

[Se connecter [!DNL Adobe Brand Concierge] à Commerce](connect.md)
