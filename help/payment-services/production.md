---
title: Activer [!DNL Payment Services] pour la production
description: Terminez le processus d’intégration en activant [!DNL Payment Services] pour la production.
exl-id: 3b1269e8-127b-47f8-9738-9722a5737c63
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
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '1110'
ht-degree: 0%
---
# Activer [!DNL Payment Services] pour la production

Vous pouvez mettre le service en production et terminer le [processus d’intégration](onboard.md), en suivant les étapes de cette rubrique, après avoir :

* [!BADGE PaaS uniquement]{type=Informative tooltip="S’applique uniquement à Adobe Commerce sur les projets cloud (infrastructure PaaS gérée par Adobe)."} [Installer](install.md) l’extension Payment Services
* [!BADGE PaaS uniquement]{type=Informative tooltip="S’applique uniquement à Adobe Commerce sur les projets cloud (infrastructure PaaS gérée par Adobe)."} [Configurer et connecter](connect.md) votre instance
* [Configurer](sandbox.md) et [tester](test-validate.md) votre sandbox

## Définir [!DNL Payment Services] comme mode de paiement

Après avoir [configuré vos services Commerce](connect.md#configure-commerce-services) et activé les [tests de sandbox](sandbox.md#sandbox-onboarding) ou [paiements en direct](#enable-live-payments), vous devez définir [!DNL Payment Services] comme mode de paiement.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Cliquez sur **[!UICONTROL Enable Payment Services]**.

   Cette option est visible si vous n&#39;avez pas encore configuré [!DNL Payment Services] comme mode de paiement pour un ou plusieurs de vos sites Web.

   Vous accédez à la zone des paramètres de la vue d’accueil avec les options appropriées développées (**[!UICONTROL Sales]** > **[!UICONTROL Payment Services]** > _[!UICONTROL Settings]_), où vous pouvez activer les options [!DNL Payment Services] comme [mode de paiement](https://experienceleague.adobe.com/fr/docs/commerce-admin/config/sales/payment-methods/payment-methods){target="_blank"}.

1. Dans _[!UICONTROL General Configuration]_, définissez **[!UICONTROL Enable]**&#x200B;sur `Yes`.
1. Définissez **[!UICONTROL Payment Action]**, pour _[!UICONTROL Credit Card Fields]_&#x200B;et&#x200B;_[!UICONTROL PayPal payment buttons]_, sur l’une des valeurs suivantes :

   | Paramètre | Description |
   |---|---|
   | `Authorize` | Valide l&#39;achat et bloque les fonds. Le montant n&#39;est pas retiré tant qu&#39;il n&#39;a pas été « capturé » par le commerçant. |
   | `Authorize and Capture` | Valide l&#39;achat et le commerçant « capture » les fonds. |

   >[!IMPORTANT]
   >
   >[!DNL Payment Services] prend en charge les captures partielles. Un commerçant peut capturer partiellement (facturer) des parties d’une commande. Par exemple, vous pouvez capturer chaque élément individuellement ou un élément maintenant et le reste plus tard.

   Les commerçants éligibles avec un contrat de surcapture PayPal peuvent également activer la [surcapture](over-capture.md) dans [!DNL Payment Services] version 2.17.0 ou ultérieure. La surcapture nécessite de définir **[!UICONTROL Payment Action]** sur `Authorize`, la capture étant effectuée ultérieurement lors de la facturation.

1. Cliquez sur **[!UICONTROL Save]**.
1. Cliquez sur **[!UICONTROL Go to Payment Services]** pour être redirigé vers la page d’accueil [!DNL Payment Services].
1. [Videz votre cache](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/tools/cache-management).

   L’effacement doit être effectué après chaque modification de la configuration.

Consultez [Configurer [!DNL Payment Services]](configure-admin.md) pour plus d&#39;informations sur la configuration des champs de carte de crédit et des boutons de paiement PayPal.

## Intégration complète des commerçants

Pour permettre à vos magasins de mettre en ligne les services de paiement, l’étape suivante consiste à terminer l’intégration en direct.

Payment Services propose des options de paiement [**avancées** (entièrement prises en charge) et **standard** (paiement express)](../payment-services/payments-options.md#standard-vs-advanced-payments-experience) et des flux d’intégration, selon le pays dans lequel vous opérez et votre expérience de paiement préférée.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Cliquez sur **[!UICONTROL Live onboarding]**.

   Cette option est visible si vous n’avez pas encore terminé l’intégration en direct pour [!DNL Payment Services].

1. Dans la fenêtre modale _Select de votre pays_, sélectionnez le pays à partir duquel vous effectuez vos opérations.

   Payment Services prend actuellement en charge toutes les options de paiement dans [cinq pays](compatibility.md#compatibility.md#standard-vs-advanced-payment-services-experience). Les services de paiement offrent des fonctionnalités de paiement express (un sous-ensemble d’options de paiement) pour tous les autres pays représentés sur la liste des pays.

   Le pays que vous choisissez dans la liste déterminera les options de paiement et le flux d&#39;intégration—[Avancé](#advanced-onboarding) (entièrement pris en charge) ou [Standard](#standard-onboarding) (Paiement express)—disponibles pour vous.

>[!TIP]
>
> Une fois que vous avez choisi et effectué une option d’intégration (Standard ou Avancée), vous devez terminer à nouveau l’intégration pour effectuer une mise à niveau ou une rétrogradation à partir de votre sélection initiale.

### Intégration avancée

Ce flux d’intégration est disponible pour les commerçants dans [les pays entièrement pris en charge](compatibility.md#accepted-credit-cards-and-currencies).

Une fois le pays sélectionné :

1. Dans la boîte de dialogue modale qui s’affiche, sélectionnez **Avancé**.

   Pour l’option **Standard**, passez au [flux d’intégration standard](#standard-onboarding).

1. Cliquez Sur **Continuer**.
1. Poursuivez avec le flux PayPal pour l’intégration avancée entièrement prise en charge, en utilisant les informations d’identification de votre compte PayPal (et non celles de votre compte Sandbox) _ou_ en vous inscrivant à un nouveau compte PayPal.

>[!IMPORTANT]
>
>**L’intégration avancée** nécessite que les commerçants [demandent des droits de paiement](#request-payments-entitlement-from-adobe) pour activer l’intégration en direct.

### Intégration standard

Ce flux d’intégration standard est disponible pour les commerçants dans les pays disponibles pour lesquels [seule la prise en charge du passage en caisse express](compatibility.md#accepted-credit-cards-and-currencies) est fournie.

Une fois le pays sélectionné :

1. Dans la fenêtre modale _Contrat de services de paiement_ qui s’affiche, cliquez sur le lien **Contrat de services de paiement** pour afficher le contrat de services de paiement Adobe Commerce.
1. Dans la fenêtre modale _Contrat de services de paiement_, cliquez sur **J&#39;accepte**.
1. Continuez avec le flux PayPal pour l&#39;intégration du paiement express, en utilisant les informations d&#39;identification de votre compte PayPal (et non celles de votre compte Sandbox) ou inscrivez-vous à un nouveau compte PayPal.

>[!IMPORTANT]
>
>Les champs [Apple Pay et carte de crédit](../payment-services/payments-options.md) ne sont pas disponibles pour l’**intégration standard**.

## Confirmer l’adresse e-mail

1. Dans la barre latérale d’administration, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**

   Le bouton _[!UICONTROL Live onboarding]_&#x200B;n’est plus visible et une zone de texte « [!UICONTROL Live payments pending] » s’affiche.

   Dans cette zone de texte, vous pouvez également être invité à confirmer votre adresse e-mail auprès de PayPal pour terminer l&#39;intégration.

1. Si vous êtes invité à confirmer votre adresse e-mail, recherchez le message de confirmation envoyé par PayPal dans votre e-mail et cliquez pour confirmer votre adresse e-mail.
1. Dans la barre latérale d’administration, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Actualisez la fenêtre de votre navigateur.

   Lorsque l&#39;intégration de votre marchand PayPal est approuvée, vous devriez voir une notification indiquant que votre système de paiement est en mode sandbox et ne traite pas les paiements en direct.

   >[!IMPORTANT]
   >
   >Si vous révoquez le consentement à [!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] pour le traitement de vos paiements (dans les paramètres de votre compte PayPal), les commandes dans votre boutique ne peuvent pas être traitées par [!DNL Payment Services]. Sur votre page d’accueil des services de paiement, une alerte concernant le consentement révoqué s’affiche.

## Demander des droits de paiement à Adobe

Pour activer vos magasins, demandez des droits de paiement à Adobe (pour l’[intégration avancée uniquement](#advanced-onboarding)) :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Cliquez sur **[!UICONTROL Get Live Payments]** dans votre page d’accueil [!DNL Payment Services].

   ![Droits de requête](assets/request-entitlements.png){width="500" zoomable="yes"}

1. Remplissez le formulaire.
1. Un membre de l&#39;équipe des ventes vous contactera.

Vous pouvez également demander des droits de paiement à Adobe à l’adresse [business.adobe.com](https://business.adobe.com/fr/resources/payment-services.html).

>[!IMPORTANT]
>
>**L’intégration en direct** n’est pas accessible tant que les droits aux paiements n’ont pas été approuvés.

## Configurer le niveau de tarification

Obtenez votre [!DNL Payment Services] _ID de commerçant_ :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Dans la vue Accueil, cliquez sur **[!UICONTROL Settings]**. Voir [Accueil](payments-home.md) pour plus d’informations.
1. Select l’_ID de commerçant_ requis et envoyez-le à votre représentant commercial, qui configurera le niveau tarifaire correct.

Voir [Traitement de niveau 2 et de niveau 3](levels-card-payment-transactions.md) pour plus d&#39;informations sur les transactions de paiement.

## Activer les paiements dynamiques

Un _ID de commerçant de production_ est généré automatiquement et renseigné dans la [configuration](configure-admin.md). Ne modifiez pas cet identifiant.

Activer les paiements dynamiques :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Sur l&#39;Accueil, cliquez sur **[!UICONTROL Settings]** en haut à droite de la page. Voir [Accueil](payments-home.md) pour plus d’informations.
1. Dans la section _[!UICONTROL General Configuration]_, définissez **[!UICONTROL Payment mode]**&#x200B;sur `Production`.
1. Cliquez sur **[!UICONTROL Save]**.
1. [Videz votre cache](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/tools/cache-management){target="_blank"}.

   >[!IMPORTANT]
   >
   >Si vous ne videz pas votre cache, les clients ne pourront pas voir les options de paiement PayPal lors du passage en caisse.

Si vous revenez à l’Accueil [!DNL Payment Services], le message Mode de paiement Sandbox n’apparaît plus, car vous traitez désormais des paiements en direct.

Voir [Configurer dans l’administration](configure-admin.md) pour les options de configuration héritées.

>[!IMPORTANT]
>
>Si vous révoquez le consentement à [!DNL Payment Services] pour le traitement de vos paiements (dans les paramètres de votre compte PayPal), les commandes dans votre boutique ne peuvent pas être traitées par [!DNL Payment Services]. Si vous souhaitez réactiver le traitement des paiements, vous devez terminer à nouveau l’intégration. Sur votre page d’accueil des services de paiement, une alerte concernant le consentement révoqué s’affiche.

## Test en production

Il est vivement recommandé de tester Paiements en production, avec des cartes de crédit et des banques réelles, avant de présenter cette fonctionnalité aux acheteurs.

Voir [Test et validation](test-validate.md) pour plus d’informations.
