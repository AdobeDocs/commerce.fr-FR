---
title: Synchroniser les flux à l’aide de l’interface de ligne de commande Commerce
description: Découvrez comment utiliser les commandes de l’interface de ligne de commande Commerce pour gérer les flux et les processus de synchronisation pour [!DNL data export extension] dans les services SaaS Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
exl-id: 1ebee09e-e647-4205-b90c-d0f9d2cac963
TQID: 'https://experienceleague.adobe.com/Vi8hMKOBjTPkSQp0t8DCkjZsJ8s3Q5GSbSXyX2gmWRo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 69371fbfb89e5ac26d4d75275df4ec5fb511b828
workflow-type: tm+mt
source-wordcount: '833'
ht-degree: 0%
---
# Synchroniser les flux à l’aide de l’interface de ligne de commande Commerce

La commande de l’interface de ligne de commande `saas:resync` permet de gérer la synchronisation des données pour les services SaaS [!DNL Adobe Commerce].

>[!NOTE]
>
>La commande `saas:resync` s’applique également aux flux [!DNL Adobe Commerce Optimizer Connector] tels que `products`, `categories` et `priceBooks`. Consultez [Flux pris en charge](../aco-connector/reference/connector-reference.md#supported-feeds) pour obtenir la liste complète des flux de connecteur et des noms d’indexeur.

Adobe déconseille d&#39;utiliser régulièrement la commande `saas:resync`. Les scénarios classiques d’utilisation de la commande sont les suivants :

- Synchronisation initiale
- Synchronisez les données avec un nouvel espace de données après avoir modifié l&#39;[identifiant d&#39;espace de données SaaS](https://experienceleague.adobe.com/fr/docs/commerce-admin/config/services/saas)
- Dépannage

Surveillez les opérations de synchronisation dans le fichier `var/log/saas-export.log`.

## Synchronisation initiale

>[!NOTE]
>
>La synchronisation initiale s’exécute automatiquement lorsque Live Search ou les recommandations de produits sont activées. Les commandes manuelles ne sont pas nécessaires.
>
>Pour les déploiements [!DNL Adobe Commerce Optimizer Connector], la commande `aco:config:init` planifie la synchronisation complète initiale en invalidant tous les indexeurs de flux du connecteur. Voir [&#128279;](../aco-connector/get-started.md#enable-the-adobe-commerce-optimizer-integration)Activer l&#39;intégration [!DNL Commerce Optimizer] 2&rbrace; et [Gérer la synchronisation vers [!DNL Commerce Optimizer]](../aco-connector/data-sync-status.md).

Lorsque vous déclenchez un `saas:resync` à partir de la ligne de commande, en fonction de la taille de votre catalogue, la mise à jour des données peut prendre de quelques minutes à quelques heures.

Les synchronisations de flux peuvent être exécutées dans n’importe quel ordre ; il n’existe aucune dépendance matérielle entre elles. La séquence suivante commence par les données de la portée en premier, ce qui est un point de départ logique puisque les portées définissent les vues du magasin auxquelles les autres flux font référence.

```shell
bin/magento saas:resync --feed scopesWebsite
bin/magento saas:resync --feed scopesCustomerGroup
bin/magento saas:resync --feed productAttributes
bin/magento saas:resync --feed categories
bin/magento saas:resync --feed products
bin/magento saas:resync --feed prices
bin/magento saas:resync --feed variants
bin/magento saas:resync --feed productoverrides
```

>[!NOTE]
>
>Votre environnement peut ne pas inclure tous les flux de cette séquence. Consultez [Flux pris en charge](reference/feed-table-reference.md#supported-feeds) pour obtenir la liste complète des flux, les noms des flux de l’interface en ligne de commande et les exigences des modules.

## Options des commandes

La commande `saas:resync` prend en charge diverses opérations de synchronisation :

- Synchronisation partielle par SKU
- Reprise des synchronisations interrompues
- Valider les données sans synchronisation

Afficher toutes les options de commande et les indicateurs :

```shell
bin/magento saas:resync --help
```

Consultez les sections suivantes pour obtenir une description des options ainsi que des exemples.

>[!NOTE]
>
>Pour obtenir des options avancées de gestion du traitement des exportations, consultez [Personnaliser le traitement des exportations](customize-export-processing.md).

## `--feed`

Obligatoire. Indique l’entité de flux à resynchroniser.

Options de commande et indicateurs de documents `bin/magento saas:resync --help`. Il ne répertorie pas tous les flux disponibles dans votre environnement. Pour obtenir la liste complète des flux avec les noms de flux de l’interface de ligne de commande, les ID d’indexeur et les tables de flux, voir [Flux pris en charge](reference/feed-table-reference.md#supported-feeds).

>[!NOTE]
>
>Les modules installés déterminent les flux que vous pouvez resynchroniser. Par exemple, `productOverrides` nécessite [!DNL Adobe Commerce] sur le cloud, sur site ou Commerce as a Cloud Service, et `orders` nécessite le module Commandes client.

>[!NOTE]
>
>La commande `saas:resync` transmet uniquement les nouveaux éléments, les éléments mis à jour et les éléments dont l&#39;exportation a échoué précédemment. Les éléments dont le hachage du contenu n’a pas changé depuis la dernière exportation sont ignorés.

**Exemple :**

```shell
bin/magento saas:resync --feed products
```

## `--by-ids`

Resynchronisez partiellement des entités spécifiques en fonction de leurs identifiants. Prend en charge les flux `products`, `productAttributes`, `productOverrides`, `prices`, `variants` et `categoryPermissions`.

Par défaut, lorsque vous utilisez l’option `--by-ids`, vous spécifiez des valeurs à l’aide des valeurs de SKU du produit. Pour utiliser des ID de produit à la place, ajoutez l’option `--id-type=productId`.

>[!NOTE]
>
>Contrairement à une resynchronisation standard, `--by-ids` contourne la vérification de hachage et force les entités spécifiées à être envoyées aux services Commerce connectés, que leur contenu ait changé ou non depuis la dernière exportation.

**Exemples :**

```shell
bin/magento saas:resync --feed products --by-ids='ADB102,ADB111,ADB112'

bin/magento saas:resync --feed products --by-ids='1,2,3' --id-type='productId'
```

## `--cleanup-feed`

Nettoyez la table de l’indexeur de flux avant de réindexer et d’envoyer des données au SaaS. Pris en charge uniquement pour `products`, `productAttributes`, `productOverrides`, `prices`, `variants` et `categoryPermissions`.

Si elle est utilisée avec l’option `--dry-run`, l’opération effectue une opération de resynchronisation d’essai pour tous les éléments.

>[!WARNING]
>
>L’utilisation de la commande de resynchronisation avec l’option `cleanup-feed` efface l’état d’exportation du flux local et peut entraîner une synchronisation incomplète. Par exemple, les suppressions d&#39;entités dans [!DNL Adobe Commerce] peuvent ne pas être reflétées dans les services Commerce connectés, ou les entités obsolètes peuvent rester dans les index des services Commerce distants même si elles ont été supprimées ou mises à jour dans [!DNL Adobe Commerce]. N’utilisez cette option que pour les reconstructions complètes de l’environnement, par exemple après un nettoyage de l’espace de données SaaS.

**Exemple :**

```shell
bin/magento saas:resync --feed products --cleanup-feed
```

## `--continue-resync`

Reprend une opération de resynchronisation interrompue. Pris en charge uniquement pour les flux `products`, `productAttributes` et `productOverrides`.

La commande ne comporte aucun point de contrôle. Elle se poursuit après l’identifiant d’entité le plus élevé déjà présent dans la table de flux, donc elle n’est fiable que dans un cas limité.

>[!WARNING]
>
>Cette option est destinée à la resynchronisation initiale, lorsqu’aucune mise à jour d’entité ne se produit en arrière-plan (par exemple, par les tâches cron). Une entité mise à jour avec un identifiant plus élevé est ajoutée à la table de flux et la commande ignore toutes les entités non synchronisées sous cet identifiant. Dans d’autres cas, exécutez à nouveau une resynchronisation complète.

**Exemple :**

```shell
bin/magento saas:resync --feed productAttributes --continue-resync
```

## `--dry-run`

Exécute le processus de réindexation des flux sans envoyer le flux à SaaS et sans enregistrer dans la table des flux. Cette option est utile pour identifier les problèmes éventuels liés à votre jeu de données.

Ajoutez la variable d’environnement `EXPORTER_EXTENDED_LOG=1` pour enregistrer la payload dans `var/log/saas-export.log`.

**Exemple :**

```shell
EXPORTER_EXTENDED_LOG=1 bin/magento saas:resync --feed products --dry-run
```

### Test d’éléments de flux spécifiques

Testez des éléments de flux spécifiques en ajoutant l’option `--by-ids` avec la collection de journaux étendue pour afficher la payload générée dans le fichier `var/log/saas-export.log`.

**Exemple :**

```shell
EXPORTER_EXTENDED_LOG=1 bin/magento saas:resync --feed products --dry-run --by-ids='ADB102,ADB111,ADB112'
```

### Tester tous les éléments de flux

Par défaut, le flux envoyé au cours d’une opération `resync --dry-run` comprend uniquement les nouveaux éléments ou les éléments dont l’exportation a échoué précédemment. Pour inclure tous les éléments du flux à traiter, utilisez l’option `--cleanup-feed`.

**Exemple :**

```shell
bin/magento saas:resync --feed products --dry-run --cleanup-feed
```

## `--force`

Force la resynchronisation des éléments de flux, que leurs données aient changé ou non, sans effacer l’état d’exportation des flux.

>[!NOTE]
>
>Nécessite la version 103.4.30 ou ultérieure de l’extension [Data Export](manage-extension.md#update-a-module-to-a-specific-version).

**Exemple :**

```shell
bin/magento saas:resync --feed products --force
```

## `--no-reindex`

Renvoie les données de catalogue existantes à [!DNL Commerce Services] sans réindexation. Non pris en charge pour les flux liés au produit.

Le comportement varie selon le [mode d&#39;exportation](sync-overview.md#synchronization-modes) :

- Mode hérité : renvoie toutes les données sans les tronquer.
- Mode immédiat : l’option est ignorée et ne synchronise que les mises à jour/échecs.

**Exemple :**

```shell
bin/magento saas:resync --feed productAttributes --no-reindex
```

>[!MORELIKETHIS]
>
> - [Consulter les journaux et résoudre les problèmes](troubleshooting/logging.md) — Diagnostiquer les erreurs d&#39;exportation de données et d&#39;exportation SaaS.
> - [Scénarios de dépannage](troubleshooting/troubleshooting-scenarios.md) — Résolvez les erreurs de configuration et les résultats de synchronisation inattendus.
> - [Fonctionnement de la synchronisation](sync-overview.md) — Découvrez les modes de synchronisation et le comportement des nouvelles tentatives.
