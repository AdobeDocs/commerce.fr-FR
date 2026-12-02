---
title: Connecter un catalogue [!DNL Adobe Commerce] à [!DNL Adobe Brand Visibility]
description: Connectez un catalogue Adobe Commerce sur l’infrastructure cloud, sur site ou Adobe Commerce as a Cloud Service à [!DNL Adobe Brand Visibility] avant d’examiner les opportunités.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 1%
---
# Connecter un catalogue [!DNL Adobe Commerce] à [!DNL Adobe Brand Visibility]

Configurez une connexion d&#39;affichage de magasin pour que [!DNL Adobe Brand Visibility] puisse accéder à votre catalogue [!DNL Adobe Commerce]. L’enrichissement de catalogue approuvé est appliqué aux champs de produit de ce catalogue.

Ces étapes sont identiques pour [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site et pour [!DNL Adobe Commerce as a Cloud Service].

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## Avant de commencer {#before-you-begin}

Renseignez les [conditions préalables](../prerequisites.md) et obtenez les informations suivantes de la part de votre administrateur Commerce :

- URL de vue de magasin
- Identifiant de l’environnement
- Code de site web, code de magasin et code d’affichage du magasin
- Clé API
- Nom d’hôte et point d’entrée [!DNL Adobe Commerce], si votre environnement les requiert

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## Ajouter une vue de magasin {#add-store-view}

1. Dans [!DNL Adobe Brand Visibility], sur le rail de gauche, accédez à **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Recherchez la marque que vous souhaitez configurer, puis cliquez sur son icône en forme de crayon.

   ![Carte de marque dans la gestion des marques avec l’icône de modification en forme de crayon mise en surbrillance](../assets/brand-management-edit-icon.png)

1. Cliquez sur **[!UICONTROL Manage connections]**.
1. Sélectionnez l’onglet **[!UICONTROL Commerce]**, puis cliquez sur **[!UICONTROL Add Store View]**.

   ![Formulaire de configuration Commerce avec les champs obligatoires URL d’affichage de la boutique, ID d’environnement, Code de site web, Code de boutique et Code d’affichage de la boutique](../assets/abv-commerce-paas-config.png)

1. Renseignez les champs . Voir [Description des champs](#commerce-connection-fields).
1. Cliquez sur **[!UICONTROL Save]**.

Pour supprimer une configuration de vue de magasin, ouvrez son entrée et cliquez sur **[!UICONTROL Delete]**.

## Descriptions des champs {#commerce-connection-fields}

| Champ | Obligatoire | Description |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Oui | URL du storefront pour la vue du magasin, y compris tout paramètre régional ou préfixe de chemin, tel que `https://brand.example.com/fr/`. |
| [!UICONTROL Environment ID] | Oui | Identifie l’environnement [!DNL Adobe Commerce] auquel [!DNL Adobe Brand Visibility] se connecte. |
| [!UICONTROL Website Code] | Oui | Code du site web [!DNL Adobe Commerce]. |
| [!UICONTROL Store Code] | Oui | Code du magasin [!DNL Adobe Commerce]. |
| [!UICONTROL Store View Code] | Oui | Code de la vue de magasin [!DNL Adobe Commerce]. |
| [!UICONTROL Host Name] | Non | Nom d’hôte de votre instance [!DNL Adobe Commerce]. |
| [!UICONTROL Adobe Commerce Endpoint] | Non | URL de votre instance [!DNL Adobe Commerce]. |
| [!UICONTROL API Key] | Oui | Authentifie les requêtes auprès des API [!DNL Adobe Commerce]. Cliquez sur **[!UICONTROL Copy]** pour copier la clé enregistrée. |

## Étape suivante {#next-steps}

[Examinez les opportunités d’enrichissement](../enrich-products/overview.md).
