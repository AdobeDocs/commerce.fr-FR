---
title: Configurer [!DNL Google Pay]
description: Acceptez [!DNL Google Pay] via le serveur Shopper MCP avec [!DNL Payment Services], y compris le flux de paiement, les composants que vous implémentez et un exemple de code.
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# Configurer [!DNL Google Pay]

Les acheteurs peuvent payer avec [!DNL Google Pay] dans une interface web ou de chat, ou par l&#39;intermédiaire d&#39;un agent qui agit en leur nom. Le serveur MCP de l’acheteur gère le côté Commerce du paiement. Votre application collecte le jeton [!DNL Google Pay], l&#39;approuve avec [!DNL PayPal] et passe la commande.

>[!NOTE]
>
>Les outils de paiement et de paiement sont en [accès anticipé](early-access.md). [!DNL Google Pay] via le serveur Shopper MCP est disponible pour [!DNL Adobe Commerce] sur l’infrastructure cloud ou sur site et [!DNL Adobe Commerce as a Cloud Service], uniquement en Amérique du Nord (NA), dans l’Union européenne (UE), au Royaume-Uni (UK), à Singapour (SG) et en Australie (AU). Il n&#39;est pas encore disponible en Inde (IN) et au Japon (JP).

## Conditions préalables {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md) est intégré, avec [[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button) activé.
- L&#39;action de paiement [!DNL Google Pay] est définie sur **[!UICONTROL Authorize]** ou **[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_). Voir [Configurer [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay).
- Il vous incombe de respecter les conditions d’utilisation, la politique d’utilisation acceptable et les directives de la marque de l’API [!DNL Google Pay].
- La page de passage en caisse est diffusée en HTTPS.

## Fourni par le serveur Shopper MCP {#provided}

| Outil | Utilisation |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal] ID client, ID de commerçant et environnement |
| `get_cart` | Total du panier ; confirme que les adresses et l’expédition sont définies. |
| `create_payment_order` | Crée l&#39;ordre de paiement. Renvoie l’identifiant de commande [!DNL PayPal] et l’identifiant de commande de paiement |
| `set_payment_method` | Définit [!DNL Google Pay] comme mode de paiement du panier |
| `place_order` | Passe la commande. Commerce autorise ou capture le paiement |

Pour plus d’informations sur chaque outil, consultez la [référence des outils](tools-reference.md#checkout).

## Ce que vous implémentez {#implement}

| Composant | Objectif |
| --- | --- |
| Configuration de [!DNL Google Pay] | Appelez [!DNL PayPal] `GetGooglePayConfig` pour obtenir les paramètres de la passerelle pour la requête [!DNL Google Pay] |
| Collecte des jetons | Web : bouton [!DNL Google Pay] et feuille de paiement. Agent : la plateforme de l&#39;agent renvoie `paymentMethodData` |
| Validation du paiement | Appelez [!DNL PayPal] `ApproveGooglePayPayment` pour joindre le jeton à la commande [!DNL PayPal] |
| Règlement | Exécutez les étapes de paiement dans l&#39;ordre, dans le code application |

## Flux de paiement {#payment-flow}

1. Définissez l’adresse de livraison, l’adresse de facturation et le mode d’expédition sur le panier. Voir [Commande d&#39;appel pour passage en caisse des invités](tools-reference.md#guest-checkout).
1. Créez la requête [!DNL Google Pay] : appelez `get_payment_configuration`, puis [!DNL PayPal] `GetGooglePayConfig`, avec le total du panier de `get_cart` comme prix final (`totalPriceStatus: FINAL`).
1. Collectez le jeton [!DNL Google Pay] de l’acheteur (`paymentMethodData`). Sur le web, afficher le bouton [!DNL Google Pay] uniquement lorsque `isReadyToPay` réussit.
1. Appeler `create_payment_order`.
1. Appelez [!DNL PayPal] `ApproveGooglePayPayment` avec le jeton et l’ID de commande [!DNL PayPal].
1. Appelez `set_payment_method` avec les deux ID de commande.
1. Appelez `place_order` et renvoyez le numéro de commande.

>[!IMPORTANT]
>
>Arrêter à la première erreur. N&#39;essayez pas de relancer automatiquement les étapes 4 à 7, car chaque étape crée ou modifie un paiement.

## Sécurité et gestion des paiements {#security}

- Envoyer le jeton [!DNL Google Pay] uniquement à [!DNL PayPal]. Ne le consignez pas et ne le transmettez pas à un modèle de langue.
- Exécutez le règlement dans le code de l’application, et non comme des appels d’outil choisis par un modèle de langue.
- Gérer le 3D sécurisé lorsque [!DNL PayPal] renvoie `PAYER_ACTION_REQUIRED`. Les exemples ne couvrent pas ce point.

## Test {#testing}

- Utilisez le sandbox [!DNL PayPal]. [!DNL Google Pay] s&#39;exécute en mode `TEST`. Voir [Test de sandbox](/help/payment-services/sandbox.md).
- Utilisez les [!DNL Google Pay] cartes de test de [!DNL PayPal], par exemple Visa `4566 2015 6284 9481`.
- Les navigateurs autorisent `http://localhost` pour les tests locaux.

## Exemple de code {#example-code}

`call_tool(name, args)` est votre appel client MCP et renvoie le résultat JSON analysé. Les agents ignorent l’exemple de navigateur et transmettent `paymentMethodData` de la plateforme de l’agent à `settle_google_pay`.

### Serveur (Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### Navigateur {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
