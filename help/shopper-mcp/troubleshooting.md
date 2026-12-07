---
title: Dépannage du serveur MCP Shopper
description: Résolvez les problèmes courants de connexion au serveur Shopper MCP, d’outils et de serveurs d’outils personnalisés, et découvrez ce qu’il faut envoyer à Adobe lorsque vous avez besoin d’aide.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# Dépannage

Utilisez ces vérifications pour résoudre les problèmes courants liés aux connexions au serveur MCP Shopper et aux serveurs d’outils personnalisés.

## Connexion et outils {#connection}

| Symptôme | Vérifications |
| --- | --- |
| Erreur d’authentification ou de validation du client | Vérifiez le point d’entrée, l’environnement ou l’ID client, ainsi que les en-têtes spécifiques au déploiement. Pour [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site, vérifiez que la clé API correspond à l’environnement sélectionné. |
| Échec du test de la connexion | Vérifiez l’accès réseau, les règles de pare-feu, la prise en charge du protocole TLS, le chemin d’accès au point d’entrée, le format de requête et les en-têtes requis. |
| Outils de recherche manquants ou ayant échoué | Vérifiez que [!DNL Live Search] est activé et que les données du catalogue sont disponibles. |
| Outil Recommendations manquant | Vérifiez que [!DNL Product Recommendations] est activé pour le client. |
| Produits ou données de magasin incorrects | Vérifiez l’ID d’environnement et les codes d’affichage du site web, du magasin et du magasin . |
| Échec de l’appel au panier ou au passage en caisse | Vérifiez que votre déploiement prend en charge l’outil, que les valeurs de panier ou d’adresse requises sont présentes et, le cas échéant, que `X-Magento-Admin-Endpoint` est défini. |
| **[!UICONTROL OAuth 2.0 Clients]** ou **[!UICONTROL Shopper MCP]** manquant dans le menu Admin | Octroyez les ressources **[!UICONTROL Agentic Commerce]** au rôle de l’utilisateur. Les rôles personnalisés ne les reçoivent pas automatiquement. Voir [Autorisations d’administrateur](authentication.md#admin-permissions). |
| Outils personnalisés manquants dans `tools/list` | Exécutez `php bin/onboard-custom-tools get` pour confirmer l’enregistrement, puis `refresh` après le déploiement des modifications de l’outil. Voir [Enregistrement d’outils personnalisés](custom-tools/register.md). |

Pour obtenir la liste complète des en-têtes, voir [Connexion au serveur MCP Shopper](connect.md#headers).

## Serveur d’outils personnalisés {#custom-tools}

| Statut | Signification | Éléments à vérifier |
| --- | --- | --- |
| `401` | Jeton porteur manquant ou mal formé, ou jeton non valide ou expiré | Actualisation des jetons |
| `503` | IMS n’a pas été atteint | Réessayez et vérifiez le statut du réseau ou de l’IMS. |
| `500` | Erreur de serveur inattendue | Les logs d’action |

Pour afficher les journaux d’actions, répertoriez les activations récentes et ouvrez celui de votre choix. Le serveur consigne le motif de rejet IMS au niveau `info`.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

Si vous modifiez `.env` ou le code d’outil, exécutez à nouveau `aio app deploy`.

## Contacter Adobe {#contact}

Si un problème persiste, contactez votre représentant [!DNL Adobe Commerce] avec :

- Identifiant de l’environnement
- Point d’entrée
- La réponse d’erreur
- Exemple de requête assainie

Effacez les secrets et les données client avant de les envoyer.
