---
title: 'Étape 1 : ingestion du catalogue'
description: Créez ou déployez une application d’ingestion qui envoie un catalogue commercial tiers à [!DNL Adobe Commerce Optimizer], puis créez une vue de catalogue.
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# Étape 1 : ingestion du catalogue

Créez ou déployez une application d’ingestion dans [!DNL Adobe App Builder] qui lit les données de produit de votre plateforme et les envoie à [!DNL Adobe Commerce Optimizer]. Créez ensuite une vue de catalogue que [!DNL Adobe Brand Visibility] et votre application de synchronisation utilisent pour lire le catalogue.

Avant de commencer, [préparez vos données de catalogue](prepare-catalog-data.md).

![Modèle d’application d’ingestion de catalogue](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## Choisir votre approche {#choose-approach}

| Votre plateforme | Approche |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Utilisez le kit de démarrage SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit)) et la cartouche SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges)), tous deux disponibles sur GitHub. |
| [!DNL SAP Commerce] | Un connecteur préconfiguré est prévu pour début décembre 2026. |
| Toute autre plateforme | Créez votre propre application d’ingestion dans App Builder avec le SDK [!DNL Adobe Commerce Optimizer]. Utilisez le kit de démarrage SFCC comme référence. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## Création d’une application d’ingestion {#build-ingestion-app}

1. **Configurer le SDK.** Utilisez le SDK TypeScript (`@adobe-commerce/aco-ts-sdk`) ou le SDK Java. Configurez le client avec vos informations d’identification, ID client, région et environnement. SDK fournit des méthodes de création, de mise à jour et de suppression pour les produits, les métadonnées des produits, les catégories, les tarifs et les prix.
1. **Mappez vos données.** Mappez les données Platform au schéma [!DNL Adobe Commerce Optimizer], y compris les champs, les attributs personnalisés, les rôles d’image, les variantes et `variantReferenceId`, les itinéraires de catégorie et les paramètres régionaux. Conservez le mappage à un seul endroit dans votre code pour faciliter sa mise à jour.
1. **Envoyer les entités dans l&#39;ordre :** métadonnées d&#39;attribut, catégories, produits, catalogue de prix et prix.
1. **Implémenter des modes de synchronisation.** La plupart des applications d’ingestion en fournissent trois :

   | Mode | Utilisez-le pour |
   | --- | --- |
   | Synchronisation complète | Chargez l’ensemble du catalogue la première fois ou recréez-le. |
   | Synchronisation Delta | Envoyez uniquement les modifications apportées depuis la dernière exécution. Planifiez-la avec un déclencheur d’alarme App Builder, en fonction de la fréquence de modification de votre catalogue. La référence Salesforce s’exécute toutes les heures 15 minutes après l’heure. |
   | Synchronisation à la demande | Envoyez une liste spécifique de SKU à des fins de test et de correctifs. |

1. **Détection des modifications pour la synchronisation delta.** Utilisez les horodatages de la dernière modification, une tâche de suivi des modifications, un fichier d’exportation ou des Webhooks. La référence Salesforce utilise une cartouche qui suit les objets modifiés et les expose par le biais d’une API personnalisée.

## Vérifier l’ingestion {#verify-ingestion}

1. Dans [!DNL Adobe Commerce Optimizer], accédez à **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**.
1. Sélectionnez la source du catalogue (paramètres régionaux) que vous avez envoyée.
1. Vérifiez le nombre total de produits et les produits reçus récemment.
1. Recherchez un SKU et ouvrez ses données JSON pour confirmer que les champs et attributs sont arrivés comme prévu.

## Création d’une vue de catalogue {#create-catalog-view}

Dans l’interface utilisateur [!DNL Adobe Commerce Optimizer], créez une vue de catalogue pour la source de catalogue que vous avez envoyée. Incluez la couche [!DNL Adobe Brand Visibility] afin que la lecture d’un produit dans la vue renvoie le nom et la description enrichis.

Notez l’ID de la vue de catalogue. Vous en avez besoin aux étapes 2 et 3.

## Étape suivante {#next-step}

[Étape 2 : resynchroniser les données enrichies](sync-back.md)
