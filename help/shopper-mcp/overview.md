---
title: Présentation du serveur MCP Shopper
description: Découvrez comment le serveur Shopper MCP permet aux assistants d’IA de rechercher votre catalogue [!DNL Adobe Commerce], de gérer les paniers et de consulter les acheteurs, ainsi que les outils pris en charge par chaque déploiement.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# Présentation du serveur MCP Shopper

[!DNL Adobe Commerce] Le serveur MCP Shopper permet aux assistants d&#39;IA compatibles d&#39;utiliser des outils MCP (Model Context Protocol) pour la découverte de catalogues, la gestion de panier et le passage en caisse. Il expose les fonctionnalités Commerce existantes à tout agent ou client compatible, y compris [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md), de sorte que le client n’a pas besoin d’appeler directement les API REST ou GraphQL sous-jacentes.

Le serveur MCP Shopper prend en charge [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, [!DNL Adobe Commerce as a Cloud Service] et [!DNL Adobe Commerce Optimizer].

## Fonctionnement {#how-it-works}

Un client MCP envoie des requêtes JSON-RPC 2.0 via HTTP au point d’entrée du serveur MCP Shopper configuré pour l’environnement cible. Les en-têtes de requête identifient le client et l’environnement, et spécifient la portée des données : vue de site web, de magasin et de magasin pour [!DNL Adobe Commerce] sur le cloud ou sur site, ou vue de catalogue pour [!DNL Adobe Commerce as a Cloud Service with CCDM] et [!DNL Adobe Commerce Optimizer]. Le serveur MCP Shopper utilise ce contexte pour traiter la requête, puis :

- Répond aux demandes de découverte de produits des services Commerce, tels que les services de catalogue, de recherche et de recommandations.
- Achemine les requêtes de panier et de passage en caisse vers votre serveur principal Commerce.
- Transfère les demandes de [outils personnalisés](custom-tools/create-server.md) au serveur [!DNL Adobe App Builder] que vous enregistrez.

## Cas d’utilisation {#use-cases}

Les agents compatibles peuvent utiliser les outils disponibles pour prendre en charge ces scénarios de storefront :

- **Rechercher des produits.** Interpréter la requête d’un acheteur, rechercher dans le catalogue et affiner les résultats avec des filtres ou un contexte de catégorie.
- **Évaluer les produits.** Récupérez les détails du produit et les variantes configurables, résumez les différences entre les produits et, si des recommandations sont configurées, suggérez des produits associés.
- **Gérer un panier.** Ajoutez des produits à un panier d’invités, affichez le contenu et les totaux, modifiez les quantités et supprimez des articles.
- **Extraire en tant qu&#39;invité** ([accès anticipé](early-access.md)). Collectez les détails de passage en caisse des invités, proposez des options d’expédition et de paiement, et passez la commande après la confirmation de l’acheteur. Voir [Commande d&#39;appel pour passage en caisse des invités](tools-reference.md#guest-checkout). Pour accepter [!DNL Google Pay], voir [Configurer [!DNL Google Pay]](payments-integration.md).
- **Extraire en tant qu&#39;acheteur connecté** ([accès anticipé](early-access.md)). Une fois que l’acheteur s’est connecté à partir de l’agent, utilisez son panier, ses adresses et son compte pour passer en caisse et rechercher ses commandes. Voir [Configurer l&#39;authentification de l&#39;acheteur](authentication.md).

Pour connaître les outils et les dépendances sous-jacents à chaque scénario, consultez la [référence aux outils](tools-reference.md).

La vidéo suivante présente un assistant de démonstration d’achat qui utilise le serveur Shopper MCP pour regrouper la découverte de produits, la gestion de panier et le passage en caisse dans une seule conversation.

>[!VIDEO](https://video.tv.adobe.com/v/3492316?captions=fre_fr)

## Disponibilité par déploiement {#availability}

| Groupe d&#39;outils | [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [Découverte de produits](tools-reference.md#product-discovery) | Généralement disponible | Généralement disponible | Généralement disponible |
| [Gestion du panier](tools-reference.md#cart-management) | Généralement disponible | Généralement disponible | Non disponible ([!DNL Adobe Commerce Optimizer] n&#39;a pas de serveur principal de transaction Commerce). Utilisez [des outils personnalisés](custom-tools/create-server.md) (planifiés) créés sur les API de votre système commercial tiers. |
| [Passage en caisse](tools-reference.md#checkout) | [Accès anticipé](early-access.md) | [Accès anticipé](early-access.md) | Non disponible ([!DNL Adobe Commerce Optimizer] n&#39;a pas de serveur principal de transaction Commerce). Utilisez [des outils personnalisés](custom-tools/create-server.md) (planifiés) créés sur les API de votre système commercial tiers. |
| [Outils personnalisés](custom-tools/create-server.md) | [Accès anticipé](early-access.md) | [Accès anticipé](early-access.md) | Prévu |

La disponibilité des outils dépend également de l’activation des fonctionnalités et de la configuration du client. La réponse `tools/list` active pour votre connexion fait autorité. Pour connaître les fonctionnalités d&#39;accès anticipé et savoir comment demander une invitation, consultez [Accès anticipé](early-access.md).

## Disponibilité régionale {#regions}

| Déploiement | Régions prises en charge | Autres régions |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Amérique du Nord (NA), Union européenne (UE), Australie (AU), Royaume-Uni (UK), Singapour (SG), Inde (IN) et Japon (JP) | Prochainement |
| [!DNL Adobe Commerce Optimizer] | Amérique du Nord (NA), Union européenne (UE), Australie (AU), Royaume-Uni (UK), Singapour (SG), Inde (IN) et Japon (JP) | Prochainement |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site | Amérique du Nord | Toutes les régions se rendent en Amérique du Nord |

Les outils de paiement et de paiement sont disponibles pour un accès anticipé uniquement en Amérique du Nord (NA), dans l&#39;Union européenne (UE), au Royaume-Uni (UK), à Singapour (SG) et en Australie (AU). Ils ne sont pas encore disponibles en Inde (IN) et au Japon (JP), y compris pour un accès anticipé. Voir [Accès anticipé](early-access.md#regions).

## Prise en main {#get-started}

Suivez le chemin d’accès de votre déploiement . Pour les détails de chaque étape, voir [Conditions préalables](prerequisites.md).

| Déploiement | Chemin |
| --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site | &#x200B;1. Remplissez les [conditions préalables](prerequisites.md).<br>2. Facultatif, pour le passage en caisse authentifié : [installez le module d’activation de l’authentification Shopper MCP](authentication/install-module.md), puis [configurez l’authentification Shopper](authentication.md).<br>3. [Se connecter au serveur MCP de l&#39;acheteur](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. Remplissez les [conditions préalables](prerequisites.md).<br>2. Facultatif, pour le passage en caisse authentifié : [configurez l&#39;authentification de l&#39;acheteur](authentication.md).<br>3. [Se connecter au serveur MCP de l&#39;acheteur](connect.md). |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. Remplissez les [conditions préalables](prerequisites.md).<br>2. [Se connecter au serveur MCP de l&#39;acheteur](connect.md).<br>3. Facultatif, pour le passage en caisse : créez [des outils personnalisés](custom-tools/create-server.md) qui appellent les API de passage en caisse de votre système commercial tiers, puis [configurez l’authentification de l’acheteur pour les outils personnalisés](authentication/aco-merchant.md) et [configurez votre agent d’IA](authentication/aco-agent.md). Des outils personnalisés pour [!DNL Adobe Commerce Optimizer] sont prévus. |

Sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site et [!DNL Adobe Commerce as a Cloud Service], vous pouvez également [créer des outils personnalisés](custom-tools/create-server.md) pour les fonctionnalités spécifiques à l’entreprise.

## Documentation connexe {#related}

- [Intégration de  [!DNL Adobe Brand Concierge]  à Commerce](/help/comm-bc-integration/overview.md)
- [Configuration des services Commerce](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Storefronts](/help/information-center/storefronts/overview.md)
