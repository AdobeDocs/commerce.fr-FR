---
title: Tester et valider
description: Les tests et la validation permettent de s'assurer que les fonctions [!DNL Payment Services] fonctionnent comme prévu et offrent les meilleures options de paiement pour vos clients
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# Tester et valider

Avant d’exposer [!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] à vos acheteurs, il est préférable de les tester dans votre environnement de sandbox _et_ en production. Les tests et la validation permettent de s&#39;assurer que les fonctions [!DNL Payment Services] fonctionnent comme prévu et fournissent les meilleures options de paiement pour votre magasin et vos clients.

## Test dans un environnement sandbox

Le test de [!DNL Payment Services] dans un environnement sandbox est une étape de validation importante, même s&#39;il s&#39;agit d&#39;un environnement simulé connecté uniquement au sandbox PayPal, et non à de vraies banques et commerçants.

1. Effectuez un passage en caisse réussi à partir de votre boutique, avec [Champs de carte de crédit](payments-options.md#credit-card-fields) ou l&#39;un des [boutons de paiement PayPal](payments-options.md#paypal-payment-buttons). Consultez [Test des informations d’identification](#testing-credentials) pour plus d’informations sur l’utilisation de fausses cartes de crédit à des fins de test.
1. Capturer (lorsque votre action de paiement est [définie sur `Authorize and Capture`](production.md#set-payment-services-as-payment-method)), [rembourser](refunds.md) ou [annuler](voids.md) la commande terminée.

Vous pouvez également [créer une facture](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"} pour une commande, si votre action de paiement est définie sur `Authorize` au lieu de `Authorize and Capture`.

1. Dans les 24 à 48 heures, affichez la transaction et d&#39;autres informations dans le [rapport des paiements](payouts.md).

1. Voir les détails de la commande dans le rapport [État du statut du paiement de la commande](order-payment-status.md).

### Test sur les environnements de développement locaux

Le test des méthodes de paiement PayPal, PayLater et Venmo sur les environnements de développement locaux nécessite que votre environnement soit accessible à partir d&#39;Internet. Ces modes de paiement utilisent un [rappel d&#39;expédition côté serveur](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) qui nécessite que PayPal communique avec votre instance Commerce pour récupérer les options d&#39;expédition et calculer les totaux.

>[!INFO]
>
>Pour garantir des résultats précis, testez toujours avec une URL accessible. Si vous n’utilisez pas d’URL accessible sur Internet, le rappel d’expédition ne peut pas fonctionner, ce qui entraîne un flux de passage en caisse différent de celui de la production.

Pour exposer votre environnement local :

1. Utilisez un service de tunneling tel que [ngrok](https://ngrok.com/) pour créer une URL accessible au public pour votre environnement local.

1. Pour correspondre à l’URL du groupe, mettez à jour la configuration de votre URL de base Commerce :

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. Complétez vos tests avec les méthodes de paiement PayPal, PayLater ou Venmo.

1. Restaurez la configuration de l’URL de base d’origine une fois le test terminé.

Si le temps de réponse du point d&#39;entrée dépasse 5 secondes, PayPal affiche un message d&#39;erreur dans le pop-up.

#### Développement local d’Apple Pay

Apple Pay nécessite une configuration supplémentaire pour le développement local. Apple Pay utilise l’enregistrement de domaine pour vérifier que votre site est autorisé à accepter les paiements Apple Pay. Cela signifie qu&#39;Apple doit pouvoir accéder à votre domaine pour valider un fichier de vérification de domaine à `/.well-known/apple-developer-merchantid-domain-association`.

Pour le développement local, votre environnement doit répondre aux exigences suivantes :

* **Accessible au public**, Apple doit pouvoir accéder à votre domaine depuis Internet.
* **Protocole HTTPS**, Apple Pay ne fonctionne que sur des connexions sécurisées.

L&#39;utilisation d&#39;un service de tunneling tel que [ngrok](https://ngrok.com/) répond aux deux exigences. Après avoir configuré ngrok comme décrit ci-dessus, [enregistrez votre domaine sandbox](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains) avec PayPal à l’aide de l’URL **ngrok**.

### Test des informations d’identification

Lors du test et de la validation de votre sandbox , vous devez utiliser de faux numéros de carte de crédit, afin de ne pas créer de frais réels sur un compte de carte de crédit existant.

Utilisez le générateur de cartes de crédit PayPal pour [générer des informations de carte de crédit aléatoires](https://developer.paypal.com/credit-card-number-generator) à des fins de test.

Pour tester Apple Pay en mode sandbox :

* Créez un [compte de testeur de sandbox Apple](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account), avec de fausses informations de carte de crédit et de facturation.
* [Enregistrez vos domaines Sandbox](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains).

>[!NOTE]
>
>Le traitement des paiements par PayPal est parfois lent et le service peut parfois tomber en panne. Cette situation n’est pas une indication de la rapidité et de l’efficacité du traitement des paiements de produits en direct.

## Test en production

Il est vivement recommandé de tester [!DNL Payment Services] en production avec des cartes de crédit et des banques réelles avant de présenter cette fonctionnalité aux acheteurs. Bien que le test de [!DNL Payment Services] dans le sandbox soit important, le test en production est la méthode la plus fiable pour s’assurer que [!DNL Payment Services] fonctionne comme prévu.

Vous pouvez tester [!DNL Payment Services] en production à l’aide de l’une des méthodes suivantes :

* Choisissez un moment où vous savez que les acheteurs ne passent pas de commande.
* Utilisez une boutique en ligne temporairement inaccessible aux acheteurs, mais que vous pouvez tester.

Complétez vos tests de production avec des cartes de crédit et des comptes PayPal réels, en testant l&#39;ensemble du cycle de vie d&#39;un paiement, y compris la capture et le remboursement. Effectuer l’intégralité du flux de paiement et de passage en caisse pendant les tests vous donne une idée précise du fonctionnement de votre fonctionnalité [!DNL Payment Services] lorsque les acheteurs en direct l’utilisent.

Assurez-vous que les renseignements qui apparaissent sur les relevés bancaires pour les méthodes de paiement que vous utilisez dans les tests de production sont corrects et attendus (y compris la description de votre entreprise).

### Tester Apple Pay en production

Pour tester Apple Pay en mode production, vous devez [enregistrer vos domaines de production](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).
