---
title: Protection contre la fraude par Signify
description: Activez la protection automatique contre la fraude pour [!DNL Payment Services] avec Signifyd.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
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
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# Protection contre les fraudes signalées

Vous pouvez activer la protection automatique contre la fraude pour [!DNL Payment Services] avec l’extension [Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html).

Adobe Commerce prend en charge Signifyd versions 5.4.0 et ultérieures. [!DNL Payment Services] prend en charge les flux Signifyd avant et après authentification.

L&#39;intégration Signifyd/[!DNL Payment Services] offre une couverture pour les cartes de crédit, les cartes de débit, les cartes voûtées, le passage en caisse par l&#39;intermédiaire de l&#39;administrateur et les méthodes de paiement PayPal et Apple Pay. Bien que certains détails des transactions ne soient pas partagés entre les Services de paiement et Signifyd, Signifyd fournit une couverture complète des risques pour tous les modes de paiement, assurant ainsi une protection de haut niveau.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button) n’est pas compatible avec Signifyd.

Pour en savoir plus sur l’installation et la configuration de l’extension, consultez la [documentation de Signifyd](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension).

## Intégration

Communiquez directement avec Signifyd pour intégrer l’extension à utiliser avec [!DNL Payment Services]. Aucune configuration [!DNL Payment Services] n’est nécessaire. Vous pouvez configurer l’extension Signify dans Admin une fois installée. Signifyd gère toute prise en charge liée à cette extension.

Lors de l’intégration à Signifyd, vous devez :

1. Contactez Signify pour configurer un nouveau compte.
1. Par défaut, Signifyd est [placé sur la liste autorisée](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md) pour s&#39;assurer qu&#39;il ne déclenche pas d&#39;autres options de paiement qu&#39;il ne prend pas en charge actuellement. Si vous souhaitez restreindre un mode de paiement particulier, vous devez apporter des modifications.
1. Confirmez auprès de Signifyd que PayPal ne refusera pas les commandes, via le paramètre de protection contre la fraude du commerçant dans PayPal, qui pourraient être approuvées par Signifyd.
1. Activez l’extension Signifyd pour qu’elle soit compatible avec [!DNL Payment Services] :
   * Lors de l’utilisation de [!DNL Payment Services] en mode _Actif_, Signifyd doit être en mode Production.
   * Lors de l’utilisation de [!DNL Payment Services] en mode _Sandbox_, Signifyd doit être en mode Test.

## Configuration

Signifyd agissant sur vos commandes, il est nécessaire de configurer l&#39;extension pour qu&#39;elle se comporte de manière appropriée en fonction de l&#39;action de paiement que vous avez définie pour [!DNL Payment Services].

Ces options de configuration ne sont pas compatibles avec les services de paiement et l’intégration de Signify :

* Lorsque [!DNL Payment Services] est configuré avec l’action de paiement _`Authorize` et que_ Signifyd est en mode `PostAuth` avec l’option _[!UICONTROL Decline Guarantees]_&#x200B;définie sur **Créer un avoir**.

  Motif : [!DNL Payment Services] crée une transaction d’autorisation que Signifyd tente ensuite de rembourser.


* [!DNL Payment Services] est configuré avec l’action de paiement _`Authorize and Capture` et_ Signifyd est en mode `PostAuth` avec l’option _[!UICONTROL Decline Guarantees]_&#x200B;définie sur **Annuler la commande**.

  Motif : [!DNL Payment Services] crée une transaction de capture que Signifyd tente ensuite d’annuler.


Consultez la documentation de Signifyd pour plus d’informations sur [la configuration de l’extension](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension).

Consultez la documentation Signifyd pour [en savoir plus sur les workflows de commande](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works).
