---
title: Enrichissement du catalogue de produits
description: Découvrez comment [!DNL Adobe Brand Visibility] enrichit les noms et les descriptions des produits, comment vérifier les mises à jour de votre catalogue et comment d’autres processus d’ingestion interagissent avec celles-ci.
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# Enrichissement du catalogue de produits

L’opportunité d’enrichissement du catalogue de produits permet de trouver des produits dont les noms et descriptions sont trop génériques, trop techniques ou trop ambigus pour que les modèles de langage de grande taille (LLM) puissent les interpréter. [!DNL Adobe Brand Visibility] utilise vos données de catalogue connectées pour générer des suggestions plus claires et riches en intentions.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

Pour consulter et déployer des suggestions, voir [Enrichissement du catalogue de produits](https://experienceleague.adobe.com/fr/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) dans la documentation [!DNL Adobe Brand Visibility]. Cette page explique ce qui se passe dans votre catalogue après le déploiement.

## Emplacement de l’enrichissement déployé {#where-enrichment-goes}

| Source du catalogue | Résultat |
| --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, ou [!DNL Adobe Commerce as a Cloud Service] | Le nom et la description enrichis sont appliqués au produit dans le catalogue [!DNL Adobe Commerce]. |
| [!DNL Adobe Commerce Optimizer] | Les valeurs enrichies sont stockées dans la couche [!DNL Adobe Brand Visibility]. Le catalogue de base est inchangé. |
| Plateforme commerciale tierce | Les valeurs enrichies sont stockées dans la couche [!DNL Adobe Brand Visibility] dans [!DNL Adobe Commerce Optimizer]. Votre intégration [sync-back](../connect-to-abv/third-party/sync-back.md) les écrit sur votre plateforme. |

## Vérifier les mises à jour du catalogue {#verify-catalog-updates}

Après avoir déployé un enrichissement dans [!DNL Adobe Brand Visibility], vérifiez le produit dans votre catalogue.

### Catalogue [!DNL Adobe Commerce] {#verify-commerce}

Ces étapes s’appliquent à [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site et à [!DNL Adobe Commerce as a Cloud Service].

1. Connectez-vous à l’administrateur [!DNL Adobe Commerce].
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Recherchez le SKU à l’aide de filtres et du sélecteur d’affichage de la boutique selon les besoins.
1. Ouvrez le produit en mode d’édition.

   Le formulaire de produit affiche le nom du produit enrichi.

   Champ ![Nom du produit après [!DNL Adobe Brand Visibility] enrichissement](../assets/abv-admin-name.png)

1. Développez **[!UICONTROL Content]** et recherchez le champ de description.

   Si vous avez déployé des modifications de description, la description enrichie s’affiche.

   Champ de description ![après l’enrichissement [!DNL Adobe Brand Visibility]](../assets/abv-admin-description.png)

Pour conserver une valeur saisie manuellement au lieu de l’enrichissement, sélectionnez **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** ou **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

Lisez le produit via une vue de catalogue qui inclut la couche [!DNL Adobe Brand Visibility]. La réponse renvoie le catalogue de base avec le nom enrichi et la description fusionnés. Pour obtenir un exemple de requête, consultez [Lire le produit enrichi](../connect-to-abv/third-party/sync-back.md#build-sync-back-app).

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### Plateforme commerciale tierce {#verify-third-party}

1. Vérifiez les valeurs enrichies dans [!DNL Adobe Commerce Optimizer], comme décrit dans la section précédente.
1. Vérifiez que votre intégration de synchronisation a reçu l’événement de catalogue et a écrit les valeurs enrichies dans le champ que vous avez choisi sur votre plateforme.

### Storefront {#verify-storefront}

Recherchez le SKU sur votre storefront et ouvrez sa page des détails du produit. Vérifiez que le nom et la description correspondent à l’enrichissement approuvé. Vérifiez également les canaux en aval qui utilisent les mêmes champs de catalogue.

## Restaurer un enrichissement {#rollback}

Annulez l’enrichissement dans [!DNL Adobe Brand Visibility].

- **[!DNL Adobe Commerce Optimizer]et tiers :** [!DNL Adobe Commerce Optimizer] supprime la valeur de calque, de sorte que la vue catalogue renvoie la valeur de base d’origine. Pour une plateforme tierce, votre intégration de synchronisation réécrit la valeur d’origine. Voir [Gérer la restauration](../connect-to-abv/third-party/sync-back.md#handle-rollback).
- **[!DNL Adobe Commerce]sur l’infrastructure cloud ou sur site, ou [!DNL Adobe Commerce as a Cloud Service] :** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## Remplacements de catalogue et ingestion {#overrides-ingestion}

Pour un catalogue [!DNL Adobe Commerce], d’autres processus, tels que les appels d’API REST, les importations CSV, les flux PIM et les modifications manuelles dans l’administration, peuvent mettre à jour les mêmes champs de produit que [!DNL Adobe Brand Visibility].

| Ce qui se passe | Résultat |
| --- | --- |
| Un processus externe envoie la valeur qui existait **avant le déploiement** | La valeur déployée via [!DNL Adobe Brand Visibility] reste en vigueur. L’opportunité n’est pas rétablie automatiquement. |
| Un processus externe envoie une valeur **new** | [!DNL Adobe Commerce] accepte la nouvelle valeur. [!DNL Adobe Brand Visibility] marque généralement l’opportunité comme **[!UICONTROL Stale]**. |
| Quelqu’un modifie manuellement la valeur dans l’Administration | La valeur Admin est prioritaire. [!DNL Adobe Brand Visibility] marque l’opportunité comme **[!UICONTROL Stale]**. Lorsque l’analyse s’exécute à nouveau, vous pouvez réinitialiser l’opportunité ou accepter une nouvelle suggestion. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## Bonnes pratiques {#best-practices}

- Documentez le système propriétaire des noms et descriptions de produits afin d’éviter tout conflit avec les tâches PIM ou de flux.
- Coordonnez les déploiements en bloc avec les équipes SEO et de marque.
- resynchronisez ou analysez-les après des importations de catalogue majeures afin que les opportunités reflètent le catalogue actuel ;

## Faites un essai dans la démonstration {#demo}

Consultez l’opportunité d’enrichissement du catalogue de produits dans l’[environnement de démonstration de Frescopa](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3).

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
