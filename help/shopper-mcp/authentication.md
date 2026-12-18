---
title: Configurer l’authentification de l’acheteur
description: Autoriser les acheteurs à se connecter à leur compte [!DNL Adobe Commerce] à partir d'un agent d'IA afin que le serveur MCP acheteur puisse gérer leur panier, leurs commandes et leur profil en leur nom.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# Configurer l’authentification de l’acheteur

L’authentification de l’acheteur permet à l’acheteur de se connecter à son compte [!DNL Adobe Commerce] à partir d’un agent d’IA, de sorte que l’agent puisse envoyer des requêtes au serveur MCP de l’acheteur comme acheteur connecté.

[!DNL Adobe Commerce] agit comme le serveur d’autorisation OAuth 2.0. L’acheteur se connecte toujours à votre storefront, de sorte que l’agent ne voit jamais le mot de passe de l’acheteur :

1. L’agent envoie l’acheteur à la page de connexion de votre boutique.
1. L’acheteur se connecte ou crée un compte.
1. [!DNL Adobe Commerce] renvoie un code d’autorisation unique à l’agent.
1. L’agent échange le code contre un jeton d’accès et un jeton d’actualisation.
1. Le serveur MCP Shopper appelle l’API GraphQL [!DNL Adobe Commerce] avec le jeton d’accès. Le jeton ne peut appeler que les opérations GraphQL couvertes par ses portées.

Le flux utilise le code d’autorisation OAuth 2.0 accordé avec PKCE (Proof Key for Code Exchange). La découverte de produits ne nécessite pas d’authentification de l’acheteur.

>[!NOTE]
>
>Le [!DNL Adobe Commerce Optimizer], les acheteurs se connectent à votre propre serveur d’autorisation OAuth 2.0, et seuls vos outils personnalisés reçoivent le jeton de l’acheteur. Voir [Configurer l’authentification de l’acheteur pour Adobe Commerce Optimizer](authentication/aco-merchant.md) et, pour les agents builders, [Configurer un agent AI pour l’authentification de l’acheteur](authentication/aco-agent.md).

## Avant de commencer {#before-you-begin}

- Vérifiez que votre déploiement remplit les [conditions préalables](prerequisites.md).
- Assurez-vous que votre storefront et votre instance [!DNL Adobe Commerce] sont diffusés via HTTPS.
- [!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."} [Installez le module d’activation de l’authentification Shopper MCP](authentication/install-module.md).
- Assurez-vous que votre rôle d’administrateur peut accéder aux pages de MCP de l’acheteur. Les rôles ayant accès à toutes les ressources, telles que **[!UICONTROL Administrators]**, y ont déjà accès. Les rôles personnalisés ne reçoivent pas automatiquement les nouvelles ressources. Voir [Autorisations d’administrateur](#admin-permissions).

## Autorisations d’administrateur {#admin-permissions}

Shopper MCP ajoute une ressource **[!UICONTROL Agentic Commerce]** au niveau supérieur de l&#39;arborescence des ressources de rôle. Pour l’accorder à un rôle personnalisé, accédez à **[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**, ouvrez le rôle et sélectionnez les ressources dans l’onglet **[!UICONTROL Role Resources]**. Voir [Rôles utilisateur](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

>[!NOTE]
>
>[!BADGE SaaS uniquement]{type=Positive url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce as a Cloud Service (infrastructure SaaS gérée par Adobe)."} Chaque instance inclut des rôles par défaut. **[!UICONTROL Administrators (Default)]** et **[!UICONTROL Integrations (Default)]** ont accès à toutes les ressources, y compris **[!UICONTROL Agentic Commerce]**. **[!UICONTROL Developers (Default)]** et **[!UICONTROL Users (Default)]** n’incluent pas les ressources **[!UICONTROL Agentic Commerce]**. Vous ne pouvez pas renommer ni supprimer les rôles par défaut, mais vous pouvez modifier leurs ressources de la même manière. Avant de cliquer sur **[!UICONTROL Save Role]**, ouvrez l’onglet **[!UICONTROL Role Info]** et cliquez sur **[!UICONTROL Confirm Identity]** en regard de **[!UICONTROL Verify Identity with Adobe IMS]**. Le rôle n’est pas enregistré tant que votre identité Adobe n’est pas vérifiée.

| Ressource | Accorde l’accès à | ID de ressource |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | La page **[!UICONTROL OAuth 2.0 Clients]** | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | La page **[!UICONTROL Shopper MCP]** et **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

Les ressources **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** et **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** affichent les sections Shopper MCP et OAuth2 sur la page de configuration de Commerce, mais elles n’accordent pas l’accès à la page elle-même. Pour ouvrir la page de configuration (**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**), le rôle a également besoin de la ressource principale du même nom. Select tous les deux dans l’arborescence de ressources de rôle.

Les modifications de rôle prennent effet la prochaine fois qu’un utilisateur se connecte. Après avoir modifié un rôle, demandez aux utilisateurs et utilisatrices bénéficiant de ce rôle de se déconnecter et de se reconnecter.

Les pages se trouvent dans différents menus, selon l’interface utilisateur d’administration :

| Interface utilisateur d’administration | Clients OAuth 2.0 | MCP de l’acheteur |
| --- | --- | --- |
| Interface utilisateur de Shell unifié [!BADGE SaaS uniquement]{type=Positive tooltip="S’applique uniquement aux projets Adobe Commerce as a Cloud Service et Adobe Commerce Optimizer (infrastructure SaaS gérée par Adobe)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| Interface utilisateur classique | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## Étape 1 : enregistrer un client OAuth 2.0 {#register-client}

Un client OAuth 2.0 identifie l’application qui demande l’accès pour l’acheteur.

1. Dans Commerce Admin, ouvrez la page **[!UICONTROL OAuth 2.0 Clients]**. Voir [Autorisations d’administrateur](#admin-permissions) pour le chemin du menu.

1. Cliquez sur **[!UICONTROL New Client]**.

1. Saisir un **[!UICONTROL Name]**. De nouveaux clients sont actifs.

1. Dans **[!UICONTROL Redirect URIs]**, saisissez un URI par ligne. L’URI de redirection de chaque requête doit correspondre exactement à l’une de ces valeurs.

   Chaque URI doit être absolu et ne comporter aucun fragment (`#`). Utilisez `https`, `http` sur `localhost`, `127.0.0.1` ou `[::1]` pour les tests locaux ou un schéma d’utilisation privé tel que `com.example.app:` pour les applications natives.

1. Dans **[!UICONTROL Allowed Scopes]**, sélectionnez les portées que le client peut demander. Voir [Étendues](#scopes).

1. Cliquez sur **[!UICONTROL Save Client]**.

   ![Formulaire client OAuth 2.0](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. Copiez le **[!UICONTROL Client ID]** et le secret client du message de confirmation.

>[!WARNING]
>
>Le secret client est affiché une seule fois. Stockez-le dans un gestionnaire de secrets. Ne le placez jamais dans le code du storefront, les en-têtes de requête MCP ou le contrôle de code source.

>[!IMPORTANT]
>
>Les acheteurs ne sont pas invités à approuver le client sur un écran de consentement lorsqu’ils se connectent via un storefront découplé. L’enregistrement d’un client l’approuve pour chaque acheteur qui se connecte. Enregistrez uniquement les clients de confiance et n’accordez que les portées dont ils ont besoin.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### Portées {#scopes}

| Portée | Permet à l’agent de |
| --- | --- |
| `cart_read` | Lire le panier |
| `cart_write` | Ajouter, mettre à jour et supprimer des articles du panier, et extraire |
| `customer_orders_read` | Lire les commandes de l’acheteur |
| `customer_profile_read` | Lire les informations du compte de l’acheteur |
| `customer_profile_write` | Mettre à jour les informations du compte de l’acheteur |
| `customer_addresses_read` | Lire les adresses de l&#39;acheteur |
| `customer_addresses_write` | Ajouter, mettre à jour et supprimer les adresses de l’acheteur |
| `wishlist_read` | Lire la liste des souhaits de l&#39;acheteur |

Un jeton d’accès ne peut appeler que les opérations GraphQL liées à ses portées. Une opération sur deux est refusée avec une erreur `graphql-authorization`. Les requêtes de catalogue, de magasin et de CMS n’ont pas besoin d’étendue.

## Étape 2 : Configurer les paramètres du storefront {#storefront-settings}

Le serveur MCP Shopper reçoit l’URL du storefront et les URL des politiques pour chaque vue du magasin. Commerce utilise l’URL de connexion pour envoyer les acheteurs à la page de connexion de droite.

1. Dans l’administration Commerce, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**.

1. Select la vue du magasin dans le sélecteur **[!UICONTROL Scope]**.

1. Développez la section **[!UICONTROL Storefront]** et passez en revue les valeurs. Les champs vides affichent une valeur suggérée.

   | Champ | Description |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | Page d’accueil du storefront sur laquelle les acheteurs continuent leur panier. |
   | **[!UICONTROL Sign-in URL]** | Page de storefront sur laquelle les acheteurs se connectent pour lier leur compte à un agent d’IA. Voir [Étape 3](#sign-in-page). [!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."} La valeur suggérée est la page de connexion native (`customer/account/login`) ou `customer/login` lorsque le module de réseau CDN [!DNL Fastly] est configuré avec un ID de service et un jeton API et que le service [!DNL Fastly] achemine vers [!DNL Edge Delivery Services]. |
   | **[!UICONTROL Privacy Policy URL]** | Page de politique de confidentialité du storefront. |
   | **[!UICONTROL Terms of Service URL]** | Page des conditions d’utilisation du storefront. |

   Toutes les valeurs doivent être des URL `https` absolues.

   ![Paramètres du storefront Shopper MCP](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. Cliquez sur **[!UICONTROL Save Config]**.

   Tant que vous n’avez pas enregistré, l’URL de storefront et l’URL de connexion utilisent les valeurs suggérées. La politique de confidentialité et les URL des conditions d’utilisation ne sont publiées qu’après l’enregistrement.

## Étape 3 : Préparer la page de connexion {#sign-in-page}

La page de connexion est l’endroit où l’agent envoie l’acheteur. La page reçoit les paramètres de requête OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) dans sa chaîne de requête.

Suivez le guide correspondant à votre storefront :

| Storefront | Guide |
| --- | --- |
| Commerce Storefront optimisé par [!DNL Edge Delivery Services] | [Préparer la page de connexion à Commerce Storefront](authentication/eds-storefront.md) |
| Autre vitrine découplée | [Préparer une page de connexion à un storefront découplé](authentication/headless-storefront.md) |
| [!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."} du storefront Luma | [Préparer la page de connexion au storefront Luma](authentication/luma-storefront.md) |

### Acheminer les chemins OAuth 2.0 dans [!DNL Fastly] {#fastly}

[!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}

Vous pouvez définir l’émetteur du serveur d’autorisation dans **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**. Si vous laissez le champ vide, le serveur utilise l’URL de base sécurisée de la vue du magasin.

Si [!DNL Fastly] sert à la fois votre storefront [!DNL Edge Delivery Services] et [!DNL Adobe Commerce] sur le même domaine, configurez Fastly pour acheminer les requêtes pour les chemins d’accès suivants vers [!DNL Adobe Commerce] :

- `/oauth2ac/*` : point d’entrée d’autorisation
- `/rest/V1/oauth2ac/*` : jeton, révocation et points d’entrée introspection
- `/.well-known/oauth-authorization-server` : métadonnées de serveur d’autorisation
- `/.well-known/oauth2ac/jwks` : clés de signature

Si [!DNL Adobe Commerce] s’exécute sur un domaine différent du storefront, définissez **[!UICONTROL Issuer]** sur le domaine storefront et acheminez les mêmes chemins du réseau CDN storefront vers [!DNL Adobe Commerce]. Les métadonnées créent chaque point d’entrée à partir de l’émetteur.

Conserver les en-têtes de cache que [!DNL Adobe Commerce] envoie : les réponses de jeton ne peuvent pas être mises en cache et les clés de métadonnées et de signature peuvent être mises en cache pendant une courte période.

## Étape 4 : Activer le MCP de l’acheteur {#activate}

L’activation enregistre votre boutique auprès du serveur Shopper MCP, de sorte que les agents d’IA puissent trouver vos vitrines et se connecter à vos clients.

1. Dans Commerce Admin, ouvrez la page **[!UICONTROL Shopper MCP]**. Voir [Autorisations d’administrateur](#admin-permissions) pour le chemin du menu.

1. Cliquez sur **[!UICONTROL Activate]**.

   **[!UICONTROL Status]** modifié en **[!UICONTROL Active]** et **[!UICONTROL Last published]** affiche la date et l’heure d’activation. Le **[!UICONTROL Registry entry]** répertorie les points d’entrée publiés et les vues de magasin.

   ![Page de plan client](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

Pour appliquer des mises à jour après avoir ajouté ou modifié les affichages du magasin ou modifié les paramètres du storefront, cliquez sur **[!UICONTROL Republish]**.

Pour désactiver le MCP acheteur, cliquez sur **[!UICONTROL Deactivate]**.  La désactivation ne supprime pas votre boutique du registre.

L’environnement Commerce Services Connector détermine le registre : les clés de production sont publiées en production et les clés de sandbox sont publiées dans sandbox. Pour les points d’entrée du Registre, consultez [Points d’entrée par région et environnement](connect.md#endpoints).

## Étape 5 : vérification de la configuration {#verify}

1. Ouvrez les métadonnées du serveur d’autorisation et confirmez qu’elles renvoient `200` avec l’émetteur, les points d’entrée et les portées :

   | Déploiement | URL des métadonnées |
   | --- | --- |
   | [!DNL Adobe Commerce] sur l’infrastructure cloud ou [!BADGE PaaS sur site uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE SaaS uniquement]{type=Positive url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce as a Cloud Service (infrastructure SaaS gérée par Adobe)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. Vérifiez que la page MCP acheteur affiche **[!UICONTROL Active]**.

1. Dans un environnement hors production, connectez un agent d’IA, demandez-lui d’afficher votre panier et connectez-vous lorsqu’il vous envoie au storefront. Vérifiez que l’agent renvoie ensuite votre panier.

Les métadonnées répertorient le jeton, la révocation et les points d’entrée d’introspection, les clés de signature (JWKS) et les méthodes d’authentification du client prises en charge (`client_secret_basic`, `client_secret_post`).

## Étape suivante {#next-step}

[Se connecter au serveur MCP Shopper](connect.md)
