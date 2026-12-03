---
title: Préparer une page de connexion à Headless Storefront
description: Implémentez la remise OAuth 2.0 pour les agents AI sur les pages de connexion et de création de compte d’un storefront découplé personnalisé avec l’API GraphQL [!DNL Adobe Commerce].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# Préparer une page de connexion à storefront découplé

Si votre storefront n&#39;est pas basé sur le storefront Commerce optimisé par [!DNL Edge Delivery Services], implémentez ce contrat sur vos pages de connexion et de création de compte. Les pages terminent la requête OAuth 2.0 avec l’API GraphQL [!DNL Adobe Commerce].

1. Lisez les paramètres de requête à partir de la chaîne de requête de la page de connexion :

   | Paramètre | Obligatoire | Description |
   | --- | --- | --- |
   | `response_type` | Oui | Doit être `code`. |
   | `client_id` | Oui | Identifiant du client OAuth 2.0 enregistré dans l’administration Commerce. |
   | `redirect_uri` | Oui | Doit correspondre exactement à un URI de redirection enregistré pour le client. |
   | `code_challenge` | Oui | Défi du code PKCE. |
   | `code_challenge_method` | Oui | Doit être `S256`. |
   | `scope` | Non | Portées séparées par des espaces. Sans cela, les portées autorisées du client s’appliquent. |
   | `state` | Non | Renvoyé inchangé au client. |

1. Conservez les paramètres pendant que l’acheteur se connecte ou crée un compte, par exemple dans `sessionStorage` pour l’onglet actuel du navigateur. Ils ne contiennent aucun secret.

1. Connectez l’acheteur comme d’habitude, par exemple avec la mutation `generateCustomerToken`.

1. Appelez la mutation `issueOauthAuthorizationCode` sur HTTPS, avec le jeton client dans l’en-tête `Authorization: Bearer` :

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. Envoyez le navigateur à `redirect_url`, par exemple avec `window.location.assign()`. L’URL transmet `code`, `state` et `iss`, ou un `error` OAuth 2.0 géré par l’agent. Le code peut être utilisé une seule fois et expire au bout de cinq minutes.

Si la mutation renvoie une erreur GraphQL, ne pas rediriger. Affichez plutôt l’erreur à l’acheteur. Cela se produit lorsque le client ou l’URI de redirection n’est pas valide, que la requête n’utilise pas HTTPS ou que le jeton n’est pas un jeton client.

Pour permettre aux acheteurs de voir et de supprimer les agents qu’ils ont liés, par exemple sur la page du compte, utilisez la requête `customerOauthAuthorizations` et la mutation `revokeOauthAuthorization(client_id)`.

## Étape suivante {#next-step}

Revenez à [Configurer l’authentification de l’acheteur](../authentication.md#activate) et activez le MCP de l’acheteur.
