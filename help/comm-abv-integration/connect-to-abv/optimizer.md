---
title: Connecter un catalogue [!DNL Adobe Commerce Optimizer] à [!DNL Adobe Brand Visibility]
description: Connectez un catalogue Adobe Commerce Optimizer, y compris un catalogue commercial tiers, à [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 1%
---
# Connecter un catalogue [!DNL Adobe Commerce Optimizer] à [!DNL Adobe Brand Visibility]

Ajoutez une vue de magasin dans [!DNL Adobe Brand Visibility], puis travaillez avec votre gestionnaire de compte technique pour connecter votre client [!DNL Adobe Commerce Optimizer]. L’enrichissement de catalogue approuvé est stocké dans [!DNL Adobe Commerce Optimizer] en tant que couche nommée [!DNL Adobe Brand Visibility]. Votre catalogue de base est inchangé.

>[!IMPORTANT]
>
>Si votre catalogue provient d’une plateforme commerciale tierce, il s’agit de l’étape finale de la [configuration tierce](third-party/overview.md#implementation-lifecycle). Terminez l’[étape 1 : ingérer le catalogue](third-party/ingest-catalog.md) et l’[étape 2 : resynchroniser les données enrichies](third-party/sync-back.md) en premier.

## Avant de commencer {#before-you-begin}

- Remplissez les [conditions préalables](../prerequisites.md).
- Vérifiez que le catalogue est disponible et synchronisé dans [!DNL Adobe Commerce Optimizer].
- Possédez votre identifiant client [!DNL Adobe Commerce Optimizer], votre région et votre type d’environnement (sandbox ou de production) depuis [!DNL Commerce Cloud Manager].

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## Ajouter une vue de magasin {#add-store-view}

1. Dans [!DNL Adobe Brand Visibility], sur le rail de gauche, accédez à **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Recherchez la marque que vous souhaitez configurer, puis cliquez sur son icône en forme de crayon.

   ![Carte de marque dans la gestion des marques avec l’icône de modification en forme de crayon mise en surbrillance](../assets/brand-management-edit-icon.png)

1. Cliquez sur **[!UICONTROL Manage connections]**.
1. Sélectionnez l’onglet **[!UICONTROL Commerce]**, puis cliquez sur **[!UICONTROL Add Store View]**.

   ![Formulaire de configuration Commerce](../assets/abv-commerce-config.png)

1. Renseignez les champs . Voir [Description des champs](#field-descriptions).
1. Cliquez sur **[!UICONTROL Save]**.

Pour supprimer une configuration de vue de magasin, ouvrez son entrée et cliquez sur **[!UICONTROL Delete]**.

## Connecter votre client {#connect-tenant}

1. Contactez votre gestionnaire de compte technique pour connecter le catalogue [!DNL Adobe Commerce Optimizer] à votre client [!DNL Adobe Brand Visibility].
1. Attendez la fin de la tâche de synchronisation ou de validation initiale avant de vous fier aux résultats du catalogue ou de l’audit pour la vue de magasin.
1. Vérifiez que les données du catalogue et du storefront sont disponibles dans [!DNL Adobe Brand Visibility].

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## Descriptions des champs {#field-descriptions}

| Champ | Obligatoire | Description |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Oui | URL du storefront pour la vue du magasin, y compris tout paramètre régional ou préfixe de chemin, tel que `https://brand.example.com/` ou `https://brand.example.com/fr/`. [!DNL Adobe Brand Visibility] traite cette URL comme dans la portée des workflows de catalogue et d&#39;audit. |
| [!UICONTROL Environment ID] | Oui | Identifie l’environnement [!DNL Adobe Commerce Optimizer] auquel [!DNL Adobe Brand Visibility] se connecte. |
| [!UICONTROL Limit maximum characters for product name] | Non | Nombre maximal de caractères pour les suggestions de noms de produits générées. |
| [!UICONTROL Limit maximum characters for product description] | Non | Nombre maximal de caractères pour les suggestions de description de produit générées. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## Étape suivante {#next-steps}

[Examinez les opportunités d’enrichissement](../enrich-products/overview.md).
