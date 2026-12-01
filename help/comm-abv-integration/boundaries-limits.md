---
title: Limites et limites
description: Découvrez ce que l’intégration [!DNL Adobe Brand Visibility] automatise pour chaque source de catalogue, où votre équipe reste responsable et ce qui limite la couverture.
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# Limites et limites

Utilisez cette page pour comprendre ce que l&#39;intégration [!DNL Adobe Brand Visibility] automatise et où votre équipe reste responsable.

## Ce qu’Adobe modifie et ne modifie pas {#responsibilities}

| Source du catalogue | Handles Adobe | Votre équipe gère |
| --- | --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, ou [!DNL Adobe Commerce as a Cloud Service] | Applique l’enrichissement de catalogue approuvé aux champs de produit. | La résolution des conflits avec d’autres processus d’ingestion. Voir [Remplacements et ingestion de catalogue](enrich-products/enrich-product-catalog.md#overrides-ingestion). |
| [!DNL Adobe Commerce Optimizer] | Stocke l’enrichissement de catalogue approuvé sous forme de calque. Le catalogue de base est inchangé. | Configuration des vues de catalogue qui incluent la couche [!DNL Adobe Brand Visibility]. |
| Plateforme commerciale tierce | Stocke l&#39;enrichissement de catalogue approuvé dans [!DNL Adobe Commerce Optimizer] et émet des événements de mise à jour. Adobe n’écrit jamais directement sur votre plateforme. | Ingestion du catalogue dans [!DNL Adobe Commerce Optimizer] et création de l’intégration de synchronisation qui décide de ce qui est écrit, quand et dans quels champs. |

Pour chaque source, l’enrichissement PDP est fourni uniquement aux agents d’IA en périphérie du réseau CDN et ne modifie pas votre catalogue, le code du storefront ou le serveur principal de Commerce.

## Explorer et lisibilité des robots {#crawling}

Les informations de catalogue et de PDP supposent que les robots pertinents pour LLM peuvent accéder aux URL qui vous intéressent et que les pages sont structurées de sorte que l’analyse automatisée soit fiable. Ces facteurs peuvent réduire la couverture :

- Des règles robots qui bloquent les robots d&#39;exploration d’IA
- Murs d’authentification ou de connexion
- Blocage géographique
- Personnalisation poussée

## Échelle {#scale-limits}

Des catalogues volumineux et un nombre d’URL élevé peuvent exercer une pression sur l’explore, l’analyse et le déploiement Edge.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## Rubriques connexes {#related-topics}

- [Présentation de l’intégration](overview.md)
- [Conditions préalables](prerequisites.md)
- [Présentation de l’enrichissement](enrich-products/overview.md)
