---
title: Création de rapports
description: Utilisez le rapport Transactions [!DNL Payment Services] dans l’interface d’administration pour consulter les taux d’autorisation, les résultats des transactions, les codes de réponse et les tendances sur les déploiements d’Adobe Commerce sur le cloud, sur site et SaaS.
role: User
level: Intermediate
exl-id: dd1d80f9-5983-4181-91aa-971522eb56fa
TQID: https://experienceleague.adobe.com/G4EOSDBdBepDJG0HyuCcQlq3-megOqpOGzSbEEnT1jc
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
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 0%
---
# Création de rapports

[!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] vous offre des rapports complets afin que vous puissiez obtenir une vue claire des transactions, des commandes et des paiements de votre boutique.

![Rapport de transactions](assets/transactions-report.png){width="700" zoomable="yes"}

Le rapport des transactions offre une visibilité sur les taux d’autorisation des transactions et les tendances négatives des transactions afin que vous puissiez surveiller efficacement l’intégrité de votre magasin et identifier et résoudre de manière préventive les problèmes de transaction.

Voir les transactions individuelles pour les commandes passées sur le storefront et leurs modes de paiement, résultat, codes réponse de paiement, etc.

Les informations fournies dans le rapport des transactions sont destinées uniquement aux commerçants. Ne partagez pas ces informations avec des clients ou d&#39;autres fraudeurs potentiels. Les informations sur les transactions peuvent être utilisées pour contourner les contrôles de sécurité ou passer des commandes qui entraînent des imputations.

Vous pouvez télécharger l&#39;état des transactions au format .csv pour l&#39;utiliser dans les logiciels de comptabilité ou de gestion des commandes existants.

>[!NOTE]
>
> Vous ne pouvez pas afficher de rapports financiers si vous n’avez pas [intégré et activé le mode réel](production.md#enable-live-payments) pour [!DNL Payment Services].

## Vue du rapport des transactions

La vue Rapport des transactions est disponible dans la vue Transactions des Services de paiement. Il comprend toutes les informations disponibles sur les transactions de votre ou vos boutique(s).

Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**&#x200B;pour afficher la vue du rapport de transactions tabulaire détaillé. Dans **[!UICONTROL Home]**, vous pouvez également choisir **[!UICONTROL View Report]**&#x200B;sous **[!UICONTROL Transactions]**&#x200B;dans [!DNL Adobe Commerce as a Cloud Service] et [!DNL Adobe Commerce Optimizer].

>[!BEGINTABS]

>[!TAB Adobe Commerce sur le cloud et sur site]

![Vue du rapport de transactions](assets/transactions-report-view.png){width="800" zoomable="yes"}

>[!TAB Adobe Commerce as a Cloud Service et Commerce Optimizer]

Pour ces déploiements SaaS, le rapport tabulaire des transactions du tableau de bord correspond aux fonctionnalités décrites dans cette rubrique (filtres, colonnes, source de données, téléchargements, etc.). Les chemins de navigation affichent **[!UICONTROL Home]** > **[!UICONTROL Transactions]** et la grille inclut des colonnes telles que **[!UICONTROL Order ID]**, **[!UICONTROL PayPal Transaction ID]**, **[!UICONTROL Customer ID]**, **[!UICONTROL Transaction Date]**, **[!UICONTROL Payment Method]**, **[!UICONTROL Payment Detail]**, **[!UICONTROL Card Last Four]**, **[!UICONTROL Result]** et **[!UICONTROL Response Code]**.

![Vue du rapport de transactions sur SaaS](assets/transactions-report-view-saas.png){width="800" zoomable="yes"}

>[!NOTE]
>
>Le tableau de bord SaaS [!DNL Payment Services] n’inclut pas tous les rapports ou points d’entrée d’accueil qui s’affichent pour Adobe Commerce sur le cloud et sur site. Voir [[!DNL Payment Services] Accueil](payments-home.md) pour savoir ce qui est disponible par déploiement.

>[!ENDTABS]

Vous pouvez configurer cette vue, conformément aux sections de cette rubrique, pour présenter au mieux les données que vous souhaitez afficher.

Voir les ID de commande Commerce et de transaction PayPal liés, les montants des transactions, le mode de paiement par transaction et plus encore, le tout dans ce rapport.

Tous les modes de paiement n’offrent pas la même granularité d’informations. Par exemple, les transactions par carte de crédit fournissent des codes de réponse, AVS et CCV, ainsi que les quatre derniers chiffres de la carte dans le rapport Transactions ; les boutons de paiement PayPal n’en fournissent pas.

Vous pouvez [télécharger les transactions](#download-transactions) au format .csv pour les utiliser dans les logiciels de comptabilité ou de gestion des commandes existants.

>[!WARNING]
>
> Le rapport de transactions n&#39;inclut aucune capture effectuée en dehors de [!DNL Payment Services].

### Source de données Select

Dans la vue Rapport de transactions, vous pouvez sélectionner la source de données—**[!UICONTROL Live]** ou **[!UICONTROL Sandbox]**—pour laquelle vous souhaitez afficher les résultats du rapport.

![Sélection des sources de données](assets/datasource.png){width="300" zoomable="yes"}

Si _[!UICONTROL Live]_&#x200B;est la source de données sélectionnée, vous pouvez afficher les informations de rapport de vos magasins qui utilisent [!DNL Payment Services] en mode production. Si&#x200B;_[!UICONTROL Sandbox]_ est la source de données sélectionnée, vous pouvez afficher les informations de rapport pour votre mode sandbox.

Les sélections de sources de données fonctionnent comme suit :

* Si aucun magasin n’utilise [!DNL Payment Services] en mode de production, la sélection de source de données est définie par défaut sur _[!UICONTROL Sandbox]_.
* Si des magasins (un ou plusieurs) utilisent [!DNL Payment Services] en mode de production, la sélection de la source de données est définie par défaut sur _[!UICONTROL Live]_.
* Les exportations de rapports respectent toujours la sélection de la source de données.

Pour sélectionner la source de données de votre rapport [!UICONTROL Transactions] :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Cliquez sur **[!UICONTROL Data source]** et sélectionnez **[!UICONTROL Live]** ou **[!UICONTROL Sandbox]**.

   Les résultats du rapport sont régénérés en fonction de la source de données sélectionnée.

### Personnaliser la période

Dans la vue Rapport de transactions , vous pouvez personnaliser la période des transactions que vous souhaitez afficher en sélectionnant des dates spécifiques. Par défaut, 30 jours de transactions sont affichés dans la grille.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Cliquez sur le filtre du sélecteur de calendrier **[!UICONTROL Transaction dates]**.
1. Sélectionnez la période applicable.
1. Affichez les transactions pour les dates spécifiées dans la grille.

### Filtrer les informations du rapport

Dans la vue Rapport des transactions , vous pouvez filtrer les statuts et les résultats à afficher en sélectionnant des critères de filtrage.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Cliquez sur le sélecteur **[!UICONTROL Filter]**.
1. Activez/désactivez les options _[!UICONTROL Transaction Result]_&#x200B;pour afficher les résultats du rapport pour les transactions de commande sélectionnées uniquement.
1. Activez/désactivez les options _[!UICONTROL Payment Method]_&#x200B;pour afficher les résultats du rapport pour le type de paiement utilisé pour la transaction.
1. Activez/désactivez les options _[!UICONTROL Payment Detail]_&#x200B;pour afficher des informations supplémentaires sur le type de paiement utilisé, le cas échéant.
1. Saisissez un _Montant de commande minimal_ ou un _Montant de commande maximal_ pour afficher les résultats du rapport dans cette plage de montant de commande.
1. Saisissez un _[!UICONTROL Order ID]_&#x200B;pour rechercher une transaction spécifique.
1. Introduisez _[!UICONTROL Card Last Four]_&#x200B;pour rechercher une carte de crédit ou de débit spécifique.
1. Saisissez un élément _[!UICONTROL Customer ID]_&#x200B;pour afficher toutes les transactions d’un client spécifique.
1. Saisissez _[!UICONTROL Customer Email]_&#x200B;pour filtrer les transactions de cet e-mail.
1. Cliquez sur **[!UICONTROL Hide filters]** pour masquer le filtre.

### Afficher et masquer les colonnes

Par défaut, le rapport Transactions affiche toutes les colonnes d’informations disponibles. Vous pouvez toutefois personnaliser les colonnes affichées dans votre rapport.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Cliquez sur l’icône **[!UICONTROL Column settings]** icône ![paramètres de colonne](assets/column-settings.png){width="20" zoomable="yes"}.
1. Pour personnaliser les colonnes affichées dans le rapport, cochez ou décochez les colonnes de la liste.

   Le rapport Transactions affiche immédiatement toutes les modifications que vous avez apportées dans le menu Paramètres de colonne . Les préférences de colonne sont enregistrées et restent actives si vous quittez la vue du rapport.

### Mise à jour des données d’un rapport

La vue Rapport de transactions affiche un horodatage _[!UICONTROL Last updated]_&#x200B;indiquant la dernière fois que les informations du rapport ont été mises à jour. Par défaut, les données du rapport de transactions sont automatiquement actualisées toutes les trois heures.

Vous pouvez également forcer manuellement une actualisation des données du rapport pour afficher les informations de rapport les plus récentes.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > _[!UICONTROL Transactions]_>**[!UICONTROL View Report]**.
1. Cliquez sur l’icône _Actualiser_ (![icône actualiser](assets/refresh-button-med.png){width="20" zoomable="yes"}).

   Les données du rapport de transactions sont actualisées, une confirmation *[!UICONTROL Update complete]* s’affiche et les dernières informations sont présentes dans la grille.

### Transactions de téléchargement

Vous pouvez télécharger un fichier .csv avec toutes les transactions visibles dans la grille d’affichage des transactions, que vous consultiez les 30 jours de transactions par défaut ou un délai personnalisé.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]** > **[!UICONTROL Transactions]**.
1. Si vous souhaitez afficher les transactions pour une période autre que les 30 derniers jours, [personnalisez la période pour vos statuts](#customize-dates-timeframe).
1. Cliquez sur l’icône _Télécharger_ ![Télécharger](assets/icon-download.png){width="20" zoomable="yes"}.

Vos transactions sont téléchargées au format .csv.

### Descriptions des colonnes

Les rapports de transactions contiennent les informations suivantes.

| Colonne | Description |
| ------------ | -------------------- |
| [!UICONTROL Order ID] | ID de commande Commerce (contient uniquement des valeurs pour les transactions réussies et est vide pour les transactions rejetées)<br> <br>Pour afficher les [informations de commande](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/orders){target="_blank"} associées, cliquez sur l’ID. |
| [!UICONTROL PayPal Transaction ID] | Identifiant de transaction fourni par le fournisseur de paiement ; contient uniquement des valeurs pour les transactions réussies et un tiret pour les transactions rejetées. Vous pouvez cliquer sur cet ID pour accéder à la page des détails de la transaction PayPal. |
| [!UICONTROL Customer ID] | ID de client Commerce d&#39;une commande<br> <br>Voir la rubrique [Informations sur le client](https://experienceleague.adobe.com/fr/docs/commerce-admin/customers/customer-accounts/account-create){target="_blank"} pour plus d’informations. |
| [!UICONTROL Transaction Date] | Date et heure de la transaction |
| [!UICONTROL Payment Method] | Type de paiement utilisé pour la transaction avec des informations sur la marque et le type de carte. Voir [types de carte](https://developer.paypal.com/api/orders/v2/definitions/card_type) pour plus d&#39;informations ; disponible pour les versions 1.6.0 et ultérieures de Payment Services |
| [!UICONTROL Payment Detail] | Fournit des informations supplémentaires sur le type de paiement utilisé pour la transaction, le cas échéant. |
| [!UICONTROL Card Last Four] | Quatre derniers chiffres des cartes de crédit ou de débit utilisées pour la transaction |
| [!UICONTROL Result] | Résultat de la transaction—*[!UICONTROL OK]* (transaction réussie), *[!UICONTROL Rejected by Payment Provider]* (rejetée par PayPal), *[!UICONTROL Rejected by Bank]* (rejetée par la banque qui a émis la carte) |
| [!UICONTROL Response Code] | Code d&#39;erreur indiquant le motif du rejet par le fournisseur de paiement ou la banque. Consultez la liste des codes de réponse possibles et leur description pour le statut [`Rejected by Bank`](https://developer.paypal.com/api/orders/v2/definitions/processor_response) et le statut [`Rejected by Payment Provider`](https://developer.paypal.com/api/orders/v2/error-messages). |
| [!UICONTROL AVS Code] | Code du service de vérification d&#39;adresse ; informations de réponse du processeur pour les demandes de paiement. Voir [liste des codes et descriptions possibles](https://developer.paypal.com/api/orders/v2/definitions/processor_response) pour plus d&#39;informations. |
| [!UICONTROL CVV Code] | Code de valeur de vérification de carte pour les cartes de crédit et de débit ; voir [liste des codes et descriptions possibles](https://developer.paypal.com/api/orders/v2/definitions/processor_response) pour plus d&#39;informations. |
| [!UICONTROL Amount] | Montant de commande de la transaction |
| [!UICONTROL Currency] | Devise utilisée pour la commande dans la transaction |
| [!UICONTROL Type] | [Action de paiement](../payment-services/production.md#set-payment-services-as-payment-method) pour la transaction—`Authorize` ou `Authorize and Capture` |

### Codes de réponse d’erreur

La colonne _Code de réponse_ affiche un code d&#39;erreur ou de succès spécifique lié à la transaction. Voici quelques codes d’erreur courants qui peuvent s’afficher :

* `PAYMENT_DENIED`—La transaction a été refusée par PayPal car elle était suspectée d&#39;être une fraude.
* `INTERNAL_SERVER_ERROR`—La transaction a été refusée par PayPal et a provoqué une erreur de serveur PayPal. La transaction peut être reprise.
* `INSTRUMENT_DECLINED`—Le client a été refusé par PayPal pour le mode de paiement sélectionné. La transaction peut être retentée avec un autre mode de paiement.
* `9500`—La transaction a été refusée par la banque associée car elle était suspectée d&#39;être une fraude.
* `5120`—La transaction a été refusée par la banque associée car le client n&#39;avait pas suffisamment de fonds pour le paiement.
* `5650`—La transaction a été refusée par la banque associée car la banque requiert une authentification forte du client ([3DS](security.md#3ds)).

Des codes de réponse d’erreur détaillés pour les transactions ayant échoué sont disponibles pour les transactions postérieures au 1er juin 2023. Des données de rapport partielles apparaîtront pour les transactions effectuées avant le 1er juin 2023.
