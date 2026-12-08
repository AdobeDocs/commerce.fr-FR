---
title: Extraire dans [!DNL Payment Services]
description: Personnalisez le passage en caisse de [!DNL Payment Services] pour l'adapter aux besoins de votre client.
feature: Payments, Checkout, Paas, Saas
exl-id: 47df165f-2145-4e0e-b272-54b8e768cf19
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 0%
---

# Extraire dans [!DNL Payment Services]

Vous pouvez configurer le passage en caisse d’Adobe Commerce [!DNL Payment Services] pour qu’il convienne le mieux à vos clientes et clients. Des fonctionnalités telles que la [annulation automatique des commandes](#order-auto-voided-if-error) et la [chambre forte des cartes de crédit](#credit-card-vaulting) garantissent à vos acheteurs une expérience utilisateur fluide.

Si votre boutique utilise Hyvä Checkout, consultez [Installer [!DNL Payment Services] pour Hyvä Checkout](hyva-checkout.md) pour connaître les exigences et la configuration du module de compatibilité.

## Commande annulée automatiquement en cas d&#39;erreur

Si une erreur se produit lors du passage en caisse, [!DNL Payment Services] annule/annule automatiquement la commande.

Un message d’erreur s’affiche sur la page de passage en caisse de l’acheteur. Le message peut varier.

![Erreur lors de l&#39;extraction](assets/user-checkout-error.png "Erreur lors de l&#39;extraction"){width="600" zoomable="yes"}

Un commentaire concernant la commande annulée s&#39;affiche également dans l&#39;Admin pour une [commande](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/orders/orders?lang=en) spécifique.

![Commentaire de commande annulé dans Admin pour la commande](assets/admin-checkout-error.png "Commentaire de commande annulé dans Admin pour la commande"){width="600" zoomable="yes"}

Si un acheteur obtient l&#39;autorisation de passer une commande, mais que celle-ci n&#39;a pas été créée et convertie en `Capture`, la commande est annulée automatiquement. Ce processus permet de s’assurer qu’aucun crédit n’est réservé sur la carte de crédit de l’acheteur et d’éviter les frais du fournisseur de services de paiement qui se produisent lorsque l’autorisation est annulée à la fin de la période standard de 29 jours.

>[!NOTE]
>
>La validation automatique de la commande ne se produit que lorsque le client utilise un mode de paiement défini sur le mode `Authorize`, et non le mode `Authorize and Capture`.

## Extraire à partir de la page du produit

Lorsqu&#39;un client effectue un passage en caisse directement à partir de la page du produit, à l&#39;aide des boutons PayPal ou [!DNL Pay Later], seul l&#39;article représenté sur la page du produit actuel est acheté. Les articles qui se trouvent déjà dans le panier du client ne sont pas ajoutés au flux de passage en caisse et ne sont pas achetés.

Cette fonction permet au client d’acheter rapidement l’article qu’il consulte actuellement, tout en conservant les articles précédemment ajoutés à son panier.
Si le client ou la cliente annule la commande, l’article de la page produit en cours est ajouté au panier du client ou de la cliente.

Lorsqu’un client accède au flux de passage en caisse à partir de la page de produit, la page de passage en caisse est simplifiée : la vue affiche uniquement les données et options liées à la commande.

## Chambre forte de carte de crédit

Les acheteurs peuvent mettre en coffre (ou « enregistrer ») leurs informations de carte de crédit pour leurs achats futurs au niveau du site web (n’importe quel magasin situé dans le compte du même commerçant).

Voir [chambre forte de carte de crédit](vaulting.md) pour plus d&#39;informations
