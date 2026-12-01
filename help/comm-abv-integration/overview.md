---
title: Intégrer des catalogues Commerce à [!DNL Adobe Brand Visibility]
description: Découvrez comment la connexion d’un catalogue d’Adobe Commerce, de Adobe Commerce Optimizer ou de commerce tiers à [!DNL Adobe Brand Visibility] aide les assistants d’IA à rechercher, comprendre et recommander vos produits.
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# Intégrer des catalogues commerciaux à [!DNL Adobe Brand Visibility]

[!DNL Adobe Brand Visibility] est une solution d’entreprise qui aide les marques à surveiller, analyser et optimiser l’affichage de leur contenu dans les réponses des grands modèles de langage (LLM) et des assistants d’IA. Comme les acheteurs utilisent de plus en plus les outils d&#39;IA pour rechercher et découvrir des produits, [!DNL Adobe Brand Visibility] permet de s&#39;assurer que votre marque et votre catalogue sont cités avec précision et affichés dans leur contexte.

La connexion d’un catalogue de commerce permet à [!DNL Adobe Brand Visibility] de passer d’informations générales sur le contenu à **des recommandations tenant compte du catalogue**. Vous pouvez :

- **Identifiez** les écarts et les incohérences dans les données de catalogue, telles que les titres, les descriptions et les attributs structurés, qui affectent la manière dont les gestionnaires de long terme interprètent vos produits.
- **L&#39;examen** a suggéré des améliorations avec le contexte connexe, y compris les justifications et les comparaisons avant et après.
- **Déployez les optimisations approuvées** dans votre catalogue et votre storefront, et annulez-les si nécessaire.

Votre catalogue reste la source de vérité. Vous examinez et approuvez chaque suggestion avant sa mise en ligne.

>[!NOTE]
>
>Ce guide couvre le côté Commerce de l’intégration. Pour obtenir des informations générales sur [!DNL Adobe Brand Visibility], consultez la [[!DNL Adobe Brand Visibility] documentation](https://experienceleague.adobe.com/en/docs/brand-visibility/using/home).

## À qui s’adresse ce guide {#who-this-is-for}

- **Les spécialistes du marketing et du marchandisage numériques** qui souhaitent que les données sur les produits soient exactes et cohérentes dans les réponses générées par l’IA et qui ont besoin d’un moyen contrôlé d’améliorer la copie de catalogue à grande échelle.
- **Administrateurs Commerce** qui possèdent l’intégrité du catalogue, les processus d’administration et les intégrations (API, CSV, PIM) qui alimentent les attributs de produit.
- **Développeurs** qui créent les intégrations d’ingestion et de synchronisation requises pour une plateforme commerciale tierce.

## Types d’enrichissement {#enrichment-types}

L’intégration offre deux types d’optimisation. Pour plus d’informations, consultez la [présentation de l’enrichissement](enrich-products/overview.md).

| | Enrichissement du catalogue de produits | Enrichissement de la page des détails du produit (PDP) |
| --- | --- | --- |
| Changements | Noms et descriptions des produits | Version de la page produit orientée IA avec des données de produit structurées |
| Qui le voit ? | Tout le monde, sur chaque canal qui utilise votre catalogue | Agents d’IA uniquement. Les acheteurs ne voient pas les modifications apportées à vos pages. |
| Comment est-il délivré ? | Ecrit dans votre catalogue (voir le tableau ci-dessous) | [Optimiser sur Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview), à la périphérie du réseau de diffusion de contenu (CDN) |

## Sources de catalogue prises en charge {#supported-sources}

La façon dont l’enrichissement de **catalogue** approuvé atteint votre catalogue dépend de l’emplacement de gestion de votre catalogue. L’enrichissement PDP fonctionne de la même manière pour chaque source.

| Source du catalogue | Où va l’enrichissement de catalogue approuvé | Guide de connexion |
| --- | --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, ou [!DNL Adobe Commerce as a Cloud Service] | Appliqué aux champs de produit dans le catalogue [!DNL Adobe Commerce]. Les utilisateurs administrateurs peuvent remplacer les valeurs enrichies. | [Connecter un [!DNL Adobe Commerce] catalogue](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] (y compris découplé) | Stocké dans [!DNL Adobe Commerce Optimizer] en tant que couche de catalogue nommée [!DNL Adobe Brand Visibility]. Le catalogue de base est inchangé. | [Connecter un [!DNL Adobe Commerce Optimizer] catalogue](connect-to-abv/optimizer.md) |
| Plateforme commerciale tierce, telle que [!DNL Salesforce B2C Commerce] ou [!DNL SAP Commerce] | Stocké dans [!DNL Adobe Commerce Optimizer] en tant que calque. Votre intégration de synchronisation vers l’arrière récupère les valeurs et les écrit sur votre plateforme. | [Fonctionnement de l’intégration tierce](connect-to-abv/third-party/overview.md) |

## Flux de données {#data-flow}

![Présentation de l’intégration](./assets/abv-integration-overview.png)

| Direction | Ce qui bouge |
| --- | --- |
| **Catalogue externe vers[!DNL Adobe Brand Visibility]** | Votre catalogue connecté fournit des données de produit et d’URL que [!DNL Adobe Brand Visibility] utilise pour générer des opportunités et des suggestions. |
| **[!DNL Adobe Brand Visibility]au catalogue et au storefront** | L’enrichissement de catalogue approuvé est écrit comme décrit dans [Sources de catalogue prises en charge](#supported-sources). L’enrichissement PDP approuvé est fourni aux agents d’IA sur le storefront via l’option Optimiser sur Edge. |

## Prise en main {#get-started}

1. Vérifiez les [conditions préalables](prerequisites.md).
1. [Choisissez un chemin de connexion](connect-to-abv/overview.md) et connectez votre catalogue.
1. [Examinez et déployez les opportunités d’enrichissement](enrich-products/overview.md).

## Rubriques connexes {#related-topics}

- [Limites et limites](boundaries-limits.md)
- [Notes de mise à jour](release-notes.md)
