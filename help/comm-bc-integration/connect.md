---
title: Connecter [!DNL Adobe Brand Concierge] à Commerce
description: Connectez [!DNL Adobe Brand Concierge] à votre magasin [!DNL Adobe Commerce] dans l’interface utilisateur du compositeur, passez en revue les compétences Commerce préconfigurées et testez les résultats dans l’aperçu.
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# Connecter [!DNL Adobe Brand Concierge] à Commerce

Connectez [!DNL Adobe Brand Concierge] au serveur MCP Shopper [!DNL Adobe Commerce] dans l’interface utilisateur du compositeur [!DNL Adobe Brand Concierge]. Ensuite, passez en revue les compétences Commerce et testez-les dans l’aperçu.

>[!IMPORTANT]
>
>À partir de l’interface utilisateur du compositeur [!DNL Adobe Brand Concierge], vous pouvez configurer la connexion uniquement pour [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site. Pour les projets Commerce qui utilisent [!DNL Adobe Commerce as a Cloud Service] ou [!DNL Adobe Commerce Optimizer], contactez votre gestionnaire de compte [!DNL Adobe Commerce] et l’équipe d’implémentation d’Adobe pour demander la configuration.

## Conditions préalables {#prerequisites}

- Votre organisation est configurée pour [!DNL Adobe Brand Concierge]. Pour obtenir l’accès, contactez votre équipe de compte Adobe. Voir la [[!DNL Adobe Brand Concierge] documentation](https://experienceleague.adobe.com/fr/docs/brand-concierge/content/home){target="_blank"}.
- Votre déploiement Commerce a configuré [!DNL Catalog Service] et [!DNL Live Search] et remplit les [conditions préalables requises pour le serveur de MCP Shopper restantes](/help/shopper-mcp/prerequisites.md).
- Vous disposez de l’identifiant d’environnement et de la clé API publique du connecteur de services Commerce pour l’environnement Commerce auquel vous souhaitez vous connecter. Un administrateur Commerce peut fournir les deux. Voir [Identification de votre environnement](/help/shopper-mcp/connect.md#identify-environment).

## Choisir le chemin de configuration {#deployment}

Le chemin d’accès de configuration dépend de l’emplacement de déploiement de votre projet Adobe Commerce :

- **[!DNL Adobe Commerce]sur l&#39;infrastructure cloud ou sur site :** Continuer vers [Se connecter au serveur MCP de l&#39;acheteur](#connect).
- **[!DNL Adobe Commerce as a Cloud Service]ou [!DNL Adobe Commerce Optimizer] :** Contactez votre gestionnaire de compte [!DNL Adobe Commerce] pour demander la configuration de la connexion.  Une fois la connexion configurée, passez en revue [les compétences Commerce](#review-skills).

## Se connecter au serveur MCP Shopper {#connect}

1. Dans l’interface utilisateur du compositeur [!DNL Adobe Brand Concierge], ouvrez **[!UICONTROL Browse integrations]**.

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. Cliquez sur la carte **[!UICONTROL Commerce MCP]**.

   Le panneau de configuration **[!UICONTROL Commerce MCP]** s’ouvre.

   ![Panneau de configuration de Commerce MCP dans la page Parcourir les intégrations de l’interface utilisateur du compositeur](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. Renseignez les champs, puis cliquez sur **[!UICONTROL Done]**. Voir [Champs de connexion](#fields).

### Champs de connexion {#fields}

| Champ | Obligatoire | Description |
| --- | --- | --- |
| [!UICONTROL Instance name] | Oui | Un nom qui identifie cette connexion Commerce dans [!DNL Adobe Brand Concierge], tel que `Commerce MCP`. |
| [!UICONTROL Environment ID] | Oui | Identifiant d’environnement Commerce. Après l’avoir saisi, cliquez sur **[!UICONTROL Fetch details]** pour charger les options d’affichage Site web, Magasin et Magasin . |
| [!UICONTROL Website code] | Oui | Site web auquel se connecter. Select-le dans la liste. |
| [!UICONTROL Store code] | Oui | Boutique à connecter. Select-le dans la liste. |
| [!UICONTROL Store view code] | Oui | Vue du magasin auquel se connecter. Il détermine le paramètre régional et les données connexes que les acheteurs voient. Select-le dans la liste. |
| [!UICONTROL API key] | Oui | La clé API publique du connecteur de services Commerce pour le même environnement. Ne saisissez pas la clé privée. |
| [!UICONTROL Magento endpoint] | Non | L’URL Commerce GraphQL, généralement l’URL de base du magasin plus `/graphql`. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Vérifier les compétences Commerce {#review-skills}

Une fois la connexion établie, [!DNL Adobe Brand Concierge] ajoute les deux compétences Commerce. Les deux sont préconfigurés à partir de modèles. Dans la plupart des cas, il vous suffit de vérifier et d’accepter chaque compétence.

![Cartes de compétences Découverte du catalogue Adobe Commerce et Comparaison des produits Adobe Commerce sur la page Parcourir les compétences](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### Vérifier les compétences de découverte de catalogue {#catalog-discovery}

1. Sur la page **[!UICONTROL Browse skills]**, cliquez sur **[!UICONTROL Adobe Commerce Catalog Discovery]**.
1. Passez en revue la description des compétences et les instructions, puis modifiez-les si votre expérience nécessite un comportement différent.
1. Acceptez la configuration.

### Examiner les compétences de comparaison de produits {#product-comparison}

1. Sur la page **[!UICONTROL Browse skills]**, cliquez sur **[!UICONTROL Adobe Commerce Product Comparison]**.
1. Passez en revue la description des compétences et les instructions, puis modifiez-les si votre expérience nécessite un comportement différent.
1. Acceptez la configuration.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## Tester l’intégration {#test}

Utilisez l&#39;aperçu pour confirmer que [!DNL Adobe Brand Concierge] renvoie les bons produits de votre catalogue.

1. Ouvrez l’aperçu.
1. Saisissez une question sur le produit, par exemple `Show me running shoes under $100`.
1. Vérifiez que les produits renvoyés existent dans la vue de magasin connectée et que leurs noms et prix sont corrects.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

Si la recherche ne renvoie aucun résultat, vérifiez que [!DNL Live Search] est activé et que les données du catalogue sont disponibles. Si les résultats n’affichent pas les bons produits ou ne stockent pas les bonnes données, vérifiez l’identifiant d’environnement et les codes d’affichage du site web, du magasin et du magasin . Pour plus de vérifications, voir [Connexion et outils](/help/shopper-mcp/troubleshooting.md#connection).

## Rubriques connexes {#related}

- [Présentation de l’intégration [!DNL Adobe Brand Concierge]](overview.md)
- [Présentation du serveur MCP Shopper](/help/shopper-mcp/overview.md)
- [Documentation [!DNL Adobe Brand Concierge]](https://experienceleague.adobe.com/fr/docs/brand-concierge/content/home)
