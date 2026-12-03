---
title: Définition d’outils personnalisés
description: Définissez des outils personnalisés pour votre serveur d’outils personnalisés Shopper MCP Server, notamment le schéma des outils, l’indicateur authentifié, des exemples d’outils et des instructions.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# Définition d’outils personnalisés

Définissez chaque outil personnalisé dans `actions/mcp-tool/tools.js` avec un schéma et un gestionnaire, puis ajoutez-le au tableau `TOOLS`. Avant de commencer, [créez un serveur d&#39;outils personnalisé](create-server.md).

## Champs de définition de l’outil {#fields}

| Champ | Type | Obligatoire | Description |
| --- | --- | --- | --- |
| `name` | chaîne | Oui | Nom utilisé par `tools/call`. |
| `title`, `description` | chaîne | Non | Affiché au modèle d’IA et au client. Une description claire aide le modèle à choisir l’outil. |
| `inputSchema` | Forme brute du zoom | Non | Arguments d’outil. Le SDK les valide et publie le schéma en tant que schéma JSON. |
| `annotations` | objet | Non | Indications MCP standard, telles que `readOnlyHint`. |
| `authenticated` | booléen | Non (la valeur par défaut est `false`) | Lorsque `true`, le gestionnaire reçoit le `{ token, clientId, scopes }` de l’appelant en tant que `auth`. Voir [L&#39;indicateur authentifié](#authenticated). |
| `handler` | fonction | Oui | `({ args, auth, logger }) => CallToolResult` |

## Exemple : appel d’un serveur principal personnalisé {#example}

L’outil suivant recherche un attribut métier personnalisé pour un SKU de produit. Remplacez l’appel du serveur principal par votre propre logique.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

Après avoir ajouté l’outil à `TOOLS`, `tools/list` le publie au format suivant :

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## Indicateur authentifié {#authenticated}

Le champ `authenticated` contrôle si le gestionnaire reçoit le contexte d’authentification de l’appelant :

- Lorsque `authenticated` est `true`, le serveur d’outils personnalisé transmet le `{ token, clientId, scopes }` de l’appelant au gestionnaire en tant que `auth`.
- Lorsque `authenticated` est `false` ou omis, le gestionnaire ne reçoit aucun contexte d’authentification.
- Le serveur rejette toute valeur non booléenne lorsqu’il charge la définition.

Le serveur d’outils personnalisés publie toujours l’indicateur dans `tools/list` en tant que `_meta.authenticated`, avec une valeur de `true` ou `false`. Cette option indique au serveur MCP acheteur quels outils nécessitent le transfert de l’en-tête d’autorisation de l’appelant. Le SDK MCP réserve `_meta` aux données personnalisées. Par conséquent, les clients SDK tels que `client.listTools()` conservent le champ.

>[!IMPORTANT]
>
>La définition de l’indicateur `authenticated` d’un outil sur `false` signifie que son gestionnaire ne reçoit pas le contexte d’authentification de l’appelant. Il ne rend pas l’outil public : chaque requête POST de MCP nécessite toujours une authentification IMS.

## Exemples d’outils {#example-tools}

Le fichier `tools.js` généré comprend deux exemples que vous pouvez utiliser comme modèles et cibles de test de fumée :

| Outil | `authenticated` | Description |
| --- | --- | --- |
| `currentDate` | `false` | Renvoie la date et l’heure actuelles de l’horloge d’exécution, éventuellement formatées pour un fuseau horaire IANA tel que `Europe/Bucharest`. Le fuseau horaire par défaut est UTC. |
| `whoAmI` | `true` | Renvoie l’identifiant du client IMS de l’appelant, l’identifiant utilisateur, le type de jeton et l’expiration. Il ne renvoie jamais le jeton lui-même. Inclus lorsque des exemples sont activés. |

## Directives {#guidelines}

- Définissez `authenticated: true` uniquement pour les outils qui ont besoin de l’identité de l’appelant, tels que les outils qui transfèrent `auth.token` vers une autre API.
- Ne jamais enregistrer ou renvoyer `auth.token`.
- Pour utiliser un secret côté exécution dans un gestionnaire, ajoutez-le en tant qu’entrée d’action dans `app.config.yaml` et lisez-le à partir des paramètres d’action.

## Protéger une autre action {#protect-action}

Pour appliquer la même protection IMS à une autre action de votre projet, encapsulez son gestionnaire avec la chaîne de middleware :

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## Test et redéploiement {#redeploy}

1. Ajoutez un test unitaire pour votre outil dans `test/`, en utilisant les tests générés comme modèle.
1. Exécutez `npm test` et `npm run lint`.
1. Exécuter `aio app deploy`.
1. Si votre serveur est déjà enregistré, [actualisez l&#39;enregistrement](register.md#manage) afin que le serveur Shopper MCP récupère les définitions d&#39;outils modifiées.

## Étape suivante {#next-step}

[Enregistrement des outils personnalisés](register.md)
