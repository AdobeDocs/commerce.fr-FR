---
title: Sécurité et conformité
description: Examinez les exigences de sécurité et de conformité de votre site.
exl-id: 083c5a12-1d78-48b5-b9e3-612b104ce7e0
feature: Payments, Checkout, Compliance
redirect_from: https://experienceleague.adobe.com/docs/commerce-merchant-services/payment-services/security.html?lang=fr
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
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '727'
ht-degree: 0%
---
# Sécurité et conformité

La sécurité est la préoccupation majeure dans [!DNL Payment Services] et aucune information privée ou réglementée par le secteur des cartes de paiement (PCI) n&#39;est transmise à travers votre [!DNL Payment Services].

## Sécurité de Commerce

[!DNL Adobe Commerce] et [!DNL Magento Open Source] incluent la prise en charge de plusieurs fonctionnalités de sécurité.

Consultez [Sécurité](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/security/security){target="_blank"} dans le guide d’utilisation principal pour passer en revue les bonnes pratiques de sécurité et apprendre à gérer les sessions d’administration et les informations d’identification, à implémenter CAPTCHA et à gérer les restrictions de site web.

## Conformité PCI

L&#39;industrie des cartes de paiement (PCI) a établi un ensemble d&#39;exigences pour les entreprises qui acceptent le paiement par carte de crédit sur Internet. En plus de maintenir un environnement sécurisé, les commerçants qui manipulent les informations de carte de crédit client sont tenus de respecter certaines directives standard.

Consultez [Instructions de conformité PCI](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/compliance/payments/compliance-pci){target="_blank"} pour plus d’informations.

Les commerçants peuvent remplir un [questionnaire d&#39;auto-évaluation (SAQ)](https://www.pcisecuritystandards.org/merchants/){target="_blank"}, qui est un outil d&#39;auto-validation pour évaluer la sécurité des données des titulaires de carte.

### Champs de carte de crédit

Avec les champs de carte de crédit, aucune donnée réglementée par PCI n’est transmise à vos services. Vous n’avez pas à stocker ni à gérer ces données, ce qui réduit considérablement les problèmes de conformité PCI.

### 3DS

PCI 3-D Secure (3DS) permet l&#39;authentification de l&#39;acheteur auprès de son émetteur de carte de crédit lors des achats par carte de crédit en ligne. Cette couche de sécurité supplémentaire contribue à prévenir la fraude en ligne et est requise dans le cadre des réglementations de conformité de l’Union européenne (UE).

[!UICONTROL Payment Services] fournit des fonctionnalités 3DS pour permettre aux commerçants de se conformer aux réglementations de l&#39;UE et de protéger les clients et les commerçants contre les activités frauduleuses dans leurs magasins.

Si vous êtes un commerçant dans l’UE ou en Grande-Bretagne où la conformité 3DS est requise, vous devez activer manuellement le 3DS (il s’agit de `Off` par défaut) dans l’[Administrateur de configuration](configure-admin.md#credit-card-fields).

3DS est pris en charge pour les champs de carte de crédit **[&#128279;](configure-admin.md#credit-card-fields)1 et &#x200B;** [[!DNL Google Pay]](configure-admin.md#google-pay)**.** Chaque mode de paiement possède son propre paramètre d’authentification 3D Secure dans l’administrateur, qui peut être défini sur `Always`, `When required` ou `Off`.

Dans [!DNL Payment Services] version 2.17.0 ou ultérieure, les acheteurs qui paient avec une [carte de crédit enregistrée](vaulting.md) peuvent également relever les défis d’authentification 3DS requis par l’émetteur. Une carte enregistrée n&#39;exempte pas un paiement de l&#39;authentification exigée par l&#39;émetteur de la carte.

>[!IMPORTANT]
>
>L&#39;exigence 3DS s&#39;applique aux opérations dans lesquelles l&#39;entreprise et la banque du titulaire de la carte sont situées dans l&#39;[Espace économique européen](https://www.efta.int/eea) (EEE) et en Grande-Bretagne. Les commerçants des États-Unis n&#39;ont pas besoin de 3DS, mais peuvent l&#39;activer pour leurs transactions si vous le souhaitez.

Les commandes passées pour l&#39;acheteur par le commerçant ou le personnel du magasin ne sont pas configurées avec des mesures de conformité 3DS. Cependant, si l’émetteur de la carte requiert 3DS, cette étape ne peut pas être contournée, quelle que soit la configuration [!UICONTROL Payment Services].

>[!MORELIKETHIS]
>
> * Voir [3DS dans les paramètres](configure-admin.md#3ds) pour plus d’informations.
> * Consultez [cartes de test](https://developer.paypal.com/v5/expanded/3d-secure/test-scenarios) dans la documentation PayPal destinée aux développeurs pour plus d&#39;informations sur les cartes de crédit spécifiques pour les tests 3DS.

### Coffre de cartes

Lorsqu&#39;un acheteur [met en chambre forte ou « enregistre » ses informations de carte de crédit](vaulting.md) pour ses achats futurs dans vos magasins, des informations de carte de crédit minimales sont partagées avec l&#39;acheteur (les quatre derniers chiffres, la date d&#39;expiration de la carte et la marque de la carte). Les informations de carte de crédit sont stockées auprès du fournisseur de paiement. Lorsqu’une carte expire ou qu’ils n’ont plus besoin des informations enregistrées, ils peuvent supprimer ce jeton afin que les informations ne soient plus stockées par le fournisseur de services de paiement.

Voir [chambre forte de carte de crédit](vaulting.md) pour plus d&#39;informations.

### Boutons de paiement PayPal

Avec les boutons de paiement PayPal, aucune donnée réglementée PCI n&#39;est transmise à vos services. Vous n’avez pas à stocker ni à gérer ces données, ce qui réduit considérablement les problèmes de conformité PCI.

Pour des raisons de sécurité, PayPal ne transmet pas l&#39;adresse de facturation lors du passage en caisse. Le pays, l&#39;adresse e-mail et le nom sont les seules informations de facturation utilisées. Vous pouvez éventuellement activer le paiement PayPal de votre site pour renvoyer l&#39;adresse de facturation complète en contactant PayPal et en effectuant un processus de vérification.

PayPal a également une protection intégrée contre la fraude qui utilise l&#39;apprentissage automatique pour vous aider à lutter contre la fraude. Pour plus d&#39;informations, consultez la [documentation sur la protection des vendeurs](https://www.paypal.com/us/webapps/mpp/security/seller-protection) de PayPal.

## Protection contre la fraude

Vous pouvez activer la protection automatisée contre la fraude pour les services de paiement avec l’[extension Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html). Consultez [Protection contre la fraude Signifyd](fraud-protection.md) pour plus d&#39;informations.

PayPal propose d&#39;autres options de [protection contre la fraude](https://www.paypal.com/us/cshelp/article/what-is-fraud-protection-help1014){target=_blank} dans sa documentation destinée aux développeurs :

* Consultez [Protection antifraude avancée](https://www.paypal.com/us/enterprise/fraud-protection-advanced#fraud-protection-advanced){target=_blank} pour plus d&#39;informations.
* Voir [Protection de refacturation](https://www.paypal.com/us/cshelp/article/what-is-chargeback-protection-help608){target=_blank} pour plus d&#39;informations.
