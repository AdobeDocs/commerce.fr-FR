---
title: Création d’un serveur d’outils personnalisés
description: Générez, configurez, testez et déployez un serveur MCP authentifié par IMS pour les outils personnalisés du serveur MCP Shopper avec le modèle [!DNL Adobe App Builder].
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# Création d’un serveur d’outils personnalisé

Les outils personnalisés ajoutent des fonctionnalités spécifiques à l&#39;entreprise à Shopper MCP Server lorsque vos besoins dépassent les [outils par défaut](../tools-reference.md). Vous les créez dans votre propre serveur MCP sur [!DNL Adobe App Builder], vous le déployez sur [!DNL Adobe I/O Runtime], puis [l’enregistrez](register.md) afin que le serveur MCP Shopper répertorie vos outils en plus des siens.

Cette page vous guide tout au long de la génération du serveur à partir du modèle [!DNL Adobe App Builder], de la configuration de l&#39;authentification et de son déploiement à l&#39;aide des exemples d&#39;outils. Pour ajouter vos propres outils, voir [Définir des outils personnalisés](define-tools.md).

La prise en charge des outils personnalisés se fait en [accès anticipé](../early-access.md) pour [!DNL Adobe Commerce] sur l’infrastructure cloud et sur site et [!DNL Adobe Commerce as a Cloud Service]. La prise en charge de [!DNL Adobe Commerce Optimizer] est prévue.

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## Ce que fournit le modèle {#template}

Le modèle est disponible dans le catalogue de modèles [!DNL Adobe App Builder] sous le nom de `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`. Il fournit les éléments suivants :

- Une application [!DNL Adobe App Builder] avec une action d’exécution, `mcp-tool`, qui utilise du HTTP diffusable sans état pour MCP. Il renvoie des réponses JSON et n’utilise pas de sessions.
- Validation du jeton [!DNL Adobe Identity Management Services] (IMS) pour chaque requête.
- Un helper `defineTool()` pour déclarer des outils avec un schéma d’entrée Zod et un gestionnaire, ainsi que deux exemples d’outils.
- Des tests unitaires, une configuration d’éclairage et un test de vérification complet du point d’entrée déployé.

## Conditions préalables {#prerequisites}

- Votre entreprise est connectée au serveur Shopper MCP et dispose d’un accès anticipé aux outils personnalisés. Les outils personnalisés étendent une connexion existante. Ils ne permettent pas d’accéder au serveur MCP de l’acheteur. Voir [Accès anticipé](../early-access.md#request).
- Les données de catalogue sont disponibles via [!DNL Catalog Service] ou le module d’activation du catalogue [Shopper MCP](../install-enablement-module.md).
- [!DNL Node.js] 22 ou version ultérieure est installé.
- Vous disposez de [!DNL Adobe I/O CLI] (`aio`), d’un projet [!DNL Adobe Developer Console] avec un accès [!DNL Adobe App Builder] et d’un espace de travail d’exécution (d’évaluation ou de production).
- Facultatif : un client compatible MCP pour les tests, tel que cURL, [!DNL MCP Inspector], [!DNL Cursor] ou [!DNL Claude Desktop].

Pour obtenir des informations générales, consultez le [[!DNL Adobe App Builder] guide de prise en main](https://developer.adobe.com/app-builder/docs/intro_and_overview/) et [présentation](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Créer le projet {#create-project}

1. Connectez-vous et créez un dossier de projet :

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. Initialisez l’application à partir du modèle :

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Répondez aux invites du générateur.

   Le nom du projet (`--project-name`, `commerce-merchandising-mcp` par défaut) doit contenir entre 1 et 64 lettres minuscules, chiffres ou tirets et doit commencer par une lettre ou un chiffre.

1. Installez les dépendances, créez votre fichier d’environnement local et liez le projet à votre espace de travail d’exécution :

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### Générer un projet autonome {#standalone}

Pour générer un projet sans `aio app init`, installez le package et [Yeoman](https://yeoman.io/learning/){target="_blank"}, puis exécutez le générateur :

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

L’option `--skip-prompt` utilise les valeurs que vous fournissez au lieu de demander.

### Ajouter le modèle à un projet existant {#existing-project}

Vous pouvez également ajouter le modèle à un projet [!DNL Adobe App Builder] existant. Le modèle ajoute l’action d’exécution `mcp-tool`, qui gère les requêtes MCP et sert de point d’entrée au serveur. Il fusionne les dépendances requises dans le projet et conserve vos actions et configurations existantes. Si une action nommée `mcp-tool` existe déjà, le générateur s&#39;arrête au lieu de la remplacer. Le générateur prend également en charge les options [!DNL Adobe App Builder] action-folder, config-path et full-key-to-manifest.


## Vérifier les fichiers générés {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

Le répertoire `actions/mcp-tool/` contient :

| Fichier | Responsabilité |
| --- | --- |
| `index.js` | Routage HTTP, conversion de requête/réponse d’E/S Runtime vers Web et chaîne de middleware |
| `server.js` | `createMcpServer()`, qui enregistre les outils |
| `tools.js` | Définitions d&#39;outils (`defineTool()`) et `registerTools()` |

### Gestion des requêtes par le serveur {#server-behavior}

Le serveur utilise le SDK MCP TypeScript officiel (`McpServer` avec `WebStandardStreamableHTTPServerTransport`). Il est sans état : chaque requête crée un serveur et un transfert, les réponses sont toujours au format JSON et le serveur n’utilise pas de flux SSE ni de sessions. L’action est déployée avec `raw-http: true`, de sorte que le corps de la requête atteint le transport inchangé.

| Méthode | Comportement | Authentification |
| --- | --- | --- |
| `POST` | Gère un message ou un lot JSON-RPC MCP via SDK. | Jeton IMS requis |
| `GET` | Renvoie un contrôle d’intégrité, tel que `{ "status": "healthy", ... }`. Une requête avec `Accept: text/event-stream` renvoie `405`. | Aucune |
| `OPTIONS` | Gère une demande de contrôle en amont CORS et renvoie `204`. | Aucune |
| `DELETE` | Renvoie `200`. Il n’y a pas de session à terminer. | Jeton IMS requis |

Étant donné que le serveur est sans état, ne vous fiez pas à l’état en mémoire entre les appels.

## Configurer l’authentification {#authentication}

Chaque requête MCP `POST` doit inclure un en-tête `Authorization` avec un jeton d’accès IMS. Seuls le contrôle d’intégrité `GET` et la demande de contrôle en amont `OPTIONS` sont publics.

Définir l’environnement IMS dans `.env` :

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

Le serveur met en cache les résultats de validation du jeton pendant 5 minutes au maximum. Il peut toujours accepter un jeton révoqué alors que son résultat de validation est mis en cache. Le serveur rejette toujours les jetons expirés.

## Tester localement {#test}

Exécutez les tests unitaires et le linter :

```bash
npm test
npm run lint
```

`npm test` exécute les tests unitaires d&#39;action et de middleware et écrit la couverture pour `actions/` à `coverage/` dans le résumé textuel et les formats LCOV. `npm run lint` exécute ESLint.

Vous pouvez éventuellement exécuter l’action localement :

```bash
aio app dev
```

Avec `aio app dev`, les actions sont exécutées localement sur `localhost:9080` par défaut. Avec `aio app run`, les actions sont déployées et diffusées à partir de [!DNL Adobe I/O Runtime] tandis que l’interface utilisateur s’exécute localement. Pour plus d’informations, consultez [développement d’application aio par rapport à l’exécution d’application aio](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) et [débogage dans [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging).

## Déployer {#deploy}

Créez et déployez l’application :

```bash
aio app build
aio app deploy
```

`aio app deploy` déploie toutes les actions sur [!DNL Adobe I/O Runtime] et tous les fichiers statiques sur le réseau CDN. La sortie répertorie l’URL de l’action web, qui est votre point d’entrée MCP :

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

Enregistrez cette URL. Vous en avez besoin pour [enregistrer votre serveur](register.md).

Pour supprimer le déploiement ultérieurement, exécutez `aio app undeploy`.

## Étape suivante {#next-step}

[Définition d’outils personnalisés](define-tools.md)

## Références {#references}

- [Source du modèle](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [SDK TypeScript du protocole de contexte du modèle](https://github.com/modelcontextprotocol/typescript-sdk)
