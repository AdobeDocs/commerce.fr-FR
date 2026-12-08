---
title: Configuration du sandbox de test
description: Utilisez un compte sandbox PayPal et l’intégration de l’administrateur pour exécuter [!DNL Payment Services] en mode test avant les paiements en direct (Adobe Commerce sur le cloud, sur site et SaaS).
role: Admin, User
level: Intermediate
exl-id: 99c14b4e-e6cf-48f9-9546-5c0d5c71464d
feature: Payments, Checkout, Configuration, Install, Paas, Saas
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
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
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
source-wordcount: '774'
ht-degree: 0%
---
# Configuration du sandbox de test

Avant de démarrer l’intégration à la sandbox, vous devez vous inscrire à un compte de développeur PayPal gratuit et créer des comptes de marchand (à utiliser pour l’intégration) et d’acheteur (à utiliser pour tester votre passage en caisse). Vous pouvez créer plusieurs comptes de développeur, si vous le souhaitez.

Un compte sandbox PayPal vous permet d&#39;utiliser [!DNL Payment Services] en mode test. PayPal exige que vous utilisiez un compte de test de sandbox d&#39;entreprise, un e-mail et un mot de passe générés par le portail de développement PayPal pour l&#39;intégration des sandbox. *Ne créez pas de compte supplémentaire pendant le processus d’intégration du sandbox.*

## Intégration des sandbox

Pour terminer l’intégration au sandbox :

1. Accédez à la page [Compte de développeur PayPal](https://developer.paypal.com/developer/accounts/).
1. Cliquez sur **[!UICONTROL Log in to Dashboard]** et connectez-vous avec votre compte de test de sandbox d&#39;entreprise généré par le portail de développement PayPal ou cliquez sur **S&#39;inscrire** pour créer un compte.
1. Créez un compte sandbox PayPal :
   1. Accédez à _[!UICONTROL Testing Tools]_>**[!UICONTROL Sandbox Accounts]**.
   1. Cliquez sur **[!UICONTROL Create account]**.

      Si vous avez créé un compte sandbox PayPal pendant le processus d’intégration de PayPal, vous devez [réinitialiser votre sandbox d’intégration](#reset-your-sandbox-account), car vous ne pouvez pas vérifier votre adresse e-mail.

   1. Select **[!UICONTROL Business]** comme type de compte et cliquez sur **[!UICONTROL Create]**.
   1. Dans la section _[!UICONTROL Sandbox Accounts]_, cliquez sur les trois points de la colonne&#x200B;_[!UICONTROL Manage accounts]_ pour le compte sandbox que vous avez créé.
   1. Cliquez sur **[!UICONTROL View/edit account]**.

      ![PayPal - Afficher/modifier le compte sandbox](assets/onboarding-viewedit-sandbox.png){width="300" zoomable="yes"}

   1. Copiez et enregistrez l’ID d’e-mail et le mot de passe généré par le système pour une utilisation ultérieure.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Cliquez sur **[!UICONTROL Sandbox onboarding]**.

   Cette option est visible si vous n’avez pas encore terminé l’intégration du sandbox pour [!DNL Payment Services].

   Un ID de vendeur de sandbox est généré automatiquement et renseigné dans [settings](configure-admin.md). Ne modifiez pas cet identifiant.

   Un créneau PayPal vous est présenté pour connecter un compte PayPal afin de commencer à accepter les paiements.

1. Saisissez l’adresse e-mail et le mot de passe du compte sandbox PayPal que vous avez généré à l’étape 3 (et non les informations de votre compte professionnel PayPal), ainsi que votre pays ou région.
1. Cliquez sur **[!UICONTROL Next]**.

   ![PayPal - Connecter un compte PayPal pour les paiements](assets/paypal-connectacct.png){width="300" zoomable="yes"}

1. Continuez à suivre le flux PayPal, en utilisant les informations d’identification de votre compte sandbox précédemment enregistré.
1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.

   Le bouton **[!UICONTROL Sandbox onboarding]** n’est plus visible et un texte « Paiements Sandbox en attente » s’affiche.

   Lorsque l&#39;intégration de votre sandbox PayPal est approuvée, une notification devrait s&#39;afficher indiquant que votre système de paiement est actuellement en mode sandbox et ne traite pas les paiements en direct.

>[!IMPORTANT]
>
>Si vous révoquez le consentement à [!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] pour le traitement de vos paiements (dans les paramètres de votre compte PayPal), les commandes dans votre boutique ne peuvent pas être traitées par [!DNL Payment Services]. Sur la page d’accueil de Payment Services, une alerte concernant le consentement révoqué s’affiche. Pour ignorer l&#39;alerte, cliquez sur **[!UICONTROL Do not show again]**.

### Réinitialiser votre compte sandbox

Si vous avez créé un compte sandbox PayPal pendant le processus d’intégration de PayPal, vous devez réinitialiser votre sandbox d’intégration, car vous ne pouvez pas vérifier votre adresse e-mail.

Pour réinitialiser votre compte sandbox :

1. Cliquez sur **[!UICONTROL Reset sandbox]**. [Créer un compte sandbox professionnel PayPal](https://developer.paypal.com/sandbox-testing/accounts#create-a-sandbox-account).
1. Cliquez sur **[!UICONTROL Sandbox onboarding]** et effectuez les étapes suivantes.

## Activer le numéro de téléphone du contact

Le numéro de téléphone de contact vous permet d&#39;obtenir les numéros de téléphone de contact que PayPal collecte auprès de vos clients. PayPal recueille toujours les numéros de téléphone des titulaires de compte PayPal pour aider à confirmer leur identité et à les contacter pour résoudre les problèmes sur leurs comptes ou pour terminer leurs processus d&#39;exécution. Cependant, PayPal décourage l&#39;utilisation des numéros de téléphone de contact directement du marchand car cela peut avoir un impact négatif sur les ventes. Pour plus d&#39;informations, consultez la documentation [Obtenir les numéros de téléphone de contact de PayPal](https://www.sandbox.paypal.com/unifiedsettings/webPreferences).

Cette fonctionnalité est `off` par défaut. Lorsque vous l’activez, les administrateurs de magasin peuvent voir les numéros de téléphone lorsqu’un client termine un flux de passage en caisse de marque en dehors de la page de passage en caisse.

>[!IMPORTANT]
>
>Ce paramètre ne s’applique pas aux autres flux de passage en caisse.

## Pays de l&#39;acheteur

En production, PayPal utilise la géolocalisation de l&#39;acheteur pour déterminer les méthodes de paiement disponibles dans les flux de paiement et d&#39;express. Étant donné que le mode sandbox ne prend pas en charge la géolocalisation, utilisez la configuration **Pays de l’acheteur** pour simuler l’emplacement de l’acheteur et contrôler les modes de paiement rendus.

Ce paramètre est utile pour tester des méthodes de paiement spécifiques à une région, telles que Venmo (États-Unis uniquement), Payer plus tard (États-Unis et Royaume-Uni) ou [Méthodes de paiement locales](payments-options.md#local-payment-methods) (Europe) sans avoir besoin de VPN.

Pour configurer le pays de l&#39;acheteur :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et sélectionnez **[!UICONTROL Payment Methods]**.

1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL General Configuration]_.

1. Définir **[!UICONTROL Method]** sur `Sandbox`.

1. Select le pays souhaité à partir de la liste déroulante **[!UICONTROL Buyer's country]**.

1. Cliquez sur **[!UICONTROL Save Config]** pour enregistrer vos modifications.

   >[!NOTE]
   >
   >Le paramètre **[!UICONTROL Buyer's country]** apparaît uniquement lorsque la méthode est définie sur `Sandbox`. Cela n’affecte pas les environnements de production.

## Test dans un environnement sandbox

Il est vivement recommandé d’utiliser des espaces de données de test pour l’intégration et les environnements d’évaluation, et de tester les paiements en production, avec des cartes de crédit et des banques réelles, avant de présenter cette fonctionnalité aux acheteurs.

Voir [Test et validation](test-validate.md) pour plus d’informations.
