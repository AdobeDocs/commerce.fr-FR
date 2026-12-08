---
title: Configuration de ligne de commande
description: Après l’installation, vous pouvez configurer [!DNL Payment Services] à l’aide de l’interface de ligne de commande (CLI).
role: Admin, Developer
level: Intermediate
exl-id: 265ab1be-fe52-41f3-85cb-addbc2ddfb17
feature: Payments, Checkout, Configuration, Integration, Paas
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '734'
ht-degree: 0%
---
# Configuration de ligne de commande

Après avoir installé [!DNL Payment Services], vous pouvez facilement le configurer à partir de [&#x200B; dans l’accueil](payments-home.md) ou via l’interface de ligne de commande (CLI).

## Configurer l’export des données

[!DNL Payment Services] combine les données de commande exportées depuis [!DNL Magento Open Source] et [!DNL Adobe Commerce] avec les données de paiement agrégées des fournisseurs de paiement pour créer des rapports utiles. L’extension [!DNL Payment Services] utilise des indexeurs pour collecter efficacement toutes les données nécessaires aux rapports.

Pour en savoir plus sur les données utilisées dans les rapports [!DNL Payment Services], consultez le [rapport sur l&#39;état du paiement des commandes](order-payment-status.md#data-used-in-the-report).

### Configurer cron sur [!DNL Magento Open Source]

Si vous souhaitez utiliser un mode d’index `BY SCHEDULE` sur [!DNL Magento Open Source], vous devez configurer cron. Voir [Configurer et exécuter cron](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs).

### Définition des indexeurs

Les données de commande sont exportées et conservées dans le service de paiement, à l’aide de l’un des deux modes d’index suivants : `ON SAVE` (par défaut) ou `BY SCHEDULE` (recommandé).

Les index suivants sont pour [!DNL Payment Services] :

| Code | Nom | Description |
|    ---    |  ---  |  ---  |
| `sales_order_data_exporter` | Flux de commande client | Construit l’index des données de commande |
| `sales_order_status_data_exporter` | Flux des statuts de commande client | Construit l&#39;index des données de statut des commandes client |
| `store_data_exporter` | Flux des magasins | Construit l’index des données du magasin |

Pour modifier le mode d’index pour les trois indexeurs, exécutez :

```bash
bin/magento indexer:set-mode schedule sales_order_data_exporter sales_order_status_data_exporter store_data_exporter
```

>[!TIP]
>
>Si vous ne spécifiez aucun indexeur dans votre commande, tous les indexeurs sont mis à jour vers la même valeur. Si vous souhaitez modifier un indexeur spécifique, vous devez le répertorier dans votre commande.

Pour en savoir plus sur la modification manuelle du mode d’un indexeur, consultez [Configuration des indexeurs](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/manage-indexers#configure-indexers){target="_blank"} dans la documentation destinée aux développeurs. Pour savoir comment le modifier dans l’administration, consultez [Gestion des index](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/tools/index-management#change-the-index-mode){target="_blank"} dans le guide d’utilisation principal.

### Réindexation manuelle des données

Vous pouvez réindexer manuellement les données, au lieu d’attendre qu’elles se produisent automatiquement. Voir [Réindexation](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/manage-indexers#reindex){target="_blank"} dans [Gérer les indexeurs](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/manage-indexers){target="_blank"} pour plus d’informations.

Lorsque le mode `BY SCHEDULE` est défini, le système suit les entités modifiées et la tâche cron met à jour l’index de ces entités selon un planning défini. Voir [Exécuter cron à partir de la ligne de commande](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#config-cli-cron-group-run) dans [Configurer et exécuter cron](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs)) pour savoir comment déclencher manuellement l’indexation à l’aide des tâches cron.

### Envoyer les données réindexées au service de paiement

Une fois les données indexées, elles sont envoyées automatiquement à [!DNL Payment Services]. Vous pouvez également déclencher manuellement le processus d’envoi des données indexées avec cette commande :

```bash
bin/magento saas:resync --feed [feedName]
```

Utilisez les options de commande suivantes :

| Commande | Description |
|  ---  |  ---  |
| `bin/magento saas:resync --feed [feedName]` | Effectue une réindexation du flux spécifié et l’envoie au service correspondant |
| `bin/magento saas:resync --no-reindex` | Ignore l’indexation et envoie des données non synchronisées depuis les index |

Le paramètre `--feed` vous permet de spécifier le flux à envoyer :

| Flux | Description |
|  ---  |  ---  |
| `paymentServicesOrdersProduction` | Flux de commandes en mode Production |
| `paymentServicesOrdersSandbox` | Flux de commandes en mode Sandbox |
| `paymentServicesOrderStatusesProduction` | Statuts des commandes en mode Production |
| `paymentServicesOrderStatusesSandbox` | Statuts de commande en mode Sandbox |
| `paymentServicesStoresProduction` | Magasins en mode Production |
| `paymentServicesStoresSandbox` | Magasins en mode Sandbox |

Toutes les données nécessaires aux rapports sont envoyées automatiquement à [!DNL Payment Services] si cron est configuré et installé. Vous pouvez également déclencher manuellement le processus d&#39;envoi de données cron à [!DNL Payment Services].

```bash
bin/magento cron:run --group payment_services_data_export
```

Pour en savoir plus sur la réindexation et les indexeurs, consultez la rubrique [Gestion des indexeurs](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/manage-indexers) dans la documentation pour les développeurs.

## Configuration de l’étendue via l’interface de ligne de commande

[!DNL Payment Services] permet aux commerçants d&#39;utiliser [plusieurs comptes PayPal](configure-admin.md#use-multiple-paypal-accounts). Vous pouvez désormais modifier les portées de ces comptes via l’interface de ligne de commande.

Pour définir l&#39;étendue au niveau `website`, exécutez :

```bash
bin/magento config:set payment/payment_services/mba_scoping_level website
```

Pour définir l&#39;étendue au niveau `store`, utilisez :

```bash
bin/magento config:set payment/payment_services/mba_scoping_level store
```

>[!TIP]
>
> Si vous souhaitez modifier la portée au niveau du magasin, contactez votre représentant commercial [!DNL Payment Services].

Une fois la portée modifiée, videz le cache pour afficher les modifications :

```bash
bin/magento cache:clean:payment_services_merchant_scopes
```

## Configuration du traitement L2/L3

[!DNL Payment Services] peut traiter les données de niveau 2 et de niveau 3 des transactions de paiement par carte afin de fournir des informations supplémentaires aux commerçants.

>[!WARNING]
>
> L&#39;intégration avec le traitement de niveau 2 et de niveau 3 avec PayPal est disponible uniquement pour les commerçants américains. Consultez [traitement des paiements](https://developer.paypal.com/expanded/level2-level3-processing){target=_blank} dans la documentation PayPal Developer pour plus d’informations.

Si vous souhaitez utiliser les données de traitement L2/L3 pour [!DNL Payment Services] ou si vous avez des questions, contactez votre gestionnaire de compte [!DNL Payment Services].

Pour en savoir plus sur le traitement L2 et L3 utilisé dans [!DNL Payment Services], voir [Traitement de niveau 2 et de niveau 3](levels-card-payment-transactions.md).
