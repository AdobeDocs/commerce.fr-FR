---
title: Connecter un compte PayPal différent pour un site Web
description: Intégration complète de PayPal à l'échelle du site Web dans l'administrateur pour connecter un compte marchand PayPal différent à un site Web individuel.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Paas, Saas
TQID: 'https://experienceleague.adobe.com/U1zGAU6vYKjk2tc2KXnvyqnYdbA2HKTCNZSKhHdS0Vw'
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
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '393'
ht-degree: 0%
---
# Connecter un compte PayPal différent pour un site Web

Pour les instances Commerce comportant **plusieurs sites Web**, vous aurez peut-être besoin de **comptes marchands PayPal différents**. [!DNL Payment Services] active l’intégration de PayPal **à l’échelle du site web** après l’intégration **globale**.

>[!NOTE]
>
> Cette fonctionnalité ne prend en charge que la connexion de nouveaux comptes.

## Conditions préalables à l’intégration à l’échelle du site web

L’intégration au niveau du site web n’est disponible que lorsque votre boutique répond à ces exigences :

- L&#39;installation du connecteur de services Commerce [&#128279;](https://experienceleague.adobe.com/fr/docs/commerce/user-guides/integration-services/saas) est terminée.
- Un compte PayPal est connecté à la portée globale (configuration par défaut).

Vous pouvez le confirmer en vérifiant que les champs suivants sont renseignés à l’étendue par défaut :

- [!UICONTROL Payment Services Sandbox ID]
- [!UICONTROL Payment Services Production ID]
- [!UICONTROL PayPal Merchant ID]

Si ces champs sont vides, vous devez d’abord [terminer l’intégration globale](configure-admin.md). Le bouton **[!UICONTROL Connect different account]** est désactivé jusqu&#39;à ce que vous ayez rempli les conditions préalables.

## Démarrer la connexion au niveau du site web

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**&#x200B;et choisissez **[!UICONTROL Payment Methods]**.
1. Dans le sélecteur d’étendue dans le coin supérieur gauche, passez de **[!UICONTROL Default Config]** à **[!UICONTROL Website]** que vous souhaitez intégrer.
1. Cliquez sur **[!UICONTROL Connect different account]**.

   Si le bouton est désactivé, votre boutique ne remplit pas les [conditions préalables](#prerequisites-global-scope) ci-dessus.

## Terminez la boîte de dialogue modale d’intégration

Une fenêtre contextuelle s’ouvre.

1. Select votre **[!UICONTROL Country]** dans la liste déroulante.
1. Choisissez votre type d’intégration : **[!UICONTROL Basic]** ou **[!UICONTROL Advanced]**.
1. Cliquez sur **[!UICONTROL Next]**.

>[!NOTE]
>
> Si vous effectuez une intégration en Hongrie, en Espagne ou en Autriche, vous devez ouvrir et afficher le lien des Conditions générales avant de pouvoir cliquer sur le bouton **[!UICONTROL I Accept]**. Le bouton est désactivé jusqu&#39;à ce que vous ouvriez les conditions générales.

## Se connecter à PayPal

Après avoir été redirigé vers la connexion PayPal, connectez-vous et suivez les étapes d&#39;intégration dans PayPal.

>[!IMPORTANT]
>
> Une fois que vous avez cliqué sur **[!UICONTROL Confirm and Continue]**, votre session pour la portée globale se termine et la connexion au niveau du site web commence. Si vous avez cliqué accidentellement sur **[!UICONTROL Connect different account]**, vous pouvez annuler en sélectionnant **[!UICONTROL Cancel]** ou en cliquant sur l’icône **X** avant de confirmer.

## Terminer et revenir à l’administrateur

1. Après avoir effectué les étapes PayPal, fermez la fenêtre PayPal.
1. Cliquez sur **[!UICONTROL Finish]**, ou sur **X** dans le coin supérieur droit, pour fermer la fenêtre contextuelle d’intégration.
1. La page de configuration de Commerce s’actualise automatiquement.

## Confirmer le résultat

Une fois la page actualisée, vérifiez les éléments suivants sur la page de configuration de l’étendue du site web :

- Un **[!UICONTROL PayPal Merchant ID]** mis à jour pour ce site web.
- Un libellé de statut affichant le résultat de l’intégration :

| Statut | Signification |
| --- | --- |
| `ACTIVE` | Intégration terminée avec succès |
| `PENDING` | L’intégration est toujours en cours de traitement. |
| `ERROR` | L’intégration n’a pas réussi |

Si vous voyez un statut `ERROR`, un message d’erreur s’affiche, expliquant le problème. Vous pouvez relancer le processus d’intégration en cliquant de nouveau sur **[!UICONTROL Connect different account]**.
