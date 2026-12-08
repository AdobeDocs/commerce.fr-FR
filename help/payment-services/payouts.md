---
title: Rapport des paiements
description: Utilisez le rapport Paiements pour une transparence totale sur le montant des paiements, le volume traité et la création de rapports détaillés au niveau des transactions pour le rapprochement financier.
role: User
level: Intermediate
exl-id: f3f99474-cd28-4c8f-b0ea-dca8e014b108
feature: Payments, Checkout, Paas, Saas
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
source-wordcount: '1356'
ht-degree: 0%
---
# Rapport des paiements

[!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] vous offre des rapports complets afin que vous puissiez obtenir une vue claire des transactions, des commandes et des paiements de votre boutique.

>[!NOTE]
>
>Les vues Paiements ci-dessous sont disponibles à partir de [!DNL Payment Services] **[!UICONTROL Home]** sur Adobe Commerce on cloud et on-premise. Ils ne s’affichent pas dans le tableau de bord [!DNL Payment Services] pour [!DNL Adobe Commerce as a Cloud Service] ou [!DNL Adobe Commerce Optimizer] ; voir [[!DNL Payment Services] Accueil](payments-home.md).

Il existe deux vues de rapports Paiements disponibles pour vous permettre d’afficher des informations détaillées sur tous vos paiements :

* **[Vue de visualisation des données des paiements](#payouts-data-visualization-view)**—Graphique disponible sur la page d&#39;accueil des services de paiement qui est une représentation visuelle des montants agrégés par jour à partir de la vue Rapport des paiements
* **[Affichage du rapport des paiements](#payouts-report-view)** : rapport disponible dans Paiements qui affiche des informations détaillées sur les paiements pour toutes les transactions

Les vues Paiements affichent des informations complètes sur les paiements en un coup d&#39;œil, ce qui vous permet d&#39;obtenir une transparence totale quant au montant des paiements, au volume traité et à la création de rapports détaillés sur le niveau des transactions pour le rapprochement financier.

Vous pouvez [télécharger les transactions de paiement](#download-transactions) au format .csv pour les utiliser dans les logiciels de comptabilité ou de gestion des commandes existants.

>[!NOTE]
>
>Les rapports de paiements affichent uniquement les commandes capturées (l’action de paiement est définie sur [`Authorize and Capture`](production.md#set-payment-services-as-payment-method)), ou [marquées comme `Invoiced`](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice).

## Vue de visualisation des données des paiements

La vue de visualisation des données des paiements est disponible dans la page d’accueil des services de paiement. Il s’agit d’une représentation visuelle des montants agrégés par jour à partir de la vue de rapport des [paiements détaillée](#payouts-report-view) dans le tableau.

Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** pour afficher le graphique de visualisation des données des crédits par rapport aux débits et les moyennes glissantes au fil du temps.

![Visualisation des données de disposition dans l’administration](assets/payouts-report.png){width="800" zoomable="yes"}

Cliquez sur **[!UICONTROL View Report]** pour accéder à la vue tabulaire détaillée [Rapport des paiements](#payouts-report-view).

### Personnaliser la période des transactions

Par défaut, 30 jours de transactions s’affichent.

Dans la vue de visualisation des données des paiements, vous pouvez personnaliser la période des transactions de paiement que vous souhaitez afficher en sélectionnant une période :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**. La vue de visualisation des données des paiements est visible dans la section Paiements .
1. Cliquez sur le filtre du sélecteur **[!UICONTROL Range]**.
1. Sélectionnez la période applicable : 30 jours, 15 jours ou 7 jours.
1. Affichez les informations sur les transactions pour les dates spécifiées.

### Informations sur les transactions

Les montants des transactions pour une période sélectionnée sont affichés à gauche de la vue de visualisation des données Paiements. Les dates de la période sélectionnée s’affichent au bas de l’affichage. S&#39;il n&#39;y a pas eu de paiements à une date donnée, cette date n&#39;apparaîtra pas.

La vue de visualisation des données des paiements comprend les informations suivantes.

| Données | Description |
| ------------ | -------------------- |
| [!UICONTROL Transaction amount] | Fourchette de montants pour les transactions dans une période spécifiée ; données sur l’axe Y (gauche) |
| Période | Période de l’intervalle spécifié ; données sur l’axe X (bas) |
| Crédit | Paiements pour la période spécifiée |
| Débit | Débits (remboursements) pour la période spécifiée |
| Moyenne glissante | Représentation du paiement moyen pour chaque date dans la période spécifiée |
| Net pour la plage | Montant net du paiement pour la période spécifiée (plage) |

## Vue du rapport des paiements

La vue Rapport des paiements est disponible dans la vue Paiements des Services de paiement. Il comprend toutes les informations disponibles sur les paiements pour vos magasins.

Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**&#x200B;pour afficher la vue détaillée du rapport tabulaire des paiements.

![Transactions de paiement dans l’administrateur](assets/payouts-report-new.png){width="800" zoomable="yes"}

Vous pouvez configurer cette vue, conformément aux sections de cette rubrique, pour présenter au mieux les données que vous souhaitez afficher.

Voir les ID de commande et de transaction Commerce liés, les montants des transactions, le mode de paiement par transaction, etc., dans cet état.

Vous pouvez [télécharger les transactions de paiement](#download-transactions) au format .csv pour les utiliser dans les logiciels de comptabilité ou de gestion des commandes existants.

>[!NOTE]
>
>Par défaut, les données affichées dans ce tableau sont triées par ordre décroissant (`DESC`) à l’aide de l’attribut `TRANS DATE`. `TRANS DATE` est la date et l&#39;heure auxquelles la transaction a été initiée.

### Source de données Select

Dans la vue Rapport des paiements, vous pouvez sélectionner la source de données—**[!UICONTROL Live]** ou **[!UICONTROL Sandbox]**—pour laquelle vous souhaitez afficher les résultats du rapport.

![Sélection des sources de données](assets/datasource.png){width="300" zoomable="yes"}

Si _[!UICONTROL Live]_&#x200B;est la source de données sélectionnée, vous pouvez afficher des informations de rapport pour les magasins en mode de production. Si&#x200B;_[!UICONTROL Sandbox]_ est la source de données sélectionnée, vous pouvez afficher les magasins d’informations de rapport en mode sandbox.

Les sélections de sources de données fonctionnent comme suit :

* Si aucun magasin n’est en mode réel, la sélection de la source de données est définie par défaut sur _[!UICONTROL Sandbox]_.
* Si vous disposez de magasins (un ou plusieurs) en mode réel, la sélection de la source de données est définie par défaut sur _[!UICONTROL Live]_.
* Les exportations de rapports respectent toujours la sélection de la source de données.

Pour sélectionner l&#39;origine de données de l&#39;état Statut du paiement de la commande :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. Cliquez sur **[!UICONTROL Data source]** et sélectionnez **[!UICONTROL Live]** ou **[!UICONTROL Sandbox]**.

   Les résultats du rapport sont régénérés en fonction de la source de données sélectionnée.

### Afficher les transactions

Par défaut, 30 jours de transactions s’affichent.

Le nombre de lignes renvoyées dans une recherche, ou affichées dans les 30 jours de transactions par défaut, s&#39;affiche au-dessus de la grille de la vue Paiements à côté du filtre du calendrier des dates de transaction.

Faites défiler l&#39;écran vers la gauche et la droite pour afficher les [informations de chaque transaction de paiement](#column-descriptions) dans le rapport quotidien, y compris la date de transaction, l&#39;ID de référence, le numéro de facture et les détails du mode de paiement.

#### Personnaliser la période des transactions

Dans la vue Rapport des paiements, vous pouvez personnaliser le délai des transactions de paiement que vous souhaitez afficher en saisissant des dates spécifiques ou en sélectionnant une période dans le sélecteur de date :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. Cliquez sur le filtre du sélecteur de calendrier _[!UICONTROL Transaction dates]_.
1. Sélectionnez la période applicable.
1. Affichez les statuts des paiements dans la grille pour les dates spécifiées.

### Afficher et masquer les colonnes

Par défaut, la vue Rapport des paiements affiche la plupart des colonnes d’informations disponibles. Vous pouvez toutefois personnaliser les colonnes affichées dans le rapport.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. Cliquez sur l’icône _Paramètres de colonne_ (![icône Paramètres de colonne](assets/column-settings.png){width="20" zoomable="yes"}).
1. Pour personnaliser les colonnes du rapport, cochez ou décochez les colonnes de la liste.

   La vue Rapport des paiements affiche immédiatement toutes les modifications que vous avez effectuées dans le menu Paramètres des colonnes. Les préférences de colonne sont enregistrées et restent actives si vous quittez la vue du rapport.

### Transactions de téléchargement

Vous pouvez télécharger un fichier .csv contenant toutes les transactions visibles dans la grille de la vue Paiements.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Payouts]_>**[!UICONTROL View Report]**.
1. [Personnaliser la période pour vos transactions](#customize-transactions-timeframe).
1. Cliquez sur l’icône _Télécharger_ ( ![Icône Télécharger](assets/icon-download.png){width="20" zoomable="yes"} ).

Vos paiements sont téléchargés au format .csv.

### Descriptions des colonnes

Les rapports de paiement contiennent les informations suivantes.

| Colonne | Description |
| ------------ | -------------------- |
| [!UICONTROL Provider] | Prestataire de paiement |
| [!UICONTROL Provider trans] | ID de transaction |
| [!UICONTROL Trans date] | Date et heure auxquelles la transaction a été initiée |
| [!UICONTROL Type] | Type de transaction—*[!UICONTROL PAYMENT]*, *[!UICONTROL BONUS]*, *[!UICONTROL CHARGEBACK]*, *[!UICONTROL CORRECTION]*, *[!UICONTROL CURRENCY_CONVERSATION]*, *[!UICONTROL DEPOSIT]*, *[!UICONTROL DISBURSEMENT]*, *[!UICONTROL DISPUTE]*, *[!UICONTROL FEES]*, *[!UICONTROL HOLD]*, *[!UICONTROL HOLD_RELEASE]*, *[!UICONTROL INCENTIVES]*, *[!UICONTROL OTHERS]*, *[!UICONTROL RECOUP]*, *[!UICONTROL REFUND]*, *[!UICONTROL REVERSAL]*, *[!UICONTROL WITHDRAWAL]* <br> <br>Voir [Types de transaction](#transaction-types) pour plus d&#39;informations. |
| [!UICONTROL Status] | Statut actuel de la transaction—*[!UICONTROL SUCCESS]*, *[!UICONTROL DENIED]*, *[!UICONTROL PENDING]* |
| [!UICONTROL Code] | Code de transaction qui indique soit Crédit (*CR*) soit Débit (*DR*) |
| [!UICONTROL Reference ID] | ID de transaction d&#39;origine auquel cet événement est associé |
| [!UICONTROL Invoice] | Identifiant de la facture (un par commande) de la transaction |
| [!UICONTROL Commerce order] | ID de commande Commerce <br> <br>Pour afficher les [informations de commande](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/orders) associées, cliquez sur l’ID. |
| [!UICONTROL Commerce trans] | ID de transaction Commerce |
| [!UICONTROL Pay method] | Type de carte de crédit—*[!UICONTROL BANK]*, *[!UICONTROL PAYPAL]*, *[!UICONTROL CREDIT_CARD]*—et fournisseur de carte associé (tel que *Visa* ou *MasterCard*) |
| [!UICONTROL TRANS AMT] | Montant de la transaction |
| [!UICONTROL CUR] | Unité monétaire du montant de la transaction |
| [!UICONTROL PENDING] | Montant à décaisser |
| [!UICONTROL CUR] | Unité monétaire du montant en attente |
| [!UICONTROL SELLER AMT] | Montant des fonds transférés à ou depuis un client <br> <br>Les fonds qui sortent du compte vendeur affichent un préfixe tiret (-). |
| [!UICONTROL CUR] | Unité monétaire du montant vendeur |
| [!UICONTROL PARTNER FEE] | Frais de partenaire associés à la transaction <br> <br>Les fonds qui sortent du compte de frais du partenaire affichent un préfixe tiret (-). |
| [!UICONTROL CUR] | Unité monétaire pour les frais de partenaire |
| [!UICONTROL PROV FEES] | Frais associés à la transaction <br> <br>Les fonds qui sortent du compte de frais du fournisseur affichent un préfixe tiret (-). |
| [!UICONTROL CUR] | Unité monétaire pour les frais du fournisseur |
| [!UICONTROL FEE %] | Pourcentage du montant de la transaction facturé en tant que frais |
| [!UICONTROL FIXED FEE] | Montant fixe des frais du prestataire |
| [!UICONTROL CHBK FEE] | Frais de refacturation associés à la transaction <br> <br>Un préfixe tiret (-) indique que les frais de refacturation ont été inversés. |
| [!UICONTROL CUR] | Unité monétaire des frais de rétrofacturation |
| [!UICONTROL HOLD AMT] | Montant mis en attente ou débloqué <br> <br>Un préfixe tiret (-) indique que des fonds bloqués sont libérés. |
| [!UICONTROL CUR] | Unité monétaire du montant du blocage |
| [!UICONTROL RECOUP AMT] | Montant récupéré du compte de récupération <br> <br>Les fonds qui sortent du compte de récupération affichent un préfixe tiret (-). |
| [!UICONTROL CUR] | Unité monétaire du montant de la récupération |

### Types de transactions

Ces types de transactions peuvent être notés dans les transactions de paiement.

| Rapport | Description |
| ------------ | -------------------- |
| [!UICONTROL PAYMENT] | Argent transféré entre un acheteur et un vendeur pour une commande |
| [!UICONTROL AUTH] | Transactions d&#39;autorisation et d&#39;annulation d&#39;autorisation |
| [!UICONTROL BONUS] | -- |
| [!UICONTROL CHARGEBACK] | Transactions de contrepassation des frais de refacturation et des frais de refacturation |
| [!UICONTROL CORRECTION] | -- |
| [!UICONTROL CURRENCY_CONVERSION] | -- |
| [!UICONTROL DEPOSIT] | -- |
| [!UICONTROL DISBURSEMENT] | -- |
| [!UICONTROL DISPUTE] | -- |
| [!UICONTROL FEES] | Frais de partenaire, frais de paiement et transactions de contrepassation des frais |
| [!UICONTROL HOLD] | -- |
| [!UICONTROL HOLD_RELEASE] | -- |
| [!UICONTROL INCENTIVES] | -- |
| [!UICONTROL OTHERS] | -- |
| [!UICONTROL RECOUP] | Récupérations sur comptes bancaires ou pertes |
| [!UICONTROL REFUND] | -- |
| [!UICONTROL REVERSAL] | -- |
| [!UICONTROL WITHDRAWAL] | -- |
