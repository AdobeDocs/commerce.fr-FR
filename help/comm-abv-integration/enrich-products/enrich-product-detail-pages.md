---
title: Enrichissement de la page des détails du produit
description: Découvrez comment [!DNL Adobe Brand Visibility] utilise votre catalogue connecté pour rechercher des détails de produit masqués aux agents d’IA et diffuse des pages de produit enrichies à la périphérie du réseau CDN.
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# Enrichissement de la page des détails du produit

L’opportunité d’enrichissement de la page des détails du produit (PDP) recherche les pages de produit sur lesquelles les agents d’IA ne peuvent pas accéder à tous les détails de produit disponibles dans votre catalogue connecté. Il compare le contenu du storefront que les agents d’IA peuvent lire avec les données de votre catalogue et fait apparaître les attributs, les variantes et les caractéristiques de produit manquants.

Lorsque vous déployez une optimisation de PDP, elle est diffusée via [Optimiser sur Edge](https://experienceleague.adobe.com/fr/docs/brand-visibility/using/resources/optimize-at-edge/overview) à la périphérie du réseau CDN et diffusée uniquement aux agents d’IA. Les acheteurs voient vos pages inchangées et votre catalogue, le code de storefront et le serveur principal de Commerce ne sont pas modifiés.

L’enrichissement PDP fonctionne de la même manière pour chaque [source de catalogue](../overview.md#supported-sources).

Pour consulter et déployer des suggestions, voir [Enrichir les pages de détails du produit](https://experienceleague.adobe.com/fr/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages) dans la documentation [!DNL Adobe Brand Visibility].

## Vérifier une optimisation déployée {#verify}

1. Dans [!DNL Adobe Brand Visibility], ouvrez l’opportunité et accédez à **[!UICONTROL Fixed Suggestions]**.
1. Recherchez la page avec le statut **[!UICONTROL Optimized]** et cliquez sur **[!UICONTROL View Live]**.
1. Vérifiez la page produit destinée aux acheteurs afin de vous assurer qu’elle reste inchangée.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## Restauration et optimisation {#rollback}

Annulez l’optimisation dans [!DNL Adobe Brand Visibility]. Le serveur Edge cesse de diffuser la version enrichie et les agents d’IA reçoivent votre page d’origine.
