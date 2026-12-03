---
title: Installation du module d’activation de l’authentification MCP Shopper
description: Installez le module d’activation de l’authentification Shopper MCP sur [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site pour ajouter le serveur OAuth 2.0 et enregistrer votre boutique auprès du serveur Shopper MCP.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# Installation du module d’activation de l’authentification MCP Shopper

[!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}

Le module d’activation de l’authentification Shopper MCP ajoute le serveur OAuth 2.0 [!DNL Adobe Commerce] qui permet aux acheteurs de se connecter à partir d’un agent d’IA et d’enregistrer votre boutique auprès du serveur Shopper MCP. Il s’agit de la première étape de la [configuration de l’authentification de l’acheteur](../authentication.md).

## Quand avez-vous besoin de ce module {#when-needed}

| Vous souhaitez que les agents | Module nécessaire ? |
| --- | --- |
| Rechercher, parcourir et comparer des produits | Non |
| Gérer un panier d’invités | Non |
| Lire ou mettre à jour le panier, les commandes, les adresses, le profil ou la liste de souhaits d’un acheteur connecté | Oui, sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site |

Le module ne fournit pas de données de catalogue. Voir les [conditions préalables](../prerequisites.md#catalog-data).

[!DNL Adobe Commerce as a Cloud Service] inclut ces fonctionnalités, vous n’avez donc pas besoin d’y installer le module.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## Avant de commencer {#before-you-begin}

- Remplissez les [conditions préalables](../prerequisites.md).
- Configurez les clés de l’API Commerce Services Connector pour l’environnement de production ou de sandbox auquel vous souhaitez vous connecter. Voir [Commerce Services Connector](https://experienceleague.adobe.com/en/docs/commerce/user-guides/integration-services/saas).

## Installation du module {#install}

1. Ajoutez le module . Il installe également le serveur OAuth 2.0 [!DNL Adobe Commerce] (`adobe-commerce/module-oauth2-server`) :

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. En mode de production, compilez le code et déployez du contenu statique.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

Le serveur OAuth 2.0 est actif dès que le module est installé.

## Étape suivante {#next-step}

[Configurer l’authentification de l’acheteur](../authentication.md)
