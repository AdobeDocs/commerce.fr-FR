---
title: Éléments de ligne pour [!DNL Payment Services]
description: Découvrez les éléments de ligne pour [!DNL Payment Services] et comment les afficher dans le tableau de bord du commerçant.
feature: Payments, Paas, Saas
role: User
exl-id: f690ff94-f83d-4525-9d52-1dea25a71060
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 0%
---
# Éléments de ligne pour [!DNL Payment Services]

Les éléments de ligne pour [!DNL Payment Services] sont les éléments inclus dans une commande. Ces lignes fournissent des informations telles que :

* Détails du produit
* Quantité
* Prix (taxes, remises et autres informations pertinentes)

Ces informations sont utiles pour le service client, la gestion des commandes et la facturation correcte.

## Configurer les éléments de ligne

[!DNL Payment Services] active les lignes par défaut. Pour configurer leurs paramètres, procédez comme suit :

1. Dans la barre latérale _Admin_, accédez à **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Accédez à **[!UICONTROL Sales]** et sélectionnez **[!UICONTROL Payment Methods]**.

1. Développez la section _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Dans la section _[!UICONTROL Payment Services]_, développez la section&#x200B;_[!UICONTROL Line Items]_.

1. Pour **[!UICONTROL Line Items Enabled]**, sélectionnez `Yes` pour activer (par défaut) ou `No` pour désactiver les éléments de ligne.

1. Cliquez sur **[!UICONTROL Save Config]** pour enregistrer vos modifications.

>[!IMPORTANT]
>
> Si vous disposez d’extensions tierces qui ajoutent des frais personnalisés (tels que des frais de gestion) à vos commandes, vous devrez peut-être désactiver les éléments de ligne. [!DNL Payment Services] calcule les articles de ligne en fonction des composants de commande Commerce standard (articles, taxe, expédition et remises). Les frais tiers qui ne sont pas reconnus par [!DNL Payment Services] peuvent entraîner une incohérence entre le total de la ligne et le total de la commande, ce qui peut empêcher l&#39;exécution du passage en caisse.

## Afficher les éléments de ligne

Pour afficher les éléments de ligne :

1. Accédez à votre tableau de bord de [vendeur PayPal](https://www.paypal.com/merchant/){target=_blank}.

1. Cliquez sur **Activité** > **Toutes les transactions**.

1. Select la commande souhaitée et affichez ses éléments de ligne :

   > Exemple d’éléments de ligne dans la vue du tableau de bord de l’acheteur

   ![Affichage des éléments de ligne](assets/paypal-shopper-dashboard-line-items-view.png){width="500" zoomable="yes"}

## Attributs d’éléments de ligne

Les lignes sont générées lorsque la commande est passée via Adobe Commerce et que les informations sont envoyées à PayPal, avec les attributs suivants :

| Attribut | Type de données | Description |
| --- | --- | --- |
| `name` | Chaîne ! | Nom de l’élément. Si un article comporte plusieurs lignes en raison de plusieurs quantités ou d&#39;un problème d&#39;arrondi de taxe, le nom de l&#39;article reste le même pour toutes les lignes, mais le prix affiché peut varier légèrement en raison de l&#39;arrondi. |
| `unit_amount` | Objet ! | Prix ou taux de l&#39;article par unité. Inclut les attributs suivants : `currency_code` et `value`. |
| `tax` | Objet | Taxe article pour chaque unité. Inclut les attributs suivants : `currency_code` et `value`. |
| `quantity` | Chaîne ! | Quantité d&#39;article. Sera un nombre entier. |
| `description` | String | Description détaillée de l&#39;objet. |
| `sku` | String | Unité de gestion des stocks (ou SKU) de l’article. |
| `url` | String | `URL` à l&#39;article en cours d&#39;achat. Visible par l&#39;acheteur et utilisée dans les expériences acheteur. |
| `upc` | Objet | Code de produit universel (ou CUP) de l’article. |
| `category` | String | Type de catégorie d&#39;articles. |

### `unit_amount` attributs

L&#39;objet `unit_amount` contient les attributs suivants :

| Attribut | Type de données | Description |
| --- | --- | --- |
| `currency_code` | Chaîne ! | [Code de devise ISO-4217 à trois caractères](https://developer.paypal.com/api/codes/currency) qui identifie la devise. |
| `value` | Chaîne ! | Indique la valeur de l’élément. `currency_code` détermine le nombre de décimales requis, le cas échéant. |

### `tax` attributs

L&#39;objet `tax` contient les attributs suivants :

| Attribut | Type de données | Description |
| --- | --- | --- |
| `currency_code` | Chaîne ! | [Code de devise ISO-4217 à trois caractères](https://developer.paypal.com/api/codes/currency) qui identifie la devise. |
| `value` | Chaîne ! | Indique la valeur de l’élément. Dépend de chaque `currency_code` pour le nombre de décimales requis. |

### `upc` attributs

L&#39;objet `upc` contient les attributs suivants :

| Attribut | Type de données | Description |
| --- | --- | --- |
| `type` | chaîne ! | Type UPC. |
| `code` | chaîne ! | Code produit UPC de l&#39;article. |

+++Exemple d’éléments de ligne

```json
{
    "name": "Crown Summit Backpack - 1",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD"
        "value": "3.13"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
},
{
    "name": "Crown Summit Backpack - 2",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD",
        "value": "3.14"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
}
```

+++

Pour plus d&#39;informations sur ces champs et leurs limites, consultez la [documentation du développeur PayPal sur les éléments de ligne](https://developer.paypal.com/api/orders/v2/definitions/line_item){target=_blank}.

## Gérer les éléments de ligne

Adobe Commerce [calcule la taxe en fonction du montant total de chaque ligne](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/taxes/taxes#warning-messages){target=_blank}, ce qui peut entraîner des problèmes d&#39;arrondi si plusieurs quantités du même article sont commandées ou si des prix incluant la taxe sont affichés dans le catalogue. Dans ce cas, la quantité totale peut être fractionnée en deux lignes, mais la quantité sera égale au total des articles commandés.

> Exemple d&#39;éléments de ligne avec des problèmes d&#39;arrondi dans la vue du tableau de bord du commerçant

![Affichage des éléments de ligne](assets/line-items-example.png){width="600" zoomable="yes"}

+++Comment Adobe Commerce calcule un problème d’arrondi dans les éléments de ligne

Les éléments de ligne pour [!DNL Payment Services] résolvent ce problème d’arrondi de sorte que la valeur `unit_amount` ou `unit_tax` corresponde au montant total de la commande. Un élément peut être divisé en deux lignes pour résoudre ce problème d&#39;arrondi :

* Lorsque le problème d&#39;arrondi apparaît sur `unit_amount`, le commerçant voit une différence de prix sur cette ligne supplémentaire.
* Lorsque le problème d’arrondi apparaît sur `unit_tax`, aucune différence n’est visible sur les éléments de ligne individuels, car `tax` n’est pas affiché dans la grille, mais uniquement sous la forme d’un total en bas.

+++
