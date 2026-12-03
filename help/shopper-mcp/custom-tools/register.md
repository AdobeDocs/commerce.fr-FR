---
title: Enregistrer les outils personnalisés
description: Enregistrez votre serveur d’outils personnalisés déployé auprès du serveur MCP Shopper à l’aide du script onboard-custom-tools , puis actualisez ou supprimez l’enregistrement.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# Enregistrement des outils personnalisés

Après avoir [déployé votre serveur d’outils personnalisé](create-server.md#deploy), enregistrez son point d’entrée MCP auprès du serveur MCP Shopper. L’enregistrement ajoute votre point d’entrée au registre du serveur MCP Commerce Shopper pour votre instance [!DNL Adobe Commerce]. Le serveur Shopper MCP répertorie ensuite vos outils avec ses outils par défaut et appelle votre point d’entrée lorsqu’un agent utilise un outil personnalisé.

Vous enregistrez le point d’entrée avec le script `bin/onboard-custom-tools` fourni par Adobe, que vous exécutez à partir de votre instance Commerce.

## Avant de commencer {#before-you-begin}

- Déployez votre serveur d’outils personnalisé et notez son URL de point d’entrée MCP. Le point d’entrée doit utiliser HTTPS sur `<namespace>.adobeioruntime.net` ou `runtime.adobe.io`. Le script rejette les autres hôtes.
- Chargez le script `onboard-custom-tools` dans le dossier `bin` de votre dossier racine [!DNL Adobe Commerce].
- Vérifiez que le connecteur de services Commerce utilise [!DNL Adobe Commerce] informations d’identification JWT (mode `Magento_JWT`). Le script signe les requêtes avec ces informations d’identification. Si le connecteur utilise les informations d’identification du compte technique IMS, le script vous avertit que le registre peut rejeter la demande.

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## Enregistrer votre point d’entrée {#register}

Exécutez ces commandes à partir du dossier racine [!DNL Adobe Commerce]. Remplacez l’URL par le point d’entrée de votre propre déploiement . Le registre utilise l&#39;URL exacte que vous fournissez et n&#39;ajoute pas `/mcp`.

1. Prévisualisez la demande d’enregistrement sans l’envoyer :

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Enregistrez le point d’entrée :

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   Pour ajouter le serveur d’outils personnalisés au registre des sandbox, utilisez `--env=sandbox`.

1. Confirmez l’enregistrement et les outils découverts :

   ```bash
   php bin/onboard-custom-tools get
   ```

1. Dans votre client MCP, appelez `tools/list` et confirmez l’affichage de vos outils personnalisés.

## Gérer l’enregistrement {#manage}

| Tâche | Commande |
| --- | --- |
| Actualiser les définitions d’outil après le déploiement des modifications d’outil | `php bin/onboard-custom-tools refresh` |
| Afficher l’enregistrement actuel et les outils stockés | `php bin/onboard-custom-tools get` |
| Remplacer le point d’entrée enregistré | Exécuter à nouveau `onboard` avec le nouveau `--runtime-url` |
| Supprimer l’enregistrement | `php bin/onboard-custom-tools delete` |

## Référence des commandes {#reference}

### Commandes {#commands}

| Commande | Description |
| --- | --- |
| `onboard` | Enregistre ou remplace l’URL d’exécution et récupère ses outils. Nécessite `--runtime-url`. |
| `refresh` | Récupère les définitions d’outil mises à jour à partir du Runtime enregistré. |
| `get` | Affiche l’enregistrement actuel et les outils stockés. |
| `delete` | Supprime l’enregistrement. |

### Options {#options}

| Option | Description |
| --- | --- |
| `--env=production\|sandbox` | Sélectionne les clés et le registre Services Connector. La valeur par défaut est `magento_saas/environment`, puis `production`. |
| `--runtime-url=<url>` | URL complète du point d&#39;entrée MCP utilisée par `onboard`. Le script n&#39;ajoute pas `/mcp`. |
| `--created-by=<text>` | Nom d’auteur facultatif stocké avec l’enregistrement. |
| `--tenant-id=<id>` | Il remplace l’ID du client. La valeur par défaut est l’identifiant d’environnement Services Connector. |
| `--registry-url=<url>` | Il remplace le point d’entrée GraphQL du Registre. |
| `--dry-run` | Affiche le point d’entrée, la payload et les en-têtes masqués sans envoyer de requête. |
| `-h`, `--help` | Affiche l’utilisation. |

### Points d’entrée du registre {#registry-endpoints}

| Environnement | Point d’entrée GraphQL |
| --- | --- |
| Production | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| Sandbox | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## Rubriques connexes {#related}

- [Dépannage](../troubleshooting.md#custom-tools)
