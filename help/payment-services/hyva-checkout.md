---
title: Installer [!DNL Payment Services] pour Hyvä Checkout
description: Installez et configurez le module de compatibilité des services de paiement pour Hyvä Checkout.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# Installer [!DNL Payment Services] pour Hyvä Checkout

Installez le module de compatibilité [!DNL Payment Services] pour utiliser [!DNL Payment Services] avec Hyvä Checkout sur [!DNL Adobe Commerce] sur le cloud ou sur site ou [!DNL Magento Open Source].

## Conditions requises

| Composant | Version requise |
| --- | --- |
| [!DNL Adobe Commerce] ou [!DNL Magento Open Source] | 2.4.6 ou version ultérieure |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 ou version ultérieure |
| Passage en caisse Hyvä | 1.3.6 ou version ultérieure |
| PHP | Une version prise en charge par votre version Commerce installée |

Avant d’installer le module de compatibilité :

* [Installez [!DNL Payment Services]](install.md), effectuez l’[intégration](onboard.md) et [configurez l’extension](configure-admin.md).
* Vérifiez que Hyvä Checkout est actif.
* Vérifiez que vous disposez d’un accès de compositeur aux référentiels Magento et Hyvä.

## Installation du module

Exécutez les commandes suivantes à partir de la racine de votre projet Commerce.

Pour [!DNL Adobe Commerce] sur l’infrastructure cloud, incorporez ces modifications dans la version de votre projet et le workflow de déploiement. Voir [Installer l’extension [!DNL Payment Services] 2&rbrace; pour les conventions d’installation sur le cloud et sur site.](install.md)

1. Installez le package :

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. Activez le module et mettez à jour la base de données :

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. En mode de production uniquement, compilez l’injection de dépendance et déployez le contenu statique :

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   Remplacez `en_GB` par le ou les paramètres régionaux utilisés par votre déploiement .

1. Effacez le cache :

   ```bash
   bin/magento cache:clean
   ```

## Configuration des modes de paiement

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]**, puis **[!UICONTROL Payment Services]**.
1. Configurez les modes de paiement et les emplacements que vous souhaitez offrir sur la page produit, le mini-panier et la page panier. Voir les [boutons de paiement Apple Pay](configure-admin.md#apple-pay), [Google Pay](configure-admin.md#google-pay) et [PayPal](configure-admin.md#paypal-payment-buttons), y compris Pay Later et Venmo.
1. Cliquez sur **[!UICONTROL Save Config]** pour enregistrer vos modifications.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

Vous pouvez également ajuster **[!UICONTROL Hyvä Checkout Messages]** si nécessaire. Par défaut, tous les messages sont activés et la durée du message est de 5 secondes.

## Disponibilité et limitations

* Fastlane n&#39;est pas pris en charge par les modules de compatibilité Hyvä et est automatiquement masqué de Hyvä Checkout.
* Les boutons de portefeuille s’affichent uniquement lorsque l’appareil, le navigateur, le pays et le portefeuille de l’acheteur sont éligibles.
* Apple Pay requiert la vérification de chaque domaine sur lequel ses boutons sont utilisés. Voir la [configuration d’Apple Pay](configure-admin.md#apple-pay).

Pour valider votre configuration de paiement, consultez [Test et validation](test-validate.md).
