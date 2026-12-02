---
title: 'Étape 2 : resynchroniser les données enrichies'
description: Créez une application de synchronisation qui écoute [!DNL Adobe Commerce Optimizer] événements de catalogue et écrit des noms de produits et des descriptions enrichis sur votre plateforme tierce.
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# Étape 2 : resynchroniser les données enrichies

Lorsque vous approuvez l’enrichissement du catalogue dans [!DNL Adobe Brand Visibility], il est écrit dans [!DNL Adobe Commerce Optimizer] dans une couche nommée [!DNL Adobe Brand Visibility]. Votre catalogue de base est inchangé. Une application de synchronisation, une action [!DNL Adobe I/O Runtime] dans [!DNL Adobe App Builder], écoute les événements de catalogue, lit le produit enrichi et écrit les champs modifiés sur votre plateforme.

![Modèle d’application de synchronisation de catalogue](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## Déterminer l’emplacement des données enrichies {#decide-destination}

Répondez à ces questions avant de créer :

| Question | Pourquoi est-ce important ? |
| --- | --- |
| Quel champ reçoit la description enrichie ? | De nombreuses plateformes comportent des descriptions courtes, longues et méta. Choisissez le champ que votre storefront affiche sur la page produit. |
| Comment les paramètres régionaux sont-ils stockés et une mise à jour les remplace-t-elle ou les fusionne-t-elle ? | Détermine si vous devez renvoyer tous les paramètres régionaux à chaque écriture. |

## Créer l’application de synchronisation {#build-sync-back-app}

1. **Abonnement aux événements du catalogue.** Dans votre projet [!DNL Adobe Developer Console], dans le même espace de travail que votre action d’exécution, ajoutez un enregistrement d’événement :

   - Fournisseur d’événements : `Commerce SaaS Catalog Events`
   - Événement : `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Méthode de diffusion : action d’exécution pointant vers votre action de synchronisation

   L’événement est une notification uniquement. Il identifie le SKU, la source du catalogue et le type de modification, mais ne contient pas de contenu de produit.

1. **Filtrer les événements.** Le flux couvre chaque modification de produit sur votre client, pas seulement l’enrichissement. Traitez un événement uniquement lorsque `instanceId` correspond à votre identifiant client et que la couche est [!DNL Adobe Brand Visibility]. Ignorer tous les autres.

1. **Lire le produit enrichi.** interroger l’API Merchandising GraphQL [!DNL Adobe Commerce Optimizer] via votre vue de catalogue ; L’en-tête `AC-View-ID` sélectionne la vue, ce qui détermine le paramètre régional et les calques renvoyés :

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **Mapper, comparer et écrire.**

   - Mappez les paramètres régionaux [!DNL Adobe Commerce Optimizer] et les champs aux paramètres régionaux de la plateforme et aux champs de votre choix.
   - Lire les valeurs actuelles de votre plateforme. Écrivez uniquement les champs qui diffèrent. Si rien ne diffère, ne faites rien.
   - Écrire uniquement les paramètres régionaux affectés. Si l’API de votre plateforme remplace un champ localisé entier lors de la mise à jour, renvoyez toutes les autres valeurs de paramètres régionaux inchangées afin qu’elles ne soient pas supprimées.
   - Appliquez une séquence d’échappement ou mettez en forme le texte comme l’exige votre plateforme, par exemple HTML dans les champs de description.

## Gérer la restauration {#handle-rollback}

Lorsque vous annulez l’enrichissement dans [!DNL Adobe Brand Visibility], [!DNL Adobe Commerce Optimizer] supprime le calque et envoie un événement de suppression. Traitez-le comme une mise à jour : lisez à nouveau le produit dans la vue de catalogue, qui renvoie désormais vos valeurs de base d’origine, et réécrivez ces valeurs.

## Étape suivante {#next-step}

[Étape 3 : Se connecter [!DNL Adobe Commerce Optimizer] à [!DNL Adobe Brand Visibility]](../optimizer.md)
