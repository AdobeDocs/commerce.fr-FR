---
title: Données disponibles
description: Utilisez les données des rapports financiers pour réconcilier les rapports avec les systèmes autres que Commerce.
role: User
level: Intermediate
exl-id: dbf41ce9-01f9-45d0-b651-e4c499e83822
feature: Payments, Checkout, Data Import/Export, Paas, Saas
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
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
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
source-wordcount: '166'
ht-degree: 0%
---
# Données disponibles

Certaines données sur les commandes et les paiements vous sont accessibles afin que vous puissiez coordonner les rapports financiers d’Adobe Commerce entre les systèmes externes.

## Réconcilier avec le système ERP

Vous pouvez réconcilier les rapports financiers Adobe Commerce avec votre système de planification des ressources de l&#39;entreprise (ERP) autre qu&#39;Adobe à l&#39;aide de l&#39;ID d&#39;incrément associé à une commande spécifique.

Lorsque les services de paiement envoient la commande Commerce à PayPal, l’ID d’incrément est inclus en tant que `custom_id` _et_ dans le `invoice_id` (qui contient également une chaîne aléatoire après le `increment_id`).

Les identifiants sont facilement accessibles dans les détails de l’activité du commerçant pour un paiement et dans le webhook PayPal.

Les `invoice_id` et `custom_id` sont affichés près du bas des détails de l’activité du commerçant pour un paiement :

![`custom_id` dans les détails de l’activité du commerçant](assets/merchant-activity-ids.png){width="600" zoomable="yes"}

`custom_id` et `invoice_id` dans les détails sur le webhook de PayPal :

```json
   ...
   {
    "id": "4E855005GK253170H",
    "intent": "AUTHORIZE",
    "status": "COMPLETED",
    "payment_source": {
        ...
    },
    "purchase_units": [
        {
            ...
            "custom_id": "000001322",
            "invoice_id": "000001322-c01bd7c3-920f-4542-a900-738082177e92",
            ...
            "payments": {
                "authorizations": [
                    {
                       ...
                        "invoice_id": "000001322-c01bd7c3-920f-4542-a900-738082177e92",
                        "custom_id": "000001322",
                        ...
                    }
                ],
                "captures": [
                    {
                        ...
                        "invoice_id": "000001322-c01bd7c3-920f-4542-a900-738082177e92",
                        "custom_id": "000001322",
                        ...
                    }
                ]
            }
        }
    ],
    "payer": {
        ...
    },
    "create_time": "2022-09-12T14:59:01Z",
    "update_time": "2022-09-12T14:59:45Z",
    "links": [
        ...
    ]
}
   ...
```

Consultez la documentation des API REST de PayPal pour plus d’informations :

* [`purchase_unit`, dans lequel résident `custom_id` et `invoice_id`](https://developer.paypal.com/api/orders/v2/definitions/purchase_unit)
* [Afficher les détails de la commande](https://developer.paypal.com/api/orders/v2/orders-get)
