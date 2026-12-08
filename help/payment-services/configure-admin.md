---
title: Configurer [!DNL Payment Services]
description: Après l’installation, vous pouvez configurer [!DNL Payment Services] dans la configuration Admin du magasin .
role: Admin, User
level: Intermediate
exl-id: e1a3269d-bdf9-4b0f-972f-e8a0ef469503
feature: Payments, Checkout, Configuration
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
source-wordcount: '3885'
ht-degree: 0%
---
# Configurer [!DNL Payment Services]

Vous pouvez personnaliser [!DNL Payment Services] selon vos besoins à l’aide des options de configuration utiles dans l’Administration.

Lorsque vous configurez [!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] dans l’administration, ces configurations s’appliquent à l’environnement défini dans le champ _[!UICONTROL Method]_&#x200B;de&#x200B;_[!UICONTROL General Configuration]_. Toute modification apportée aux champs de configuration est indépendante du changement de la sélection _[!UICONTROL Method]_. Si vous changez de méthode, vos sélections ne sont pas réinitialisées.

Si vous exécutez une seule instance Commerce avec plusieurs sites web (et vues de boutique), vous aurez peut-être besoin d’un compte marchand PayPal différent pour certains sites web. [!DNL Payment Services] prend en charge l&#39;intégration de PayPal à l&#39;échelle du site web dans l&#39;administrateur une fois l&#39;instance configurée et intégrée à l&#39;étendue globale (par défaut). Consultez [Connecter un compte PayPal différent pour un site web](connect-website-account.md) pour connaître les conditions préalables et les étapes complètes d&#39;intégration d&#39;un compte PayPal de taille site web.

Pour les magasins utilisant Hyvä, consultez les instructions et limites de configuration [Thèmes Hyvä](hyva-themes.md#configure-payment-methods) et [Passage en caisse Hyvä](hyva-checkout.md#configure-payment-methods).

## Configuration générale

Dans la section _[!UICONTROL General Configuration]_, configurez le pays commerçant, activez les services de paiement et choisissez les paiements de test de sandbox ou de production.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.

1. Définissez le champ _[!UICONTROL Merchant Country]_&#x200B;dans&#x200B;_[!UICONTROL Merchant Location]_. Si aucun _[!UICONTROL Merchant Country]_&#x200B;n’est spécifié, le&#x200B;_[!UICONTROL Default Country]_ de la configuration générale est utilisé.

1. Pour accéder à la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL General Configuration]_.

1. Pour activer [!DNL Payment Services] pour votre boutique, définissez **Activer** sur `Yes`.

1. Pour la méthode **1&rbrace;, définissez-la sur `Sandbox` si vous testez toujours [!DNL Payment Services] pour votre magasin ou sur `Production` si vous êtes prêt à activer les paiements dynamiques.**

1. Vérifiez que les champs [!UICONTROL Payment Services Sandbox ID] et [!UICONTROL Payment Services Production ID] contiennent des valeurs.

   [!DNL Payment Services] remplit automatiquement ces champs après avoir configuré [Commerce Services Connector](../landing/saas.md){target=_blank} et ouvert le tableau de bord [!DNL Payment Services] pour la première fois. Ces identifiants lient votre espace de données Commerce Services à [!DNL Payment Services].

   >[!WARNING]
   >
   > Si vous devez modifier votre identifiant d&#39;espace de données dans le connecteur de services Commerce, vous devez réinitialiser votre identifiant [!DNL Payment Services]. Cliquez sur **Réinitialiser l’ID des services de paiement** pour réinitialiser votre ID de sandbox. Si vous avez réinitialisé votre ID de sandbox [!DNL Payment Services], vous devez procéder à une nouvelle intégration.

1. Vérifiez que les champs [!UICONTROL PayPal Merchant ID] et [!UICONTROL PayPal Merchant Status] contiennent des valeurs.

   PayPal fournit automatiquement ces valeurs lorsque vous ouvrez le tableau de bord [!DNL Payment Services] pour la première fois.

1. Dans **[!UICONTROL Soft Descriptor]**, saisissez votre texte personnalisé (jusqu’à 22 caractères), en remplaçant `Soft descriptor` ou la valeur existante.

   Ce texte apparaît sur les relevés bancaires des clients pour aider à distinguer les transactions provenant de différents magasins, marques ou catalogues.

1. Définissez **[!UICONTROL Over Capture Enabled]** sur `Yes` pour activer la [surcapture](over-capture.md) si vous êtes un commerçant éligible utilisant [!DNL Payment Services] version 2.17.0 ou ultérieure.

   Cette option nécessite un accord de surcapture PayPal et une valeur [!UICONTROL Payment Action] de `Authorize` pour le mode de paiement.

1. Cliquez sur **[!UICONTROL Save Config]**.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]** et cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
| --- | --- | --- |
| [!UICONTROL Enable] | site internet | Activez ou désactivez [!DNL Payment Services] pour votre site web. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Over Capture Enabled] | site internet | Activer ou désactiver la [surcapture](over-capture.md) pour les commerçants éligibles avec un contrat de surcapture PayPal. Nécessite [!DNL Payment Services] version 2.17.0 ou ultérieure et une action de paiement de `Authorize`. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]`. Valeur par défaut : `[!UICONTROL No]`. |
| [!UICONTROL Method] | vue magasin | Définissez la méthode, ou l’environnement, de votre magasin. Options : [!UICONTROL Sandbox] / [!UICONTROL Production] |
| [!UICONTROL Payment Services Sandbox ID] | vue magasin | Votre ID de marchand de sandbox, qui est généré automatiquement lors de l’intégration au sandbox. |
| [!UICONTROL Payment Services Production ID] | vue magasin | Votre ID de commerçant de production, qui est généré automatiquement lors de l’intégration de la production (en direct). |
| [!UICONTROL PayPal Merchant ID] | vue magasin | Identifiant unique de votre compte PayPal Merchant, généré lors de la création de votre compte PayPal. |
| [!UICONTROL PayPal Merchant Status] | vue magasin | Statut de votre ID de vendeur PayPal. |
| [!UICONTROL Soft Descriptor] | affichage du site web ou de la boutique | Ajoutez un descripteur à vos sites web et vue(s) de boutique pour ajouter des informations aux transactions client qui délimitent les marques, les boutiques ou les lignes de produits. |

## Connecter un compte PayPal différent pour un site Web

Si vous exécutez une seule instance Commerce avec **plusieurs sites web** (et vues de magasin), vous aurez peut-être besoin d’un **compte marchand PayPal différent** pour certains sites web. [!DNL Payment Services] vous permet de terminer l’intégration de PayPal à l’échelle du site web **&#x200B;**&#x200B;dans l’administrateur une fois l’instance configurée et intégrée à l’étendue **globale** (par défaut).

Dans les versions antérieures, le mappage de compte PayPal au niveau du site Web exigeait généralement que vous [contactiez le support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) ou votre représentant Adobe. Utilisez l&#39;action **[!UICONTROL Connect different account]** lorsque vous remplissez les conditions préalables ci-dessous.

### Conditions préalables (portée globale)

Le contrôle **[!UICONTROL Connect different account]** n&#39;est disponible et activé que sur une étendue **website** lorsque **tous** les éléments suivants sont déjà vrais pour l&#39;instance à la configuration **par défaut/global** :

1. L&#39;installation du connecteur de services Commerce [&#128279;](../landing/saas.md) est terminée.

1. Les clés API [Sandbox et production](connect.md#configure-commerce-services) (publiques et privées) sont enregistrées dans l’Admin.

1. **[!UICONTROL Payment Services Sandbox ID]** et **[!UICONTROL Payment Services Production ID]** sont renseignés dans [Configuration générale](#general-configuration).

1. Un compte marchand PayPal global est connecté et vous avez terminé l&#39;intégration de PayPal pour cette portée par défaut (les champs **[!UICONTROL PayPal Merchant ID]** et connexes sont renseignés pour la portée globale comme décrit dans [Configuration générale](#general-configuration)).

   Si l’intégration globale est incomplète, le bouton [!UICONTROL Connect different account] est désactivé dans [!UICONTROL Payment Methods] > [!UICONTROL Payment Services] à l’étendue [!UICONTROL Website]. Terminez la configuration du connecteur de services Commerce et l’intégration à PayPal au niveau de la portée globale (par défaut) avant de connecter un autre compte.

## [!UICONTROL Credit Card Fields]

Les options de paiement [!UICONTROL Credit Card Fields] offrent un passage en caisse simple et sécurisé pour les modes de paiement par carte de crédit ou de débit.

Voir [Options de paiement](payments-options.md#credit-card-fields) pour plus d&#39;informations.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL Credit Card Fields]_.
1. Pour **[!UICONTROL Title]**, saisissez du texte (si nécessaire) pour modifier le nom du mode de paiement, comme indiqué lors du passage en caisse.
1. Pour [définir l&#39;action de paiement](production.md#set-payment-services-as-payment-method), sélectionnez **[!UICONTROL Authorize]** ou **Autoriser et capturer**.
1. Pour donner la priorité à un mode de paiement sur la page de passage en caisse, fournissez une valeur `Numeric Only` dans le champ **[!UICONTROL Sort order]**.
1. Pour **[!UICONTROL Show on checkout page]**, choisissez `Yes` pour activer les champs de carte de crédit sur la page de passage en caisse.
1. Pour **[!UICONTROL Vault Enabled]**, choisissez `Yes` pour activer le coffre par carte de crédit pour le passage en caisse.
1. Pour **[!UICONTROL Vault Enabled in Admin]**, choisissez `Yes` pour permettre au commerçant de créer des commandes pour les clients à l’aide de leur carte de crédit voûtée.
1. Pour activer **[!UICONTROL 3D Secure authentication]** (`Off` par défaut), choisissez `Always` ou `When required`.
1. Pour **[!UICONTROL Debug Mode]**, choisissez `Yes` pour activer le mode de débogage ou `No` pour le désactiver.
1. Cliquez sur **[!UICONTROL Save Config]** pour enregistrer vos modifications.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Title] | vue magasin | Ajoutez le texte à afficher en tant que titre pour cette option de paiement dans la vue Mode de paiement lors du passage en caisse. Options : [!UICONTROL text field] |
| [!UICONTROL Payment Action] | site internet | [action de paiement](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) pour le mode de paiement spécifié. Options : [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Sort order] | vue magasin | Ordre de tri du mode de paiement spécifié dans la page de passage en caisse. Valeur `Numeric Only` |
| [!UICONTROL Show on checkout page] | site internet | Activez ou désactivez les champs de carte de crédit sur la page de passage en caisse. Options : [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled] | vue magasin | Activer ou désactiver [le coffre de cartes de crédit](vaulting.md). Options : [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled in Admin] | vue magasin | Activez ou désactivez la possibilité pour le commerçant [de passer des commandes pour les clients de l&#39;administrateur](vaulting.md) à l&#39;aide d&#39;un mode de paiement en chambre forte. Options : [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL 3D Secure authentication] | site internet | Activez ou désactivez [3DS Secure authentication](security.md#3ds). Options : [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | site internet | Activez ou désactivez le mode de débogage. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Fastlane]

[[!DNL Fastlane by PayPal]](https://www.paypal.com/us/cshelp/article/what-is-fastlane-by-paypal-help1096) permet aux clients d&#39;enregistrer leur carte et les informations d&#39;expédition lors de la passage en caisse des invités pour accélérer leurs achats futurs.

Voir [Options de paiement](payments-options.md#fastlane-button) pour plus d&#39;informations.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL Fastlane]_.
1. Pour l’activer, sélectionnez `Yes` pour le **[!UICONTROL Enable Fastlane]** (`No` le désactive).

   >[!NOTE]
   >
   > Si [!UICONTROL Fastlane] est activé, l’option de paiement [!UICONTROL Credit Card Fields] est désactivée.

1. Pour **[!UICONTROL Title]**, saisissez du texte (si nécessaire) pour modifier le nom du mode de paiement, comme indiqué lors du passage en caisse. Le titre par défaut est `Credit Card (via Fastlane)`
1. Pour [définir l&#39;action de paiement](production.md#set-payment-services-as-payment-method), sélectionnez **[!UICONTROL Authorize]** ou **Autoriser et capturer**.
1. Pour activer **[!UICONTROL 3D Secure Authentication for Fastlane]** (`Off` par défaut), choisissez `When required` pour respecter la réglementation de l’UE ou `Always` pour ajouter une couche de protection supplémentaire contre la fraude.

   >[!NOTE]
   >
   > Si l&#39;émetteur de la carte requiert une authentification 3D Secure, cette étape ne peut pas être contournée, quelle que soit la configuration [!UICONTROL Payment Services].

1. Pour donner la priorité à un mode de paiement sur la page de passage en caisse, fournissez une valeur `Numeric Only` dans le champ **[!UICONTROL Sort order]**.
1. Indiquez si le branding [!UICONTROL Fastlane] est activé lors du passage en caisse dans Adobe Commerce en définissant le champ **[!UICONTROL Enable messaging]** sur `Yes`.
1. Cliquez sur **[!UICONTROL Save Config]** pour enregistrer vos modifications.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Enable Fastlane] | vue magasin | Activez ou désactivez [!DNL Fastlane] sur la page de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | vue magasin | Ajoutez le texte à afficher en tant que titre pour cette option de paiement dans la vue Mode de paiement lors du passage en caisse. La valeur par défaut est `Credit Card (via Fastlane)`. Options : [!UICONTROL text field] |
| [!UICONTROL Payment Action] | site internet | [action de paiement](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) pour le mode de paiement spécifié. Options : [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL 3D Secure authentication] | vue magasin | Activer ou désactiver l&#39;authentification sécurisée [3D pour Fastlane](security.md#3ds). Options : [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Sort order] | vue magasin | Ordre de tri du mode de paiement spécifié dans la page de passage en caisse. Valeur `Numeric Only` |
| [!UICONTROL Enable messaging] | vue magasin | Indiquez si le branding [!UICONTROL Fastlane] est activé lors de l’extraction dans Adobe Commerce. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |

### Facultatif. Paramètres de style avancés

Ces paramètres facultatifs peuvent personnaliser l&#39;affichage de [!UICONTROL Fastlane] sur votre site web.

>[!TIP]
>
>Les styles qui ne respectent pas les directives d’accessibilité reviennent aux paramètres par défaut.

1. Dans la section _[!UICONTROL Payment Services]_, accédez à la section&#x200B;_[!UICONTROL Fastlane]_.
1. Développez la section _[!UICONTROL Advanced Style Settings (optional)]_.
1. Modifiez les paramètres selon les besoins.
1. Cliquez sur **[!UICONTROL Save Config]** pour enregistrer vos modifications.

Consultez les [Documents pour les développeurs PayPal](https://developer.paypal.com/limited-release/accelerated-checkout-bt/) pour plus d’informations sur la personnalisation.

#### Root Settings

Ces paramètres facultatifs modifient le composant de passage en caisse global [!UICONTROL Fastlane].

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Background Color] | vue magasin | Définit la couleur d’arrière-plan du composant. Seulement `RGB` valeurs |
| [!UICONTROL Border Color] | vue magasin | Définit la couleur de bordure du composant. Seulement `RGB` valeurs |
| [!UICONTROL Font Family] | vue magasin | Définit la police du composant. Seules les polices disponibles dans votre thème s’affichent |
| [!UICONTROL Font Size Base] | vue magasin | Définit la taille de la police. Seulement `px` (pixel) valeurs |
| [!UICONTROL Padding] | vue magasin | Définit la marge intérieure dans le composant. Seulement `px` (pixel) valeurs |
| [!UICONTROL Primary Color] | vue magasin | Définit la couleur principale du composant. Seulement `RGB` valeurs |
| [!UICONTROL Text Color] | vue magasin | Définit la couleur principale du texte dans le composant. Seulement `RGB` valeurs |

#### Paramètres d’entrée

Ces paramètres facultatifs s’appliquent aux champs de saisie client de votre composant [!UICONTROL Fastlane].

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Background Color] | vue magasin | Définit la couleur d’arrière-plan du composant. Seulement `RGB` valeurs |
| [!UICONTROL Border Color] | vue magasin | Définit la couleur de bordure du composant. Seulement `RGB` valeurs |
| [!UICONTROL Border Radius] | vue magasin | Définit le rayon de la bordure. Seulement `px` (pixel) valeurs |
| [!UICONTROL Border Width] | vue magasin | Définit la largeur de la bordure. Seulement `px` (pixel) valeurs |
| [!UICONTROL Focus Border Color] | vue magasin | Définit la couleur de la bordure de mise au point du composant. Seulement `RGB` valeurs |
| [!UICONTROL Text Color Base] | vue magasin | Définit la couleur principale du texte dans le composant. Seulement `RGB` valeurs |

## [!UICONTROL Apple Pay]

Avec [!DNL Apple Pay], les commerçants peuvent offrir une expérience de passage en caisse sécurisée, rapide et transparente, prenant en charge jusqu’à 99 domaines par compte de commerçant. Dans **Safari** (macOS et iOS), le bouton [!DNL Apple Pay] renseigne automatiquement les informations de paiement, de contact et d’expédition à partir de l’appareil du client, à la fois au début du passage en caisse (express) et sur la page de passage en caisse finale. Dans **Chrome, Firefox ou Microsoft Edge**, [!DNL Apple Pay] est disponible pendant **le passage en caisse express** et l’**étape de passage en caisse finale**. Sur le bureau, un code QR et un **iPhone** (iOS 18 ou version ultérieure) permettent à l’acheteur de terminer son paiement dans la feuille de paie Apple. Assurez-vous que **[!UICONTROL Show Apple Pay on product detail page]** ou d&#39;autres emplacements sont activés là où vous souhaitez effectuer un passage en caisse express.

>[!IMPORTANT]
>
> Apple rejette les paiements provenant de domaines non vérifiés. Les commerçants doivent vérifier tous les domaines où des boutons Apple Pay sont utilisés. Des restrictions par pays s’appliquent. Consultez la [documentation Apple Pay](https://developer.apple.com/documentation/applepayontheweb/) pour plus d’informations sur les exigences de vérification de domaine.

Voir [Options de paiement](payments-options.md#apple-pay-button) pour plus d&#39;informations.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL Apple Pay]_.
1. Pour **[!UICONTROL Title]**, saisissez du texte (si nécessaire) pour modifier le nom du mode de paiement, comme indiqué lors du passage en caisse.
1. Pour [définir l&#39;action de paiement](production.md#set-payment-services-as-payment-method), sélectionnez **[!UICONTROL Authorize]** ou **[!UICONTROL Authorize and Capture]**.
1. Spécifiez où l’option [!DNL Apple Pay] est activée dans Adobe Commerce en sélectionnant `Yes` dans les options suivantes selon vos besoins :
   * **[!UICONTROL Show Apple Pay on checkout page]**
   * **[!UICONTROL Show Apple Pay at start of checkout]**
   * **[!UICONTROL Show Apple Pay on product detail page]**
   * **[!UICONTROL Show Apple Pay in mini cart preview]**
   * **[!UICONTROL Show Apple Pay on cart page]**
1. Pour activer le mode de débogage, sélectionnez `Yes` pour le **[!UICONTROL Debug Mode]** (`No` le désactive).
1. Pour enregistrer vos modifications, cliquez sur **[!UICONTROL Save Config]** .
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Title] | vue magasin | Ajoutez le texte à afficher en tant que titre pour cette option de paiement dans la vue Mode de paiement lors du passage en caisse. Options : [!UICONTROL text field] |
| [!UICONTROL Payment Action] | site internet | [action de paiement](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) pour le mode de paiement spécifié. Options : [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Show Apple Pay on checkout page] | site internet | Activez ou désactivez [!DNL Apple Pay] sur la page de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay at start of checkout] | vue magasin | Activez ou désactivez [!DNL Apple Pay] au début du flux de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | vue magasin | Ordre de tri du mode de paiement spécifié dans la page de passage en caisse. Valeur `Numeric Only` |
| [!UICONTROL Show Apple Pay on product detail page] | vue magasin | Activer ou désactiver [!DNL Apple Pay] sur la page des détails du produit. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay in mini cart preview] | vue magasin | Activer ou désactiver [!DNL Apple Pay] dans l’aperçu du mini panier. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay on cart page] | vue magasin | Activez ou désactivez [!DNL Apple Pay] dans sur la page du panier. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | site internet | Activez ou désactivez le mode de débogage. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Google Pay]

L&#39;option de paiement [!UICONTROL Google Pay] permet au commerçant d&#39;offrir Google Pay à ses acheteurs, qui peuvent utiliser le Google Wallet sur leurs appareils pour effectuer des achats.

Voir [Options de paiement](payments-options.md#google-pay-button) pour plus d&#39;informations.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL Google Pay]_.
1. (Facultatif) Modifiez le nom du mode de paiement affiché lors du passage en caisse en saisissant le nouveau nom dans le champ **[!UICONTROL Title]**.
1. [Définissez l&#39;action de paiement](production.md#set-payment-services-as-payment-method) en sélectionnant **[!UICONTROL Authorize]** ou **[!UICONTROL Authorize and Capture]**.
1. Spécifiez où l’option [!DNL Google Pay] est activée dans Adobe Commerce en sélectionnant `Yes` dans les options suivantes selon vos besoins :
   * **[!UICONTROL Show Google Pay on checkout page]**
   * **[!UICONTROL Show Google Pay at start of checkout]**
   * **[!UICONTROL Show Google Pay on product detail page]**
   * **[!UICONTROL Show Google Pay in mini cart preview]**
   * **[!UICONTROL Show Google Pay on cart page]**
1. Pour choisir si les acheteurs verront une page **Révision de la paie Google** distincte après la feuille de paie Google, définissez **[!UICONTROL Skip Review]** sur `Yes` ou `No`. Lorsque la valeur est définie sur `Yes`, les flux express pris en charge affichent **les méthodes d’expédition dans la feuille de paie Google** (rappels d’expédition côté client) et peuvent être terminés sans l’étape de révision supplémentaire. Lorsque la valeur est définie sur `No`, les acheteurs peuvent confirmer l’expédition et les totaux sur la page de révision avant de payer.
1. Pour activer **[!UICONTROL 3D Secure authentication]** (`Off` par défaut), choisissez `Always` ou `When required`.
1. Pour activer le mode de débogage, sélectionnez `Yes` pour le **[!UICONTROL Debug Mode]** (`No` le désactive).
1. Configurez l’aspect du bouton _[!UICONTROL Google Pay]_&#x200B;en sélectionnant les **[!UICONTROL Button Color]**,**[!UICONTROL Button Type]**&#x200B;et **[!UICONTROL Button Style]**&#x200B;selon vos besoins.
1. Pour définir la hauteur, utilisez la valeur par défaut de la hauteur définie dans **[!UICONTROL Button Style]**.
1. Pour enregistrer vos modifications, cliquez sur **[!UICONTROL Save Config]** .
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Title] | vue magasin | Spécifie le libellé de texte qui s&#39;affiche pour cette option de paiement dans la vue Mode de paiement lors du passage en caisse. Options : `[!UICONTROL text field]` |
| [!UICONTROL Payment Action] | site internet | [action de paiement](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods) pour le mode de paiement spécifié. Options : `[!UICONTROL Authorize]` / `[!UICONTROL Authorize and Capture]` |
| [!UICONTROL Show Google Pay on checkout page] | site internet | Activez ou désactivez [!DNL Google Pay] sur la page de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay at start of checkout] | vue magasin | Activez ou désactivez [!DNL Google Pay] au début du flux de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | vue magasin | Ordre de tri du mode de paiement spécifié dans la page de passage en caisse. Valeur `Numeric Only` |
| [!UICONTROL Show Google Pay on product detail page] | vue magasin | Activer ou désactiver [!DNL Google Pay] sur la page des détails du produit. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay in mini cart preview] | vue magasin | Activer ou désactiver [!DNL Google Pay] dans l’aperçu du mini panier. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay on cart page] | vue magasin | Activer ou désactiver [!DNL Google Pay] sur la page du panier. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Skip Review] | vue magasin | Lorsque la valeur est définie sur `[!UICONTROL Yes]`, les flux express [!DNL Google Pay] éligibles peuvent omettre la page de révision distincte après la feuille de paie ; les modes d&#39;expédition apparaissent dans la feuille de paie Google. Lorsque la valeur est définie sur `[!UICONTROL No]`, les acheteurs accèdent à la page de révision pour confirmer l’expédition et les totaux. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL 3D Secure authentication] | vue magasin | Activez ou désactivez [Authentification sécurisée 3D](security.md#3ds). Options : [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | site internet | Activez ou désactivez le mode de débogage. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Button Color] | Affichage de la boutique | Définissez la couleur du bouton [!DNL Google Pay]. Options : `[!UICONTROL Default]` / `[!UICONTROL Black]` / `[!UICONTROL White]` |
| [!UICONTROL Button Type] | Affichage de la boutique | Définissez le type du bouton [!DNL Google Pay]. Options : `[!UICONTROL buy]` / `[!UICONTROL checkout]` / `[!UICONTROL order]` / `[!UICONTROL pay]` / `[!UICONTROL plain]` |

Pour plus d’informations, consultez la documentation Options d’objet de requête de l’API Google Pay[&#128279;](https://developers.google.com/pay/api/web/reference/request-objects) .

## [!DNL PayPal Payment Buttons]

Les options de paiement [!DNL PayPal payment buttons] offrent un processus de paiement simple, rapide et sécurisé pour votre client.

Voir [Options de paiement](payments-options.md#paypal-payment-buttons) pour plus d&#39;informations.

Configurer [!DNL PayPal payment buttons]

Vous pouvez activer et configurer les options de paiement des boutons de paiement PayPal dans l’administrateur :

Dans [!DNL Payment Services] version 2.17.0 ou ultérieure, **[!UICONTROL Skip Review]** contrôle si le paiement PayPal Express inclut une page d&#39;examen du commerçant une fois que l&#39;acheteur a quitté la fenêtre modale de paiement PayPal. Cette page d&#39;évaluation est distincte de la fenêtre modale de paiement PayPal. Consultez la [page de vérification de PayPal Express](payments-options.md#paypal-express-review-page) pour plus d&#39;informations.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL PayPal payment buttons]_.
1. Pour modifier le nom du mode de paiement tel qu&#39;il apparaît lors du passage en caisse, modifiez le champ _[!UICONTROL Title]_.
1. Pour [définir l&#39;action de paiement](production.md#set-payment-services-as-payment-method), sélectionnez **[!UICONTROL Authorize]** ou **[!UICONTROL Authorize and Capture]**.
1. Pour PayPal Express Checkout, définissez **[!UICONTROL Skip Review]** sur `No` pour afficher la page d&#39;évaluation du vendeur avant que l&#39;acheteur ne passe la commande, ou `Yes` pour l&#39;ignorer.
1. Pour donner la priorité à un mode de paiement sur la page de passage en caisse, fournissez une valeur `Numeric Only` dans le champ **[!UICONTROL Sort order]**.
1. Pour activer/désactiver les messages [Pay Later](payments-options.md#pay-later-button), sélectionnez `Yes`/`No` pour **[!UICONTROL Display Pay Later Message]**.

   * Si vous activez la messagerie [Payer plus tard](payments-options.md#pay-later-button), un bouton modal **[!UICONTROL Configure Messaging]** s’affiche pour vous permettre de définir les styles du **[!UICONTROL PayPal Pay Later messaging]**.

1. Indiquez où les boutons de paiement PayPal sont activés dans Adobe Commerce en sélectionnant `Yes` dans les options suivantes, le cas échéant :
   * **[!UICONTROL Show buttons on checkout page]**
   * **[!UICONTROL Show buttons at start of checkout]**
   * **[!UICONTROL Show buttons on product detail page]**
   * **[!UICONTROL Show buttons in mini cart preview]**
   * **[!UICONTROL Show buttons on cart page]**
1. Pour activer Venmo comme option de paiement, sélectionnez `Yes` pour **[!UICONTROL Venmo Enabled]**.
1. Pour activer les cartes de crédit et de débit comme option de paiement (bouton PayPal Smart), sélectionnez `Yes` pour **[!UICONTROL Credit and Debit Card Enabled]**.
1. Pour activer/désactiver l&#39;option de paiement [PayPal Pay Later](payments-options.md#pay-later-button), sélectionnez `Yes`/`No` pour **[!UICONTROL PayPal Pay Later Enabled]**.
1. Pour activer le mode de débogage, sélectionnez `Yes` pour le **[!UICONTROL Debug Mode]** (`No` le désactive).
1. Pour enregistrer vos modifications, cliquez sur **[!UICONTROL Save Config]** .
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Title] | vue magasin | Ajoutez le texte à afficher comme titre pour cette option de paiement dans la vue Mode de paiement lors du passage en caisse. Options : champ de texte |
| [!UICONTROL Payment Action] | site internet | [action de paiement](https://experienceleague.adobe.com/en/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"} pour le mode de paiement spécifié. Options : [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Skip Review] | vue magasin | Dans [!DNL Payment Services] version 2.17.0 ou ultérieure, contrôlez la page d&#39;évaluation des commerçants pour le passage en caisse PayPal Express. Définissez cette valeur sur `[!UICONTROL No]` pour afficher la page après le modal de paiement PayPal, ou sur `[!UICONTROL Yes]` pour l’ignorer. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]`. Valeur par défaut : `[!UICONTROL Yes]`. |
| [!UICONTROL Display Pay Later Message] | site internet | Activez ou désactivez la messagerie PayPal Pay Later dans le panier, la page produit, le mini panier et pendant le flux de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Configure Messaging] | vue magasin | Modifiez les styles de messagerie PayPal Pay Later. Options : `[!UICONTROL Product page]` / `[!UICONTROL Cart]` |
| [!UICONTROL Show buttons on checkout page] | vue magasin | Activez ou désactivez [!DNL PayPal payment buttons] sur la page de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons at start of checkout] | vue magasin | Activez ou désactivez [!DNL PayPal payment buttons] au début du flux de passage en caisse. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | vue magasin | Ordre de tri du mode de paiement spécifié dans la page de passage en caisse. Valeur `Numeric Only` |
| [!UICONTROL Show buttons on product detail page] | vue magasin | Activer ou désactiver [!DNL PayPal payment buttons] sur la page des détails du produit. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons in mini cart preview] | vue magasin | Activer ou désactiver [!DNL PayPal payment buttons] dans l’aperçu du mini panier. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons on cart page] | vue magasin | Activez ou désactivez [!DNL PayPal payment buttons] dans sur la page du panier. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL App Switch] | vue magasin | Cette option s&#39;applique uniquement aux commerçants et aux acheteurs **US**. Lorsqu&#39;ils sont activés, tous les paiements Express PayPal essaieront de passer par l&#39;application mobile PayPal lorsqu&#39;ils seront disponibles. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Contact Preference] | vue magasin | Cette option s&#39;applique uniquement aux commerçants et aux acheteurs **US**. Si la valeur est définie sur **yes**, l&#39;adresse e-mail et le numéro de téléphone de l&#39;acheteur s&#39;affichent dans la fenêtre modale de paiement PayPal. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Venmo Enabled] | vue magasin | Activez ou désactivez l&#39;option de paiement Venmo où les boutons de paiement sont affichés. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Credit and Debit Card Enabled] | vue magasin | Activez ou désactivez les options des cartes de crédit et de débit où s’affichent les boutons de paiement. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL PayPal Pay Later Enabled] | vue magasin | Activez ou désactivez l&#39;apparence de l&#39;option de paiement PayPal Pay Later lorsque les boutons de paiement sont affichés. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | site internet | Activez ou désactivez le mode de débogage. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Modes de paiement locaux

Les modes de paiement locaux (LPM) prennent en charge les modes de paiement spécifiques à la région et locaux, tels que les virements bancaires et les solutions de paiement localisées, parallèlement aux options existantes basées sur les cartes. Les commerçants peuvent activer ou désactiver les LPM disponibles directement dans la configuration Commerce. Consultez [Options de paiement](payments-options.md#local-payment-methods) pour plus d&#39;informations sur les méthodes disponibles.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL Local Payment Methods]_.
1. Pour **[!UICONTROL Active]**, sélectionnez `Yes` pour activer les LPM ou `No` pour les désactiver.
1. Pour **[!UICONTROL Title]**, saisissez le texte à afficher comme nom du mode de paiement lors du passage en caisse. Ce titre apparaît également dans la grille des commandes client.
1. Pour **[!UICONTROL Allowed Payment Methods]**, sélectionnez les modes de paiement que vous souhaitez proposer. Les méthodes disponibles dépendent de l&#39;adresse de facturation de l&#39;acheteur et de la devise de base du site Web.
1. Pour **[!UICONTROL Sort Order]**, saisissez une valeur numérique pour déterminer la position d&#39;affichage des LPM dans la liste des modes de paiement disponibles.
1. Pour enregistrer vos modifications, cliquez sur **[!UICONTROL Save Config]**.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Active] | site internet | Activez ou désactivez les modes de paiement locaux. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | vue magasin | Nom du mode de paiement affiché lors du passage en caisse et dans la grille de la commande client. Options : [!UICONTROL text field] |
| [!UICONTROL Allowed Payment Methods] | site internet | Select des LPM à proposer. Les méthodes ne sont visibles que par les clients dont l’adresse de facturation et la devise du site web correspondent aux exigences de la méthode. Options : `Bancontact` / `BLIK` / `eps` / `iDEAL` / `MyBank` / `Przelewy24` |
| [!UICONTROL Sort Order] | vue magasin | Position d&#39;affichage du groupe LPM dans la liste des modes de paiement disponibles. Ce paramètre s&#39;applique à tous les LPM en tant que groupe ; les LPM individuels ne peuvent pas être triés indépendamment. Valeur `Numeric Only` |

>[!NOTE]
>
>Chaque mode de paiement local (LPM) a des exigences spécifiques en termes de pays et de devise. Un mode de paiement s&#39;affiche uniquement lorsque le pays de l&#39;adresse de facturation du client et la devise de base du site Web correspondent à ces exigences. Par exemple, Bancontact n’apparaît que pour les clients ayant une adresse de facturation belge lorsque la devise de base est l’euro.

## Éléments de ligne

Les articles de ligne envoient des informations détaillées sur les commandes à PayPal, y compris les détails des produits, les quantités et les prix. Le système active cette fonctionnalité par défaut. Voir [Éléments de ligne](line-items.md) pour plus d&#39;informations.

### Options de configuration

| Champ | Portée | Description |
|---|---|---|
| [!UICONTROL Line Items Enabled] | site internet | Activez ou désactivez l&#39;envoi d&#39;éléments de ligne et de la répartition des montants à PayPal. Désactivez ce paramètre si vous utilisez des extensions tierces qui ajoutent des frais personnalisés non pris en charge par [!DNL Payment Services]. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Style de bouton

Vous pouvez également configurer les options _[!UICONTROL Button style]_&#x200B;des boutons de paiement :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Sales]** et choisissez **[!UICONTROL Payment Methods]**.
1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL PayPal Smart Button Styling]_.
1. Pour définir la disposition, sélectionnez `Vertical` ou `Horizontal` pour **[!UICONTROL Layout]**
1. Pour définir la couleur, sélectionnez l&#39;une des couleurs disponibles dans **[!UICONTROL Color]**.
1. Pour définir la forme, sélectionnez `Rectangular` ou `Pill` pour **[!UICONTROL Shape]**.
1. Pour utiliser la hauteur par défaut, sélectionnez `Yes` ou `No` pour **[!UICONTROL Use Default Height]**.
1. Pour définir la hauteur personnalisée, ajoutez la hauteur en pixels souhaitée pour **[!UICONTROL Height]**.
1. Pour définir le slogan, sélectionnez `Yes` ou `No` pour **[!UICONTROL Tagline]**.
1. Pour enregistrer vos modifications, cliquez sur **[!UICONTROL Save Config]** .
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**, puis cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

### Options de configuration

| Champ | Portée | Description |
|--- |--- |--- |
| [!UICONTROL Layout] | Affichage de la boutique | Définissez le style de disposition des boutons de paiement Paypal. Options : `[!UICONTROL Vertical]` / `[!UICONTROL Horizontal]` |
| [!UICONTROL Color] | Affichage de la boutique | Définissez la couleur des boutons de paiement Paypal. Options : [!UICONTROL Blue] / `[!UICONTROL Gold]` / `[!UICONTROL Silver]` / `[!UICONTROL White]` / `[!UICONTROL Black]` |
| [!UICONTROL Shape] | Affichage de la boutique | Définissez la forme des boutons de paiement Paypal. Options : `[!UICONTROL Rectangular]` / `[!UICONTROL Pill]` |
| [!UICONTROL Use Default Height] | Affichage de la boutique | Définit si les boutons de paiement PayPal utilisent une hauteur par défaut. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Height] | Affichage de la boutique | Définissez la hauteur des boutons de paiement PayPal. Valeur par défaut : aucune |
| [!UICONTROL Label] | Affichage de la boutique | Définissez le libellé qui apparaît sur les boutons de paiement PayPal. Options : `[!UICONTROL PayPal]` / `[!UICONTROL Checkout]` / `[!UICONTROL Buynow]` / `[!UICONTROL Pay]` / `[!UICONTROL Installment]` |
| [!UICONTROL Tagline] | Affichage de la boutique | Active le slogan. Options : `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Vider le cache

Si vous modifiez la configuration dans _Paramètres_, videz manuellement le cache afin que votre boutique affiche les dernières configurations.

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL System]** > **[!UICONTROL Cache Management]**.
1. Cliquez sur **[!UICONTROL Flush Cache]** pour actualiser tous les caches non valides.

Si un type de cache de la table Gestion du cache a le statut `INVALIDATED`, votre boutique risque de ne pas afficher la configuration la plus récente pour cet élément. Videz le cache pour mettre à jour votre magasin afin d’afficher la configuration la plus récente.

Pour vous assurer que votre magasin affiche la configuration correcte, [videz régulièrement le cache](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/tools/cache-management).

## Configuration des rôles

Pour que les utilisateurs administrateurs puissent créer et gérer des commandes dans Commerce Admin, activez les ressources spécifiques à [!DNL Payment Services] pour les rôles utilisateur.

Pour savoir comment gérer les rôles, voir [Rôles utilisateur](https://experienceleague.adobe.com/en/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

Lors de l’affectation de ressources au rôle, vous devez sélectionner les éléments suivants :

* **Payer avec[!DNL Payment Services]** : cette ressource garantit que lorsque vous créez une commande dans l&#39;administrateur, [!DNL Payment Services] cartes de crédit sont disponibles comme mode de paiement. Si vous sélectionnez la ressource parent **Actions**, cette ressource sera également sélectionnée.

* **[!DNL Payment Services]** : cette ressource inclut les ressources **Tableau de bord** et **Proxy de services SaaS**, qui doivent également être sélectionnées. Elles garantissent que [!DNL Payment Services] apparaît dans le menu _Ventes_.

  ![Ressources des services de paiement](assets/roles-payments.png){width="400" zoomable="yes"}


## Coffre de cartes

Vous pouvez activer la fonctionnalité qui permet à vos clients d&#39;enregistrer leurs informations de carte de crédit dans leur compte Mon compte pour les achats futurs.

Vous pouvez également utiliser le stockage des cartes dans l’administrateur pour terminer les commandes suivantes pour les clients existants.

Activez ou désactivez le coffre de cartes dans les [paramètres de champ de carte de crédit](#credit-card-fields).

Voir [chambre forte de carte de crédit](vaulting.md) pour plus d&#39;informations.

## 3DS

3DS protège les clients et les commerçants contre les activités frauduleuses dans leurs magasins et permet de se conformer aux normes de l&#39;Union européenne (UE).

Activez ou désactivez 3DS dans les [paramètres de champ de carte de crédit](#credit-card-fields).

Voir [3DS dans Sécurité](security.md#3ds) pour plus d&#39;informations.

## Utiliser plusieurs comptes PayPal

Dans [!UICONTROL Payment Services], vous pouvez utiliser plusieurs comptes PayPal dans **un** compte marchand au niveau du site web. Par exemple, si vous exploitez des magasins dans plusieurs pays (qui utilisent différentes [devises](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/currency/currency)) ou si vous souhaitez utiliser Adobe Commerce pour certaines parties de votre entreprise, mais pas _tous_, vous pouvez configurer votre compte commercial pour utiliser plusieurs comptes PayPal.

Consultez [Site, magasin et étendue d’affichage](https://experienceleague.adobe.com/en/docs/commerce-admin/start/setup/websites-stores-views) pour plus d’informations sur la hiérarchie des sites web, magasins et affichages de magasin.

Pour connecter un compte PayPal **différent à un site web individuel** de l’administrateur après l’intégration des services Commerce **globaux** et PayPal terminée, utilisez **[!UICONTROL Connect different account]** à l’étendue **[!UICONTROL Website]**. Voir [Connecter un compte PayPal différent pour un site Web](#connect-a-different-paypal-account-for-a-website).

Consultez [Configuration de la ligne de commande](configure-cli.md#configure-scope-via-cli) pour plus d’informations sur la configuration des étendues de plusieurs comptes PayPal via l’interface de ligne de commande.
