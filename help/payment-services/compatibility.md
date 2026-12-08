---
title: Compatibilité pour [!DNL Payment Services]
description: Découvrez si [!DNL Payment Services] est disponible dans votre pays et sa compatibilité avec votre version d'Adobe Commerce.
role: User
level: Intermediate
feature: Payments, Checkout, Paas, Saas
exl-id: 4bef8429-5053-424d-806a-9e8b96295b1b
TQID: 'https://experienceleague.adobe.com/UUD0IiEiwh0sZKMkclOJtoC2bKYcmDN3WAWD16mfad4'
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '533'
ht-degree: 0%
---
# Compatibilité pour [!DNL Payment Services]

[!DNL Payment Services] est disponible pour [!DNL Adobe Commerce as a Cloud Service], toutes les versions de [!DNL Adobe Commerce on Cloud] et locales prises en charge, ainsi que pour Magento Open Source. Voir la page [Politique de cycle de vie](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/planning/lifecycle-policy) pour obtenir des informations spécifiques à la version.

## Conditions préalables

Pour utiliser [!DNL Payment Services], vous devez d&#39;abord connecter votre instance Commerce. **Vous n&#39;effectuez cette connexion qu&#39;une seule fois**.

1. Si vous ne savez pas si votre instance est connectée, accédez à **Système** > Services > **Connecteur de services Commerce** pour afficher vos clés API et les détails de votre identifiant SaaS. Si ces valeurs sont présentes, votre instance est connectée.

1. Si vous devez toujours connecter votre instance, consultez les instructions de la page [Commerce Services Connector](../landing/saas.md).

   >[!TIP]
   >
   > Pour plus d’informations, consultez notre tutoriel vidéo [Adobe Commerce Services Connector](https://experienceleague.adobe.com/fr/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) .

1. Si vous avez déjà connecté votre instance, accédez à la page [intégration](onboard.md) pour connaître les étapes suivantes.

>[!IMPORTANT]
>
> Tous les commerçants autorisés pour [!DNL Payment Services] peuvent utiliser **un espace de données de production** et **deux espaces de données de test**.

## Compatibilité Hyvä

Des modules de compatibilité sont disponibles pour les thèmes Hyvä et le passage en caisse Hyvä sur [!DNL Adobe Commerce] et [!DNL Magento Open Source]. Consultez les [exigences relatives aux thèmes Hyvä](hyva-themes.md#requirements) et les [exigences relatives à la Conclusion de la transaction Hyvä](hyva-checkout.md#requirements) pour connaître les versions prises en charge et les conditions préalables.

## Expérience [!DNL Payment Services] standard et avancée

[!DNL Payment Services] fournit des options de paiement et des flux d’intégration **standard** (paiement express) et **avancés** (entièrement pris en charge), en fonction du pays dans lequel vous opérez.

>[!NOTE]
>
> [!DNL Payment Services] fournit [des fonctionnalités de passage en caisse express](../payment-services/payments-options.md) (sous-ensemble d&#39;options de paiement) pour d&#39;autres [pays disponibles lors de l&#39;intégration](../payment-services/production.md#complete-merchant-onboarding).

### Quelle option [!DNL Payment Services] vous convient le mieux ?

>[!VIDEO](https://video.tv.adobe.com/v/3447920?captions=fre_fr)

Voir [Connexion](connect.md) pour plus d’informations sur la configuration de votre extension [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB Standard (Paiement express)]

![check](assets/icon-check.png) PayPal Checkout

![vérifier](assets/icon-check.png) le bouton PayPal Débit ou Carte de crédit

![vérifier](assets/icon-check.png) les configurations de passage en caisse personnalisées

![vérifier](assets/icon-check.png) le prix standard

![check](assets/icon-check.png) **Disponible dans plus de 200 pays**

[![en savoir plus](assets/learn-more-button.svg)](onboard.md)

>[!TAB Avancé (Entièrement Pris En Charge)]

![chèque](assets/icon-check.png) Carte de débit

![vérifier](assets/icon-check.png) le crédit PayPal

![vérifier](assets/icon-check.png) les champs de carte de crédit

![vérifier](assets/icon-check.png) le bouton Apple Pay

![bouton Vérifier](assets/icon-check.png) Google Pay

![vérifier](assets/icon-check.png) les boutons de paiement PayPal

![vérifier](assets/icon-check.png) le bouton Venmo

![vérifier](assets/icon-check.png) le bouton PayPal Débit ou Carte de crédit

![vérifier](assets/icon-check.png) Bouton Payer plus tard

![vérifier](assets/icon-check.png) les configurations de passage en caisse personnalisées

![vérifier](assets/icon-check.png) Tarification personnalisée

![check](assets/icon-check.png) (fonctionnalités de tarification L2/L3 - États-Unis uniquement)

![check](assets/icon-check.png) Disponible dans 37 pays dont l&#39;Allemagne, l&#39;Australie, l&#39;Autriche, la Belgique, la Bulgarie, le Canada, la Chine, Chypre, le Danemark, l&#39;Espagne, l&#39;Estonie, les États-Unis, la Finlande, la France, la Grèce, Hong Kong, la Hongrie, l&#39;Irlande, l&#39;Italie, le Japon, la Lettonie, le Liechtenstein, la Lituanie, le Luxembourg, Malte, le Mexique, la Norvège, les Pays-Bas, la Pologne, le Portugal, la République tchèque, la Roumanie, le Royaume-Uni, Singapour, la Slovaquie, la Slovénie, la Suède. **Taux négociés disponibles aux États-Unis (US), au Canada (CA), en Australie (AU), en France (FR), au Royaume-Uni (GB), en Italie (IT), aux Pays-Bas (NL), en Allemagne (DE)**

[![en savoir plus](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

Consultez la [Politique de cycle de vie](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/planning/lifecycle-policy) et les [[!DNL Payment Services] notes de mise à jour](release-notes.md) pour plus d’informations sur les versions et les versions.

Pour obtenir les instructions complètes et démarrer le processus d’intégration, consultez [Prise en main de [!DNL Payment Services]](onboard.md).

### Cartes de crédit et devises acceptées

[!DNL Payment Services] accepte les devises des pays dans lesquels il est disponible. Voir [Configuration de la devise](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/site-store/currency/currency-configuration) pour plus d&#39;informations sur la configuration des taux de change.

Pour plus d&#39;informations sur les devises et les modes de paiement disponibles avec les produits et services PayPal, consultez les pages suivantes :

* [Documentation sur les devises prises en charge](https://developer.paypal.com/reports/reference/supported-currencies).

* [Documentation des modes de paiement](https://developer.paypal.com/payment-methods).
