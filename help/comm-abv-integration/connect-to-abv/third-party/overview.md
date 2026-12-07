---
title: Fonctionnement de l’intégration Commerce tierce
description: Découvrez comment un catalogue commercial tiers se connecte à [!DNL Adobe Brand Visibility] via [!DNL Adobe Commerce Optimizer], de l’ingestion à la synchronisation.
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# Fonctionnement de l’intégration commerciale tierce

Les commerçants sur des plateformes telles que [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce] ou une plateforme locale peuvent utiliser [!DNL Adobe Brand Visibility] sans reconstituer la plateforme. Vous conservez votre plateforme commerciale, votre storefront et votre système de catalogue, et envoyez votre catalogue de produits à [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] utilise ce catalogue pour générer [PDP et un enrichissement de catalogue](../../enrich-products/overview.md) que vous pouvez examiner et approuver.

>[!NOTE]
>
>Cette fonctionnalité est disponible avec [!DNL Adobe Commerce Optimizer] et [!DNL Adobe Commerce Optimizer] découplé. Ce guide utilise [!DNL Adobe Commerce Optimizer] pour faire référence aux deux.

## Flux de données {#data-flow}

L’image suivante montre comment un catalogue commercial tiers est envoyé à [!DNL Adobe Brand Visibility] via [!DNL Adobe Commerce Optimizer].

![Présentation de l’intégration tierce](../../assets/abv-integration-overview.png)

| Direction | Ce qui bouge |
| --- | --- |
| **Catalogue externe vers[!DNL Adobe Brand Visibility]** | Votre catalogue connecté fournit des données de produit et d’URL que [!DNL Adobe Brand Visibility] utilise pour générer des opportunités et des suggestions. |
| **[!DNL Adobe Brand Visibility]au catalogue et au storefront** | L’enrichissement de catalogue approuvé est écrit comme décrit dans [Sources de catalogue prises en charge](../../overview.md#supported-catalog-sources). L’enrichissement PDP approuvé est fourni aux agents d’IA sur le storefront via l’option Optimiser sur Edge. |

La vidéo suivante illustre l’intégration entre Adobe Brand Visibility et Adobe Commerce Optimizer à l’aide d’un storefront Salesforce Commerce Cloud.

>[!VIDEO](https://video.tv.adobe.com/v/3509185?captions=fre_fr)

## Avantages {#benefits}

- **Pas de reformatage.** [!DNL Adobe Commerce Optimizer] fonctionne avec votre plateforme, votre storefront et votre système de catalogue existants.
- **Un flux pour les deux optimisations.** Un seul flux de catalogue vers [!DNL Adobe Commerce Optimizer] alimente l&#39;enrichissement PDP et l&#39;enrichissement du catalogue.
- **Enrichir une fois, utiliser partout.** Une fois que vous avez resynchronisé l’enrichissement du catalogue, il atteint votre storefront, vos places de marché, vos flux publicitaires et les autres canaux qui utilisent votre catalogue.
- **Aucune modification du storefront pour l&#39;enrichissement PDP.** Il est diffusé uniquement aux agents d’IA à la périphérie du réseau CDN, de sorte que vous ne modifiez pas le code ou les modèles du storefront.
- **Vous gardez le contrôle.** Examinez et approuvez chaque suggestion avant qu’elle ne soit activée, puis annulez-la à tout moment. Adobe n’écrit jamais directement sur votre plateforme commerciale.

## Architecture {#architecture}

![Architecture commerciale tierce](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **Envoyez votre catalogue à [!DNL Adobe Commerce Optimizer].** Une intégration qui s&#39;exécute dans [!DNL Adobe App Builder] lit les données de produit à partir de votre plateforme et les envoie à [!DNL Adobe Commerce Optimizer].
1. **Vérifier les suggestions dans [!DNL Adobe Brand Visibility].** [!DNL Adobe Brand Visibility] analyse votre catalogue et vos pages de produits et génère des suggestions de PDP et d’enrichissement de catalogue. Vous pouvez les examiner, les modifier et les approuver.
1. **Déployez les optimisations approuvées.**
   - **Enrichissement PDP (3a) :** [!DNL Adobe Brand Visibility] déploie les optimisations PDP approuvées sur votre réseau CDN Edge via l’option Optimiser sur Edge. Les agents d’IA reçoivent la page enrichie. Les acheteurs reçoivent votre page originale.
   - **Enrichissement du catalogue (3b) :** [!DNL Adobe Brand Visibility] écrit les optimisations de catalogue approuvées dans [!DNL Adobe Commerce Optimizer] en tant que couche. Votre catalogue de base dans [!DNL Adobe Commerce Optimizer] est inchangé.
1. **Récupérez le catalogue optimisé.** [!DNL Adobe Commerce Optimizer] émet un événement lorsqu’un produit est optimisé. Une deuxième intégration d’App Builder écoute l’événement, lit le produit optimisé et l’écrit dans la source de vérité de votre catalogue.

### Ce qui change et où {#what-changes}

| | enrichissement PDP | Enrichissement du catalogue |
| --- | --- | --- |
| Changements | Version de la page produit orientée IA avec des données de produit structurées | Nom et description du produit |
| Où vit le changement | À la périphérie du réseau CDN | Dans [!DNL Adobe Commerce Optimizer] comme calque [!DNL Adobe Brand Visibility], puis dans votre catalogue après l’avoir resynchronisé |
| Qui le voit ? | Agents d’IA uniquement | Tout le monde, sur chaque canal qui utilise votre catalogue |
| Modifications apportées à votre serveur principal de catalogue ou de commerce | Aucune | Ce que votre intégration de synchronisation écrit uniquement |
| Travail du développeur | Ingestion de catalogue | Ingestion de catalogues et intégration de synchronisation |
| Restaurer | Restaurer dans [!DNL Adobe Brand Visibility]. L’Edge cesse de diffuser l’optimisation. | Restaurer dans [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] supprime le calque et votre intégration de synchronisation rétablit les valeurs d’origine. |

## Concepts clés {#key-concepts}

| Terme | Définition |
| --- | --- |
| Source de vérité du catalogue | Système sur lequel vos données de produit sont gérées aujourd’hui, tel que votre plateforme commerciale ou votre système de gestion des informations produit (PIM). |
| Catalogue de base | Données de produit inchangées que vous envoyez à [!DNL Adobe Commerce Optimizer]. |
| Source du catalogue | Un ensemble de données de produit spécifique aux paramètres régionaux dans [!DNL Adobe Commerce Optimizer], tel que `en-US`. Vous envoyez chaque produit une fois par source de catalogue. |
| Couche Catalogue | Ensemble de remplacements stocké au-dessus du catalogue de base sans le modifier. [!DNL Adobe Brand Visibility] écrit l’enrichissement du catalogue dans une couche nommée [!DNL Adobe Brand Visibility]. |
| Vue Catalogue | Une vue configurée de votre catalogue [!DNL Adobe Commerce Optimizer] qui définit la source de catalogue et les calques renvoyés. La lecture d’un produit via une vue de catalogue renvoie le catalogue de base avec des calques fusionnés. |

## Technologies Adobe {#adobe-technologies}

| Technologie | Rôle dans cette solution |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Fournit des informations de visibilité sur l’IA. Génère, déploie et restaure les optimisations de fichiers PDF et de catalogues. |
| [!DNL Adobe Commerce Optimizer] | Catalogue de logiciels en tant que service (SaaS) et service de marchandisage. Stocke votre catalogue de base et la couche [!DNL Adobe Brand Visibility] et fournit la page [!UICONTROL Data Sync], les vues de catalogue et les événements de catalogue. |
| [!DNL Commerce Cloud Manager] | Fournit votre identifiant client [!DNL Adobe Commerce Optimizer], votre région et votre type d’environnement. |
| [!DNL Adobe Commerce Optimizer] API et SDK d’ingestion de données | API REST et SDK TypeScript/JavaScript et Java pour l’envoi de produits, de métadonnées d’attributs, de catégories, de tarifs et de prix. |
| API GraphQL de marchandisage [!DNL Adobe Commerce Optimizer] | Lit le produit optimisé via une vue de catalogue. |
| [!DNL Adobe Developer Console] | Crée le projet, les informations d’identification, les services d’API et les enregistrements d’événements pour vos intégrations. |
| [!DNL Adobe App Builder] et [!DNL Adobe I/O Runtime] | Hébergez les intégrations d’ingestion et de synchronisation comme des actions d’exécution, avec la planification et le stockage de l’état de l’application. |
| [!DNL Adobe I/O Events] | Diffuse [!DNL Adobe Commerce Optimizer] événements de catalogue à votre action d’exécution de synchronisation. |

## Conditions préalables {#prerequisites}

Outre les [conditions préalables générales](../../prerequisites.md), vous avez besoin des éléments suivants :

| Ce dont vous avez besoin | Pourquoi | Où l&#39;obtenir |
| --- | --- | --- |
| client [!DNL Adobe Commerce Optimizer] (commencer avec un sandbox) | Stocke votre catalogue et le catalogue optimisé. | [!DNL Commerce Cloud Manager]. Notez l’ID du client, la région (par exemple `na1`) et le type d’environnement. |
| projet [!DNL Adobe Developer Console] dans la même organisation Adobe, créé à partir du modèle [!DNL Adobe App Builder] | Héberge vos applications d’ingestion et de synchronisation. | [!DNL Adobe Developer Console] |
| Services d’API : [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events] et [!DNL I/O Management API] | Autorisez vos applications à envoyer des données à [!DNL Adobe Commerce Optimizer] et à s&#39;abonner à ses événements. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Cycle de vie de la mise en œuvre {#implementation-lifecycle}

![Cycle de vie de l’implémentation](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Étape | Ce que vous avez configuré | Propriétaire | Terminé lorsque |
| --- | --- | --- | --- |
| Avant de commencer : [Préparez les données de votre catalogue](prepare-catalog-data.md) | Mappage de champs entre votre plateforme et [!DNL Adobe Commerce Optimizer] | Développeur et marchandiseur | Le mappage couvre les données de base, d’intention et de relation. |
| [Étape 1 : ingestion du catalogue](ingest-catalog.md) | Une application d’ingestion et une vue de catalogue | Développeur | Les produits apparaissent sur la page [!UICONTROL Data Sync] et peuvent être lus dans la vue catalogue. |
| [Étape 2 : resynchroniser les données enrichies](sync-back.md) | Application de synchronisation qui écrit des noms et descriptions enrichis sur votre plateforme | Développeur | L&#39;application est déployée et abonnée à [!DNL Adobe Commerce Optimizer] événements de catalogue. |
| [Étape 3 : Se Connecter [!DNL Adobe Commerce Optimizer]](../optimizer.md) | La connexion entre [!DNL Adobe Brand Visibility] et votre client | [!DNL Adobe Brand Visibility] administrateur | [!DNL Adobe Brand Visibility] affiche la connexion comme active. |

Une fois ces étapes terminées, [!DNL Adobe Brand Visibility] lit votre catalogue à partir de [!DNL Adobe Commerce Optimizer] et l’enrichissement de catalogue approuvé revient automatiquement à la source de vérité de votre catalogue.
