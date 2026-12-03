---
title: Configurer l’authentification des acheteurs pour Adobe Commerce Optimizer
description: Enregistrez votre serveur d’autorisation OAuth 2.0 et votre client avec le registre MCP, transmettez les résultats de la connexion au serveur d’authentification MCP et demandez à vos outils personnalisés de se connecter à l’acheteur le [!DNL Adobe Commerce Optimizer].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# Configurer l’authentification de l’acheteur pour [!DNL Adobe Commerce Optimizer]

L’authentification de l’acheteur permet aux agents d’IA d’appeler vos outils personnalisés au nom d’un acheteur connecté. Le [!DNL Adobe Commerce Optimizer], l’acheteur se connecte à **votre propre serveur d’autorisation** OAuth 2.0 :

- Adobe ne voit jamais le mot de passe de l’acheteur.
- Adobe obtient, chiffre, stocke et actualise les jetons de l’acheteur. Les agents ne reçoivent jamais de jetons d’acheteur. Ils ne reçoivent qu&#39;un lien de connexion.
- Votre outil personnalisé reçoit le jeton d’accès de l’acheteur dans l’en-tête `X-Tool-Authorization` et le valide comme toute autre requête envoyée à vos API.

Cette page est destinée aux commerçants. Les créateurs d’agents suivent [Configurer un agent AI pour l’authentification des acheteurs](aco-agent.md).

## Composants {#components}

| Composant | Détenu par | Rôle |
| --- | --- | --- |
| Serveur MCP pour acheteurs | Adobe | Point d’entrée `/mcp` que les agents appellent. Authentifie les agents, appelle vos outils personnalisés et demande des jetons d’acheteur au serveur d’authentification MCP. |
| Registre MCP | Adobe | Stocke l’enregistrement de votre serveur et de votre client OAuth 2.0, l’exécution de vos outils personnalisés et les enregistrements d’agents. Vous appelez son API GraphQL. |
| Serveur d’authentification MCP | Adobe | Exécute le flux de code d’autorisation OAuth 2.0 avec PKCE sur votre serveur d’autorisation, stocke, chiffre et actualise les jetons d’acheteur, et avertit les agents. |
| Votre serveur d’autorisation OAuth 2.0 | Marchand | Signe l’acheteur dans et émet des jetons vers le serveur d’authentification MCP. |
| Votre page de redirection (`redirect_uri`) | Marchand | Reçoit le code et l’état d’autorisation après la connexion, les transmet au serveur d’authentification MCP et indique le résultat à l’acheteur. |
| Agent d’IA | Créateur d’agent | Appelle le serveur MCP de l’acheteur, envoie l’acheteur pour qu’il se connecte, reçoit la notification et effectue de nouvelles tentatives. |

## Fonctionnement {#how-it-works}

1. L&#39;agent appelle l&#39;un de vos outils personnalisés sur `/mcp` avec ses informations d&#39;identification d&#39;agent et l&#39;ID de session de l&#39;acheteur (`X-Session-Id`).
1. Le serveur MCP Shopper appelle le runtime de vos outils personnalisés. L&#39;appel ne comporte aucun jeton d&#39;acheteur. Votre exécution répond donc HTTP `401`.
1. Le serveur MCP de l’acheteur demande au serveur d’authentification MCP un jeton pour ce client, cet agent et cette session. Aucun n&#39;existe encore. L&#39;outil renvoie donc `auth_required` avec un lien de connexion (`authorizationUrl`).
1. L’agent affiche le lien vers l’acheteur, qui se connecte et consent sur votre serveur d’autorisation.
1. Votre serveur d’autorisation redirige l’acheteur vers votre `redirect_uri`. Votre serveur principal transfère la chaîne de requête, inchangée, au rappel du serveur d’authentification MCP.
1. Le serveur d’authentification MCP échange le code au point d’entrée de jeton, stocke les jetons et informe le webhook de l’agent (`AUTHORIZED`).
1. L&#39;agent retente le même appel outil avec le même `X-Session-Id`. Le serveur MCP Shopper appelle à nouveau votre runtime avec `X-Tool-Authorization: Bearer <shopper-access-token>`. Votre exécution valide le jeton et renvoie le résultat.

Les appels ultérieurs avec le même ID de session réutilisent le jeton. Lorsque votre serveur émet des jetons d’actualisation, le serveur d’authentification MCP actualise automatiquement le jeton d’accès, de sorte que l’acheteur n’ait pas à se reconnecter.

>[!NOTE]
>
>Les jetons d’acheteur sont liés à un client, un agent et une session d’acheteur.

## Avant de commencer {#before-you-begin}

- Votre instance [!DNL Adobe Commerce Optimizer] a été intégrée au serveur Shopper MCP. Voir [Accès anticipé](../early-access.md).
- Vous disposez d’un serveur d’autorisation OAuth 2.0 pour vos clients qui prend en charge le code d’autorisation accordé avec PKCE (`S256`) et les clients confidentiels (authentification du client HTTP de base).
- Vous disposez d’un site web HTTPS public où vous pouvez héberger la page de redirection.
- L’exécution de vos outils personnalisés est déployée. Voir [Créer un serveur d&#39;outils personnalisé](../custom-tools/create-server.md).
- Vous disposez des informations d’identification de serveur à serveur OAuth fournies par Adobe pour obtenir un jeton de service IMS. Vous envoyez ce jeton au registre MCP et au rappel du serveur d’authentification MCP.

### Informations requises {#required-information}

| Informations | Description | Exemple |
| --- | --- | --- |
| ID de client | Identifiant d&#39;instance de votre instance [!DNL Adobe Commerce Optimizer], que les agents envoient `X-Environment-Id`. Utiliser la même valeur dans chaque enregistrement. | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| Afficher l’ID | Identifiant de la vue [!DNL Adobe Commerce Optimizer] (`X-View-Id`). | `<your-view-id>` |
| URL de Storefront | URL HTTPS publique du storefront (`websiteUrl`). | `https://www.example.com` |
| Point d’entrée d’autorisation | URL HTTPS où les acheteurs se connectent. | `https://login.example.com/oauth2/authorize` |
| Point d’entrée du jeton | URL HTTPS qui émet des jetons, accessible à partir d’Internet. | `https://login.example.com/oauth2/token` |
| ID client et secret client | Client confidentiel que vous créez sur votre serveur d’autorisation pour le serveur MCP Shopper. | `smcp-client` |
| URI de redirection | Page de votre site qui reçoit l’acheteur après sa connexion. Voir [Étape 6](#redirect-page). | `https://www.example.com/oauth/smcp-callback` |
| Portées (facultatif) | Portées OAuth 2.0 dont vos outils personnalisés ont besoin. | `openid orders:read` |
| URL d’exécution | Point d’entrée MCP de l’exécution de vos outils personnalisés sur [!DNL Adobe I/O Runtime]. Voir [Étape 2](#custom-tools). | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| Identifiants du service IMS | Informations d’identification de serveur à serveur OAuth pour appeler le registre MCP et le rappel du serveur d’authentification MCP. | Fourni par Adobe |

### Points d’entrée par environnement {#endpoints}

| Service | Production | Sandbox |
| --- | --- | --- |
| Serveur MCP Shopper (agents) | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| API GraphQL du registre MCP | UE : `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA : `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Rappel du serveur d’authentification MCP | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>Démarrer dans l’environnement Sandbox. Les enregistrements sont effectués par environnement. Répétez-les en production lorsque vous êtes prêt à les publier.

## Étape 1 : obtenir un jeton de service IMS {#ims-token}

Demandez un jeton avec les informations d’identification de serveur à serveur OAuth fournies par Adobe dans le [!DNL Adobe Developer Console] :

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

Envoyez chaque requête du registre MCP en tant que GraphQL `POST` au registre de votre environnement, avec le jeton dans l’en-tête `Authorization: Bearer`. Pour vérifier votre accès, exécutez :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

La réponse renvoie `null` jusqu’à ce que vous enregistriez votre serveur d’autorisation à l’étape [3](#register-server). Transmettez des secrets en tant que variables GraphQL plutôt qu’en ligne.

## Étape 2 : enregistrement de vos outils personnalisés {#custom-tools}

Seuls les outils personnalisés peuvent demander la connexion de l’acheteur à [!DNL Adobe Commerce Optimizer]. Enregistrez d’abord le point d’entrée MCP de l’exécution de vos outils personnalisés :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

Le registre utilise l&#39;URL exacte que vous fournissez et n&#39;ajoute pas `/mcp`. Après avoir déployé les modifications d&#39;outil, appelez `refreshCustomTools(tenantId: "<tenant-id>")`.

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## Étape 3 : préparation de votre serveur d’autorisation OAuth 2.0 {#prepare-server}

Créez un **client confidentiel** pour le serveur MCP Shopper sur votre serveur d’autorisation, puis vérifiez ces conditions requises :

| Exigence | Détails |
| --- | --- |
| Point d’entrée d’autorisation | URL `https://` absolue qui prend en charge `response_type=code` avec PKCE `S256`. Il ne doit pas déjà contenir de paramètre que le serveur d’authentification MCP ajoute (`response_type`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `scope`) et ne doit pas contenir de fragment (`#`). |
| URI de redirection | Votre page de redirection ([Étape 6](#redirect-page)), exactement comme vous l’avez enregistrée à [Étape 5](#register-client). |
| Point d’entrée du jeton | URL `https://` absolue sur un hôte public. Les hôtes qui se résolvent sur des adresses privées, de bouclage, link-local ou autres adresses réservées sont refusés. Accepte l’authentification du client HTTP de base (`client_secret_basic`) avec un corps de formulaire pour `grant_type=authorization_code` (avec `code`, `redirect_uri` et `code_verifier`) et `grant_type=refresh_token`. Répond dans les 5 secondes. |
| Réponse du jeton | Contient un `access_token` et un `token_type` `Bearer` non vides. `expires_in` doit durer plus de 5 minutes, car les jetons sont actualisés 5 minutes avant leur expiration. Sans `expires_in`, 30 minutes sont supposées. `refresh_token` est facultatif, mais recommandé : sans cela, l’acheteur se reconnecte à l’expiration du jeton d’accès. `scope` est facultatif et, lorsqu’il est présent, doit être une chaîne séparée par des espaces. Les portées accordées sont lues à partir de celui-ci, ou à partir de la revendication `scope` du jeton d’accès (JWT). Si votre serveur accorde moins de portées que demandé, la connexion réussit toujours avec les portées accordées uniquement. |
| Portées (facultatif) | Publiez les métadonnées du serveur d’autorisation (RFC 8414) à l’adresse `https://<storefront-host>/.well-known/oauth-authorization-server` avec `scopes_supported`. Le registre le lit lorsque vous enregistrez des étendues ([Étape 5](#register-client)). Si votre serveur d’autorisation s’exécute sur un domaine différent du storefront, acheminez `/.well-known/oauth-authorization-server` de votre réseau CDN storefront vers votre serveur d’autorisation. |

## Étape 4 : enregistrer votre serveur d’autorisation OAuth 2.0 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| Champ | Obligatoire | Remarques |
| --- | --- | --- |
| `tenantId` | Oui | Votre identifiant client (`X-Environment-Id`). |
| `authorizationEndpoint` | Oui | URL absolue `https://`. Voir [Étape 3](#prepare-server). |
| `tokenEndpoint` | Oui | URL `https://` absolue sur un hôte public. Voir [Étape 3](#prepare-server). |
| `type` | Avec `storefronts` | `ACO` |
| `storefronts` | Si vous utilisez des portées | Une entrée par vue [!DNL Adobe Commerce Optimizer]. Chaque entrée nécessite `viewId`. Toutes les URL sont des URL absolues de `https://`. Le premier storefront avec un `websiteUrl` est utilisé pour lire vos métadonnées d&#39;étendues. |
| `customerAccountType` | Non | `GLOBAL` ou `WEBSITE` : mode de partage des comptes clients. |

>[!CAUTION]
>
>L’enregistrement à nouveau pour le même client remplace chaque champ à l’exception de `createdAt`. Les champs que vous laissez de côté sont effacés, alors envoyez toujours l’enregistrement complet.

## Étape 5 : enregistrement de votre client OAuth 2.0 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri` est **votre page de redirection** ([Étape 6](#redirect-page)), et non une URL Adobe. Il doit correspondre à l’URI de redirection configuré pour le client sur votre serveur d’autorisation.
- Le secret client est chiffré avant d’être stocké et n’est jamais renvoyé ni consigné.
- `scopes` est facultatif. Chaque étendue comprend 1 à 256 caractères ASCII imprimables, à l’exception de l’espace, `"` et `\`. Vous pouvez enregistrer jusqu’à 50 portées distinctes. Les doublons sont supprimés et les portées sont sensibles à la casse. Enregistrez d’abord le serveur ([Étape 4](#register-server)) avec un storefront `websiteUrl` : chaque portée doit être répertoriée dans `scopes_supported` sur `https://<websiteUrl-host>/.well-known/oauth-authorization-server`, qui est lue avec une temporisation de 5 secondes et sans suivre les redirections.
- Les étendues sont fixes par identifiant client. Pour les modifier, créez un nouveau client sur votre serveur d’autorisation et enregistrez son identifiant client et son secret.

### Erreurs de registre {#registry-errors}

| Code | Signification | Que faire |
| --- | --- | --- |
| `BAD_REQUEST` | Un champ est manquant ou non valide, par exemple une URL `https`, une portée non valide ou une portée non prise en charge. Le message nomme le champ, jamais le secret. | Corrigez le champ et renvoyez la requête. Rien n&#39;a été stocké. |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later` ou une autre erreur de serveur. | Réessayez ultérieurement. Vous pouvez réessayer en toute sécurité. |

## Étape 6 : Héberger votre page de redirection {#redirect-page}

Après la connexion, votre serveur d’autorisation redirige le navigateur de l’acheteur vers votre `redirect_uri` avec `code` et `state`, ou avec `error` et `state`. Sur **votre serveur**, la page doit :

1. Transférez la chaîne de requête **inchangée** au rappel du serveur d’authentification MCP, `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`, avec `Authorization: Bearer <ims-service-token>`.
1. Redirigez le navigateur (`302`) vers une page de résultats dont l’URL comporte **no** `code` ou `state`, et affichez un message en fonction du résultat. Voir [Messages pour l&#39;acheteur](#shopper-messages). Si l’acheteur actualise la page de résultats, le rappel n’est pas renvoyé.

Exemple de gestionnaire de redirection (Node.js et Express) :

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### Réponses de rappel {#callback-responses}

| Situation | HTTP | Réponse | Ce que cela signifie |
| --- | --- | --- | --- |
| Connecté | `200` | `{"status":"AUTHORIZED"}` | Les jetons sont stockés et l’agent est averti. |
| L’acheteur ou votre serveur d’autorisation a refusé la demande | `200` | `{"status":"DENIED","error":"access_denied"}` (exemple) | Rien n’est stocké et l’agent est averti. `error` est le code d’erreur OAuth 2.0 renvoyé par votre serveur. Il est omis lorsque le code n’est pas une erreur OAuth 2.0 standard. |
| Votre serveur accorde moins de portées que demandé | `200` | `{"status":"AUTHORIZED"}` | Les jetons sont stockés avec les portées accordées uniquement et l’agent est averti. Votre outil personnalisé gère les appels nécessitant une portée manquante ([Étape 7](#custom-tool-responses)). Vérifiez les étendues que votre serveur accorde à ce client. |
| `code` ou `error` manquant, répété ou supplémentaire | `400` | `invalid_request` | Transférez la chaîne de requête d’origine inchangée. |
| État inconnu, expiré ou utilisé | `400` | `invalid_state` | Les liens de connexion sont valides pendant 10 minutes et peuvent être utilisés une seule fois. Démarrez une nouvelle connexion. |
| Le point d’entrée du jeton a rejeté le code | `400` | `invalid_grant` | Démarrez une nouvelle connexion. |
| Client mal configuré | `502` | `server_error` | Corrigez votre enregistrement ou votre serveur d’autorisation, puis démarrez une nouvelle connexion. Voir [Dépannage](#troubleshooting). |
| Dépendance non disponible | `503` | `temporarily_unavailable` | Démarrez une nouvelle connexion. Si la nouvelle tentative renvoie `invalid_state`, la tentative a déjà été utilisée. |

Les réponses d&#39;erreur (`4xx` et `5xx`) sont JSON, `{"error": "<code>", "error_description": "..."}`. Le tableau présente le code `error`.

### Messages pour l’acheteur {#shopper-messages}

Affichez un message pour chaque résultat à l’acheteur :

| Résultat | Réponse de rappel | Message suggéré |
| --- | --- | --- |
| Connecté | `"status": "AUTHORIZED"` | Vous êtes connecté. Vous pouvez revenir à la conversation. |
| Refusé | `"status": "DENIED"` | L’accès a été refusé. Vous pouvez réessayer à partir de la conversation. |
| Lien expiré ou déjà utilisé | `"error": "invalid_state"` | Ce lien a expiré ou a déjà été utilisé. Demandez-en un nouveau dans la conversation. |
| Toute autre erreur ou aucune réponse | Toute autre erreur ou une temporisation | Nous n&#39;avons pas pu terminer la connexion. Réessayez à partir de la conversation. |

## Étape 7 : faire en sorte que vos outils personnalisés demandent la connexion de l’acheteur {#custom-tool-responses}

Répondez à chaque requête de Shopper MCP Server comme suit :

| Requête | Répondre avec |
| --- | --- |
| `initialize`, `tools/list` | Une réponse normale. Ne répondez jamais `401` ici en cas d&#39;acheteur manquant : un `401` sur `initialize` signifie que les informations d&#39;identification de service du serveur MCP d&#39;acheteur ont été rejetées. |
| `tools/call` pour un outil qui a besoin d’un acheteur, sans `X-Tool-Authorization` ou avec un jeton non valide ou ayant expiré | Statut HTTP `401`. Le serveur MCP de l’acheteur démarre ensuite la connexion de l’acheteur. |
| `tools/call` avec `X-Tool-Authorization: Bearer <shopper-access-token>` | Validez le jeton par rapport à votre serveur d’autorisation (signature ou introspection, expiration, audience et portées), identifiez l’acheteur à partir de celui-ci et renvoyez le résultat. |
| `tools/call` avec un jeton valide qui n’a pas d’étendue dont l’outil a besoin | Un résultat d’outil normal qui explique l’autorisation manquante. Ne répondez pas `401`, car la connexion à nouveau accorde les mêmes portées. |
| `tools/call` pour un outil qui n&#39;a pas besoin d&#39;un acheteur | Un résultat normal. |

>[!IMPORTANT]
>
>Identifiez l’acheteur uniquement à partir du jeton validé, jamais à partir des arguments de l’outil. Si votre runtime répond toujours `401` à la reprise avec un jeton, l’agent reçoit `auth_unavailable`, et non un nouveau lien de connexion.

## Étape 8 : vérifier la configuration {#verify}

1. Interrogez l’enregistrement de votre serveur et vérifiez les points d’entrée et les storefronts :

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. Si vous utilisez des portées, vérifiez que `https://<storefront-host>/.well-known/oauth-authorization-server` les répertorie.

1. Avec le créateur d’agent, exécutez le test de bout en bout dans le sandbox :

   1. Appelez un outil personnalisé qui a besoin d’un acheteur, avec un nouveau `X-Session-Id`. Attendez `auth_required`.
   1. Ouvrez `authorizationUrl` dans un navigateur et connectez-vous avec un acheteur de test.
   1. Vérifiez que votre page de redirection affiche le message de réussite et que le rappel a renvoyé `AUTHORIZED`.
   1. Vérifiez que le webhook de l’agent reçoit `{"status": "AUTHORIZED"}` avec le même `state`.
   1. Réessayez l’appel d’outil avec le même `X-Session-Id`. Attendez-vous aux données de l’acheteur.
   1. Rappelez l’outil plus tard avec le même `X-Session-Id`. Aucune nouvelle connexion n’est nécessaire.

   Votre runtime reçoit `X-Tool-Authorization` uniquement lors de la nouvelle tentative et l’agent ne voit jamais de jeton d’acheteur.

## Tenir à jour votre inscription {#maintain}

| Tâche | Comment |
| --- | --- |
| Faire pivoter le secret client (recommandé une fois par an) | &#x200B;1. Ajoutez un nouveau secret au client sur votre serveur d&#39;autorisation et conservez l&#39;ancien.<br>2. Appelez `rotateOAuth2ClientSecret`, comme indiqué après ce tableau. Le secret précédent est toujours utilisé comme solution de secours pendant 7 jours.<br>3. Supprimez l’ancien secret de votre serveur d’autorisation dans ces 7 jours. |
| Modifier les portées | Créez un nouveau client sur votre serveur d’autorisation et enregistrez son identifiant client et son secret ([Étape 5](#register-client)). Les jetons émis vers l’ancien client continuent à fonctionner jusqu’à leur expiration. |
| Mettre à jour des points d’entrée ou des storefronts | Enregistrez à nouveau avec l’entrée complète ([Étape 4](#register-server)). |
| Supprimer l’authentification de l’acheteur | Appelez les mutations de suppression, comme indiqué après ce tableau. |

Faites pivoter le secret client :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

Supprimez l’authentification de l’acheteur et l’enregistrement des outils personnalisés :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## Limites et délais {#limits}

| Poste | Valeur |
| --- | --- |
| Lien de connexion (`state`) | Valable 10 minutes. Peut être utilisé une seule fois. |
| Actualisation du jeton d’accès | 5 minutes avant expiration. On suppose que 30 minutes se produisent sans `expires_in`. |
| Rétention du jeton d’actualisation | 365 jours après sa dernière conservation. |
| Point d’entrée du jeton | 5 secondes par requête. Doit se trouver sur un hôte public. |
| Secret client après rotation | Le secret précédent est conservé comme solution de secours pendant 7 jours. |
| Portées | Au maximum 50 portées distinctes, chacune comprise entre 1 et 256 caractères. |
| Découverte d’outils personnalisés | 15 secondes, 4 Mo par réponse, 8 Mo au total et 1 000 outils. |

## Dépannage {#troubleshooting}

| Problème | Solution |
| --- | --- |
| L’enregistrement des portées échoue avec `BAD_REQUEST`. | Enregistrez d’abord le serveur, avec un storefront comportant un `websiteUrl`. `https://<websiteUrl-host>/.well-known/oauth-authorization-server` doit répondre dans les 5 secondes, sans redirection, et répertorier chaque portée dans `scopes_supported`. L’enregistrement du même ID client avec différentes portées est rejeté. Utilisez un nouveau client. |
| Le rappel renvoie `502` `server_error`. | L’enregistrement client ou le serveur d’autorisation est mal configuré. Vérifiez que l’ID client et le secret correspondent à votre serveur d’autorisation, et que le point d’entrée du jeton est public et répond avec `access_token`, `token_type` `Bearer` et un `expires_in` de plus de 5 minutes. |
| L&#39;agent obtient `auth_unavailable` au lieu d&#39;un lien de connexion. | Vérifiez que le serveur d’autorisation ([Étape 4](#register-server)) et le client ([Étape 5](#register-client)) sont enregistrés pour ce client, et que le point d’entrée d’autorisation ne comporte aucun fragment (`#`) et ne contient pas déjà des paramètres OAuth 2.0 tels que `client_id` ou `scope`. Vérifiez également que votre runtime accepte le jeton de l’acheteur lors de la nouvelle tentative. |
| Le rappel renvoie `invalid_state`. | Le lien a expiré (10 minutes), était déjà utilisé ou la demande a été transférée deux fois. Laissez l’agent appeler à nouveau l’outil pour obtenir un nouveau lien. |

### FAQ {#faq}

**Les agents voient-ils le mot de passe ou les jetons de l&#39;acheteur ?**

Non. L’acheteur se connecte à votre serveur d’autorisation. Adobe stocke les jetons chiffrés et les envoie uniquement à vos outils personnalisés.

**Quels outils demandent la connexion de l&#39;acheteur ?**

Seuls les outils personnalisés qui répondent à HTTP `401` sur `tools/call`. Voir [Étape 7](#custom-tool-responses).

**Ai-je besoin de jetons d’actualisation ?**

Non, mais sans eux, l’acheteur se connecte à nouveau à chaque expiration du jeton d’accès.

**Mon point d&#39;entrée de jeton peut-il se trouver sur un réseau privé ?**

Non. Il doit être résolu en adresses publiques uniquement, utiliser `https://` et être accessible à partir d&#39;Internet.

## Étape suivante {#next-step}

Partagez votre ID client, votre ID d’affichage et le point d’entrée du serveur MCP Shopper avec les créateurs d’agents qui suivent [Configurer un agent AI pour l’authentification des acheteurs](aco-agent.md).
