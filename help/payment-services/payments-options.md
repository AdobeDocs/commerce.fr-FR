---
title: Options de paiement
description: Définissez les options de paiement afin de personnaliser les méthodes disponibles pour les clients de votre boutique.
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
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
source-wordcount: '2455'
ht-degree: 0%
---
# Options de paiement

Avec [!DNL Adobe Commerce] et [!DNL Magento Open Source] [!DNL Payment Services], vous disposez de plusieurs options de paiement.

Vous pouvez configurer ces options de paiement dans les [paramètres de l&#39;accueil](payments-home.md) ou la [configuration du magasin](configure-admin.md) (recommandée pour les options de paiement héritées ou une configuration multi-magasin).

Il existe différents comportements pour chaque mode de paiement en fonction de l’étape du processus de passage en caisse :

* Page de produit : page de produit d&#39;un article
* Mini panier : disponible lorsqu&#39;un produit a été ajouté au panier et que vous cliquez sur l&#39;icône du panier.
* Panier : disponible lorsque vous cliquez sur _Afficher et modifier le panier_ à partir du mini-panier.
* Vue de passage en caisse : disponible lorsque vous cliquez sur _Passer en caisse_ à partir d&#39;un mini-panier ou d&#39;un panier

>[!IMPORTANT]
>
>L&#39;intégration de [!DNL Payment Services] doit être terminée avant que les paiements puissent être traités.

## Expérience de paiements standard ou avancés

[!DNL Payment Services] fournit des options de paiement et des flux d’intégration **avancés** (entièrement pris en charge) et **standard** (paiement express), en fonction du pays dans lequel vous opérez.

* **Avancé** - Toutes les [options de paiement](../payment-services/payments-options.md) disponibles sont disponibles pour les [pays actuellement entièrement pris en charge](compatibility.md#standard-vs-advanced-payment-services-experience). Lors de l’intégration pour activer les paiements dynamiques, sélectionnez l’option [Intégration avancée](../payment-services/production.md#advanced-onboarding).

* **Standard** - Un sous-ensemble d&#39;options de paiement (Paiement express) (cartes de crédit et de débit PayPal) est disponible pour d&#39;autres pays pris en charge. Les champs [Carte de crédit](#credit-card-fields) et [Apple Pay](#apple-pay-button) ne sont pas disponibles pour cette option d’intégration. Lors de l’intégration pour activer les paiements en direct, sélectionnez l’option [Intégration standard](../payment-services/production.md#standard-onboarding).

Consultez [Activer [!DNL Payment Services] pour la production](../payment-services/production.md#complete-merchant-onboarding) pour plus d’informations sur l’intégration avancée et standard.

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields] fournit un passage en caisse simple et sécurisé pour les modes de paiement par carte de crédit ou de débit. Lorsqu’un acheteur passe en caisse à l’aide des champs de carte de crédit, il saisit son nom, son adresse de facturation et ses informations de carte de crédit ou de débit pour passer sa commande. Leurs informations client sont utilisées en toute sécurité pendant la session d’achat pour les guider facilement tout au long du flux de passage en caisse.

![Champs de carte de crédit dans le passage en caisse](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### Bouton [!DNL Fastlane]

[!DNL Fastlane] offre un moyen rapide, sécurisé et simple de payer en ligne. Lors d&#39;une **passage en caisse des invités**, vous pouvez stocker en toute sécurité votre carte et les informations d&#39;expédition pour des achats encore plus rapides à l&#39;avenir.

>[!NOTE]
>
> Les modules de compatibilité [Thèmes Hyvä](hyva-themes.md#availability-and-limitations) ou [Passage en caisse Hyvä](hyva-checkout.md#availability-and-limitations) ne prennent pas en charge Fastlane.

* **Accès instantané pour les acheteurs vérifiés** : reconnaissez les millions de clients récurrents et activez les paiements transparents en quelques secondes.
* **Augmenter le chiffre d’affaires** : améliorez les taux de conversion et d’autorisation avec davantage d’achats terminés.
* **Accélérer le passage en caisse** : simplifiez le processus de passage en caisse grâce à une expérience de connexion sécurisée et sans mot de passe.

Lorsque [!DNL Fastlane] est activé, le système désactive l’option [!UICONTROL Credit Card Fields] par défaut.

>[!NOTE]
>
> Dans les instances Sandbox, les transactions Fastlane n’affichent pas l’adresse d’expédition dans la vue Activité de transaction .

Voir la rubrique [Fastlane by PayPal](https://www.paypal.com/us/fastlane){target=_blank} pour plus d&#39;informations.

### Bouton [!DNL Apple Pay]

Avec [!DNL Apple Pay], les commerçants peuvent offrir une expérience de passage en caisse sécurisée et rationalisée (jusqu’à 99 domaines par compte de commerçant), ce qui peut augmenter les conversions.

* **Safari (macOS et iOS)** — le bouton [!DNL Apple Pay] remplit automatiquement les informations de paiement, de contact et d’expédition stockées directement à partir de l’appareil Apple du client, à la fois au début du passage en caisse (express) et sur la page de passage en caisse finale.
* **Chrome, Firefox et Microsoft Edge** — les acheteurs peuvent utiliser [!DNL Apple Pay] à la fois pendant le **passage en caisse express** et à l’**étape de passage en caisse finale**. Sur le bureau, un **code QR** s’affiche afin que l’acheteur effectue le paiement dans la feuille de paie Apple sur un **iPhone** (iOS 18 ou version ultérieure) à l’aide de l’application Camera pour ouvrir le flux du portefeuille.

Pour obtenir une présentation Apple de ce flux, voir [Nouveautés du wallet et [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank} (Apple Developer, WWDC24).

![Bouton Apple Pay dans le minicart](assets/applepay-button.png){width="500" zoomable="yes"}

Lorsqu’il est activé, le bouton [!DNL Apple Pay] est visible à partir de la page du produit, du mini-panier, du panier et des vues de passage en caisse. Vous pouvez configurer [!DNL Apple Pay] dans la configuration du magasin ou dans l’Accueil de l’extension.

Les clients peuvent **appliquer ou supprimer un code de règle de prix de panier unique (coupon)** pendant le passage en caisse express [!DNL Apple Pay].

>[!NOTE]
>
> Le certificat de vérification de domaine Apple Pay est déjà inclus dans le code [!DNL Payment Services]. Vérifiez que le chemin `/.well-known/apple-developer-merchantid-domain-association` renvoie un code de réponse 200. Consultez la [documentation PayPal destinée aux développeurs pour l’intégration à Apple Pay](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file).

pour plus d’informations sur le certificat **Vérification du domaine de paiement Apple**.

Consultez [Paramètres](configure-admin.md#apple-pay) pour plus d’informations.

#### Limites de [!DNL Apple Pay] express

**Codes promotionnels dans la feuille de paie [!DNL Apple Pay]**

* Les codes promotionnels entrés dans la feuille de paie [!DNL Apple Pay] s&#39;appliquent uniquement au flux express. Elles ne sont pas appliquées lorsque [!DNL Apple Pay] est sélectionné sur la page de passage en caisse standard.
* Seul **un** code promotionnel peut être appliqué par feuille de paie [!DNL Apple Pay].
* Il n&#39;y a pas de page de révision [!DNL Apple Pay] ; l&#39;acheteur effectue l&#39;achat directement à partir de la feuille de paie.
* Si l&#39;acheteur ferme et rouvre la feuille de paie [!DNL Apple Pay], le code promotionnel saisi précédemment n&#39;est pas mémorisé ; seul le montant de la remise reste reflété dans les totaux.

**Navigateurs autres que Safari**

* Les boutons [!DNL Apple Pay] ne s’affichent pas sur les appareils Android dans le flux de passage en caisse express ou standard.
* Pour **produits virtuels**, la feuille de paie [!DNL Apple Pay] demande toujours une adresse de livraison. L’adresse est utilisée comme estimation de la meilleure utilisation de l’adresse de facturation pour calculer les totaux, car Apple ne fournit pas l’adresse de facturation tant que l’acheteur n’a pas autorisé le paiement.

### Bouton [!DNL Google Pay]

En intégrant [!DNL Google Pay] à votre expérience de passage en caisse, les commerçants peuvent collecter des informations de paiement, de contact et d’expédition enregistrées à partir du compte Google de l’acheteur, offrant ainsi une procédure de passage en caisse pratique et rationalisée sur les navigateurs et applications pris en charge.

[!DNL Google Pay] n&#39;est disponible que dans certains pays ou régions et sur certains appareils. Consultez la [[!DNL Google Pay] documentation](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration) pour plus d’informations.

![Bouton Google Pay lors du passage en caisse](assets/google-pay-button.png){width="500" zoomable="yes"}

Lorsqu’il est activé, le bouton [!DNL Google Pay] est visible à partir de la page du produit, du mini-panier, du panier et des vues de passage en caisse. Consultez [Paramètres](configure-admin.md) pour plus d’informations.

Le passage en caisse de [!DNL Google Pay] **express** peut afficher **les méthodes d’expédition dans la feuille de paie Google**, prendre en charge une étape facultative de **révision** (configurer **[Ignorer la révision](configure-admin.md#google-pay)**) et inclure un champ **code promotionnel** lors du passage en caisse.

>[!NOTE]
>
> L&#39;API [!DNL Google Pay] ne peut être utilisée que sur des sites web dans un contexte sécurisé. Pour plus d&#39;informations, consultez la documentation de [Dépannage](https://developers.google.com/pay/api/web/support/troubleshooting).

#### Limites de [!DNL Google Pay] express

**Livraison dans la feuille de paie**

* Le comportement **shipping-in-sheet** (rappel d’expédition côté client) n’est disponible que lorsque **[!UICONTROL Skip Review]** est défini sur `Yes` dans la [configuration de Google Pay](configure-admin.md#google-pay).

**Codes promotionnels dans la feuille de paie [!DNL Google Pay]**

* Les codes promotionnels entrés dans la feuille de paie [!DNL Google Pay] s&#39;appliquent uniquement au flux express. Elles ne sont pas appliquées lorsque [!DNL Google Pay] est sélectionné sur la page de passage en caisse standard.
* Seul **un** code promotionnel peut être appliqué par feuille de paie [!DNL Google Pay], même si votre magasin autorise plusieurs coupons par commande. (Plusieurs coupons restent pris en charge dans le panier et le passage en caisse standard.)
* Les codes promotionnels ne peuvent pas être appliqués aux produits de carte cadeau.
* Le champ Code promotionnel **n’est pas pris en charge sur les appareils Android**.
* Les codes ajoutés dans la feuille de paie [!DNL Google Pay] peuvent uniquement être supprimés de la feuille de paie, et non de la page du panier Commerce.
* Sur Adobe Commerce 2.4.4-2.4.6, la ligne de remise de la feuille de paie [!DNL Google Pay] peut ne présenter aucune valeur en raison d’une limitation de la plateforme.
* Sur Adobe Commerce 2.4.7, la valeur de remise peut ne pas apparaître dans la feuille de paie [!DNL Google Pay] pour certains produits (principalement les produits téléchargeables) en raison d’une limitation de la plateforme dans la réponse de GraphQL.
* Si une règle de prix de [panier automatique](https://experienceleague.adobe.com/en/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart) s’applique (par exemple, « 50 $ de réduction lorsque vous dépensez plus de 200 $ »), elle est combinée avec tout code que l’acheteur applique dans la feuille de paie. Par conséquent, les totaux indiqués sur la feuille de paie [!DNL Google Pay] peuvent différer du récapitulatif de la commande.

### [!DNL PayPal Payment Buttons]

Avec [!DNL PayPal payment buttons], les acheteurs peuvent passer en caisse en utilisant un mode de paiement enregistré ou une autre option proposée par PayPal. PayPal peut enregistrer ses adresses d&#39;expédition et de facturation ainsi que ses détails de paiement pour les achats futurs.

![Bouton PayPal](assets/paypal-button.png){width="350" zoomable="yes"}

Vous pouvez configurer [!UICONTROL PayPal payment buttons] dans la configuration du magasin ou l’Accueil [!DNL Payment Services].

Découvrez les modes de paiement disponibles par pays dans la documentation sur les [modes de paiement](https://developer.paypal.com/payment-methods) de PayPal.

#### Bouton [!DNL PayPal]

Les clients peuvent utiliser le bouton PayPal pour passer en caisse en toute facilité et en toute confiance

Le bouton [!DNL PayPal] est visible à partir de la page du produit, du mini-panier, du panier et des vues de passage en caisse.

#### Page d&#39;évaluation de PayPal Express

Dans [!DNL Payment Services] version 2.17.0 ou ultérieure, les commerçants peuvent configurer une page d&#39;examen de commerçant facultative pour PayPal Express Checkout. Cette page est distincte de la fenêtre modale de paiement PayPal et permet aux acheteurs de consulter le total de la commande finale et les conditions générales applicables avant de passer une commande.

Pour contrôler cette étape, utilisez **[!UICONTROL Skip Review]** dans la configuration des [boutons de paiement PayPal](configure-admin.md#paypal-payment-buttons) :

* `No` : l’acheteur revient à la page d’examen du commerçant après avoir terminé le modal de paiement PayPal et confirme la commande avant qu’elle ne soit passée.
* `Yes` - La page de révision du commerçant est ignorée.

Le paramètre de page de révision ne remplace pas la responsabilité du commerçant de respecter les exigences réglementaires applicables. Le paramètre de la page de révision de la paie [Google existant](configure-admin.md#google-pay) est configuré séparément.

#### Bouton [!DNL Venmo]

Les clients peuvent passer en caisse à l’aide du bouton [Venmo](https://venmo.com/), visible à partir de la page du produit, du mini-panier, du panier et des vues de passage en caisse.

#### Bouton de carte de débit ou de crédit PayPal

Les clients peuvent passer en caisse à l&#39;aide du bouton PayPal Débit ou Carte de crédit.

Le bouton PayPal Débit ou Carte de crédit est visible depuis la page de passage en caisse.

Cette option peut être utilisée pour présenter une option de paiement par carte de débit ou de crédit à vos acheteurs à l&#39;aide d&#39;un bouton hébergé par PayPal comme alternative à une intégration par carte de crédit.

#### Bouton [!DNL Pay Later]

Offrez à vos clients des paiements à court terme sans intérêt et d&#39;autres options de financement afin qu&#39;ils puissent acheter maintenant et payer plus tard avec le bouton [!DNL Pay Later].

Le bouton [!DNL Pay Later] est visible à partir de la page du produit, du mini-panier, du panier et des vues de passage en caisse.

Consultez les informations sur les [offres Pay Later](https://developer.paypal.com/pay-later/overview#us) dans la documentation PayPal destinée aux développeurs. Utilisez le menu déroulant **Pays ou région** pour sélectionner une région d’intérêt.

Découvrez comment désactiver ou activer la messagerie [!DNL Pay Later] en mettant à jour la configuration [Paramètres](configure-admin.md#paypal-payment-buttons).

##### Facultatif. Configuration des messages de paiement différé

**Configurer la messagerie** pour [Payer plus tard](configure-admin.md#paypal-payment-buttons) permet aux commerçants de modifier les styles par défaut pour cette option de paiement. Si vous définissez **[!UICONTROL Display Pay Later Message]** sur `Yes` dans votre configuration [Paramètres](configure-admin.md#paypal-payment-buttons), un bouton modal **[!UICONTROL Configure Messaging]** s’affiche afin que vous puissiez définir les styles pour **[!UICONTROL PayPal Pay Later messaging]**.

![Messages De Paiement Différé](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### Rappels d’expédition côté serveur pour les boutons de paiement PayPal

Les méthodes de paiement PayPal, Pay Later et Venmo utilisent un [rappel d&#39;expédition côté serveur](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) qui permet à PayPal de communiquer directement avec votre instance Commerce pour récupérer les options d&#39;expédition et calculer les totaux en temps réel.

Comme les frais d’expédition et les taxes sont calculés dynamiquement par le biais de rappels, l’acheteur voit les options d’expédition mises à jour et les totaux directement dans la fenêtre modale de paiement PayPal ou Venmo. Pour PayPal Express Checkout, la [page d&#39;évaluation des commerçants](#paypal-express-review-page) facultative est une étape distincte après la modale de paiement PayPal, contrôlée par **[!UICONTROL Skip Review]**.

>[!NOTE]
>
>Le point d’entrée de rappel doit être accessible au public et répondre dans les 5 secondes. Si le temps de réponse dépasse cette limite, PayPal affiche un message d&#39;erreur dans le pop-up. Consultez [Test sur des environnements de développement locaux](test-validate.md#test-on-local-development-environments) pour plus d’informations sur le test local de ces modes de paiement.

### Utiliser uniquement les boutons de paiement PayPal

Pour mettre rapidement votre boutique en mode production, vous pouvez configurer _uniquement_ boutons de paiement PayPal (Venmo, PayPal, etc.), au lieu d&#39;utiliser également l&#39;option de paiement par carte de crédit PayPal.

Cela vous permet d’effectuer les opérations suivantes :

* Fournissez diverses options de paiement, y compris les boutons Venmo et PayPal, avec la possibilité de désactiver les champs de carte hébergée par PayPal et d&#39;utiliser un fournisseur de carte de crédit existant.
* Utilisez votre fournisseur de carte de crédit existant pour les paiements par carte de crédit, tout en utilisant les autres options de paiement de PayPal.
* Utilisez les boutons de paiement PayPal dans les régions où PayPal ne prend pas en charge les cartes de crédit comme option de paiement.

Pour **capturer des paiements avec _uniquement_ boutons de paiement PayPal (_pas_ l&#39;option de paiement par carte de crédit PayPal)** :

1. Vérifiez que votre boutique est [&#x200B; en mode de production](configure-admin.md#general-configuration).
1. [Configurez les boutons de paiement PayPal souhaités](configure-admin.md#paypal-payment-buttons) dans les paramètres.
1. Désactivez _l&#39;option **[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;dans la section&#x200B;_[!UICONTROL Payment buttons]_._

Pour **capturer des paiements avec votre fournisseur de carte de crédit existant _et_ boutons de paiement PayPal** :

1. Vérifiez que votre boutique est [&#x200B; en mode de production](configure-admin.md#general-configuration).
1. [Configurez les boutons de paiement PayPal souhaités](configure-admin.md#paypal-payment-buttons).
1. Désactivez _l&#39;option **[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;dans la section&#x200B;_[!UICONTROL Payment buttons]_._
1. Désactivez _l&#39;option **[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)**&#x200B;dans la section&#x200B;_[!UICONTROL Credit card fields]_ et utilisez votre [compte de fournisseur de carte de crédit existant](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/payments/payments#payments)._

## Modes de paiement locaux

Les modes de paiement locaux (LPM) prennent en charge les modes de paiement spécifiques à la région et locaux, tels que les virements bancaires et les solutions de paiement localisées, parallèlement aux options existantes basées sur les cartes. Les commerçants peuvent activer ou désactiver les LPM disponibles directement dans la configuration Commerce. Les LPM élargissent les capacités de paiement d’Adobe, répondent aux besoins du marché européen, améliorent la localisation des paiements et contribuent à augmenter la conversion, l’adoption par les commerçants et la satisfaction des acheteurs.

Les LPM disponibles sont les suivants :

| Mode de paiement | Pays | Devise monétaire |
|----------------|-----------|----------|
| Bancontact | Belgique | EUR |
| CLIGNOTER | Pologne | PLN |
| eps | Autriche | EUR |
| IDEAL | Pays-Bas | EUR |
| MyBank | Italie | EUR |
| Przelewy24 | Pologne | EUR, PLN |

Les LPM sont affichés aux clients en fonction de leur adresse de facturation et de la devise de base de leur site web. Un mode de règlement apparaît uniquement lorsque les deux conditions correspondent aux exigences du mode de règlement.

Pour plus d&#39;informations, consultez [Configuration des modes de paiement locaux](configure-admin.md#local-payment-methods).

## Boutons de passage en caisse express

Pour accélérer le passage en caisse, des options de paiement express sont disponibles au début du flux de passage en caisse. Les clients peuvent effectuer leur achat à l’aide de PayPal, PayPal Pay Later, Venmo, Apple Pay ou Google Pay.

Une fois activés, les boutons de passage en caisse express s’affichent au début du processus de passage en caisse, offrant ainsi un chemin d’achat plus rapide aux clients qui préfèrent les méthodes de paiement par portefeuille numérique.

Pour activer les boutons de passage en caisse express, configurez chaque mode de paiement individuellement :

* **PayPal et payer plus tard** : activez **[!UICONTROL Show buttons at start of checkout]** dans les paramètres [Boutons de paiement PayPal](configure-admin.md#paypal-payment-buttons).

* **Apple Pay** : activez **[!UICONTROL Show Apple Pay at start of checkout]** dans les paramètres [Apple Pay](configure-admin.md#apple-pay).

* **Google Pay** : activez **[!UICONTROL Show Google Pay at start of checkout]** dans les paramètres [Google Pay](configure-admin.md#google-pay).

>[!NOTE]
>
>La disponibilité du mode de paiement dépend de la localisation de l&#39;acheteur. Pour simuler différentes régions pour les tests de sandbox, utilisez la configuration du pays de l’acheteur [1&rbrace;. &#x200B;](sandbox.md#buyers-country)Par exemple, Venmo n’est disponible qu’aux États-Unis. Pay Later est disponible aux États-Unis et au Royaume-Uni.

## Options de passage en caisse

Pour correspondre à la manière dont vos acheteurs préfèrent payer, configurez l’expérience de passage en caisse Adobe Commerce avec [!DNL Payment Services]. Des fonctionnalités telles que la mise en chambre forte de la carte de crédit [1](vaulting.md) et la validation automatique des commandes garantissent une transaction transparente et sans tracas pour vos clients.

Avec Adobe Commerce et Magento Open Source [!DNL Payment Services], vous disposez de plusieurs expériences de passage en caisse. Il existe différents comportements pour chaque mode de paiement en fonction de l’étape du processus de passage en caisse :

* Page de produit : page de produit d&#39;un article

* Mini panier : disponible lorsqu&#39;un produit a été ajouté au panier et que vous cliquez sur l&#39;icône du panier.

* Panier : disponible en cas de clic sur Afficher et modifier le panier à partir du mini-panier.

* Vue de passage en caisse : disponible lorsque vous cliquez sur Passer en caisse à partir d&#39;un mini-panier ou d&#39;un panier

### Recalcul de commande

Lorsqu’un client accède au flux de paiement PayPal à partir du mini-panier, du panier ou de la page produit, il peut consulter l’adresse de livraison sélectionnée dans la fenêtre modale de paiement PayPal. Une fois que le client a sélectionné le mode d’expédition, le montant de la commande est recalculé et il peut consulter les coûts d’expédition et les taxes. Pour PayPal Express Checkout, la [page d&#39;évaluation des commerçants](#paypal-express-review-page) facultative permet au client d&#39;examiner le total final et les conditions générales applicables avant de passer la commande.

Lorsqu’un client accède au flux de passage en caisse à partir de la page de passage en caisse, le système connaît déjà l’adresse de livraison et le montant calculé final, et les totaux sont correctement représentés.

Les congés fiscaux, les frais d&#39;expédition et les taxes de vente peuvent varier considérablement d&#39;un endroit à l&#39;autre. Une fois que [!DNL Payment Services] a reçu l&#39;adresse et le tarif de livraison, il recalcule rapidement tous les coûts applicables et les affiche correctement pendant les dernières étapes de la commande.

Découvrez la disponibilité des modes de paiement par pays dans la documentation [Modes de paiement PayPal](https://developer.paypal.com/payment-methods){target=_blank}.
