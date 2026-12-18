---
title: Référence des outils du serveur Shopper MCP
description: Examinez les outils de découverte de produits, de gestion des paniers et de passage en caisse fournis par le serveur Shopper MCP, ainsi que les dépendances et l’ordre d’appel pour chacun d’eux.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# Référence des outils

Le serveur MCP Shopper fournit des outils pour la découverte de produits, la gestion des paniers, le passage en caisse et les paiements. Les outils disponibles dépendent de votre déploiement. Voir [Disponibilité par déploiement](overview.md#availability). La réponse `tools/list` active pour votre connexion fait autorité.

## Découverte de produits {#product-discovery}

| Outil | Objectif | Dépendance ou note |
| --- | --- | --- |
| `product_search` | Rechercher des produits à l’aide d’une expression, de filtres, d’un tri et d’une pagination. | Nécessite [!DNL Live Search] sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site. |
| `searchable_attributes` | Codes d’attribut de liste disponibles pour le filtrage et le tri. | Nécessite [!DNL Live Search] sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site. Utilisez ces codes d’attribut dans les filtres de recherche. |
| `product_facets` | Renvoyer les valeurs et les nombres de filtres disponibles pour un contexte de recherche. | Nécessite [!DNL Live Search] sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site. |
| `search_categories` | Rechercher des catégories de candidats pour une expression. | Nécessite [!DNL Live Search] sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site. |
| `product_data` | Récupérez les détails du produit en fonction du SKU exact. | Les données du catalogue doivent être disponibles. Recherchez d’abord si vous devez trouver le SKU. |
| `product_variants` | Récupérez les variantes et les combinaisons d’options d’un produit configurable. | Les données du catalogue doivent être disponibles. |
| `categories_data` | Récupérez une catégorie et jusqu’à trois niveaux de descendants par ID de catégorie. | Utilise les données de catégorie Commerce. |
| `product_recommendations` | Récupérer les unités de recommandation pour un contexte de produit et de page. | Nécessite [!DNL Product Recommendations] sur [!DNL Adobe Commerce] dans l’infrastructure cloud ou sur site. |

## Gestion du panier {#cart-management}

Les outils de panier qui agissent sur le panier d’un acheteur connecté nécessitent l’authentification de l’acheteur. Les flux de panier d’invités ne nécessitent pas d’authentification.

Pour les clients disposant d’un client OAuth 2.0 dans le registre MCP, envoyez `X-Agent-ID`, `X-Agent-Key` et `X-Session-Id` à la place et le MCP obtient le jeton. Afficher la [liste complète](./authentication/aco-agent.md#headers) des en-têtes requis. Le MCP peut renvoyer :

- `auth_required` : ouvrez `authorizationUrl` et réessayez après que le webhook a confirmé la connexion
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| Outil | Objectif | Dépendance ou note |
| --- | --- | --- |
| `add_to_cart` | Créez un panier d’invités si nécessaire et ajoutez des produits. | Enregistrez l’ID de panier renvoyé pour les opérations ultérieures. |
| `get_cart` | Récupérez le contenu du panier, les détails des articles et les totaux. | Nécessite l’ID de panier. |
| `remove_from_cart` | Supprimez un article du panier en fonction de son article UID. | Nécessite l’ID de panier et l’UID d’article. |
| `update_cart_items` | Modifier les quantités d’articles du panier existants. Une quantité de `0` supprime l’élément. | Nécessite le jeton de l’acheteur. |
| `merge_guest_cart` | Déplacez un panier d’invité dans le panier de l’acheteur une fois celui-ci connecté. Si le panier principal de l’acheteur est vide, le panier invité est affecté à l’acheteur et conserve son état de passage en caisse (merge_strategy: « assigned ») ; dans le cas contraire, les articles invités sont fusionnés dans le panier de l’acheteur et le panier invité est désactivé (merge_strategy: « merged »). | Nécessite le jeton de l’acheteur. |

## Passage en caisse et paiement {#checkout}

Les outils de paiement et de paiement sont disponibles pour un [accès anticipé](early-access.md) uniquement en Amérique du Nord (NA), dans l&#39;Union européenne (UE), au Royaume-Uni (UK), à Singapour (SG) et en Australie (AU). Ils ne sont pas encore disponibles en Inde (IN) et au Japon (JP). Voir [Disponibilité régionale](early-access.md#regions).

| Outil | Objectif | Dépendance ou note |
| --- | --- | --- |
| `set_guest_email` | Définissez l’adresse e-mail sur un panier d’invités. | Utilisé pour le passage en caisse des invités. |
| `set_shipping_address` | Définissez l’adresse de livraison pour le panier. | Obligatoire avant de récupérer les méthodes d’expédition. |
| `get_available_shipping_methods` | Récupérez les méthodes d’expédition du panier. | Définissez d’abord l’adresse de livraison. |
| `set_shipping_method` | Select un mode d’expédition. | Utilisez une méthode renvoyée par `get_available_shipping_methods`. |
| `set_billing_address` | Définissez l’adresse de facturation ou indiquez qu’elle correspond à l’adresse de livraison. | Requis avant de récupérer les modes de paiement et de passer une commande. |
| `get_available_payment_methods` | Récupérez les modes de paiement disponibles pour le panier. | Définissez d’abord l’adresse de facturation. |
| `get_payment_configuration` | Répertorier les [[!DNL Payment Services]](/help/payment-services/guide-overview.md) modes de paiement activés pour un emplacement de storefront, tel qu&#39;un passage en caisse ou un panier. Lecture seule. N’a pas besoin de panier. | Nécessite [!DNL Payment Services]. Appelez-le avant `create_payment_order` pour confirmer qu’une méthode de wallet est activée. Si la réponse inclut une valeur `capability`, la méthode n’est pas activée pour cet emplacement. |
| `create_payment_order` | Créez une commande [!DNL Payment Services] ([!DNL PayPal]) pour le panier. | Nécessite [!DNL Payment Services]. Appelez-le avant `set_payment_method` pour toute méthode de wallet ([!DNL Google Pay], [!DNL Apple Pay] ou [!DNL PayPal] Smart Buttons). Non idempotent : chaque appel crée une nouvelle commande [!DNL PayPal]. Par conséquent, ne réessayez pas après une temporisation ou une erreur tant que vous n’avez pas confirmé l’échec de l’appel précédent. |
| `set_payment_method` | Select un mode de paiement. | Utilisez une méthode configurée pour le magasin Commerce. Pour une méthode de wallet [!DNL Payment Services], transmettez les `mp_order_id` et `id` renvoyés par `create_payment_order`. |
| `get_payment_order` | Récupérez le statut d&#39;une commande [!DNL Payment Services] ([!DNL PayPal]). Lecture seule. | Nécessite [!DNL Payment Services]. Vérifiez que le statut est `APPROVED` avant d&#39;appeler `place_order`. Si le statut est toujours `CREATED`, l’acheteur n’a pas confirmé le paiement et `place_order` échoue. |
| `place_order` | Envoyez le panier en tant que commande. | Irréversible. Nécessite des articles de panier, une adresse de facturation et un mode de paiement. Sauf si le panier est virtuel, nécessite également une adresse et une méthode d’expédition. |
| `guest_order` | Récupérez les détails de la commande des invités par numéro de commande, adresse e-mail et nom de facturation. | Les détails doivent correspondre à la commande. |
| `guest_order_by_token` | Récupérez les détails de la commande des invités en fonction du jeton de commande que `place_order` renvoie. | Utilisez-le au lieu de `guest_order` lorsque vous disposez du jeton . Il fonctionne sur chaque version de Commerce, tandis que les champs de recherche dont `guest_order` a besoin diffèrent selon les versions. |
| `customer_orders` | Récupérez les commandes du client connecté, la plus récente en premier ou les détails complets d&#39;une commande par numéro de commande. | Nécessite le jeton de l’acheteur. Utilisez-le à la place de `guest_order` pour les clients enregistrés, car les recherches de commandes de clients invités ne renvoient pas leurs commandes. Renvoie uniquement les commandes à partir de la vue de magasin connectée. |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

Les outils de paiement sélectionnent un mode de paiement déjà configuré pour la boutique Commerce. Les méthodes de portefeuille [!DNL Payment Services] utilisent des outils supplémentaires. Voir [Configurer [!DNL Google Pay]](payments-integration.md) et [Commande d&#39;appel pour les paiements du portefeuille des services de paiement](#wallet-payments). Pour d&#39;autres intégrations de processeurs de paiement, contactez votre représentant [!DNL Adobe Commerce].

### Commande d’appel pour passage en caisse des invités {#guest-checkout}

1. Définir l&#39;e-mail d&#39;invité avec `set_guest_email`.
1. Définissez l’adresse de livraison avec `set_shipping_address`.
1. Récupérez les méthodes d’expédition avec `get_available_shipping_methods`, puis sélectionnez-en une avec `set_shipping_method`.
1. Définissez l’adresse de facturation avec `set_billing_address`.
1. Récupérer les modes de paiement avec `get_available_payment_methods`, puis sélectionner un mode avec `set_payment_method`.
1. Passez en revue le panier avec l’acheteur et obtenez sa confirmation.
1. Envoyez la commande avec `place_order`.

>[!CAUTION]
>
>`place_order` est irréversible. Obtenez toujours la confirmation de l&#39;acheteur avant de l&#39;appeler.

### Commande d&#39;appel pour [!DNL Payment Services] paiements de portefeuille {#wallet-payments}

Pour les Smart Buttons [!DNL Google Pay], [!DNL Apple Pay] et [!DNL PayPal], remplacez l’étape 5 de l’ordre d’appel de passage en caisse des [invités](#guest-checkout) par les étapes suivantes :

1. Vérifiez que la méthode de wallet est activée avec `get_payment_configuration`.
1. Créez une commande [!DNL Payment Services] avec `create_payment_order` et enregistrez les `id` et `mp_order_id` renvoyés.
1. Demandez à l&#39;acheteur de confirmer le paiement dans le portefeuille.
1. Définissez le mode de paiement avec `set_payment_method`. Transmettez `mp_order_id` comme `payments_order_id` et `id` comme `paypal_order_id`.
1. Confirmez que le statut de la commande est `APPROVED` avec `get_payment_order`.

Vérifiez ensuite le panier avec l’acheteur et envoyez la commande avec `place_order`.

Pour un flux [!DNL Google Pay] complet, y compris les appels [!DNL PayPal] effectués par votre application et un exemple de code, consultez [Configurer [!DNL Google Pay]](payments-integration.md).

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## Outils personnalisés {#custom-tools}

Les outils personnalisés que vous enregistrez apparaissent dans `tools/list` à côté des outils par défaut. Voir [Créer un serveur d&#39;outils personnalisé](custom-tools/create-server.md).
