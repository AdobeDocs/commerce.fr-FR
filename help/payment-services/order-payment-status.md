---
title: Etat Statut du paiement de la commande
description: Utilisez l'état Statut de paiement de la commande pour avoir une meilleure visibilité sur le statut de paiement de vos commandes et identifier les problèmes potentiels.
role: User
level: Intermediate
exl-id: 192e47b9-d52b-4dcf-a720-38459156fda4
feature: Payments, Checkout, Orders, Paas, Saas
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
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2255'
ht-degree: 0%
---
# Etat Statut du paiement de la commande

[!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] vous offre des rapports complets afin que vous puissiez obtenir une vue claire des [transactions](reporting.md), commandes et paiements de votre boutique.

>[!NOTE]
>
>Les vues du statut de paiement de la commande ci-dessous sont disponibles à partir de [!DNL Payment Services] **[!UICONTROL Home]** sur Adobe Commerce on cloud et on-premise. Ils ne s’affichent pas dans le tableau de bord [!DNL Payment Services] pour [!DNL Adobe Commerce as a Cloud Service] ou [!DNL Adobe Commerce Optimizer] ; voir [[!DNL Payment Services] Accueil](payments-home.md).

Il existe deux vues d&#39;état du statut de paiement des commandes pour vous permettre de consulter rapidement le statut de paiement de vos commandes :

* **[Vue de visualisation du statut de paiement des commandes](#order-payment-status-data-visualization-view)**—Graphique disponible sur l&#39;Accueil des services de paiement qui est une représentation visuelle des statuts de paiement agrégés par jour à partir de la vue du rapport du statut de paiement des commandes
* **[Affichage de l&#39;état du statut de paiement de la commande](#order-payment-status-report-view)** : état disponible dans le statut de paiement de la commande qui affiche les statuts de paiement détaillé, de facturation, d&#39;expédition, de remboursement et de litige pour toutes les transactions

Les vues du statut de paiement de la commande vous permettent de comprendre facilement où se trouve une commande spécifique dans le flux de traitement de la commande en trésorerie. Ces rapports vous permettent de consulter rapidement les commandes (en fonction de leur statut de paiement et de leur date de paiement) et d’identifier les problèmes potentiels.

Vous pouvez [télécharger les états de paiement des commandes](#download-order-payment-statuses) au format .csv pour les utiliser dans les logiciels de comptabilité ou de gestion des commandes existants.

>[!NOTE]
>
>Vous ne pouvez pas afficher de rapports financiers si vous n’avez pas [intégré et activé le mode réel](production.md#enable-live-payments) pour [!DNL Payment Services].

## Vue de visualisation des données relatives au statut de paiement de la commande

La vue de visualisation des données relatives au statut du paiement de la commande est disponible dans l’Accueil des services de paiement. Il s&#39;agit d&#39;une représentation visuelle des statuts de paiement agrégés par jour à partir de la vue de rapport de statut de paiement de commande [tabulaire détaillée](#order-payment-status-report-view).

Dans la barre latérale _Admin_, accédez à **Ventes** > **Services de paiement** > _Commandes_ pour afficher le tableau de visualisation des données [des statuts de paiement](#statuses-information).

![Visualisation des données de disposition dans l’administration](assets/orderpayment-dataviz.png){width="800" zoomable="yes"}

Cliquez sur **[!UICONTROL View Report]** pour accéder à la vue du rapport tabulaire détaillé [État du paiement des commandes](#order-payment-status-report-view).

### Personnaliser la période des statuts

Par défaut, 30 jours de statuts de paiement s’affichent.

Dans la vue de visualisation du statut de paiement de la commande, vous pouvez personnaliser le délai des statuts de paiement que vous souhaitez afficher en sélectionnant une période :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**. La vue de visualisation des données relatives au statut de paiement des commandes est visible dans la section _Commandes_.
1. Cliquez sur le filtre du sélecteur **[!UICONTROL Range]**.
1. Sélectionnez la période applicable : 30 jours, 15 jours ou 7 jours.
1. Affichez les informations sur les statuts pour les dates spécifiées.

### Informations sur les statuts

Les statuts de paiement pour une période sélectionnée s&#39;affichent à gauche de la vue de visualisation des données sur le statut de paiement de la commande. Les dates de la période sélectionnée s’affichent au bas de l’affichage. S’il n’y a pas eu de commande à une date donnée, cette date n’apparaît pas.

La vue de visualisation des données relatives au statut de paiement de la commande comprend les informations suivantes.

| Données | Description |
| ------------ | -------------------- |
| [!UICONTROL Orders] | Plage de montants pour les commandes dans la période spécifiée ; données sur l’axe Y (gauche) |
| Période | Période de l’intervalle spécifié ; données sur l’axe X (bas) |
| Autorisé | Commande autorisée |
| Capture demandée | Capture demandée pour la commande |
| Capture confirmée | Capture de commande terminée |
| Capture partielle | Ordre partiellement capturé |
| Échec de la capture | Échec de la capture de commande |
| Annulé | Commande annulée |

## Vue du rapport sur le statut du paiement de la commande

La vue du rapport Statut du paiement de la commande est disponible dans la vue d&#39;accueil des services de paiement. Il comprend des statuts détaillés (paiement, facturation, expédition, remboursement, litige, etc.) pour toutes les transactions.

Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**&#x200B;pour afficher la vue du rapport tabulaire détaillé sur l’état du paiement des commandes.

![Transactions de statut de paiement des commandes dans l&#39;administrateur](assets/orders-report-data.png){width="800" zoomable="yes"}

Vous pouvez configurer cette vue, conformément aux sections de cette rubrique, pour présenter au mieux les données que vous souhaitez afficher.

Vous pouvez [télécharger les transactions de paiement](#download-order-payment-statuses) au format .csv pour les utiliser dans les logiciels de comptabilité ou de gestion des commandes existants.

>[!NOTE]
>
>Par défaut, les données affichées dans ce tableau sont triées par ordre décroissant (`DESC`) à l’aide de l’attribut `TRANS DATE`. `TRANS DATE` est la date et l&#39;heure auxquelles la transaction a été initiée.

### Mises à jour du statut des paiements

Certains modes de paiement nécessitent un certain temps pour saisir le paiement. [!DNL Payment Services] détecte désormais les statuts en attente d&#39;une transaction de paiement dans une commande en :

* Détection synchrone de `pending capture` transactions
* Surveillance asynchrone de `pending capture` transactions

>[!NOTE]
>
>La détection des statuts en attente des transactions de paiement dans une commande empêche l&#39;expédition accidentelle de commandes si le paiement n&#39;a pas encore été reçu. Cela peut concerner les transactions par chèque électronique et PayPal.

#### Détection synchrone des transactions de capture en attente

Détecter automatiquement les transactions de capture avec un statut `Pending` et empêcher les commandes d&#39;entrer un statut `Processing` lorsqu&#39;une telle transaction est détectée.

Lors du passage en caisse du client ou lorsqu’un administrateur crée une facture pour un paiement précédemment autorisé, [!DNL Payment Services] détecte automatiquement les transactions de capture ayant le statut `Pending` et déplace les commandes correspondantes vers le statut `Payment Review`.

#### Surveillance asynchrone des transactions de capture en attente

Détecter quand une transaction de capture en attente passe au statut `Completed` afin que les commerçants puissent reprendre le traitement de la commande concernée.

>[!NOTE]
>
>La surveillance asynchrone est désactivée par défaut. Lorsque cette option est désactivée, les commandes avec une transaction de capture `Pending` ne sont pas automatiquement déplacées vers `Payment Review`. Pour activer ce comportement, activez la surveillance asynchrone en suivant les étapes ci-dessous.

Activer la surveillance asynchrone : [!BADGE PaaS uniquement]{type=Informative tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}

1. Activez le paramètre `async_status_updates`. Comme ce paramètre n’est pas disponible dans l’Administration, activez-le à partir de la ligne de commande :

   ```bash
   bin/magento config:set payment/payment_services/async_status_updates 1
   ```

1. Activez et planifiez la tâche cron `sync_order_payment_status` de sorte que les mises à jour de l’état soient automatiquement récupérées. Voir [Configurer les tâches cron](https://experienceleague.adobe.com/fr/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs).

Une fois le paramètre et la tâche cron activés, la tâche cron s’exécute toutes les 10 minutes pour récupérer les mises à jour des commandes avec le statut `Payment Review`. Après la configuration, aucune action supplémentaire du commerçant n’est requise dans des conditions de fonctionnement normales.


Les commerçants peuvent vérifier le statut de paiement mis à jour à partir de la vue du rapport Statut du paiement de la commande.

### Données utilisées dans le rapport

[!DNL Payment Services] utilise les données de commande et les combine avec les données de paiement agrégées provenant d&#39;autres sources (y compris PayPal), afin de fournir des rapports significatifs et très utiles.

Les données de commande sont exportées et conservées dans le service de paiement. Lorsque vous [modifiez ou ajoutez des statuts de commande](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/order-status#custom-order-status) ou [modifiez une vue de magasin](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/site-store/store-views#edit-a-store-view), [magasin](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/setup/store-details#store-information) ou un nom de site web, ces données sont combinées aux données de paiement et le rapport Statut du paiement des commandes est renseigné avec les informations combinées.

Ce processus comporte deux étapes :

1. L’index est modifié, soit `ON SAVE` (à chaque modification des informations de commande ou de magasin), soit `BY SCHEDULE` (selon un planning cron préconfiguré), en fonction de sa configuration dans [Gestion des index](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/tools/index-management) dans l’administration.

   Par défaut, l’indexation des données se produit `ON SAVE`, ce qui signifie que chaque fois qu’un élément change dans la commande, le statut de la commande, l’affichage du magasin, le magasin ou le site web, le processus de réindexation se produit immédiatement.

1. Les données indexées sont envoyées au service de paiement, qui les renseigne ensuite dans le rapport d&#39;état du paiement de la commande.

Les seules données exportées et collectées à des fins de reporting sont les données utilisées par l&#39;état du statut de paiement des commandes.

>[!NOTE]
>
>Par défaut, les données affichées dans ce tableau sont triées par ordre décroissant (`DESC`) à l’aide de l’attribut `ORDER DATE`. `ORDER DATE` est la date et l’heure de création de la commande.

#### Configurer l’export des données

Même si, par défaut, la réindexation se produit en mode `ON SAVE`, il est recommandé de procéder à l’indexation en mode `BY SCHEDULE`. L&#39;index `BY SCHEDULE` s&#39;exécute selon un planning cron d&#39;une minute et toutes les données modifiées apparaissent dans votre rapport d&#39;état des commandes dans les deux minutes suivant la modification des données. Cette réindexation planifiée vous permet de réduire la pression sur votre magasin, en particulier si vous avez un grand volume de commandes entrantes, car elle se produit selon un planning (et non pas lorsque chaque commande est passée).

Vous pouvez modifier le mode d&#39;index—`ON SAVE` ou `BY SCHEDULE`—[dans l&#39;Admin](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/tools/index-management#change-the-index-mode).

Pour savoir comment configurer l’exportation des données, consultez [Configuration de ligne de commande](configure-cli.md#configure-data-export).

### Source de données Select

Dans la vue du rapport Statut du paiement des commandes, vous pouvez sélectionner la source de données—**[!UICONTROL Live]** _ ou **[!UICONTROL Sandbox]**—pour laquelle vous souhaitez afficher les résultats du rapport.

![Sélection des sources de données](assets/datasource.png){width="300" zoomable="yes"}

Si _[!UICONTROL Live]_&#x200B;est la source de données sélectionnée, vous pouvez afficher les informations de rapport de vos magasins qui utilisent [!DNL Payment Services] en mode production. Si&#x200B;_[!UICONTROL Sandbox]_ est la source de données sélectionnée, vous pouvez afficher des informations de rapport pour le mode sandbox.

Les sélections de sources de données fonctionnent comme suit :

* Si aucun magasin n’utilise [!DNL Payment Services] en mode réel, la sélection de source de données est définie par défaut sur _[!UICONTROL Sandbox]_.
* Si des magasins (un ou plusieurs) utilisent [!DNL Payment Services] en mode réel, la sélection de source de données est définie par défaut sur _[!UICONTROL Live]_.
* Les exportations de rapports respectent toujours la sélection de la source de données.

Pour sélectionner la source de données de votre rapport [!UICONTROL Order Payment Status] :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > **[!UICONTROL Orders]** > **[!UICONTROL View Report]**.
1. Cliquez sur le filtre du sélecteur _[!UICONTROL Data source]_&#x200B;et sélectionnez **[!UICONTROL Live]**&#x200B;ou **[!UICONTROL Sandbox]**.

   Les résultats du rapport sont régénérés en fonction de la source de données sélectionnée.

### Personnaliser la période des dates de commande

Dans la vue du rapport Statut du paiement de la commande, vous pouvez personnaliser le délai des résultats de statut que vous souhaitez afficher en sélectionnant des dates spécifiques. Par défaut, 30 jours de statut de paiement des commandes sont affichés dans la grille.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Cliquez sur le filtre du sélecteur de calendrier _[!UICONTROL Order dates]_.
1. Sélectionnez la période applicable.
1. Affichez les statuts de paiement des commandes pour les dates spécifiées dans la grille.

### Filtrer les informations du rapport

Dans la vue d&#39;état Statut du paiement de la commande, vous pouvez filtrer les statuts et les résultats à afficher en sélectionnant des critères de filtrage.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Cliquez sur le sélecteur **[!UICONTROL Filter]**.
1. Activez/désactivez les options _Statut de paiement_ pour afficher les résultats du rapport pour les statuts de paiement de commande sélectionnés uniquement.
1. Affichez les résultats du rapport dans une plage de montant de commande en saisissant un _[!UICONTROL Min Order Amount]_&#x200B;ou un _[!UICONTROL Max Order Amount_].
1. Cliquez sur **[!UICONTROL Hide filters]** pour masquer le filtre.

### Afficher et masquer les colonnes

Par défaut, l&#39;état Statut du paiement de la commande affiche toutes les colonnes d&#39;informations disponibles. Vous pouvez toutefois personnaliser les colonnes affichées dans votre rapport.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Cliquez sur l’icône _Paramètres de colonne_ (![icône Paramètres de colonne](assets/column-settings.png){width="20" zoomable="yes"}).
1. Pour personnaliser les colonnes du rapport, cochez ou décochez les colonnes de la liste.

   L&#39;état Statut du paiement de la commande affiche immédiatement toutes les modifications effectuées dans le menu Paramètres des colonnes. Les préférences de colonne sont enregistrées et restent actives si vous quittez la vue du rapport.

### Afficher les statuts

La vue d&#39;état Statut de paiement de la commande affiche des informations complètes sur le statut de paiement de chaque commande.

Par défaut, 30 jours de statut de paiement des commandes sont affichés dans la grille.

Faites défiler l&#39;écran vers la gauche et la droite pour afficher les [informations sur le statut du paiement de la commande](#column-descriptions), y compris la date de commande, la date autorisée, la facture, l&#39;expédition, le statut de paiement, etc.

Le nombre de lignes renvoyées dans une recherche, ou affichées dans les 30 jours par défaut des statuts de paiement de la commande, s&#39;affiche au-dessus de la grille d&#39;affichage du statut de paiement de la commande à côté du filtre du sélecteur de calendrier Dates de commande .

#### Statut de rémunération

La colonne Statut du règlement affiche le statut actuel de tout règlement. Un paiement `Capture failed` affiche un statut d’alerte rouge et un paiement `Voided` un statut d’alerte gris.

#### Statut du remboursement

La colonne Statut du remboursement indique le statut actuel de tout remboursement. Un paiement `Capture failed` affiche un statut d’alerte rouge et un paiement `Voided` un statut d’alerte gris.

### Mise à jour des données d’un rapport

La vue du rapport Statut du paiement des commandes affiche un horodatage _[!UICONTROL Last updated]_&#x200B;indiquant la dernière mise à jour des informations du rapport. Par défaut, les données du rapport Statut du paiement des commandes sont automatiquement actualisées toutes les trois heures.

Vous pouvez également forcer manuellement une actualisation des données de l&#39;état du statut de paiement des commandes pour afficher les informations les plus récentes.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Cliquez sur l’icône _Actualiser_ (![icône actualiser](assets/refresh-button-med.png){width="20" zoomable="yes"}).

   Les données du rapport Statut du paiement de la commande sont actualisées, une confirmation *[!UICONTROL Update complete]* s&#39;affiche et les dernières informations sont présentes dans la grille.

### Afficher les litiges

Vous pouvez afficher tous les litiges sur les commandes de votre boutique et accéder au Centre de résolution PayPal pour prendre des mesures à leur sujet, à partir du rapport Statut du paiement des commandes .

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Accédez à **[!UICONTROL Disputes column]**.
1. Affichez tous les litiges relatifs à une commande spécifique et consultez [le statut du litige](#statuses-information).
1. Consultez les détails du litige dans le [Centre de résolution PayPal](https://www.paypal.com/us/cshelp/article/what-is-the-resolution-center-help246) en cliquant sur le lien de l&#39;ID litige qui commence par _PP-D-_.
1. Prenez les mesures appropriées pour régler le différend, au besoin.

   Pour trier les litiges par statut, cliquez sur l&#39;en-tête de colonne [!UICONTROL Disputes].

### Télécharger les statuts de paiement des commandes

Vous pouvez télécharger un fichier .csv avec tous les statuts visibles dans la grille d&#39;affichage du statut du paiement des commandes, que vous consultiez les statuts par défaut de 30 jours ou un délai personnalisé.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Orders]_>**[!UICONTROL View Report]**.
1. Si vous souhaitez afficher les statuts pour une période autre que les 30 derniers jours, [personnalisez la période pour vos statuts](#customize-order-dates-timeframe).
1. Cliquez sur l’icône _Télécharger_ (![icône de téléchargement](assets/icon-download.png){width="20" zoomable="yes"}).

Les statuts de paiement de votre commande sont téléchargés au format .csv.

### Descriptions des colonnes

Les états de statut du paiement de la commande contiennent les informations suivantes.

| Colonne | Description |
| ------------ | -------------------- |
| [!UICONTROL Order ID] | ID de commande Commerce<br> <br>Pour afficher les [informations de commande](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/orders){target="_blank"} associées, cliquez sur l’ID. |
| [!UICONTROL Order Date] | Date et heure de commande |
| [!UICONTROL Authorized Date] | Date et heure de l’autorisation de paiement |
| [!UICONTROL Order Status] | Statut de la commande [Commerce actuelle](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/order-status){target="_blank"} |
| [!UICONTROL Invoiced] | Statut de la facture de la commande : *[!UICONTROL No]*, *[!UICONTROL Partial]* ou *[!UICONTROL Yes]* |
| [!UICONTROL Shipped] | Statut d&#39;expédition de la commande : *[!UICONTROL No]*, *[!UICONTROL Partial]* ou *[!UICONTROL Yes]* |
| [!UICONTROL Order Amt] | Montant total général de la commande |
| [!UICONTROL Cur] | Type de devise de la commande |
| [!UICONTROL Pay Status] | Statut du paiement d’une commande spécifique |
| [!UICONTROL Paid Amt] | Montant payé sur une commande |
| [!UICONTROL Cur] | Type de devise du montant payé sur une commande |
| [!UICONTROL Refund Status] | Statut d&#39;un remboursement sur une commande (telles que des informations provenant des retours, des retours client et des avoirs) : *[!UICONTROL Requires refund]*, *[!UICONTROL Refund requested]*, *[!UICONTROL Refunded]*, *[!UICONTROL Refund failed]* ou *[!UICONTROL Voided]* |
| [!UICONTROL Refund Amount] | Montant total du remboursement pour une commande |
| [!UICONTROL Cur] | Type de devise du montant remboursé pour une commande |
| [!UICONTROL Disputes] | Statut de tout litige sur une commande (informations issues de litiges et de refacturations)—*[!UICONTROL Open]*, *[!UICONTROL Waiting for buyer response]*, *[!UICONTROL Waiting for seller response]*, *[!UICONTROL Under review]*, *[!UICONTROL Resolved]* ou *[!UICONTROL Other]* |
| [!UICONTROL Payment Method] | Mode de paiement utilisé dans la transaction Commerce pour une commande |
| [!UICONTROL Website] | Site Web à partir duquel la commande a été passée |
| [!UICONTROL Store] | Magasin à partir duquel la commande a été passée |
| [!UICONTROL Store View] | Vue de magasin à partir de laquelle la commande a été passée |
