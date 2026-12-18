---
title: Configurer un agent AI pour l’authentification des acheteurs sur Adobe Commerce Optimizer
description: Intégrez votre agent AI au registre MCP, envoyez les informations d'identification de l'agent et une session d'acheteur au serveur MCP Shopper, gérez les demandes de connexion, recevez des notifications webhook et relancez les appels d'outil pour les commerçants [!DNL Adobe Commerce Optimizer].
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# Configurer un agent AI pour l’authentification des acheteurs

Utilisez ce guide pour ajouter la connexion de l&#39;acheteur à un agent AI qui appelle le serveur MCP de l&#39;acheteur pour un commerçant [!DNL Adobe Commerce Optimizer]. Vous apprendrez à intégrer l’agent et à inclure ses informations d’identification et un identifiant de session client dans les requêtes. Le guide explique également comment gérer les demandes de connexion, recevoir des notifications et effectuer de nouvelles tentatives

Pour connaître le fonctionnement du flux et ce que le commerçant configure, consultez [Fonctionnement](aco-merchant.md#how-it-works).

## Avant de commencer {#before-you-begin}

- Vous disposez des informations d’identification de serveur à serveur OAuth fournies par Adobe pour obtenir un jeton de service IMS pour l’API MCP Registry. Voir [Obtenir un jeton de service IMS](aco-merchant.md#ims-token).
- Vous disposez d’un point d’entrée HTTPS public qui peut recevoir des notifications webhook.
- Vous disposez d’un emplacement pour stocker un secret (la clé API de l’agent), tel qu’un gestionnaire de secrets.
- Du commerçant, vous disposez de l’identifiant client (`X-Environment-Id`) et de l’identifiant de vue (`X-View-Id`).

Pour les URL du serveur MCP Shopper et du registre MCP, voir [Obtenir le point d’entrée](../connect.md#get-endpoint) et [par région et par environnement](../connect.md#endpoints).

## Étape 1 : enregistrer votre agent {#register-agent}

Appelez `onboardAgent` sur le registre MCP avec votre URL webhook :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl` est une URL `https://` absolue sur un hôte public, comportant au maximum 2 048 caractères. Voir [Étape 4](#webhook).
- La réponse contient vos `agentId` et `apiKey` (64 caractères hexadécimaux en minuscules). Envoyez toujours la clé telle qu’elle est renvoyée.
- L&#39;enregistrement d&#39;un agent n&#39;est pas lié à un marchand. Utilisez les mêmes informations d’identification pour chaque client [!DNL Adobe Commerce Optimizer].

>[!WARNING]
>
>La clé API ne s’affiche qu’une seule fois. Stockez-le dans un gestionnaire de secrets. Ne le placez jamais dans le contrôle de code source, les URL ou les journaux.

## Étape 2 : envoyer les informations d’identification de l’agent et une session client {#headers}

Envoyez ces en-têtes à chaque appel au serveur MCP Shopper :

| En-tête | Obligatoire | Valeur |
| --- | --- | --- |
| `X-Agent-ID` | Toujours | Votre `agentId`. |
| `X-Agent-Key` | Toujours | Votre `apiKey`, tel qu&#39;il a été renvoyé lors de l&#39;enregistrement. |
| `X-Environment-Id` | Toujours | Identifiant du client du commerçant. |
| `X-View-Id` | Toujours | ID de vue [!DNL Adobe Commerce Optimizer] du commerçant. Obligatoire pour acheminer l&#39;appel en tant que [!DNL Adobe Commerce Optimizer]. |
| `X-Session-Id` | Lorsqu’un outil a besoin d’un acheteur | Votre identifiant pour la conversation de l’acheteur : au moins 32 caractères à partir de `A-Z`, `a-z`, `0-9`, `.`, `_` et `-`. Envoyez-le à chaque appel de cette conversation. |
| `X-Mcp-Registry` | Toujours | `true`. Le serveur MCP de l’acheteur lit ensuite l’enregistrement du commerçant dans le registre MCP. Sans cet en-tête, les outils personnalisés du vendeur ne sont pas chargés et la connexion de l’acheteur n’est pas disponible. |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- Générez des identifiants de session avec un générateur aléatoire sécurisé ; par exemple `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` (43 caractères).
- Traitez l’ID de session comme un cookie de session : impossible à deviner, jamais dans les URL ou les journaux et jamais partagé entre les acheteurs.
- Un ID de session appartient à votre agent. Si un autre agent envoie le même ID de session, il obtient une session distincte et sa propre connexion.
- Réutilisez le même ID de session pour réutiliser la connexion de l’acheteur. Lorsque le jeton d’accès expire dans les 5 minutes, l’appel suivant l’actualise ou demande à l’acheteur de se reconnecter s’il n’existe aucun jeton d’actualisation utilisable. Utilisez un nouvel ID de session pour recommencer, par exemple lorsque l’acheteur se déconnecte ou qu’un autre acheteur utilise l’agent.
- Les informations d&#39;identification d&#39;agent manquantes ou incorrectes renvoient le HTTP `401` avec `{"error": "unauthorized", "message": "Invalid agent credentials."}`.

## Étape 3 : gérer les demandes de connexion {#sign-in-requests}

Lorsqu’un outil ne peut pas s’exécuter sans acheteur connecté, le résultat de l’outil est `isError: true` et son contenu textuel est un objet JSON :

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | Lorsque | Que faire |
| --- | --- | --- |
| `auth_required` | L’acheteur ne s’est pas encore connecté ou doit se reconnecter. | Afficher `authorizationUrl` à l&#39;acheteur. Il expire à `expiresAt`, au bout de 10 minutes. Mémorisez `state` pour cette conversation et attendez le webhook ([Étape 4](#webhook)). |
| `session_id_required` | `X-Session-Id` est manquant ou malformé. | Envoyez un `X-Session-Id` valide et réessayez. |
| `auth_unavailable` | La connexion est temporairement indisponible ou l&#39;exécution du commerçant a rejeté le jeton de l&#39;acheteur. | Réessayez ultérieurement. Si l&#39;erreur persiste, contactez le commerçant. |

>[!NOTE]
>
>Ne transmettez jamais de jetons d’acheteur vous-même. Les outils n’acceptent pas d’argument `auth_token`, et l’en-tête `Authorization` que vous envoyez n’est jamais transféré à [!DNL Adobe Commerce] ou à des outils personnalisés.

## Étape 4 : recevoir des notifications webhook {#webhook}

Une fois la connexion terminée, le serveur d’authentification MCP envoie :

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | Lorsque | `error` |
| --- | --- | --- |
| `AUTHORIZED` | L’acheteur s’est connecté et les jetons sont stockés. | Absent |
| `DENIED` | L&#39;acheteur ou le serveur d&#39;autorisation du commerçant a refusé la demande. | Le code d’erreur OAuth 2.0, par exemple `access_denied` ou `invalid_scope`. Absent lorsque le serveur d’autorisation a renvoyé un code non standard. |
| `FAILED` | La connexion n&#39;a pas pu être établie. | `invalid_grant`, `temporarily_unavailable` ou `server_error` |

- Répondez avec un `2xx` dans les 5 secondes. Les réponses `5xx`, les dépassements de délai et les erreurs de connexion font l’objet de reprises, avec 3 tentatives au total et une interruption exponentielle de 0,5 seconde. Les réponses `3xx` et `4xx` ne sont pas reprises et les redirections ne sont pas suivies.
- La diffusion est le meilleur effort. Si aucune notification n’arrive, laissez l’acheteur vous indiquer qu’il a terminé, puis réessayez quand même.
- Utilisez `tenantId` et `state` pour trouver la conversation.

>[!IMPORTANT]
>
>Les notifications ne sont pas signées et ne contiennent jamais de jetons ni d’ID de session. Traitez-les comme un signal indiquant de réessayer, et non comme une preuve de connexion.

## Étape 5 : relancer l’appel de l’outil {#retry}

| Notification | Étape suivante |
| --- | --- |
| `AUTHORIZED` | Réessayez le même appel d’outil avec les mêmes en-têtes `X-Session-Id` et . Le serveur MCP Shopper transmet désormais le jeton de l’acheteur à l’outil personnalisé. |
| `DENIED` | Vérifier `error`. Pour `access_denied` ou aucune erreur, indiquez à l&#39;acheteur que la connexion a été annulée. L’appel de l’outil recommence une nouvelle connexion. Pour `temporarily_unavailable`, réessayez plus tard. Pour tout autre code, par exemple `invalid_scope`, `unauthorized_client` ou `server_error`, le commerçant doit d’abord corriger sa configuration. N’essayez pas de réessayer dans une boucle. |
| `FAILED` | Pour `invalid_grant` ou `temporarily_unavailable`, appelez à nouveau l’outil pour démarrer une nouvelle connexion. Pour `server_error`, le commerçant doit d&#39;abord corriger sa configuration. |

## Gérer les informations d’identification de l’agent {#manage}

Faites pivoter la clé API :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

La nouvelle clé n’est affichée qu’une seule fois. La clé précédente continue à fonctionner jusqu’à ce que les validations mises en cache expirent, pendant environ 2 minutes (120 secondes).

Supprimez l’agent :

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## Dépannage {#troubleshooting}

| Problème | Solution |
| --- | --- |
| L’agent obtient le HTTP `401` `Invalid agent credentials.` | Vérifiez à la fois `X-Agent-ID` et `X-Agent-Key`, et vérifiez que la clé n&#39;a pas pivoté et que l&#39;agent n&#39;a pas été supprimé. |
| Échec de `onboardAgent` ou `rotateAgentApiKey` avec `Agent key generation is temporarily unavailable`. | Aucun agent ou clé n&#39;a été créé ou modifié. Relancez l’appel ultérieurement. |
| Les outils personnalisés du commerçant sont manquants dans `tools/list`. | Envoyer `X-Mcp-Registry: true`. Les outils personnalisés sont chargés uniquement à partir du registre MCP. |
| L&#39;agent obtient `auth_unavailable` au lieu d&#39;un lien de connexion. | Vérifiez que vous envoyez `X-Mcp-Registry: true`. Si vous le faites, l’enregistrement ou l’exécution du commerçant est mal configuré. Voir la section [dépannage des commerçants](aco-merchant.md#troubleshooting). |
| Le webhook n’arrive jamais. | Vérifiez que l’URL webhook est une URL `https://` publique, répond à `2xx` dans les 5 secondes et ne redirige pas. La diffusion est le meilleur effort. Réessayez donc l’appel de l’outil. |

## Limites {#limits}

| Poste | Valeur |
| --- | --- |
| Lien de connexion (`state`) | Valable 10 minutes. Peut être utilisé une seule fois. |
| `X-Session-Id` | Au moins 32 caractères de `A-Z`, `a-z`, `0-9`, `.`, `_` et `-`. |
| Webhook | 3 tentatives, 5 secondes chacune, retour exponentiel de 0,5 seconde. |
| URL du Webhook | `https://`, hôte public, 2 048 caractères maximum. |

## Étape suivante {#next-step}

[Connectez-vous au serveur Shopper MCP](../connect.md) et vérifiez que les outils personnalisés du commerçant apparaissent dans `tools/list`.
