---
title: Installation du module d’activation du catalogue Shopper MCP
description: Installez le module d'activation du catalogue Shopper MCP sur [!DNL Adobe Commerce] sur l'infrastructure cloud ou sur site pour exporter les données de catalogue pour le serveur Shopper MCP.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# Installation du module d’activation du catalogue MCP Shopper

Le module d&#39;activation du catalogue Shopper MCP est un moyen facultatif pour [!DNL Adobe Commerce] sur les déploiements d&#39;infrastructure cloud ou sur site de rendre les données de catalogue disponibles pour le serveur Shopper MCP. Il exporte les données de catalogue de votre instance Commerce vers les services SaaS [!DNL Adobe Commerce]. Si vous utilisez déjà [!DNL Catalog Service], vous n&#39;avez pas besoin de ce module.

Le module fournit uniquement des données de catalogue. Il ne configure ni [!DNL Live Search] ni [!DNL Product Recommendations]. Voir [Configurer les services dont vous avez besoin](prerequisites.md#services).

## Avant de commencer {#before-you-begin}

- Vérifiez que votre entreprise approuve le partage d’informations de catalogue, notamment les produits, les attributs, les prix et les catégories, avec les services SaaS d’Adobe.
- Vérifiez que les tâches cron et les indexeurs sont en cours d’exécution.

## Installation du module {#install}

1. Ajoutez et installez le module :

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Configurez les clés de l’API Commerce Services Connector .

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. Démarrez la synchronisation initiale du catalogue :

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

La synchronisation initiale peut prendre entre 30 minutes et plusieurs heures, selon la taille et la complexité du catalogue.

Pour plus d&#39;informations sur la façon dont le module gère les types de produits personnalisés, consultez [Prise en charge des types de produits personnalisés dans l&#39;exportation des données du catalogue SaaS](/help/data-export/custom-product-types.md).

## Étape suivante {#next-step}

[Se connecter au serveur MCP Shopper](connect.md)
