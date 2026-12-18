---
title: Se connecter au serveur MCP Shopper
description: Connectez un client MCP à Shopper MCP Server en identifiant votre environnement, en définissant les en-têtes requis, en initialisant une session et en vérifiant les outils.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# Se connecter au serveur MCP Shopper

Connectez votre client MCP au point d’entrée du serveur MCP Shopper affecté à votre environnement, envoyez les en-têtes requis et vérifiez que les outils et les données de catalogue attendus sont renvoyés.

## Avant de commencer {#before-you-begin}

- Vérifiez que votre déploiement remplit les [conditions préalables](prerequisites.md).
- Pour les outils de panier, de commande et de compte, [configurez l’authentification de l’acheteur](authentication.md). Le [!DNL Adobe Commerce Optimizer], [configurez l’authentification de l’acheteur pour les outils personnalisés](authentication/aco-merchant.md).
- Utilisez un client MCP qui prend en charge HTTP POST et JSON-RPC 2.0.
- Démarrez dans un environnement hors production.

## Étape 1 : identification de votre environnement {#identify-environment}

Recherchez l’identifiant de l’instance et de l’environnement Commerce auxquels vous souhaitez vous connecter. Les espaces de données et les clients étant isolés, ne réutilisez pas d’identifiant dans les environnements.

| Déploiement | Identifiant | Où le trouver |
| --- | --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site | ID d’environnement ou ID d’espace de données SaaS (UUID) | Dans l’administration Commerce, accédez à **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]**, puis sélectionnez l’espace de données de production ou hors production. |
| [!DNL Adobe Commerce as a Cloud Service] | ID de client ou ID d’instance (valeur courte, non UUID) et ID de cellule | Dans [!DNL Commerce Cloud Manager], ou dans le segment client du point d’entrée GraphQL storefront ou `config.json`. L’ID de cellule est votre région. Par exemple, en Amérique du Nord, elle est de `na1` et en Europe de `eu1`. |
| [!DNL Adobe Commerce Optimizer] | Identifiant du client ou de l&#39;instance attribué et identifiant de la vue (`X-View-Id`) | Confirmez les deux valeurs avec votre représentant [!DNL Adobe Commerce]. |

## Étape 2 : obtenir le point d’entrée {#get-endpoint}

Utilisez le point d’entrée affecté à votre client et à votre environnement. Les modèles suivants sont fournis à titre de référence uniquement. Le point d’entrée affecté fait autorité.

| Déploiement | Modèle de point d’entrée |
| --- | --- |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site (production) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] (`<cell-id>` est votre région, par exemple `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] (production) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### Points d’entrée par région et environnement {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] et [!DNL Adobe Commerce Optimizer] utilisent les points d’entrée suivants du registre MCP et du serveur d’authentification MCP pour l’authentification de l’acheteur. Pour le point d’entrée du serveur MCP Shopper, consultez le tableau de cette étape.

| Service | Production | Sandbox |
| --- | --- | --- |
| API GraphQL du registre MCP | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`, où `<region>` est le code à deux lettres de votre région. Voir [Points d&#39;entrée du registre MCP par région](#registry-endpoints). | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Rappel du serveur d’authentification MCP | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

Les environnements Sandbox sont disponibles uniquement en Amérique du Nord. Par conséquent, chaque région utilise les points d’entrée Sandbox d’Amérique du Nord.

#### Points d’entrée du registre MCP par région {#registry-endpoints}

Utilisez le point d’entrée de production pour la région de votre client :

| Région | API GraphQL du registre MCP de production |
| --- | --- |
| Amérique du Nord | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Union européenne (UE) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Royaume-Uni (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Singapour (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Australie (AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Inde (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Japon (JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## Étape 3 : collecter les valeurs d’en-tête {#headers}

Recherchez les codes d’affichage de site web, de magasin et de magasin dans l’administration Commerce sous **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**. Copiez chaque valeur exactement comme configurée.

Si vous utilisez le serveur Shopper MCP avec [!DNL Adobe Brand Concierge], les codes d’affichage du site web, du magasin et du magasin sont récupérés automatiquement.

| En-tête | Description | Application |
| --- | --- | --- |
| `X-Environment-Id` | Identifiant de l’étape [1](#identify-environment). | Requis pour tous les déploiements |
| `X-Website-Code` | Site web à cibler. Une valeur par défaut courante est `base`. | Requis pour tous les déploiements |
| `X-Store-Code` | Groupe de magasins à cibler. | Requis pour tous les déploiements |
| `X-Store-View-Code` | Vue de magasin qui détermine le paramètre régional renvoyé et les données d’affichage de magasin associées. | Requis pour tous les déploiements |
| `X-View-Id` | Identifiant de vue utilisé pour le routage du client. | [!DNL Adobe Commerce Optimizer] uniquement |
| `X-Api-Key` | Clé API du connecteur de services Commerce publics pour l’environnement de production ou de sandbox. | [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site uniquement |
| `X-Magento-Admin-Endpoint` | URL Commerce GraphQL, généralement l’URL de base du magasin plus `/graphql`. Achemine les requêtes de panier et de passage en caisse vers le serveur principal Commerce. | [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site uniquement |
| `X-Customer-Group` | ID de groupe de clients. La valeur par défaut est `0` si elle est omise. | Facultatif |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | Informations d’identification de l’agent, session de l’acheteur et recherche dans le registre. `X-Mcp-Registry: true` est nécessaire pour charger les outils personnalisés du commerçant. Voir [Configurer un agent AI pour l&#39;authentification des acheteurs](authentication/aco-agent.md#headers). | [!DNL Adobe Commerce Optimizer] authentification de l’acheteur uniquement |

>[!WARNING]
>
>`X-Api-Key` est la clé publique, et non la moitié privée de la paire de clés Commerce Services Connector. Ne placez pas de clés privées ou d’autres secrets dans les en-têtes de requête MCP.

## Étape 4 : Initialiser la connexion {#initialize}

Envoyez une requête `initialize` avec les en-têtes requis. Remplacez les espaces réservés par les valeurs de votre environnement et ajoutez `X-Api-Key`, `X-Magento-Admin-Endpoint` ou `X-View-Id` si votre déploiement les nécessite.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

Stockez le `Mcp-Session-Id` renvoyé et incluez-le dans les demandes ultérieures, selon les besoins de votre client MCP.

## Étape 5 : vérifier la connexion {#verify}

1. Appelez `tools/list` et vérifiez que les outils attendus s&#39;affichent.

   L’ensemble d’outils varie selon le déploiement, l’activation des fonctionnalités et la configuration du client. Voir [Disponibilité par déploiement](overview.md#availability).

1. Envoyez une requête `product_search` de base.
1. Vérifiez que la réponse contient des produits de la vue de magasin attendue ou de la vue de catalogue pour [!DNL Adobe Commerce Optimizer].

Confirmez également ce qui suit :

- L’identifiant d’environnement ou de client et les codes d’affichage du site web, du magasin et du magasin correspondent au magasin prévu.
- La synchronisation des catalogues est terminée.
- Si [!DNL Product Recommendations] est activé, `product_recommendations` renvoie des résultats.
- Les outils de panier et de passage en caisse ne sont testés que dans un environnement hors production.

Si une vérification échoue, voir [Dépannage](troubleshooting.md).

## Facultatif : routage via un domaine personnalisé {#custom-domain}

Vous pouvez utiliser un proxy inverse de réseau CDN pour exposer le point d’entrée MCP sur un domaine que vous contrôlez, tel que `https://yourdomain.com/mcp`. Configurez le proxy pour acheminer le chemin `/mcp` vers le point d’entrée attribué par Adobe et pour transmettre ou définir les en-têtes requis.

Coordonnez la configuration avec votre fournisseur de réseau CDN et le représentant [!DNL Adobe Commerce], puis vérifiez le point d’entrée, les en-têtes et la configuration TLS.

## Étapes suivantes {#next-steps}

- Consultez la référence [Outils](tools-reference.md).
- [Créez des outils personnalisés](custom-tools/create-server.md) pour les fonctionnalités spécifiques à votre entreprise.
