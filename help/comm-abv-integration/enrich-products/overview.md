---
title: Présentation de l’enrichissement
description: Découvrez comment trouver des opportunités Commerce dans [!DNL Adobe Brand Visibility], lire leurs mesures et états de suggestion, et comparer l’enrichissement du catalogue de produits et des pages de détails des produits.
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# Présentation de l’enrichissement

Après [connexion d’un catalogue de commerce](../connect-to-abv/overview.md), [!DNL Adobe Brand Visibility] offre deux opportunités Commerce :

| Opportunité | Ce qu&#39;il fait | Où vont les modifications approuvées |
| --- | --- | --- |
| [Enrichissement du catalogue de produits](enrich-product-catalog.md) | Suggère des noms et des descriptions de produits plus clairs lorsque la copie est mince, vague ou incohérente. | Votre catalogue. La destination dépend de votre [source de catalogue](../overview.md#supported-sources). |
| [Enrichissement de la page des détails du produit](enrich-product-detail-pages.md) | Identifie les détails du produit auxquels les agents d’IA ne peuvent pas accéder sur le storefront. | Diffusé aux agents d’IA à la périphérie du réseau CDN via [Optimiser sur Edge](https://experienceleague.adobe.com/fr/docs/brand-visibility/using/resources/optimize-at-edge/overview). La vitrine donnant sur les clients est inchangée. |

## Opportunités Commerce ouvertes {#open-opportunities}

1. Dans le rail de gauche de [!DNL Adobe Brand Visibility], cliquez sur **[!UICONTROL Opportunities]**.
1. Cliquez sur **[!UICONTROL Commerce Opportunity]**.
1. Sélectionnez **[!UICONTROL Product Catalog Enrichment]** ou **[!UICONTROL Product Detail Page Enrichment]**.

![Filtrage et types d’optimisation des opportunités Commerce](../assets/abv-opportunities.png)

## Mesures des opportunités {#metrics}

| Opportunité | Éléments répertoriés |
| --- | --- |
| Enrichissement du catalogue de produits | URL évaluées pour la qualité de l’enrichissement |
| Enrichissement de la page des détails du produit | Pages de produits présentant des écarts de visibilité des données de catalogue |

Les deux vues incluent le **trafic d’agent**, qui signale les visites et les interactions initiées par les agents d’IA.

## États de la suggestion {#suggestion-states}

Les deux opportunités organisent les suggestions en ces vues :

| Vue | Contient |
| --- | --- |
| [!UICONTROL Current Suggestions] | Éléments nouveaux ou actifs à vérifier. |
| [!UICONTROL Fixed Suggestions] | Éléments déployés ou résolus. L’enrichissement du catalogue de produits affiche le statut **[!UICONTROL Applied]**. L’enrichissement de la page des détails du produit affiche le statut **[!UICONTROL Optimized]** et une action **[!UICONTROL View Live]**. |
| [!UICONTROL Ignored Suggestions] | Éléments que vous avez choisi de ne pas traiter. |

Une suggestion de catalogue déployé est marquée **[!UICONTROL Stale]** lorsque la valeur du catalogue actif ne correspond plus à la suggestion, par exemple après une importation ou une modification manuelle dans l’administration. Voir [Remplacements et ingestion de catalogue](enrich-product-catalog.md#overrides-ingestion).

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

Pour connaître les étapes de révision, de déploiement et de restauration dans l’interface [!DNL Adobe Brand Visibility], consultez la [[!DNL Adobe Brand Visibility] documentation des opportunités](https://experienceleague.adobe.com/fr/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog).
