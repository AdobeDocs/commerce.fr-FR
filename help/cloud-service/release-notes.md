---
title: Notes de mise à jour de [!DNL Adobe Commerce as a Cloud Service]
description: Découvrez toutes les dernières fonctionnalités et améliorations de [!DNL Adobe Commerce as a Cloud Service].
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="SaaS uniquement" type="Positive" url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce as a Cloud Service et Adobe Commerce Optimizer (infrastructure SaaS gérée par Adobe)."
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# Notes de mise à jour

Les notes de mise à jour suivantes contiennent des mises à jour de [!DNL Adobe Commerce as a Cloud Service].

>[!NOTE]
>
>Si vous utilisez Adobe Commerce On-Premise ou Adobe Commerce sur une infrastructure cloud, consultez les [notes de mise à jour d’Adobe Commerce](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/notes/overview).

## Modifications de l’interface d’administration

L’administrateur [!DNL Adobe Commerce as a Cloud Service] fonctionne désormais comme les autres produits Adobe que vous utilisez déjà, avec le même sélecteur de navigation supérieure, de produits et d’organisations. Connectez-vous une seule fois pour passer facilement d’un produit à l’autre et aux instances Commerce, sans connexion distincte pour Commerce Cloud Manager et chaque instance. Un sélecteur d’instances et une navigation Commerce consultable vous permettent d’atteindre rapidement les objectifs recherchés.

Chaque expérience d’administration possède sa propre URL. Les liens d’instance dans Commerce Cloud Manager ouvrent par défaut la nouvelle expérience d’administration Commerce, à l’aide de **[!UICONTROL Admin URL (Unified Shell UI)]**. L’interface utilisateur classique reste prise en charge. Vous pouvez donc continuer à utiliser les workflows habituels tout en vous adaptant à la nouvelle expérience. Pour utiliser l’interface utilisateur classique, ouvrez le panneau des détails de l’instance et sélectionnez **[!UICONTROL Admin URL (Classic UI)]**. Les URL d’administration et les signets existants continuent d’ouvrir l’interface utilisateur classique.

En savoir plus sur [Commerce Admin dans l’expérience unifiée Adobe](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/admin/admin-unified-experience).

## Janvier 2027 - #1 de publication {#latest}

[!BADGE Sandbox]{type=Caution tooltip="Les éléments répertoriés ne sont actuellement disponibles que dans les environnements Sandbox. Adobe commence par rendre les nouvelles versions disponibles dans les environnements Sandbox afin de donner le temps de tester les modifications à venir avant que la version ne soit disponible dans les environnements de production."}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

Les éléments suivants ont été publiés dans les environnements Sandbox le 5 janvier 2027.

>[!BEGINSHADEBOX]


### Ajouter vos propres clés publiques pour les vues de catalogue privé

La nouvelle page **[!UICONTROL Public Access Keys]** vous permet d’ajouter votre propre clé publique et de l’affecter à une vue de catalogue. Vous pouvez ainsi utiliser une paire de clés RSA que vous générez et gérez en dehors de Commerce pour accéder à [des vues de catalogue privées](https://experienceleague.adobe.com/fr/docs/commerce/optimizer/setup/restricted-access-keys). <!-- COMOPT-2946 -->

### Autoriser les produits en rupture de stock dans les listes de souhaits

Le nouveau paramètre **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** permet aux acheteurs d’enregistrer les produits en rupture de stock dans leurs listes de souhaits sans afficher les produits en rupture de stock ailleurs dans le storefront. <!-- ACCS-2409 -->

Pour activer ce paramètre, accédez à [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options] et définissez **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** sur **Oui**.

### Annuler les articles de commande sélectionnés dans le storefront

La nouvelle mutation GraphQL `cancelOrderItems` permet aux clients connectés d&#39;annuler les articles sélectionnés sur leurs propres commandes : <!-- ACCS-2447 -->

Cette mutation nécessite que vous activiez [l&#39;annulation de la commande](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow) pour le magasin.

### Créer des factures impayées et enregistrer les paiements externes

Vous pouvez désormais créer une facture avec le statut **En attente** sans capturer le paiement, puis enregistrer le paiement après l’avoir collecté en dehors de Commerce. <!-- ACCS-2227 -->

* Pour créer une facture impayée, définissez `deferred_payment` sur `true` dans une demande de `POST /V1/order/:orderId/invoice`. Ce paramètre remplace `capture: true`.

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* Après avoir collecté le paiement, envoyez une demande `POST /V1/invoices/:invoiceId/capture` sans montant. Commerce enregistre le paiement pour le montant total de la facture et met à jour les totaux de la facture, de la commande et du paiement sans contacter un fournisseur de paiement.

### Identifier l’utilisateur administrateur dans les événements de commande

Les abonnements aux événements peuvent désormais inclure le nom d’utilisateur et l’adresse e-mail de l’utilisateur administrateur qui a effectué une modification. Utilisez `context_admin_user.get_username` et `context_admin_user.get_email` comme [sources de champ contextuel](https://developer.adobe.com/commerce/extensibility/events/context-fields), par exemple dans les abonnements `observer.sales_order_save_after` et `observer.sales_order_status_history_save_after`. <!-- ACCS-1889 -->

### Récupération des chaînes de modification d’ordre via GraphQL

La requête GraphQL `customer.order_chains` renvoie les chaînes de modification de commande d’un client. Une chaîne est un ordre d’origine et chaque ordre modifié à partir de celui-ci. <!-- ACCS-2226 -->

`OrderChain` contient les éléments suivants :

* `anchor_number`, `order_count` et `order_numbers` identifient la commande d’origine et répertorient les commandes de la chaîne.
* `items` regroupe les lignes de chaque commande de la chaîne, avec les quantités commandées, facturées, expédiées et remboursées. <!-- ACCS-2248 -->
* `current_order_number` et `current_order` renvoient l’ordre le plus récent de la chaîne, `original_order` renvoie l’ordre d’origine et `orders` renvoie chaque ordre de la chaîne, le plus ancien en premier. <!-- ACCS-2318 -->
* `totals` renvoie les totaux des ventes agrégés pour chaque commande de la chaîne. <!-- ACCS-2226 -->

Pour les utilisateurs de la société B2B, `order_chains` et `chain_totals` suivent les mêmes règles de visibilité de commande de la société que la requête `customer.orders`. <!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>Cette fonctionnalité est désactivée par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

### Enregistrez le motif Autre retour via REST

Les points d’entrée REST `POST /V1/returns` et `PUT /V1/returns/:id` acceptent et renvoient désormais `reason_other` sur les éléments renvoyés. Ce champ stocke le texte qui explique le retour lorsque le motif de l&#39;élément est **Autre**. <!-- ACCS-2348 -->

### Envoyer les acheteurs vers la page de connexion appropriée à partir des agents d’IA

[!DNL Commerce Shopper MCP Server] reçoit désormais l’URL de connexion de chaque vue de magasin. Les agents AI envoient donc les acheteurs à la page de connexion du site web où se trouve leur compte. Voir [Configurer les paramètres du storefront](/help/shopper-mcp/authentication.md#storefront-settings). <!-- AGENTCOM-2780 -->

### Définir des quantités définies par l’utilisateur pour les options de case à cocher et de lot à sélection multiple

Dans le [!DNL Commerce Admin], vous pouvez désormais sélectionner **[!UICONTROL User Defined]** pour les sélections dans les options de lot **[!UICONTROL Checkbox]** et **[!UICONTROL Multiple Select]**. Les acheteurs peuvent ensuite définir la quantité de chaque produit sélectionné lorsqu’ils ajoutent le lot au panier avec la mutation GraphQL `addProductsToCart`. <!-- ACCS-2500 -->

>[!IMPORTANT]
>
>Cette fonctionnalité est désactivée par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

### Afficher les attributs personnalisés de l&#39;avoir dans les grilles d&#39;administration

Les applications [!DNL Admin UI SDK] peuvent désormais utiliser les [colonnes de la grille d&#39;attributs personnalisés de l&#39;avoir](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns) pour afficher les attributs personnalisés de l&#39;avoir dans la grille d&#39;avoir. <!-- ACCS-2157 -->

Le filtrage de ces colonnes nécessite le filtrage des attributs personnalisés des avoirs, qui est désactivé par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

### Abonnement à des événements d’abonnement à une newsletter

Vous pouvez désormais vous abonner à l’événement `observer.newsletter_subscriber_save_after` pour recevoir les modifications des abonnés à la newsletter. La payload de l’événement comprend `subscriber_id`, `store_id`, `customer_id`, `subscriber_email`, `subscriber_status` et `change_status_at`. <!-- ACCS-2186 -->

Les valeurs sensibles dans les payloads d’événement, telles que les mots de passe et les jetons, sont [masquées](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads) de la même manière que sur [!DNL Adobe Commerce] dans l’infrastructure cloud et sur site.

### Changer la devise du panier pour les commandes de l’administrateur

Le nouveau point d’entrée REST d’administration `PUT /V1/carts/:cartId/currency` bascule un panier vers une autre devise autorisée pour sa boutique, comme le sélecteur de devise sur la page Admin **[!UICONTROL Create New Order]**. <!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### Mettre à jour les attributs personnalisés de l&#39;article de commande

Le nouveau point d’entrée REST `POST /V1/orders/items/:itemId/customAttributes` ajoute, met à jour ou supprime des attributs personnalisés sur un élément de commande existant. <!-- ACCS-2304 -->

* Envoyez les attributs dans un tableau `customAttributes`. Les attributs sont mis en correspondance par `attribute_code` et les attributs qui ne figurent pas dans la requête sont conservés.
* Envoyez une valeur vide pour supprimer un attribut.

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Le type GraphQL `ProductReview` comprend désormais `product_sku`, `product_name` et `product_url_key`. <!-- ACCS-2291 -->

* Les mutations GraphQL `subscribeProductAlertStock` et `subscribeProductAlertPrice` renvoient désormais une erreur lorsque les alertes de retour en stock ou de prix sont désactivées pour la boutique. <!-- ACCS-2450 -->

* Amélioration des performances des requêtes de commande GraphQL, telles que `customer.orders` et `guestOrder`, qui renvoient de nombreuses commandes ou de nombreux éléments. <!-- ACCS-2531 -->

* Correction d’un problème lié à l’enregistrement des noms d’affichage de site web, de magasin et de magasin contenant des caractères spéciaux. <!-- ACCS-2558 -->

* L’ajout d’un produit à un panier par le biais de l’API REST échoue désormais lorsque le produit n’est affecté à aucun site web.

* Correction d’un problème en raison duquel la modification de la catégorie racine d’un magasin renvoyait une erreur. <!-- PR #2196 (no ticket) -->

* Correction d’un problème en raison duquel l’enregistrement d’un lot avec de nombreuses options et sélections échouait. <!-- ACCS-2553 -->

* Correction d’un problème en raison duquel la suppression d’un produit configurable pouvait laisser des paniers avec des articles masqués et des quantités et des totaux incorrects, ce qui bloquait le passage en caisse. <!-- ACCS-2585, AC-20513 -->

* Amélioration de la suppression d’un produit entre guillemets négociables. <!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Décembre 2026 - #2 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 8 décembre 2026.

>[!BEGINSHADEBOX]

### Joindre des fichiers PDF aux e-mails personnalisés

Le point d’entrée REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) accepte désormais un tableau `attachments` facultatif, ce qui vous permet d’envoyer des fichiers, tels qu’une étiquette de retour, avec un e-mail. <!-- ACCS-2224 -->

1. Chargez le fichier avec les [points d’entrée de chargement prédéfinis](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads), en définissant `mediaResourceType` sur `CUSTOM_EMAIL_ATTACHMENT`.
1. Envoyez le `key` renvoyé par le chargement dans le tableau `attachments`, avec un `filename` facultatif à afficher au destinataire.

### Annuler les éléments de commande sélectionnés

Le nouveau point d’entrée REST [`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) annule les éléments de commande sélectionnés sans affecter le reste de la commande. <!-- ACCS-2379, ACCS-2380 -->

L&#39;annulation des articles sélectionnés n&#39;annule pas les paiements ou ne déclenche pas de webhooks d&#39;annulation de commande entière.

### Identification des articles du panier non enregistrés dans les Webhooks

Le collecteur de [totaux](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items) et les [webhooks de perception d’impôts](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) en cours de traitement utilisent désormais les clés de ligne de panier ajoutées dans [Adobe Commerce Webhooks 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes), de sorte que les applications puissent travailler avec les articles du panier avant de les enregistrer :

* Les totaux des payloads de webhook de collecteur (remises, frais personnalisés et prix des articles) incluent les `line_key` et `parent_line_key` de chaque article du panier.
* Les lignes de produit dans `oopQuote.items` de la payload webhook de collecte de taxes incluent le `line_key` de l’élément de panier correspondant. <!-- CEXT-7102, ACCS-2275 -->
* Dans les réponses de prix d&#39;article et de remise, faites référence à un article non enregistré par son `line_key`. Utilisez `line_key` au lieu de `item_id` dans une entrée `price_updates` ou répertoriez les clés de ligne dans `discount_item_id_array`.
* Les éléments du panier dans les payloads webhook du collecteur de totaux en cours de traitement incluent désormais `is_virtual`, qui inclut les éléments qui ne sont pas enregistrés. <!-- ACCS-2383 -->

### Marquer les frais d&#39;expédition comme indisponibles

Une réponse webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` peut désormais inclure un `error_message` pour un taux. Le storefront affiche l’opérateur avec le message et `available: false`. Les autres tarifs du transporteur demeurent disponibles. Pour masquer un taux sans message, continuez à utiliser `remove: true`. <!-- ACCS-2359 -->

### Rembourser les paiements hors traitement en ligne

Les modes de paiement hors traitement peuvent désormais afficher le bouton **[!UICONTROL Refund Online]** lorsque vous créez un avoir à partir d&#39;une facture. Pour l’afficher pour un mode de paiement, ajoutez `{"key": "allow_online_refunds", "value": "true"}` au `custom_config` du mode de paiement. <!-- ACCS-2200 -->

Le nouveau webhook synchrone `plugin.magento.out_of_process_payment_methods.api.refund_request.execute` envoie les détails du remboursement à votre application de paiement avant que Commerce enregistre l’avoir, y compris si le remboursement est en ligne ou hors ligne. Votre application peut refuser le remboursement ou renvoyer un `comment` que Commerce ajoute à l’avoir en tant que commentaire interne. Voir [Remboursements des paiements hors traitement](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds).

### Récupérer les produits comparés pour la création de commande d’administration

Les nouveaux [points d’entrée REST d’administration](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists) renvoient les produits comparés d’un client, de sorte qu’une page Créer une commande personnalisée créée avec [!DNL Admin UI SDK] peut les ajouter au panier.

* `GET /V1/customers/:customerId/compare-list/items` renvoie les produits de la liste de comparaison du client. <!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items` renvoie les produits récemment comparés du client. <!-- ACCS-2332 -->

Les mutations GraphQL `createCompareList`, `addProductsToCompareList` et `assignCompareListToCustomer` enregistrent désormais les produits récemment comparés pour les clients connectés, de sorte que ces produits apparaissent également dans la commande de création d’administration. <!-- ACCS-2333 -->

Cette fonctionnalité nécessite que vous [activiez les rapports](https://experienceleague.adobe.com/fr/docs/commerce-admin/config/general/reports). Accédez à [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options] et vérifiez les paramètres suivants :

* Définir **[!UICONTROL Enable Reports]** sur **[!UICONTROL Yes]**
* Définir **[!UICONTROL Enable "Add Product To Compare List" Report]** sur **[!UICONTROL Yes]**

### Définir des dates d’expiration pour les coupons individuels

Les règles de prix de panier qui utilisent un coupon spécifique peuvent désormais définir une date d’expiration de [pour chaque code de coupon](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates). <!-- CCSAAS-5883 -->

Pour utiliser les dates d’expiration des coupons, activez **[!UICONTROL Use individual coupon expiration dates]** dans la règle de prix du panier. Cette option est disponible pour les règles [!UICONTROL Specific Coupon] qui ne génèrent pas automatiquement de codes de coupon.

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* L’API REST d’adresse d’entreprise renvoie désormais `is_default` dans les réponses `GET` et l’accepte lorsque vous créez ou mettez à jour une adresse. <!-- USF-4552 -->

* La mutation GraphQL `addProductsToRequisitionList` confirme maintenant que la liste de demandes appartient au client avant d’ajouter des produits. <!-- CCSAAS-5854 -->

* Correction d’un problème en raison duquel l’API REST d’entreprise B2B tronquait les noms d’entreprise et les adresses postales lors du renvoi d’une réponse réussie. Les noms de société prennent désormais en charge jusqu’à 255 caractères. <!-- CCSAAS-5581 -->

* Correction d’un problème en raison duquel le déplacement d’une catégorie via l’API REST renvoyait un résultat positif, mais ne plaçait pas la catégorie à la bonne position. <!-- ACCS-2203 -->

* Correction d’un problème en raison duquel les erreurs de validation d’adresse, y compris les erreurs renvoyées par les webhooks de validation d’adresse, étaient remplacées par un message générique « L’enregistrement de l’adresse a échoué ». <!-- CEXT-7068 -->

* Correction d’un problème en raison duquel `company.addresses.items.custom_attributes` renvoyait un tableau vide dans les réponses de GraphQL. <!-- USF-4541 -->

* Correction d’un problème en raison duquel le rôle Utilisateur par défaut pour les sociétés nouvellement créées n’incluait pas l’autorisation d’afficher les adresses des sociétés. <!-- USF-4556 -->

* Correction d’un problème en raison duquel les clients ne pouvaient pas se connecter après qu’un utilisateur administrateur a terminé une session d’achats assistés par le vendeur. <!-- USF-4160 -->

* Correction d’un problème en raison duquel les liens de produit dans les e-mails de retour en stock et d’alerte de prix pouvaient utiliser la mauvaise URL. <!-- ACCS-2347 -->

* Correction d’un problème en raison duquel la modification ou la suppression d’un webhook dans le [!DNL Commerce Admin] pouvait échouer. <!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Décembre 2026 - #1 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 2 décembre 2026.

>[!BEGINSHADEBOX]

### Envoi de copies d’e-mails personnalisés

Le point d’entrée REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) accepte désormais les tableaux `ccEmails` et `bccEmails` facultatifs pour envoyer des copies d’un e-mail à d’autres destinataires. <!-- ACCS-2225 -->

### Nomination des sources d’inventaire via REST

Les nouveaux points d’entrée REST d’administration suivants fournissent des fonctionnalités de [nomination de la source](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination) et de disponibilité : <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources` et `PUT /V1/carts/:cartId/nominated-sources` lisent et définissent la source d’inventaire désignée pour chaque article de panier.
* `GET /V1/inventory/source-availability` renvoie la disponibilité par source pour un magasin.
* `GET /V1/inventory/stock-availability` renvoie la quantité vendable au niveau du stock pour un magasin.

### Réinitialiser les prix des articles de panier personnalisés

Vous pouvez désormais supprimer un [prix personnalisé](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) d’un article de panier sans supprimer ni ajouter à nouveau l’article. Définissez l’attribut d’extension `reset_custom_price` sur `true` dans une requête `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### Exclure les articles du panier des remises

Vous pouvez désormais exclure des articles de panier individuels des remises de règle de prix de panier en définissant l’attribut d’extension `apply_discounts` sur `false` dans les requêtes `POST /V1/carts/:quoteId/items` et `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2190 -->

### Récupérer les listes de souhaits des clients

Les nouveaux points d’entrée REST suivants vous permettent de récupérer les [listes de souhaits des clients](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists) : <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists` renvoie les listes de souhaits du client.
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items` renvoie les éléments d&#39;une liste de souhaits avec leurs options de produit enregistrées.

### Taxe sur les frais de douane

Les frais de douane renvoyés par le webhook `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` sont désormais envoyés au webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` sous la forme d’éléments avec le code `oope_custom_fee_<fee code>`, à des fins fiscales. <!-- ACCS-2274 -->

### Rechercher des événements et des webhooks dans l’administrateur

La disposition des pages **[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]) et **[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]) de [!DNL Commerce Admin] a été repensée et peut faire l’objet d’une recherche. Vous pouvez effectuer une recherche par nom de module, d’événement ou webhook, sélectionner un élément pour afficher son schéma de payload (noms et types de champs) dans un volet en regard de la liste, puis copier le schéma au format JSON. <!-- CEXT-6999 -->

### Appliquer les paramètres du carnet d&#39;adresses de l&#39;entreprise lors de l&#39;enregistrement du storefront

La mutation GraphQL [`createCompany`](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings) accepte désormais une entrée facultative `config` qui applique les paramètres du carnet d’adresses de la société (`address_book_enabled` et `custom_shipping_address_enabled`) lors de la création de la société. <!-- USF-4527 -->

Par défaut, cette option est désactivée. Pour l’activer, accédez à [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General] et définissez **[!UICONTROL Allow Company Configuration on Storefront Registration]** sur **Oui**. Ce champ s&#39;affiche uniquement lorsque **[!UICONTROL Allow Company Registration from the Storefront]** est défini sur **Oui**.

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Un paramètre facultatif est disponible pour réduire les appels répétés au webhook `collect_taxes`. Contactez votre responsable du succès client Adobe Commerce pour l’activer.

* La payload du webhook `collect_taxes` inclut désormais `is_virtual` pour chaque élément et un `parent_code` pour les éléments enfants des lots de prix dynamiques. <!-- CEXT-7035, CEXT-7049 -->

* Correction d’un problème en raison duquel la mutation GraphQL `addProductsToCart` pouvait renvoyer le prix d’origine des nouveaux articles au lieu des prix d’article renvoyés par le webhook. <!-- CEXT-7019 -->

* Correction d’un problème en raison duquel le webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` ne supprimait pas les taux fournis par les transporteurs d’expédition hors processus. <!-- ACCS-2251 -->

* Correction d’un problème en raison duquel les modifications apportées au webhook `observer.rma_save_before` n’étaient pas enregistrées via REST lors de l’utilisation d’attributs personnalisés. <!-- CCSAAS-5728 -->

* Correction d’un problème en raison duquel l’administrateur renvoyait une erreur 404 après la création d’un devis négociable. <!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Novembre 2026 - #2 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 18 novembre 2026.

>[!BEGINSHADEBOX]

### Examens de produits

[Des avis de produits](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews) sont désormais disponibles pour [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-2277, ACCS-432 -->

Les révisions de produits sont désactivées par défaut. Pour activer les révisions, accédez à [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews], décochez la case [!UICONTROL Use System Value] et définissez [!UICONTROL Enabled] sur **Oui**.

Utilisez la requête GraphQL [`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) pour récupérer les révisions et la mutation [`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review) pour créer des révisions.

### Attributs personnalisés

Cette version introduit plusieurs nouvelles fonctionnalités REST et GraphQL pour gérer les attributs personnalisés :

* **Avoirs**
  * Le point d’entrée REST `GET /V1/creditmemos` peut désormais filtrer les avoirs par valeurs d’attribut personnalisées. Utilisez le nom du champ `custom_attributes.<code>` dans les critères de recherche, par exemple `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`. <!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >Cette fonctionnalité est désactivée par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

* **Commandes**
  * Le nouveau point d’entrée REST `POST /V1/orders/:orderId/customAttributes` ajoute ou met à jour des attributs personnalisés sur une commande existante. <!-- ACCS-2137 -->
* **Renvoie**
  * Les autorisations de retour de marchandises (RMA) prennent désormais en charge les attributs personnalisés sur le retour lui-même, en plus des articles renvoyés. <!-- CEXT-6925 -->
    * Les points d’entrée REST `/V1/returns` enregistrent et renvoient `custom_attributes` lors du retour.
    * Le type GraphQL `Return` comprend un champ `custom_attributes`.
  * Lorsqu’un retour comporte un attribut personnalisé `return_address`, Commerce utilise cette adresse au lieu de l’adresse de retour configurée. Vous pouvez définir cet attribut via les points d’entrée REST `/V1/returns` ou le webhook `observer.rma_save_before`. <!-- ACCS-2184 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème en raison duquel l’enregistrement des paramètres d’intégration [!DNL AEM Assets] via le point d’entrée REST `PUT /V1/system/config` ne synchronisait pas les images du produit. <!-- ACCS-2282 -->

* Correction d’un problème en raison duquel le sélecteur de SKU de cadeau dans une règle de prix de panier Cadeau gratuit ne s’ouvrait pas lorsque plusieurs sources d’inventaire étaient activées. <!-- ACCS-2208 -->

* Correction d’un problème en raison duquel les acheteurs B2B ne pouvaient pas renvoyer les articles expédiés sur le storefront lorsque les produits étaient supprimés du catalogue partagé de leur entreprise. <!-- ACCS-2283, AC-19727 -->

* Correction d’un problème en raison duquel les clients recevaient un e-mail « Vous avez été lié à une entreprise » supplémentaire. <!-- ACCS-2292, ACCS-856 -->

* Les devis négociables et les modèles de devis incluent désormais un champ GraphQL `created_by` qui inclut le nom du vendeur et le nom de l&#39;acheteur. <!-- USF-4511 -->

* Correction d’un problème en raison duquel le point d’entrée REST `POST /V1/customers` renvoyait une erreur 400. <!-- CCSAAS-5786 -->

* L’enregistrement d’un client ne réenregistre plus les adresses inchangées. <!-- CCSAAS-5599 -->

* Correction d’un problème en raison duquel des commandes simultanées du même produit avec [!UICONTROL Manage Stock] désactivé pouvaient échouer. <!-- CCSAAS-5778, ACP2E-5457 -->

* Correction d’un problème en raison duquel le point d’entrée REST `POST /V1/invoice/:invoiceId/refund` renvoyait une erreur lorsque vous remboursiez la quantité totale facturée restante. <!-- CCSAAS-5794, AC-16056 -->

* Amélioration des performances du point d’entrée REST `GET /V1/products`. <!-- CCSAAS-4664 -->

* Les importations de CSV de produit prennent désormais en charge les URL d’image qui ne se terminent pas par une extension de nom de fichier. <!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Novembre 2026 - #1 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 10 novembre 2026.

>[!BEGINSHADEBOX]

### Application d’attributs personnalisés lors de l’ajout de produits au panier

Vous pouvez désormais appliquer des attributs personnalisés aux articles du panier avec la mutation [`addProductsToCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products) en spécifiant un tableau de paires clé/valeur dans le champ `CartItemInput.custom_attributes`. <!-- ACCS-1980 -->

### Modifier les attributs d&#39;article retourné

Le nouveau `observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) vous permet de lire un retour et ses éléments avant l’enregistrement du retour, puis de modifier les valeurs d’attribut. <!-- ACCS-2062 -->

* La payload inclut les éléments de retour lorsque l’enregistrement crée ou modifie des éléments, par exemple lorsqu’un retour est créé dans [!DNL Commerce Admin], via REST ou via la mutation GraphQL `requestReturn`.
* Le webhook s’exécute dans le cadre de l’enregistrement du retour. Si un webhook obligatoire échoue, le retour n’est pas enregistré.

### Exclure des articles des expéditions

Le nouveau `plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) vous permet d’exclure les articles de commande des nouveaux envois, tels que les articles exécutés par un tiers. <!-- ACCS-2088 -->

### Inclure les adresses de livraison

Les nouvelles commandes non virtuelles créées via les points d’entrée REST `POST /V1/orders` et `PUT /V1/orders/create` nécessitent désormais une [adresse de livraison](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders). Les requêtes sans adresse d’expédition renvoient une erreur HTTP 400. Cette modification empêche les commandes sans informations d’expédition de provoquer des échecs d’e-mail de commande. <!-- CCSAAS-5351 -->

Pour créer une commande sans adresse de livraison :

* Définissez `is_virtual` sur `1` lorsque la commande contient uniquement des produits numériques.
* Passez la commande à partir d’un panier à l’aide du point d’entrée `PUT /V1/carts/:cartId/order`.

### Récupérer [!DNL AEM Assets] images de catégorie

Les types GraphQL `CategoryInterface` et `CategoryTree` incluent désormais un champ [`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images) qui renvoie l’image de catégorie affectée à partir de [!DNL AEM Assets]. <!-- ACCS-2180 -->

### Récupérer les soldes créditeurs du magasin client

Le nouveau point d’entrée REST [`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) renvoie le solde de crédit de magasin d’un client. Ce point d’entrée nécessite l’autorisation [!UICONTROL Manage Store Credit Balances]. <!-- CCSAAS-5274 -->

### Récupérer les totaux des lignes de l&#39;article de facture

Le type GraphQL [`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) comprend désormais un champ `row_total` qui renvoie le sous-total de ligne stocké pour un élément de facture. <!-- USF-4460 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème en raison duquel [!DNL AEM Assets] images de produit étaient renvoyées sans rôles d’image dans les requêtes de produit GraphQL. Pour restaurer les rôles d’image des produits exportés avant ce correctif, [resynchronisez le flux de données de produit](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports). <!-- ACCS-2180 -->

* Correction d’un problème où les options de produit configurables, telles que la couleur ou la taille, étaient absentes des `selected_options` dans les réponses de commande GraphQL lorsque l’élément de commande contenait également des options personnalisées. <!-- CCSAAS-5722 -->

* Correction d’un problème où les règles du Carnet d’adresses d’entreprise s’appliquaient aux utilisateurs de l’entreprise sur les sites Web où les entreprises étaient désactivées. <!-- ACCS-2138 -->

* Correction d’un problème en raison duquel le point d’entrée REST `POST /V1/orders/:orderId/edit/start` renvoyait une erreur 404 lorsque vous modifiiez une commande avec une adresse de livraison modifiée. <!-- ACCS-2220 -->

* Correction d’un problème en raison duquel la mutation GraphQL `requestReturn` échouait lorsqu’un attribut personnalisé d’élément de retour facultatif était envoyé avec une valeur vide. <!-- CCSAAS-5628 -->

* Correction d&#39;un problème en raison duquel le traitement des stocks pouvait s&#39;arrêter lorsque des produits étaient supprimés après une action en masse [!UICONTROL Update attributes]. <!-- CCSAAS-5713 -->

* Correction d’un problème en raison duquel les e-mails de rappel de panier abandonnés pouvaient envoyer des e-mails de rappel supplémentaires. <!-- CCSAAS-5707 -->

* Correction d’un problème en raison duquel les e-mails d’alerte de prix et de retour en stock n’étaient pas envoyés. <!-- ACCS-2268 -->

* Correction d’un problème en raison duquel le webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` pouvait omettre `custom_attributes`. <!-- CEXT-6870, CEXT-6959 -->

* Correction d’un problème en raison duquel la mutation GraphQL `addProductsToCart` pouvait renvoyer une erreur lors de l’utilisation du collecteur de totaux hors processus . <!-- ACCS-2263, CEXT-6986 -->

* Correction d’un problème en raison duquel les requêtes et les mutations du panier GraphQL pouvaient renvoyer une erreur après la suppression d’un produit configurable d’un panier.<!-- CCSAAS-5721 -->

* Correction d’un problème en raison duquel l’enregistrement ou la récupération d’un client avec de nombreuses adresses enregistrées pouvait expirer. <!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Octobre 2026 - version #3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 28 octobre 2026.

>[!BEGINSHADEBOX]

### Ajout de variables personnalisées pour classer les e-mails de commentaires

Le `observer.email_order_comment_set_template_vars_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) est désormais disponible. Utilisez-le pour ajouter ou modifier des variables de modèle dans l’e-mail de commentaire de commande avant que l’e-mail ne soit rendu. <!-- ACCS-2087 -->

### Remboursement du crédit de magasin

Le point d’entrée REST [`POST /V1/creditmemo/refund`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit) accepte désormais un champ facultatif `extension_attributes.refund_to_store_credit_amount` qui rembourse tout ou partie d’un avoir au crédit de la boutique du client.<!-- ACCS-2068 -->

Deux [nouvelles autorisations de rôle d’administrateur](https://experienceleague.adobe.com/fr/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources) contrôlent l’accès au crédit de la boutique : <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### Envoyer des e-mails transactionnels

Vous pouvez désormais vous abonner aux événements suivants dans [!DNL Adobe I/O Events] et utiliser [!DNL App Builder] pour envoyer des e-mails transactionnels à partir d’une plateforme de messagerie tierce : <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` - Un client reçoit l’e-mail d’affectation de société. La payload comprend les détails de la société et du client.
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` - Les commandes sont marquées comme prêtes pour le retrait en magasin.
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` - Une commande fournisseur est rejetée.

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d&#39;un problème en raison duquel les nouvelles commandes, factures et expéditions pouvaient prendre plus de temps à apparaître dans les grilles de ventes [!DNL Commerce Admin]. <!-- ACCS-2122 -->

* Correction d&#39;un problème en raison duquel l&#39;enregistrement d&#39;un produit pouvait définir la quantité vendable de ses produits associés sur 0. <!-- ACCS-2139 -->

* Correction d’un problème où les produits sans affectation de catégorie pouvaient être ajoutés au panier via GraphQL sans les autorisations de catégorie appropriées. <!-- CCSAAS-5560 -->

* Correction d’un problème en raison duquel le déplacement d’une catégorie pouvait créer une catégorie en double. <!-- MDEE-1473 -->

* Correction d’un problème en raison duquel les points d’entrée REST `/V1/products/external-media` échouaient. <!-- ACCS-1776 -->

* Correction d’un problème en raison duquel le point d’entrée REST `PUT /V1/companyCredits/:id` renvoyait une erreur 400 lorsque le champ `credit_comment` n’était pas vide. Le commentaire est maintenant enregistré. <!-- ACCS-2141 -->

* Les abandons, avis et avertissements PHP n&#39;entraînent plus l&#39;échec des requêtes. Ces messages sont consignés et la requête est terminée. <!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Octobre 2026 - version #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 20 octobre 2026.

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### Gérer les régions de pays personnalisées

Les nouveaux [points d’entrée de l’API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions) permettent aux intégrations de gérer des régions personnalisées, telles que des États ou des provinces, pour les pays qui ne sont pas couverts par les données de région par défaut.

Les régions par défaut (système) ne peuvent pas être modifiées ni supprimées. Ces points d’entrée nécessitent l’autorisation [!UICONTROL Manage Country Regions]. <!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` - Répertoriez et recherchez les régions d&#39;un pays.
* `POST /V1/directory/countries/:countryId/regions` - Créez jusqu&#39;à 500 régions personnalisées dans une seule demande. Si la validation d’une région échoue, aucune région n’est créée.
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - Mettre à jour une région personnalisée.
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - Supprimez une région personnalisée.

### Abonnement aux événements d’adresse du client

Les intégrations peuvent désormais s’abonner aux événements suivants via [!DNL Adobe I/O Events] pour synchroniser les modifications apportées aux carnets d’adresses des clients enregistrés. Les adresses de passage en caisse des invités ne déclenchent pas ces événements. <!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` - Une adresse de client est supprimée.
* `observer.customer_address_save_commit_after` - Une adresse de client est créée ou mise à jour.

### Validation des fichiers chargés et importés

Vous pouvez désormais fournir une somme de contrôle SHA-256 facultative lorsque vous demandez une URL de chargement présignée. Envoyez la même valeur dans l’en-tête `x-amz-checksum-sha256` lorsque vous chargez le fichier. <!-- ACCS-1464 -->

* GraphQL - Spécifiez le champ `checksum_sha256` comme entrée de la mutation [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation).
* REST - Utilisez le nouveau point d’entrée [`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) avec le champ `checksumSha256`.

### Afficher les totaux des commandes sur une chaîne de modification de commande

Le type GraphQL `Customer` comprend désormais un champ `chain_totals(filter: CustomerChainTotalsFilterInput)` qui renvoie des totaux agrégés sur chaque commande dans une chaîne de modification de commande. Filtrez par n’importe quel numéro d’ordre de la chaîne avec `original_number`. Seule la condition `eq` est prise en charge. Ce champ utilise le même indicateur de fonctionnalité que le filtre de commande `original_number`, qui est désactivé par défaut. <!-- ACCS-1443 -->

[!DNL Commerce Admin] peut également afficher les totaux consolidés sur une chaîne de modification de commande dans la grille [!UICONTROL Order Chains] ([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains]) et dans un résumé [!UICONTROL Order Chain Totals] sur la vue des détails de la chaîne de commande.

Pour activer ces champs, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

### Vérifier la disponibilité au niveau des stocks

La nouvelle requête GraphQL [`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) renvoie la disponibilité au niveau du stock pour un maximum de 100 SKU. <!-- ACCS-2079 -->

>[!IMPORTANT]
>
>Cette version comprend des modifications apportées à la requête GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability).
>
>* Les champs `is_saleable` et `backorder_message` sont supprimés de `sourceAvailability`. Demandez-les plutôt à partir de la requête `stockAvailability`.

### Stock et quantité de flux de produits

Les flux de produits exportent désormais les paramètres de quantité d’inventaire et de panier par le biais de l’attribut de produit personnalisé `ac_inventory`, ainsi que la classe de taxe et l’attribut définis par le biais des attributs de produit personnalisés `ac_tax_class` et `ac_attribute_set`. <!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

Comme ces points d’entrée externes ont été modifiés, vous devez [resynchroniser manuellement le flux de données](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports).


### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème où les images de catégorie n’étaient pas renvoyées dans GraphQL lorsque [!DNL AEM Assets] était le propriétaire de la visualisation. <!-- ACCS-1943 -->

* Correction d’un problème en raison duquel la création d’une catégorie pouvait renvoyer une erreur lors de l’utilisation de [!DNL AEM Assets]. <!-- CCSAAS-5562 -->

* Correction d’un problème en raison duquel les e-mails de partage du registre des cadeaux n’étaient pas envoyés. <!-- CCSAAS-5312 -->

* Correction d’un problème en raison duquel la mutation GraphQL `placeOrder` pouvait renvoyer une erreur lors de la demande de titres de taxe d’expédition. <!-- CCSAAS-5569 -->

* Correction d’un problème en raison duquel la synchronisation des flux de produits pouvait s’arrêter lorsque les options d’attribut contenaient des libellés pour les magasins supprimés ou aucun libellé. <!-- ACCS-2097 -->

* Correction d’un problème en raison duquel la commande d’un panier créé via `PUT /V1/carts/:cartId/order` pouvait échouer après l’autorisation de paiement. <!-- ACCS-2091, PAY-6857 -->

* Correction d’un problème en raison duquel la création d’une commande à partir du panier d’un client dans le [!DNL Commerce Admin] pouvait modifier le total des autorisations de paiement et supprimer les adresses du panier du client. <!-- ACCS-2100 -->

* L’application ou la suppression d’une remise d’expédition via l’API REST lorsqu’une commande est en cours de placement dans le même panier renvoie désormais une erreur réutilisable. <!-- ACCS-2077 -->

* Les événements d’enregistrement de produit (`observer.catalog_product_save_commit_after` et `observer.catalog_product_save_after`) incluent désormais les produits actuels associés, de mise à niveau et de vente croisée lorsque des liens de produit sont ajoutés, mis à jour ou supprimés. <!-- ACCS-2049 -->

* Les points d’entrée REST `/V1/returns` enregistrent et renvoient désormais des attributs personnalisés. <!-- CCSAAS-5588 -->

* Correction d’un problème en raison duquel le champ `telephone` était obligatoire dans l’entrée GraphQL `CartAddressInput`, ce qui empêchait l’affichage des méthodes d’expédition lors du passage en caisse. <!-- ACCS-1944 -->

* Correction d’un problème où les prix spéciaux avec une période étaient exportés à l’aide du fuseau horaire par défaut au lieu du fuseau horaire du site web. <!-- ACCS-2101 -->

* Correction d’un problème en raison duquel les frais d’expédition et les taxes n’interagissaient pas correctement pour les commandes passées via GraphQL. <!-- ACCS-1995 -->

* Correction d’un problème en raison duquel l’activation de [!UICONTROL Company] et [!UICONTROL Shared Catalog] au niveau de la portée du site web échouait. <!-- ACCS-1999 -->

* Correction d’un problème en raison duquel certains produits configurables arrêtaient la synchronisation avec le catalogue lorsqu’un produit enfant avait une valeur vide pour un attribut configurable. <!-- ACCS-2107 -->

* Correction d&#39;un problème en raison duquel [!UICONTROL New Return] e-mails pouvaient être envoyés sans les éléments renvoyés répertoriés lorsque la condition, la résolution ou la raison d&#39;un élément n&#39;était pas définie. <!-- CCSAAS-5585 -->

* Correction d’un problème en raison duquel le chargement de la page [!UICONTROL Catalog] > [!UICONTROL Categories] dans le [!DNL Commerce Admin] échouait pour les magasins avec des attributs de catégorie qui n’ont aucun type d’entrée. <!-- CCSAAS-5582 -->

* Correction d’un problème en raison duquel la portée [!UICONTROL Global] ne pouvait pas être ouverte dans [!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]. <!-- CCSAAS-5583 -->

* Correction d’un problème en raison duquel les utilisateurs administrateurs non autorisés à modifier le prix ou le statut du produit ne pouvaient pas ouvrir la page [!UICONTROL Add Product]. <!-- CCSAAS-5584 -->

* Correction d’un problème en raison duquel le formulaire de taux de taxe ne s’ouvrait pas en mode multi-magasin. <!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Octobre 2026 - version #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 7 octobre 2026.

>[!BEGINSHADEBOX]

### Accédez aux détails de la société dans le webhook des taux d’expédition

La payload du webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` inclut désormais les attributs personnalisés `company_id` du panier et de la société. Les intégrations d’expédition [!DNL App Builder] peuvent donc déterminer l’éligibilité, comme la livraison gratuite, sans appeler [!DNL Commerce]. Mappez les champs `rateRequest.company` dans la configuration [!UICONTROL Hook Fields] du webhook. <!-- CCSAAS-5485 -->

### Gérer les règles de prix de catalogue dans REST

Les nouveaux [points d’entrée de l’API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules) permettent aux intégrations de gérer et de rechercher [les règles de prix de catalogue](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) par programmation. <!-- ACCS-1621 -->

Les points d’entrée suivants sont protégés par l’autorisation `Magento_CatalogRule::promo_catalog`, qui protège également l’écran Règle de prix du catalogue d’administration . Un accès de niveau administrateur ou intégration est requis pour utiliser ce point d’entrée.

* `GET /V1/catalogPriceRules/metadata` - Découvrez les actions de remise autorisées et les attributs de condition, ainsi que leurs opérateurs et sources de valeur.
* `GET /V1/catalogPriceRules/search` - Liste et règles de recherche avec les critères de recherche standard (filtres, tri, pagination).
* `GET /V1/catalogPriceRules/:ruleId` - Obtenez une règle, y compris son arborescence complète de conditions.
* `POST /V1/catalogPriceRules` - Créez une règle.
* `PUT /V1/catalogPriceRules/:ruleId` - Mettre à jour une règle. Envoyez uniquement les champs à modifier.
* `DELETE /V1/catalogPriceRules/:ruleId` - Supprimez une règle.

### Protection des chargements prédéfinis avec reCAPTCHA

Vous pouvez désormais exiger la validation de [!DNL Google reCAPTCHA] sur la mutation [`initiateUpload` de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload) pour protéger les chargements de fichiers présignés. Pour activer ce paramètre dans [!DNL Admin], accédez à [!UICONTROL **Activer pour le chargement présigné**] dans [!UICONTROL **Magasins**] > [!UICONTROL **Configuration**] > [!UICONTROL **Sécurité**] > [!UICONTROL **Storefront reCAPTCHA de Google**]. <!-- CCSAAS-5490 -->

### Créer des attributs personnalisés pour les retours avec REST

Les points d’entrée `/V1/returns` de l’API REST acceptent des éléments d’attributs de retour (RMA) personnalisés, de sorte que les intégrations back-end telles que les systèmes de gestion des commandes peuvent synchroniser les champs de retour sans utiliser l’API GraphQL storefront.

Définissez les valeurs d’attribut de fichier et d’image avec une clé du flux `/V1/media/initiate-upload` et `finish-upload`. <!-- CCSAAS-5502 -->

### Restreindre l’enregistrement d’une société invitée

Une nouvelle option de configuration vous permet d’empêcher les clients invités non authentifiés d’enregistrer une société sur le storefront via la mutation GraphQL `createCompany`.

Cette option n&#39;est pas disponible dans [!DNL Commerce Admin]. Pour l’activer, définissez l’indicateur de configuration `btob/company/restrict_guest_company_registration` sur `1` avec le point d’entrée de l’API REST [`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) :

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

Lorsqu’il est activé, [!DNL Commerce] bloque les appelants invités de la mutation `createCompany` et de la requête `isCompanyEmailAvailable`. <!-- ACCS-1823 -->

### Audit d’une commande via GraphQL

L’objet d’entrée GraphQL `CustomerOrdersFilterInput` prend désormais en charge un champ `original_number` qui vous permet de filtrer n’importe quel numéro de commande dans une chaîne de modification de commande. La réponse renvoie l’ordre d’origine et tous les ordres créés à partir des modifications suivantes sous la forme d’une chaîne unique, correspondant au filtre `order_original_id` dans REST. <!-- ACCS-1442 -->

Pour activer cette fonctionnalité, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

### Planifier des règles de prix de catalogue par date et heure

Vous pouvez désormais définir l’heure de la journée pour qu’une [règle de prix de catalogue](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) commence ou se termine dans le [!DNL Commerce Admin]. <!-- ACCS-1762 -->

### Appliquer des remises d’expédition personnalisées via l’API REST d’administration

Vous pouvez désormais appliquer une [remise d’expédition](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts) arbitraire à un panier par le biais de l’API REST d’administration, dans les cas qui ne correspondent pas à une règle de prix de panier.

Utilisez `POST /V1/carts/:cartId/shipping-discount` pour définir la remise. Un accès de niveau administrateur ou intégration est requis pour utiliser ce point d’entrée. <!-- ACCS-1156 -->

### Ajouter des articles de panier à un prix personnalisé

Vous pouvez désormais définir un prix personnalisé [&#x200B; pour un article de panier](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) en ajoutant l’attribut d’extension `custom_price` aux points d’entrée REST d’article de panier standard d’ajout ou de mise à jour (`POST /V1/carts/:cartId/items` et `PUT /V1/carts/:cartId/items/:itemId`). Vous devez fournir un jeton d’administration ou d’intégration pour définir un prix personnalisé. Les requêtes comportant un prix négatif ou un type de produit non pris en charge, tel qu&#39;un produit groupé avec une tarification dynamique, sont rejetées. <!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

Les points d’entrée `GET /V1/carts/:cartId` et `GET /V1/carts/:cartId/items` renvoient également la valeur `custom_price`.

### Isoler les paniers créés par l’administrateur des paniers storefront

Une fonctionnalité de souscription, désactivée par défaut, isole les paniers que les administrateurs et les intégrations peuvent créer via l’API REST à partir du panier storefront actif du client. Lorsqu’il est activé, `POST /V1/customers/:customerId/carts` crée toujours un panier inactif que l’administrateur et les appelants de l’intégration peuvent gérer via les points d’entrée REST de panier sans modifier le panier de l’acheteur. <!-- ACCS-1153 -->

Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

### Envoyer des e-mails transactionnels via des plateformes tierces

Les nouveaux événements vous permettent d’envoyer des e-mails transactionnels à partir d’une plateforme de messagerie tierce, telle que [!DNL Salesforce Marketing Cloud], via [!DNL App Builder]. Abonnement aux événements suivants via [!DNL Adobe I/O Events] : <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` - Un solde de crédit de magasin est enregistré. Ajoutez une règle d’abonnement où `notify_by_email` est égal à `1` pour recevoir un événement par e-mail de notification de crédit de magasin.
* `observer.giftcard_item_email_send_after` - Un e-mail de carte cadeau est envoyé pour un article de commande. La payload inclut tous les codes de carte cadeau pour l’article.
* `plugin.customer.api.account_management.activate` - Un client confirme son compte.
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` - Un devis négociable est refusé.

### Limites d’API en bloc

L’API [Bulk](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints) applique désormais un nombre maximal d’entités par requête. Les requêtes qui dépassent la limite renvoient une erreur. Le champ [!UICONTROL Maximum Entities Per Bulk Request] non configurable dans la [Référence de configuration](https://experienceleague.adobe.com/fr/docs/commerce-admin/config/general/bulk-api) affiche la limite. Pour plus d’informations, voir [Sécurité de l’API](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints). <!-- ACCS-703 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Le [!DNL Commerce Admin] affiche désormais un avertissement lorsque vous créez ou modifiez un webhook qui inclut l’en-tête `X-OW-EXTRA-LOGGING` de Adobe I/O Runtime défini sur `on`. L’en-tête est destiné au débogage et n’est pas recommandé en production. <!-- CCSAAS-5486 -->

* Les fichiers téléchargés via les URL de téléchargement S3 prédéfinies comportent désormais des analyses supplémentaires à la recherche de programmes malveillants. <!-- ACCS-1463 -->

* Correction d’un problème en raison duquel la quantité vendable pouvait être sous-déclarée pour les produits, ce qui pouvait bloquer incorrectement les contrôles de stock d’ajouts au panier, de REST et de GraphQL. <!-- ACCS-1908 -->

* Correction d’un problème en raison duquel la grille de clients [!DNL Commerce Admin] affichait des lignes en double pour les clients B2B qui appartenaient à une entreprise. <!-- ACCS-1143 -->

* Correction d’un problème en raison duquel l’enregistrement de la configuration d’intégration [!DNL AEM Assets] n’enregistrait pas le client. <!-- ACAP-1317 -->

* Correction d’un problème en raison duquel un prix spécial pouvait dépasser sa date d’expiration. <!-- CCSAAS-5499 -->

* Correction d&#39;un problème en raison duquel le chargement de la grille [!UICONTROL Return Items] échouait pour un retour en attente. <!-- CCSAAS-5514 -->

* Correction d’un problème en raison duquel la demande de prix ou de totaux de panier pouvait renvoyer une erreur lorsque le panier contenait un article en rupture de stock. <!-- CEXT-6776 -->

* Correction d&#39;un problème en raison duquel le client d&#39;inventaire pouvait surcharger la file d&#39;attente de messages lors de la recherche d&#39;un SKU manquant. <!-- ACCS-1976 -->

* La requête GraphQL `customerDownloadableProducts` renvoie désormais des métadonnées de fichier pour les produits téléchargeables configurés avec une URL externe, de sorte que les storefronts puissent déterminer le type de fichier et s’il faut ouvrir ou télécharger la ressource. <!-- ACCS-1735 -->

* La requête GraphQL `sourceAvailability` applique désormais les autorisations de catégorie et de catalogue partagé B2B, de sorte que les acheteurs ne reçoivent le stock par source que pour les produits qu’ils sont autorisés à voir. <!-- ACCS-1888 -->

* Correction d’un problème en raison duquel les clients ne pouvaient pas définir de mot de passe à partir du lien de l’e-mail de bienvenue et les nouveaux clients n’apparaissaient pas dans la grille des clients [!DNL Commerce Admin]. <!-- ACCS-1979 -->

* Correction d’un problème en raison duquel les commandes modifiées via l’API REST de modification de commande pouvaient enregistrer des articles au mauvais prix. <!-- ACCS-1982 -->

* Correction d’un problème en raison duquel les produits supprimés du catalogue partagé d’une entreprise restaient visibles sur le storefront et étaient silencieusement supprimés du panier. <!-- CCSAAS-5544 -->

* Correction d’un problème en raison duquel un produit de catalogue partagé dans une catégorie refusée au groupe de clients s’affichait sur le storefront mais ne pouvait pas être ajouté au panier. Une autorisation de refus de catégorie est désormais prioritaire sur l’appartenance au catalogue partagé. <!-- CCSAAS-5549 -->

* Correction d’un problème en raison duquel le fait de passer une commande via GraphQL pouvait renvoyer une erreur lorsqu’un élément de taxe d’expédition n’avait pas de titre. <!-- CCSAAS-5552 -->

* Correction d’un problème en raison duquel le point d’entrée REST `GET /V1/customers/:customerId/companyRoles` renvoyait des autorisations vides pour un administrateur d’entreprise. <!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Septembre 2026 - #2 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été ajoutés aux environnements de production le 22 septembre 2026.

>[!BEGINSHADEBOX]

### Joindre des fichiers et des images aux demandes de retour

Les clients peuvent désormais charger des fichiers et des images lors de l’envoi d’une demande de retour via la mutation GraphQL storefront [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment). Utilisez la mutation [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation) pour charger le fichier, puis affectez la clé renvoyée à un attribut personnalisé d’élément renvoyé. <!-- CCSAAS-5410 -->

### Contrôle de l&#39;apparence de la source d&#39;inventaire

Chaque source d’inventaire comprend désormais un bouton bascule [!UICONTROL **Visible sur Storefront**] sur la [page de modification de la source](https://experienceleague.adobe.com/fr/docs/commerce-admin/inventory/sources/sources-add) dans [!DNL Commerce Admin] ([!UICONTROL **Magasins**] > [!UICONTROL **Inventaire**] > [!UICONTROL **Sources**]). La requête GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) renvoie des informations de stock uniquement pour les sources que vous marquez comme visibles. Les sources sont masquées par défaut. <!-- ACCS-1645 -->

### Guider les expéditions multi-sources

Lorsqu&#39;une commande contient des articles nominés pour différentes sources d&#39;inventaire, la page [!DNL Commerce Admin] [!UICONTROL **Sélection Source**] vous guide désormais automatiquement dans la sélection de la source appropriée pour chaque article. <!-- ACCS-1832 -->

### Requête sur les détails de disponibilité de la source pour le storefront

La requête GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) renvoie désormais des informations supplémentaires pour les storefronts :

* Chaque source inclut son indicateur `name` et un indicateur `is_pickup_location_active`, de sorte que les storefronts puissent afficher les noms des sources et identifier les emplacements de retrait actifs en magasin. <!-- ACCS-1614 -->

* Le type `SourceAvailability` comprend désormais `is_saleable` et `backorder_message` champs, de sorte que les storefronts peuvent obtenir [!UICONTROL Add to Cart] sur la véritable vendabilité plutôt que sur le stock physique. <!-- ACCS-1858 -->

### Récupération des autorisations client

Un nouveau point d’entrée REST [!DNL Commerce] (`GET /V1/customers/:customerId/companyRoles`) renvoie tous les rôles et autorisations d’entreprise attribués à un client. Le type GraphQL `CompanyBasicInfo` inclut désormais également les données `role_id`, `role_name` et d’autorisation, de sorte que les intégrations puissent récupérer les affectations de rôle de société d’un utilisateur ou d’une utilisatrice sur tous les comptes associés dans une seule requête. <!-- ACCS-1617 -->

### S’abonner à un webhook d’enregistrement de facture

Le webhook `observer.sales_order_invoice_save_after` permet d’exécuter la logique après l’enregistrement d’une facture. <!-- CEXT-6706 -->

### Afficher les informations sur la source nominée

Lorsqu&#39;une commande contient des articles avec une origine de stock désignée, le [!DNL Commerce Admin] les étiquette désormais sur la page d&#39;affichage de la commande et dans l&#39;écran de sélection de l&#39;origine de l&#39;expédition, de sorte que les commerçants puissent exécuter les commandes à partir de l&#39;origine appropriée. <!-- ACCS-941 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Chargement du prix au niveau du panier et du passage en caisse optimisé pour éviter les problèmes liés à un grand nombre de catalogues partagés. <!-- ACCS-1150 -->

* Correction d’un problème en raison duquel les modifications d’attribut de fichier n’étaient pas respectées. <!-- CCSAAS-5395 -->

* Correction d’un problème où les données de remplacement de produit pouvaient être incohérentes. <!-- ACCS-1844 -->

* Correction d’un problème où les requêtes simultanées d’API REST pouvaient entraîner par intermittence une erreur 401. <!-- CCSAAS-5417 -->

* Correction d’un problème en raison duquel la date de début ou de fin d’une règle de prix de panier pouvait fonctionner de manière inattendue lorsqu’aucune heure explicite n’était définie. <!-- ACCS-1856 -->

* Correction d’un problème en raison duquel une règle de prix de panier acceptait des dates de début ou de fin inexistantes. <!-- ACCS-1902 -->

* Correction d’un problème qui empêchait l’enregistrement de votre configuration [!UICONTROL Catalog]. <!-- CCSAAS-5436 -->

* Correction d’un problème qui pouvait se produire lors de requêtes simultanées à l’API d’importation (`POST /V1/import/json`). <!-- ACCS-1053 -->

* Correction d’un problème en raison duquel la quantité vendable pouvait sur-déclarer la disponibilité des produits avec une source d’inventaire désignée. <!-- ACCS-1103 -->

* Correction d&#39;un problème en raison duquel l&#39;API Order Comment (`POST /V1/orders/{id}/comments`) ne respectait pas l&#39;insensibilité à la casse. <!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Septembre 2026 - #1 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés en production le 8 septembre 2026.

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service mise à jour vers la version 2.4.9

[!DNL Adobe Commerce as a Cloud Service] contient désormais toutes les modifications de la version 2.4.9 de [!DNL Adobe Commerce].

Pour plus d’informations, consultez les [notes de mise à jour d’Adobe Commerce 2.4.9](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/notes/adobe-commerce/2-4-9).

### Synchroniser les configurations de sandbox et de production via l’API REST

Les nouveaux points d’entrée de l’API REST [`GET` et `PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) permettent aux intégrations de lire et de mettre à jour les valeurs de configuration système de Commerce, notamment :

* Informations sur le magasin
* Paramètres d’expédition et de taxe
* Paramètres du mode de paiement
* Paramètres B2B et d’entreprise

Ces points d’entrée permettent aux administrateurs de synchroniser la configuration entre les environnements par programmation au lieu de reconfigurer manuellement le [!DNL Commerce Admin]. L’exécution de `GET /V1/system/config` sur votre environnement de sandbox, puis de `PUT /V1/system/config` avec la configuration de sandbox récupérée précédemment, vous permet de synchroniser les modifications de configuration du sandbox avec la production. <!-- ACCS-607, CCSAAS-5346 -->

### Demander la disponibilité de l’inventaire via GraphQL

Une nouvelle requête GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) renvoie la disponibilité du stock par source pour un ou plusieurs SKU, de sorte que les vitrines telles que les pages de produits et de catégories puissent afficher des informations de stock précises pour chaque source d’inventaire.

[Activer La Disponibilité **Par Source**](https://experienceleague.adobe.com/fr/docs/commerce-admin/inventory/configuration/global-options). <!-- ACCS-933 -->

### Lire les paramètres de liste de souhaits et de partage de compte persistants via GraphQL

La requête GraphQL [`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) renvoie désormais les valeurs de configuration `persistent_enabled`, `persistent_shopping_cart`, `persistent_options_wishlist` et `share_customer_accounts_scope`, de sorte que les storefronts puissent accéder aux paramètres persistants du panier et de la liste de souhaits du commerçant sans contacter l’assistance. <!-- USF-4051 -->

### Rechercher des commandes client par produit, SKU ou ID de commande

L’entrée GraphQL [`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) prend désormais en charge un champ facultatif `search` qui correspond au numéro de commande, au SKU de l’élément ou au nom de l’élément, combiné à tout autre filtre que vous fournissez. <!-- USF-4290 -->

### Mettre à jour et supprimer des modèles d’e-mail personnalisés via l’API

Les nouveaux points d’entrée de modèle d’e-mail `PUT` et `DELETE` [personnalisé](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) permettent aux intégrations de mettre à jour et de supprimer des modèles d’e-mail personnalisés. <!-- CCSAAS-5091 -->

### Affichage des groupes d’options et des identifiants de produit via l’API REST

L’appel REST `GET /V1/products/:sku/options` renvoie désormais `group` et `option_uids` champs pour chaque option, correspondant aux identifiants déjà disponibles via GraphQL. <!-- ACCS-1370 -->

### Nouveaux événements de catalogue partagé

Vous pouvez désormais vous abonner aux événements de catalogue partagé suivants à l’aide de [!DNL Adobe I/O Events]:<!-- ACCS-1532 -->

* Affectation de catégorie (`observer.shared_catalog_assign_categories`)
* Annulation de l&#39;affectation d&#39;une catégorie (`observer.shared_catalog_unassign_categories`)
* Affectation d&#39;entreprise (`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* Annulation de l&#39;affectation de l&#39;entreprise (`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* Annulation de l’affectation de tous les par l’entreprise (`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* Enregistrement de catalogue partagé (`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* Suppression du catalogue partagé (`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### Utiliser les adresses de la société pour les commandes fournisseur, les devis et les retours

Les carnets d’adresses d’entreprise s’intègrent désormais à d’autres workflows B2B. Les entreprises qui utilisent un carnet d’adresses partagé voient des adresses d’entreprise cohérentes dans :

* Commandes fournisseur
* Achat instantané
* Registre des cadeaux
* Réorganiser
* Retours et RMA
* Factures
* Expéditions
* Avoirs
* Devis négociables
* Modèles de devis

Pour plus d’informations, notamment sur les mutations de GraphQL et les points d’entrée REST, consultez le [Journal des modifications du package B2B de compatibilité Storefront](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20).

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### Masquer les images des affichages de boutique dans [!DNL AEM Assets]

L&#39;intégration [!DNL AEM Assets] prend désormais en charge un paramètre `hiddenStoreViews`, de sorte que les images importées peuvent être définies comme masquées sur des vues de magasin spécifiques. Cela vous permet d’afficher différentes images de produits sur différentes vitrines régionales ou démographiques. <!-- ACAP-1308 -->

### Intégrer des comptes PayPal à la portée du site web

Les commerçants peuvent désormais intégrer en libre-service un autre compte PayPal à la portée du site web directement à partir de [!DNL Commerce Admin]. La page d&#39;accueil des services de paiement comprend désormais un bouton **Connecter un compte PayPal différent pour un site Web** qui redirige vers la page de configuration d&#39;administration pour les modes de paiement. Voir [Connecter un compte PayPal différent pour un site Web](https://experienceleague.adobe.com/fr/docs/commerce/payment-services/configure/connect-website-account) pour plus d&#39;informations. <!-- PAY-6961 -->

### Règles de prix de panier cadeau gratuites

La règle de prix [**Cadeau gratuit**](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift) est désormais disponible dans [!DNL Commerce Admin] pour les storefronts.
<!-- AC-17678 -->

Cette règle vous permet d’ajouter un produit cadeau gratuit au panier lorsque les conditions de la règle sont remplies. Lorsqu’une règle nécessite un choix, les acheteurs peuvent sélectionner un SKU de cadeau à l’aide de la nouvelle mutation GraphQL [`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift), qui prend en charge les produits de cadeau configurables et groupés.

### Planifier des règles de prix de panier par date et heure

Vous pouvez maintenant définir l’heure à laquelle vous souhaitez qu’une [règle de prix de panier](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information) commence ou se termine dans le [!DNL Commerce Admin]. La grille Règles de prix du panier affiche les heures planifiées et l’API REST honore une heure envoyée le `from_date` et le `to_date` au lieu de définir la règle sur minuit. <!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### Enregistrer les modifications de commande dans l’historique des commandes

>[!IMPORTANT]
>
>Cette fonctionnalité est désactivée par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

Lorsqu’une commande est modifiée, Commerce peut désormais ajouter un commentaire lisible par l’utilisateur à l’historique de la nouvelle commande qui résume ce qui a changé par rapport à la commande qu’elle a remplacée. <!-- ACCS-1157 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème qui pouvait se produire lorsque des commandes d’invités étaient passées à l’aide de l’e-mail d’un client enregistré. <!-- CCSAAS-5313 -->

* Correction d’un problème en raison duquel des exécutions d’exportation de données répétées pouvaient entraîner des problèmes de ressources. <!-- CCSAAS-5275 -->

* Correction d’un problème de secours lié aux libellés de la galerie de médias GraphQL dans l’intégration [!DNL AEM Assets]. <!-- ACAP-1308 -->

* Correction d’un problème lié aux paramètres de SDK [!DNL PayPal] qui pouvait affecter le rendu de passage en caisse. <!-- PAY-6961 -->

* Correction d’un problème en raison duquel des méthodes de paiement [!DNL Payment Services] non prises en charge pouvaient apparaître au passage en caisse. <!-- PAY-6976 -->

* Correction d’un problème en raison duquel les payloads d’événement avec des champs évalués par tableau, tels que les événements d’affectation de catégorie de catalogue partagée et d’entreprise, pouvaient contenir des objets vides au lieu des données attendues. <!-- CEXT-6554 -->

* Correction d’un problème en raison duquel la configuration de plusieurs attributs de client ou d’adresse de client pouvant faire l’objet de recherches pouvait entraîner des erreurs d’affichage. La grille des clients vous avertit désormais lorsque vous atteignez la limite. <!-- CCSAAS-5303 -->

* Correction d’un problème en raison duquel les URL des images de catégorie étaient rompues dans le flux d’exportation des données de catégorie. <!-- ACCS-1571 -->

* Correction d’un problème en raison duquel l’affectation ou l’annulation de l’affectation simultanée de produits dans différents catalogues partagés pouvait échouer par intermittence. <!-- CCSAAS-5287 -->

* Si vous définissez **Utiliser dans les options de recherche** sur Non, l&#39;attribut reste visible sous la forme d&#39;une colonne de grille, mais n&#39;est pas pris en compte dans la limite de 16 colonnes. <!-- CCSAAS-5370 -->

* Correction d’un problème qui pouvait avoir un impact sur la navigation de l’administrateur. <!-- CCSAAS-5232 -->

* Correction d’un problème en raison duquel les paniers vides pouvaient signaler des totaux non nuls. <!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## Août 2026 - #1 de mise à jour

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés en production le 12 août 2026.

>[!BEGINSHADEBOX]

### Abonnement à un événement pour les paiements de factures

Un nouvel événement `observer.sales_order_invoice_pay` est émis lorsqu&#39;un paiement de facture est enregistré, de sorte que les intégrations peuvent s&#39;abonner à l&#39;événement au lieu d&#39;interroger les modifications de statut de facture. <!-- CEXT-5983 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème en raison duquel la récupération des sociétés affectées d’un client via GraphQL pouvait être lente. <!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## Juillet 2026

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Les éléments suivants sont disponibles sur les environnements de production à compter du 28 juillet 2026.

>[!BEGINSHADEBOX]

### Modifier les commandes avec REST

>[!IMPORTANT]
>
>Cette fonctionnalité est désactivée par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

Les nouveaux points d’entrée [de l’API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) répliquent la fonctionnalité [!DNL Commerce Admin] [!UICONTROL **Modifier l’ordre**], ce qui permet aux intégrations de modifier un ordre par programmation :

| Méthode | Point d’entrée | Description |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | Copiez la commande dans un nouveau panier modifiable et renvoyez l’ID de panier. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | Envoyez le panier modifié comme nouvelle commande et annulez la commande d’origine. |

Après avoir appelé `edit/start`, modifiez le panier renvoyé en utilisant les points d’entrée REST de panier standard, puis appelez `edit/submit`. La nouvelle commande hérite du mode de paiement de la commande d’origine, à moins que vous ne la remplaciez par le panier. Elle est créée en tant que remplacement lié de l’original annulé. Les deux points d’entrée nécessitent la ressource ACL `Magento_Sales::actions_edit`. <!-- ACCS-1284 -->

### Filtrer les commandes et les factures par société

Les points d’entrée `GET /V1/orders` et `GET /V1/invoices` de l’API REST prennent désormais en charge le filtrage par `company_id` et `company_name`, ce qui permet aux intégrations B2B de récupérer les commandes ou les factures d’une entreprise spécifique dans une seule requête. <!-- ACCS-1111, CCSAAS-5076 -->

### Importer plus de codes de coupon par fichier

La limite d’importation de coupons en bloc par fichier peut être ajustée en contactant votre responsable du succès client Adobe Commerce ou en créant un ticket d’assistance. <!-- CCSAAS-5176 -->

### Gérer les modèles d’e-mail personnalisés via l’API

Les nouveaux points d’entrée d’API REST suivants permettent aux intégrations de répertorier, de récupérer et de créer [des modèles d’e-mail personnalisés](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) :

| Méthode | Point d’entrée | Description |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | Répertoriez vos modèles d’e-mail personnalisés, en renvoyant l’identifiant, le code, l’objet et le type de chaque modèle. |
| `GET` | `/V1/custom-email/templates/{id}` | Récupérer un modèle unique, y compris son corps et ses styles |
| `POST` | `/V1/custom-email/templates` | Créez un modèle d’e-mail personnalisé et renvoyez son identifiant attribué par le serveur. |

Utilisez un ID de modèle renvoyé avec le point d’entrée `POST /V1/custom-email/send` au lieu de rechercher l’ID manuellement.

Tous les points d’entrée `custom-email` nécessitent l’accès à la ressource `Marketing > Communications > Email template` [role](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources). <!-- CCSAAS-5089, CCSAAS-5090 -->

### Gérer la séquence de commandes complète via l’API REST

>[!IMPORTANT]
>
>Cette fonctionnalité est expérimentale et doit être activée en contactant votre responsable du succès client Adobe Commerce ou en créant un ticket d’assistance.

Les nouveaux points d’entrée [`orderChain` de l’API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) permettent aux intégrations de modifier un ordre à l’aide de son identifiant et de résoudre automatiquement la chaîne complète des ordres modifiés :

| Méthode | Point d’entrée | Description |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | Créez une facture pour la commande, en résolvant les articles sur la facture dans la chaîne de commande. |
| `POST` | `/V1/orderChain/{id}/cancel` | Annule la commande courante dans la chaîne. |
| `POST` | `/V1/orderChain/{id}/hold` | Mettre la commande en attente. |
| `POST` | `/V1/orderChain/{id}/unhold` | Supprimez le blocage de la commande. |
| `POST` | `/V1/orderChain/{id}/emails` | Envoyez une notification électronique de commande. |
| `POST` | `/V1/orderChain/{id}/comments` | Ajoutez un commentaire à la commande. |
| `GET` | `/V1/orderChain/{id}/comments` | Récupérez les commentaires de commande. |
| `GET` | `/V1/orderChain/{id}/statuses` | Récupérez le statut actuel de la commande. |

Les points d’entrée `GET` qui prennent en charge le filtrage des factures, des expéditions, des avoirs et des retours prennent désormais en charge le filtrage par `order_original_id`. Le filtrage par `order_original_id` renvoie des détails sur l’ensemble de la chaîne de commande, et pas seulement sur une seule commande. Un exemple de point d’entrée qui prend en charge cette fonctionnalité est `GET /V1/invoices`. <!-- ACCS-1004, ACCS-1005 -->

### Rechercher les valeurs d’attribut personnalisées dans la grille de commande

>[!IMPORTANT]
>
>Cette fonctionnalité est désactivée par défaut. Pour l’activer, contactez votre responsable du succès client Adobe Commerce ou créez un ticket d’assistance.

Les commerçants peuvent désormais filtrer la grille de commande [!DNL Commerce Admin] en fonction des valeurs stockées dans les attributs personnalisés de commande. Un filtre [!UICONTROL **Attributs personnalisés**] est disponible dans la ligne de filtre de grille d&#39;ordre.<!-- ACCS-923 -->

### Définir une source d’inventaire désignée pour les articles du panier

La nouvelle mutation GraphQL `setNominatedSourceOnCartItems` affecte une source d&#39;inventaire spécifique aux articles du panier, prenant en charge des scénarios tels que le retrait en magasin (BOPIS) et l&#39;expédition en magasin. La mutation accepte un `cart_id` et une liste d’éléments, chacun avec un `cart_item_uid` et un `source_code`, et renvoie un `rejected_items` avec un code d’erreur structuré : `UNKNOWN_SOURCE`, `SOURCE_DISABLED`, `NOT_ENOUGH_QTY` ou `SKU_SOURCE_CONFLICT`. Chaque SKU d’un panier est résolu sur une source nommée unique et la transmission d’une valeur `source_code` nulle ou vide efface la nomination. <!-- ACCS-932 -->

### Abonnement à un événement pour les paniers correspondant aux règles de rappel

Un nouvel événement `observer.reminder_matched_carts` est émis une fois que les règles de rappel par e-mail ont exécuté leur logique de correspondance, transportant des informations sur les paniers correspondants. Les intégrations peuvent s’abonner à cet événement et transférer les données vers un système externe, tel qu’une plateforme marketing, au lieu de compter sur les e-mails de rappel natifs. <!-- CCSAAS-5173 -->

### Supprimer les e-mails transactionnels par zone ou modèle

Une nouvelle configuration [Suppression d’e-mails](https://experienceleague.adobe.com/fr/docs/commerce-admin/config/services/email-suppression) ([!UICONTROL **Magasins**] > [!UICONTROL **Configuration**] > [!UICONTROL **Adobe Services**] > [!UICONTROL **Suppression d’e-mails**]) permet aux administrateurs d’arrêter de manière sélective [!DNL Commerce] l’envoi d’e-mails transactionnels. Vous pouvez supprimer des e-mails par domaine fonctionnel (compte client, Order Management, retours, passage en caisse, marketing ou B2B) ou par une liste exacte d’identifiants de modèle.<!-- ACCS-1025 -->

### Afficher l’historique des modifications de commande dans Admin

La page des détails de la commande [!DNL Commerce Admin] affiche désormais la séquence de modification complète d&#39;une commande qui inclut la commande d&#39;origine et toutes les commandes enfants créées lors des modifications ultérieures. Les commerçants peuvent naviguer entre les commandes, activer/désactiver la visibilité des commandes annulées et accéder à toutes les factures, expéditions, avoirs et commentaires de commande associés depuis la vue de séquence.<!-- ACCS-968 -->

>[!NOTE]
>
>Pour activer cette fonctionnalité, contactez votre responsable du succès client Adobe Commerce.

### Afficher les ressources synchronisées dans [!DNL AEM Assets]

L’intégration [!DNL AEM Assets] inclut désormais une page [!UICONTROL **État de synchronisation**] ([!UICONTROL **Magasins**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **État de synchronisation**]) avec une vue de liste centrée sur les ressources de toutes les ressources synchronisées, y compris le filtrage, les colonnes triables telles que la date de la dernière synchronisation et les détails d’erreur pour les synchronisations ayant échoué.<!-- ACAP-1246 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Les catalogues partagés volumineux sont désormais plus faciles à gérer dans l’administration, avec des temps de chargement améliorés et une probabilité réduite de dépassements de délai. <!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* Correction d&#39;un échec de création d&#39;expédition qui se produisait lors de la création d&#39;expéditions pour des commandes contenant des produits configurables. <!-- ACCS-1095 -->

* Correction d’un problème dans [!DNL Commerce Admin] en raison duquel le menu de navigation de gauche pouvait disparaître. <!-- ACCS-1035 -->

* Amélioration des performances d’affectation et d’annulation d’affectation dans les catalogues partagés. <!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* Amélioration des performances de l’intégration [!DNL AEM Assets]. <!-- ACAP-1242 -->

* Correction d’une erreur qui pouvait se produire lors de l’ajout d’un SKU de produit simple à un produit configurable dans le [!DNL Commerce Admin]. <!-- ACCS-1132 -->

* Correction d’un problème en raison duquel la file d’attente de messages pouvait arrêter le traitement de nouveaux messages lorsqu’elle accumulait trop d’enregistrements obsolètes. <!-- ACCS-1292 -->

* Correction d’un problème en raison duquel la création de la commande d’administration échouait avec une erreur « SKU non disponible dans le catalogue partagé ». <!-- ACCS-1318 -->

* Correction d’un blocage qui se produisait lors de la création ou de la modification de produits groupés. <!-- CCSAAS-5211 -->

* Correction d&#39;un problème en raison duquel le placement de la commande ne réservait pas le stock à la source désignée pour les articles utilisant le retrait en magasin ou l&#39;expédition en magasin. <!-- ACCS-1374 -->

* Les frais personnalisés obsolètes sont désormais effacés de la réponse à la requête de panier. <!-- ACCS-1400 -->

* Correction d’un problème dans l’intégration [!DNL AEM Assets] en raison duquel les attributs de rôle de ressource de produit perdaient des données de paramètres régionaux lors de l’exportation du catalogue. <!-- ACCS-1401 -->

* Amélioration de l&#39;avertissement reçu lors de l&#39;enregistrement d&#39;une intégration indiquant que [!DNL Dynamic Media] n&#39;est pas activé. <!-- ACAP-1298 -->

* Les champs Nom de l’événement et Alias sont désormais validés pour être en minuscules lorsque vous vous abonnez à un événement. <!-- CEXT-6164 -->

* Les modèles de règles d’expression régulière Webhook sont désormais validés lorsque vous enregistrez un webhook conditionnel. <!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## Juin 2026 - version #1

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Les éléments suivants ont été publiés dans les environnements de production le 4 juin 2026.

>[!BEGINSHADEBOX]

### Ajout et modification de codes de coupon personnalisés dans Admin

Les commerçants peuvent désormais [créer et modifier des codes de coupon personnalisés](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes) directement à partir de [!DNL Commerce Admin] sur les règles de prix de panier manuelles. Un nouveau bouton [!UICONTROL **Ajouter un coupon personnalisé**] est disponible dans la section [!UICONTROL **Gérer les codes coupon**] lors de la modification d’une règle de prix de panier. <!-- CCSAAS-4508 -->

### Suivi des expéditions à l&#39;aide de transporteurs par défaut et personnalisés

Le suivi des commandes est désormais fiable pour les transporteurs d’expédition par défaut et personnalisés dans [!DNL Commerce Admin], ce qui aide les commerçants à offrir des expériences de suivi post-achat cohérentes. Auparavant, la sélection d&#39;un opérateur, tel qu&#39;UPS ou FedEx, et l&#39;application d&#39;un identifiant de tracking pouvaient empêcher l&#39;affichage du lien de tracking. Aucune action du commerçant n&#39;est requise pour restaurer ce comportement. La prise en charge des liens de suivi est également disponible pour [les opérateurs personnalisés](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference) créés avec [!DNL App Builder Integration Starter Kit]. <!-- ACCS-891 -->

### Affichage des types d’entrée d’attribut dans la grille Attributs de produit

Une nouvelle colonne [!UICONTROL **Type d’attribut**] est désormais visible dans la grille Attributs du produit dans ([!UICONTROL **Magasins**] > _[!UICONTROL Attributes]_>[!UICONTROL **Produit**]), qui affiche le type d’entrée (tel que le champ de texte, la liste déroulante ou oui/non) pour chaque attribut de produit, y compris les types fournis par les extensions. Cela facilite l’identification et la gestion des attributs lorsque vous utilisez des jeux d’attributs volumineux. <!-- ACCS-925 -->

### Personnaliser l’en-tête de réponse pour les e-mails personnalisés

Les commerçants peuvent désormais configurer l’en-tête [!UICONTROL **Répondre à**] utilisé par le point d’entrée [POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/), de sorte que les réponses des clients puissent être acheminées vers une adresse différente de celle de l’expéditeur. <!-- ACCS-1037 -->

### Affichez les prix de niveau sur la page de modification de produit dans les environnements de catalogue partagé volumineux

Les commerçants disposant d&#39;un grand nombre de catalogues partagés peuvent désormais accéder à l&#39;onglet en lecture seule [!UICONTROL **Prix de niveau**] sur la page de modification du produit dans le [!DNL Commerce Admin]. <!-- CCSAAS-4922 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème où le point d’entrée REST POST `V1/async/custom-email/send` renvoyait une erreur de validation `UnstructuredArray`. Le point d’entrée asynchrone fonctionne désormais de manière cohérente avec le point d’entrée POST synchrone `V1/custom-email/send`. <!-- ACCS-921 -->

* Correction d’un problème où les attributs sérialisables personnalisés sur des entités telles que Société étaient involontairement effacés lors de la mise à jour de l’entité par le biais de REST sans inclure les attributs personnalisés dans la payload. Les attributs personnalisés sont désormais conservés lorsqu’ils ne sont pas fournis. <!-- ACCS-946 -->

* Correction d’une erreur « le client n’est pas autorisé » qui empêchait les connexions GraphQL invitées lorsque l’en-tête `X-Adobe-Company` était présent dans la requête. <!-- ACCS-949 -->

* Correction d’un problème en raison duquel la modification ou la suppression d’une entreprise dans le [!DNL Commerce Admin] pouvait échouer avec une erreur « Aucune entité de ce type » après l’affectation d’un client à l’entreprise via le point d’entrée REST PUT `V1/customers/companies`. <!-- ACCS-856 -->

* Correction d&#39;un problème lié aux statuts de grille de commande client obsolètes. <!-- CCSAAS-4915 -->

* Correction d’un problème dans le [!DNL Commerce Admin] en raison duquel les fichiers joints en tant qu’exemples et liens sur des produits téléchargeables renvoyaient une erreur `404` lorsqu’ils étaient accessibles à partir de la page de modification du produit. <!-- CCSAAS-4394 -->

* Correction d’une erreur « Clé de tableau non définie « simple_sku » qui pouvait se produire lors de la création d’une expédition pour une commande contenant des produits configurables. <!-- CCSAAS-4877 -->

* La requête GraphQL `guestOrderByToken` renvoie désormais un message d’erreur plus informatif lorsqu’elle est appelée avec un jeton incorrect, au lieu d’une erreur de serveur interne. <!-- CCSAAS-4921 -->

* La requête GraphQL `customer` renvoie désormais un message d’erreur plus informatif lorsque les commandes client ne peuvent pas être chargées. <!-- ACCS-867 -->

* Le point d’entrée REST GET `V1/customers/{customerId}` renvoie désormais le champ de configuration `assistance_allowed`. <!-- USF-4132 -->

>[!ENDSHADEBOX]

## #1 de mise à jour de mai 2026

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 7 mai 2026.

>[!BEGINSHADEBOX]

### Ignorer reCAPTCHA pour l’authentification OTP par programmation

Une nouvelle option de configuration vous permet d’ignorer la validation reCAPTCHA pour la mutation GraphQL [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token). Cela active des workflows de poinçonnage B2B. L’échange de mot de passe à usage unique (OTP) est lancé par programmation sans entrée de formulaire, ce qui rend la validation reCAPTCHA inutile. Cette fonctionnalité s’appuie sur la fonctionnalité [connexion par code unique](https://experienceleague.adobe.com/fr/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"} introduite dans la version de mars 2026. La mutation `exchangeOtpForCustomerToken` continue de nécessiter reCAPTCHA par défaut lorsque reCAPTCHA est activé pour la connexion client. Contactez votre responsable du succès client Adobe Commerce pour activer cette option. <!-- ACCS-850 -->

### Modifier les commandes partiellement facturées

Le bouton [!UICONTROL **Modifier**] est désormais disponible sur l&#39;écran [!UICONTROL **Affichage des commandes**] pour les commandes partiellement facturées, ce qui donne aux commerçants une plus grande flexibilité pour modifier les commandes qui sont toujours en cours. Auparavant, les commandes comportant des factures ne pouvaient pas être modifiées, même s&#39;il restait des articles non facturés. Tant qu’un article de la commande peut toujours être facturé, la commande peut être modifiée. Les commerçants avec des intégrations personnalisées qui reposent sur la restriction de modification précédente doivent passer en revue leurs workflows. <!-- ACCS-849 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème où l’attribut d’extension `stock_item` n’était pas renvoyé sur le point d’entrée de liste de l’API REST `GET /V1/products`. La réponse correspond désormais au contrat d’API documenté. <!-- ACCS-819 -->

* Correction d’un problème en raison duquel les liens de réinitialisation de mot de passe dans les e-mails renvoyaient une erreur 404. <!-- ACCS-797 -->

* Amélioration des performances des requêtes d’historique de commandes pour les sociétés utilisant des filtres de période. <!-- ACCS-859 -->

* Correction d’un problème en raison duquel les utilisateurs d’une entreprise B2B pouvaient voir les commandes d’homologues avant qu’un utilisateur ne rejoigne l’entreprise. <!-- ACCS-859 -->

* Résolution des problèmes de délai d’expiration de passage en caisse qui pouvaient affecter les performances de l’API REST lors du chargement des devis avec `trigger_recollect` activé. <!-- CCSAAS-4904 -->

* Correction de problèmes de chargement de page qui pouvaient se produire après l’envoi d’une commande dans le [!DNL Commerce Admin]. <!-- CCSAAS-4413 -->

* Correction d&#39;un problème en raison duquel les commandes avec le même horodatage pouvaient afficher des informations obsolètes sur le statut des commandes dans la grille des commandes client. <!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## Avril 2026 - #3 de publication

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 27 avril 2026.

>[!BEGINSHADEBOX]

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Ajout du point d’entrée `GET /V1/order-statuses` de l’API REST pour récupérer tous les statuts de commande configurés avec leurs affectations d’état. <!-- CEXT-6100 -->

* Correction d’un problème en raison duquel `custom_attributes` pour des entités telles que Commande, Panier, Facture, Avoir et Société ne s’affichait pas dans le schéma REST. <!-- CCSAAS-4818 -->

* Résolution des erreurs de traitement des messages en double (`MessageLockException`) dans le client API en bloc asynchrone. <!-- CCSAAS-4805 -->

* Les attributs de produit numériques s’affichent désormais sous la forme de filtres de plage de/à dans la grille de produits [!DNL Commerce Admin] lorsque l’attribut est activé pour les options de filtre. <!-- ACCS-761 -->

* Correction d’un problème en raison duquel les e-mails de rappel d’abandon de panier n’affichaient pas les images du produit lors de l’utilisation de [!DNL AEM Assets]. <!-- ACCS-798 -->

* Correction d’un problème en raison duquel une erreur false « taille maximale de chargement » pouvait s’afficher lors de l’ajout de fichiers, d’exemples ou de liens vers des produits téléchargeables. <!-- ACCS-813 -->

* Correction d’un problème en raison duquel l’enregistrement d’un produit affecté à plusieurs catalogues partagés pouvait entraîner une erreur. <!-- ACCS-788 -->

* Correction d’un problème en raison duquel la requête d’historique de commandes pouvait être lente et entraîner des erreurs de mémoire insuffisante pour la base de données pour les entreprises ayant de nombreuses commandes. <!-- ACCS-808 -->

* Correction d’un problème en raison duquel la validation du fichier d’importation pouvait échouer. <!-- CCSAAS-4364 -->

* Suppression de la configuration **[!UICONTROL Recently Viewed/Compared Products]** de la section **[!UICONTROL Catalog]** dans **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**, car elle n’est pas prise en charge par l’administrateur [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-793 -->

>[!ENDSHADEBOX]

## Avril 2026 - #2 de publication

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Les éléments suivants ont été publiés dans les environnements de production le 16 avril 2026.

>[!BEGINSHADEBOX]

### Mise en œuvre de totaux de devis personnalisés avec webhooks

Le `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) est désormais disponible dans [!DNL Adobe Commerce as a Cloud Service]. Utilisez-le pour implémenter des modifications de totaux de devis personnalisés via l’extensibilité hors processus. <!-- CEXT-5896 -->

### Règles de rappel d’e-mail réutilisables (expérimentales)

>[!IMPORTANT]
>
>Cette fonctionnalité est expérimentale et doit être activée en contactant votre responsable du succès client Adobe Commerce ou en créant un ticket d’assistance.

[Les règles de rappel d’e-mail](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability) prennent désormais en charge un paramètre de réutilisation de règle facultatif qui permet à la même règle de s’appliquer à nouveau à un client une fois que la condition de déclenchement d’origine ne s’applique plus.

Par exemple, si un client abandonne un panier, effectue l’achat et abandonne ultérieurement un nouveau panier, la règle peut se déclencher à nouveau. Sans ce paramètre, un client qui efface le déclencheur d’origine est définitivement exclu des futures correspondances de la même règle.

### Afficher le rapport des transactions de Payment Services

Si vous avez activé [[!DNL Payment Services]](https://experienceleague.adobe.com/fr/docs/commerce/payment-services/get-started/production), l’[interface utilisateur du tableau de bord](../payment-services/payments-home.md) est désormais disponible dans [!DNL Commerce Admin], ce qui permet d’accéder au [rapport de transactions](../payment-services/reporting.md#transactions-report-view) pour afficher et gérer les transactions de paiement. <!-- PAY-6510 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’une erreur 500 sur la page Entreprises d’affectation de catalogue partagé qui pouvait se produire lors de l’utilisation de catalogues partagés volumineux avec l’interface utilisateur d’administration de SDK. <!-- CCSAAS-4783 -->

* Correction d’un problème en raison duquel les clients de l’entreprise ne pouvaient pas voir leurs propres commandes si celles-ci étaient passées avant que le client ne soit affecté à l’entreprise. <!-- ACCS-746 -->

>[!ENDSHADEBOX]

## Avril 2026

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 1er avril 2026.

>[!BEGINSHADEBOX]

### Ajouter des fichiers aux produits

[!DNL Adobe Commerce as a Cloud Service] prend désormais en charge [l’ajout de fichiers aux produits](./product-files.md) à l’aide d’attributs de produit de type fichier. Vous pouvez charger les fichiers manuellement sur la page de modification du produit, par programmation via l’API REST, ou en bloc en fournissant des URL externes au format CSV. <!-- ACCS-535, ACCS-565 -->

### Vérification du statut d’abonnement aux alertes de prix et de stock via GraphQL

De nouvelles requêtes GraphQL, [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"} et [`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}, permettent aux storefronts de déterminer si un acheteur est déjà abonné aux alertes de stock ou de prix pour un produit. <!-- ACCS-334 -->

### Créer des attributs de produit numériques qui prennent en charge les valeurs négatives

Un nouveau type d’entrée d’attribut de produit `numeric` [&#128279;](https://experienceleague.adobe.com/fr/docs/commerce-admin/catalog/product-attributes/attributes-input-types) permet aux commerçants de créer des attributs décimaux prenant en charge les valeurs négatives. <!-- ACCS-600 -->

### Configuration de requête reCAPTCHA pour plusieurs formulaires dans une seule requête GraphQL

La requête [`recaptchaFormConfigs`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs) peut renvoyer des détails de configuration pour plusieurs types de formulaires dans une seule requête. <!-- ACCS-628 -->

### Afficher toutes les commandes d&#39;entreprise avec une nouvelle autorisation B2B

Un nouveau `view_all_company_orders` [rôle de société](https://developer.adobe.com/commerce/webapi/rest/b2b/roles) permet aux clients de la société B2B d’afficher toutes les commandes au sein de leur société, y compris les commandes historiques créées par les utilisateurs administrateurs. <!-- ACCS-675 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Vous pouvez désormais filtrer les résultats de l’API REST Order et Company à l’aide des attributs personnalisés applicables, prenant en charge des scénarios tels que les recherches de commandes au niveau de l’entreprise. <!-- ACCS-633 -->

* Correction d’une erreur qui pouvait s’afficher dans la Developer Console du navigateur. <!-- CCSAAS-4650 -->

* Correction d’une erreur qui pouvait se produire lors de l’annulation d’une commande invitée avec des commentaires de commande. <!-- ACCS-674 -->

* Correction d&#39;une erreur qui pouvait se produire lors de l&#39;ajout d&#39;un produit groupé avec de nombreux articles associés à une liste de demandes d&#39;approvisionnement. <!-- ACCS-627 -->

>[!ENDSHADEBOX]

## Mars 2026 - #2 de publication

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production le 24 mars 2026.

>[!BEGINSHADEBOX]

### Connectez-vous en tant que client à l’aide de codes uniques

Les administrateurs peuvent désormais générer des [codes à usage unique](https://experienceleague.adobe.com/fr/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer) pour l’emprunt d’identité du client via l’API [!DNL Commerce Admin] et REST. Le code unique peut être échangé contre un jeton d’accès client par le biais des mutations GraphQL `generateCustomerToken` ou `exchangeOtpForCustomerToken`, ce qui permet d’activer les flux « Se connecter en tant que client » sans mot de passe pour les scénarios d’achat assistés par le vendeur. <!-- ACCS-404 -->

Pour obtenir des conseils sur l’implémentation de cette fonctionnalité à l’aide d’API, consultez la documentation [API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/) et [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token).

### Gérer les comptes de carte cadeau via l’API REST

[Les comptes de cartes-cadeaux](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/) peuvent désormais être créés, mis à jour, supprimés et interrogés via l’API REST. En outre, la prise en charge de l’importation en bloc JSON est disponible via le point d’entrée `/V1/import/json`, ce qui permet aux intégrations tierces de synchroniser les cartes-cadeaux par programmation. <!-- ACCS-476 -->

### Déclencher des e-mails transactionnels via l’API REST

Un nouveau point d’entrée de l’API REST (`POST /V1/custom-email/send`) vous permet de [déclencher des e-mails transactionnels](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) à la demande en spécifiant un identifiant de modèle d’e-mail, un e-mail de destinataire et des variables de modèle. L’API prend en charge les tableaux imbriqués en tant que variables de modèle pour le contenu d’e-mail complexe. <!-- ACCS-325, ACCS-481 -->

### Abonnez-vous au webhook des taux d’obtention des frais d’expédition hors processus .

Le webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` est désormais disponible dans la liste des Webhooks d’administration dans [!DNL Adobe Commerce as a Cloud Service]. Utilisez-le pour implémenter [des méthodes d’expédition personnalisées](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods). <!-- ACCS-478 -->

### Chargement de PDF et d’autres fichiers via les attributs de produit

Un nouveau « fichier » [Type d’entrée d’attribut](https://experienceleague.adobe.com/fr/docs/commerce-admin/catalog/product-attributes/attributes-input-types) vous permet de créer des jeux d’attributs dans lesquels vous pouvez charger des fichiers, tels que des PDF, sur des produits individuels. Vous pouvez configurer les extensions de fichier autorisées et la taille de fichier maximale en accédant à [!UICONTROL **Magasins**] > [!UICONTROL **Configuration**] > [!UICONTROL _Catalogue_] > [!UICONTROL **Attributs de fichier de produit**]. <!-- ACCS-535, ACCS-565 -->

### Configuration des attributs personnalisés d’entreprise

Les administrateurs peuvent désormais gérer les attributs personnalisés de l’entreprise sur la page d’édition Entreprise dans [!DNL Commerce Admin]. Les attributs personnalisés peuvent être configurés, enregistrés et validés à partir de l’interface utilisateur d’administration pour [!DNL Adobe Commerce as a Cloud Service].

Pour configurer les attributs personnalisés de l’entreprise, accédez à [!UICONTROL **Clients**] > [!UICONTROL **Entreprises**] et sélectionnez une entreprise pour ouvrir la page de modification. Sélectionnez ensuite l’onglet [!UICONTROL **Attributs personnalisés**] pour ajouter de nouveaux attributs.
<!-- ACCS-294 -->

### S’abonner aux alertes de prix et de stocks via GraphQL

Les storefronts EDS fonctionnent désormais avec [des alertes de prix et de stock](https://experienceleague.adobe.com/fr/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup). <!-- ACCS-334 -->

En outre, il existe plusieurs nouvelles mutations de GraphQL auxquelles vous abonner ou vous désabonner des alertes de prix et d’actions :

+++Nouvelles mutations de GraphQL

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Le rôle d’entreprise [!UICONTROL Sales] > [!UICONTROL View Orders] fonctionne désormais comme prévu. <!-- ACCS-604 -->

* L’attribut d’extension du client `last_login_at` est désormais disponible via l’API REST, ce qui permet aux intégrations de récupérer la date de connexion la plus récente pour chaque client. <!-- ACCS-555 -->

* Correction d’un problème lié aux suggestions de formulaire d’intégration [!DNL AEM Assets]. <!-- ACCS-209 -->

* Correction d’un problème en raison duquel les actions d’affectation et de désaffectation d’entreprise en bloc sur la grille de catalogue partagé pouvaient provoquer une erreur. <!-- CCSAAS-4614 -->

* Correction d’un problème en raison duquel le prix personnalisé du panier était remplacé lorsque le même produit était ajouté au panier avec une quantité différente ou un prix personnalisé. <!-- ACCS-529 -->

* Les UID des éléments de la liste de demandes sont désormais cohérents avec les UID des éléments de panier et de liste de souhaits. <!-- ACCS-349 -->

* Correction d’un délai d’expiration de la page de modification de produit qui pouvait se produire avec des catalogues partagés volumineux. <!-- CCSAAS-4657 -->

* Réactivation des points d’entrée GET `/V1/directory/countries` et GET `/V1/directory/countries/:countryId` de l’API REST pour les intégrations d’administration, ce qui permet aux clients de rechercher des données de pays et de région valides. <!-- ACCS-518 -->

* Correction d’un problème de délai d’expiration qui pouvait se produire dans l’API REST lorsqu’un utilisateur disposait d’un catalogue partagé volumineux. <!-- ACCS-4657 -->

* Correction d’un problème en raison duquel les sociétés B2B bloquées pouvaient toujours ajouter des produits au panier. <!-- ACCS-552 -->

* Si les grilles Client ou Société contiennent une grande quantité de données, les boutons d’exportation ne sont plus disponibles pour éviter les erreurs. <!-- ACCS-320 -->

* Correction d’un problème en raison duquel les tailles de fichiers joints ne s’affichaient pas correctement. <!-- ACCS-566 -->

* Correction d’un problème lié à la création et la suppression des types d’attributs « Fichier » dans le [!DNL Commerce Admin]. <!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## Mars 2026 - #1 de publication

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production de [!DNL Adobe Commerce as a Cloud Service] le 9 mars 2026.

>[!BEGINSHADEBOX]

### Outils et tutoriels de codage d’App Builder AI

Vous pouvez désormais utiliser l’[outil de développement de codage d’IA](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"} pour créer de nouvelles applications [!DNL App Builder] et convertir les extensions PHP [!DNL Adobe Commerce] existantes en applications [!DNL App Builder]. Les tutoriels suivants sont disponibles pour montrer comment utiliser les outils :

* [Tutoriels préalables](./tutorials/tutorial-prerequisites.md)
* [Tutoriel sur l’extension d’évaluations](./tutorials/ratings-extension.md)
* [Tutoriel sur l’extension des méthodes d’expédition](./tutorials/shipping-method-extension.md)

### Accéder à la gestion de l’application App Builder via l’administrateur

Le [!DNL Commerce Admin] inclut désormais une option de menu liée à [App Management](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}, un shell unifié de gestion de [!DNL App Builder] applications associées à l’instance Commerce. Cet ajout est optimisé par la dernière mise à jour SDK de l’interface utilisateur d’administration. <!-- CEXT-5755 -->

### Modification de la limite de création de l’entité de requête

Auparavant, la limite du nombre de sites web, de boutiques et d’affichages de boutique était limitée à 50. Vous pouvez désormais envoyer une [demande d’assistance](https://experienceleague.adobe.com/home?lang=fr&support-tab=home#support) pour modifier ces limites, si nécessaire. <!-- ACCS-398 -->

### Personnaliser les messages d’authentification du storefront avec des codes d’erreur structurés

La mutation [`generateCustomerToken` de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"} renvoie désormais des codes d’erreur saisis avec des messages d’erreur, ce qui permet aux storefronts d’afficher des messages d’interface utilisateur spécifiques par raison d’échec. Les codes d’erreur disponibles sont les suivants : `CUSTOMER_MISSING_EMAIL`, `CUSTOMER_MISSING_PASSWORD`, `CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`, `CUSTOMER_ACCOUNT_NOT_CONFIRMED` et `CUSTOMER_GENERIC_ERROR`. <!-- ACCS-301 -->

### Envoyer des rappels automatisés par e-mail pour l’inactivité du panier et de la liste de souhaits

Le module [Rappel par e-mail](https://experienceleague.adobe.com/fr/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`) est désormais actif dans [!DNL Adobe Commerce as a Cloud Service]. Il permet aux commerçants de créer des règles de rappel automatisées qui déclenchent des e-mails aux clients en fonction de l’inactivité du panier et de la liste de souhaits. <!-- CCSAAS-4597 -->

### S’abonner au webhook des événements de suppression de catégorie

Le webhook `observer.catalog_category_delete_before` est désormais disponible dans [!DNL Adobe Commerce as a Cloud Service]. Utilisez-la pour exécuter la logique avant qu’une catégorie ne soit supprimée. <!-- CEXT-5862 -->

### Suivre les commandes passées par des invités avec un e-mail enregistré

Une nouvelle configuration facultative au niveau du magasin permet aux clients de [suivre les commandes d’invités](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails) qu’ils ont passées. Cela s’applique si la commande a été passée à l’aide d’une adresse e-mail correspondant à un compte client enregistré. <!-- ACCS-289 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’un problème en raison duquel certains administrateurs d’organisation pouvaient accéder incorrectement aux instances du client sans droits par client. <!-- ACCS-335 -->

* Correction d’un problème en raison duquel un utilisateur pouvait se déconnecter de [!DNL Commerce Admin] lors de la modification d’un catalogue partagé. <!-- ACCS-318 -->

* Correction d’un problème en raison duquel certains champs de Webhooks s’affichaient incorrectement dans l’interface utilisateur [!DNL Commerce Admin]. <!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## Février 2026 - #2 de mise à jour

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production de [!DNL Adobe Commerce as a Cloud Service] le 24 février 2026.

>[!BEGINSHADEBOX]

### Envoi de champs de contexte avec des événements commerciaux

[!DNL Adobe Commerce as a Cloud Service] prend désormais en charge [les champs de contexte](https://developer.adobe.com/commerce/extensibility/events/context-fields) dans les payloads d’événement, ce qui vous permet d’inclure par défaut des données qui ne font pas partie de l’événement. <!-- CEXT-5713 -->

### Abonnez-vous aux événements d’enregistrement d’élément de devis à l’aide d’un nouveau webhook

Le webhook `observer.sales_quote_item_save_before` est désormais disponible dans [!DNL Adobe Commerce as a Cloud Service]. Utilisez-la pour exécuter la logique avant d&#39;enregistrer un article de devis. <!-- ACCS-346 -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d’une erreur qui provoquait des problèmes d’affichage dans la liste de produits [!DNL Commerce Admin]. La liste des produits limite désormais le nombre de catalogues partagés affichés pour améliorer les performances. <!-- CCSAAS-1242 -->

* Correction d’une erreur GraphQL qui empêchait l’ajout de cartes-cadeaux personnalisables au panier. <!-- ACCS-313 -->

>[!ENDSHADEBOX]

## Février 2026 - #1 de mise à jour

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production de [!DNL Adobe Commerce as a Cloud Service] le 10 février 2026.

>[!BEGINSHADEBOX]

### Personnaliser les méthodes d’expédition et afficher les rapports d’administration

Les améliorations suivantes ont été apportées à [!DNL Commerce Admin] :

* Amélioration des [payloads webhook d’expédition &#x200B;](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload) hors processus pour inclure les attributs personnalisés d’adresse d’expédition. Cette modification permet aux commerçants de mettre en œuvre des méthodes d’expédition personnalisées. <!-- ACCS-235 -->

* Ajout d’un accès aux rapports d’administration, y compris les rapports pour [les clients](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/reporting/customer-reports), [le marketing](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/reporting/marketing-reports), [les produits](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/reporting/product-reports) et [les ventes](https://experienceleague.adobe.com/fr/docs/commerce-admin/start/reporting/sales-reports). <!-- CCSAAS-3085 -->

>[!NOTE]
>
>Les rapports non disponibles dans [!DNL Adobe Commerce as a Cloud Service] sont étiquetés comme PaaS uniquement ([!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/fr/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}).

### Capturer des montants de facture personnalisés via l’API REST

L’API Invoice prend désormais en charge [les montants de capture personnalisés](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts) à l’aide d’attributs d’extension. <!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>En raison de restrictions légales, le montant de la capture personnalisée n&#39;est disponible que dans la région Amérique du Nord (NA) et d&#39;autres régions où la surcapture des paiements est autorisée.

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction du filtre de la grille de coupons pour afficher tous les coupons personnalisés créés via l’API ou par importation. <!-- CCSAAS-4509 -->

* Correction d’un problème dans le [!DNL Storefront Compatibility B2B Package] en raison duquel la mutation `setNegotiableQuoteShippingAddress` n’enregistrait pas les adresses saisies manuellement dans le carnet d’adresses du client, même lorsque `save_in_address_book` était défini sur `true`. <!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* Correction d’un problème où les images du produit ne s’affichaient pas correctement dans [!DNL Edge Delivery Services] en raison de valeurs `no_selection` corrompues dans les attributs personnalisés liés aux rôles des ressources. <!-- ACAP-1206 -->

* Correction d’un problème qui empêchait les comptes utilisateur fédérés avec des valeurs de prénom ou de nom nulles d’accéder à l’administrateur Commerce. <!-- ACCS-200 -->

* Simplification de la configuration du sélecteur de ressources en fournissant automatiquement des identifiants de client IMS spécifiques à une région. Les commerçants n’ont plus besoin d’envoyer de tickets d’assistance pour configurer le sélecteur de ressources afin de mapper les images de catégories de produits aux ressources. Le système utilise désormais automatiquement les ID client IMS dédiés en fonction de la région Commerce. <!-- ACCS-175 -->

* Diverses améliorations des performances et de l’optimisation. <!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## Janvier 2026

[!BADGE Production]{type=Neutral tooltip="Les éléments répertoriés sont actuellement disponibles dans les environnements de production."}

Les éléments suivants ont été publiés dans les environnements de production de [!DNL Adobe Commerce as a Cloud Service] le 20 janvier 2026.

>[!BEGINSHADEBOX]

### Listes déroulantes B2B

Les modifications suivantes ont été apportées aux composants de liste déroulante B2B :

* [!DNL Commerce Storefront on Edge Delivery Services] inclut désormais [les composants de dépôt B2B](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). Les listes déroulantes B2B suivantes sont désormais disponibles :

  * **[Gestion de l’entreprise](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** - Active la gestion des profils d’entreprise et les autorisations basées sur les rôles pour les storefronts Adobe Commerce.
  * **[Sélecteur d’entreprise](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** - Fournit un composant d’interface utilisateur permettant aux utilisateurs de basculer entre plusieurs entreprises auxquelles ils sont associés.
  * **[Commandes fournisseur](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** - Gère les workflows de commande fournisseur, les règles d&#39;approbation et l&#39;historique de commande fournisseur pour les transactions B2B.
  * **[Gestion des devis](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** - Active les devis négociables pour les clients B2B avec des workflows de demande, de négociation et d&#39;approbation de devis.
  * **[Listes de demandes d&#39;approvisionnement](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** - Fournit des outils pour créer et gérer des listes de demandes d&#39;approvisionnement pour les achats répétés et les commandes en bloc.

* Publication du package de compatibilité B2B Storefront. Ce package améliore le schéma GraphQL B2B [!DNL Adobe Commerce] pour améliorer le développement sur les systèmes B2B.

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### Liens cliquables vers des dispositifs de suivi d’expédition externes

Transformer les numéros de suivi des expéditions inclus dans les e-mails des acheteurs en texte brut en liens cliquables en [activant les URL de suivi personnalisées](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls). Cette fonctionnalité est prise en charge pour USPS, UPS, FedEx et DHL. <!-- See PR #716 in commerce-admin -->

### Assistance Google reCAPTCHA Enterprise

Les storefronts [!DNL Adobe Commerce as a Cloud Service] prennent désormais en charge [reCAPTCHA Enterprise](https://experienceleague.adobe.com/fr/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise). Cette fonctionnalité offre une protection de robots avancée en utilisant l’analyse de risque adaptative et le machine learning pour distinguer précisément les utilisateurs humains des robots automatisés. Il renforce la sécurité du site, empêche les activités frauduleuses et réduit le spam et les abus afin de maintenir une expérience d&#39;achat fiable. <!-- CCSAAS-4242 -->

### Accès administrateur spécifique à l’instance

Vous pouvez désormais [attribuer l’accès &#x200B;](./user-management.md#add-users) des utilisateurs à [!DNL Adobe Commerce as a Cloud Service] instances individuelles dans Admin Console. <!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### Observability

En utilisant [!DNL App Builder], vous pouvez obtenir une visibilité plus approfondie de votre instance [!DNL Adobe Commerce as a Cloud Service] avec l’[observabilité OpenTelemetry](https://developer.adobe.com/commerce/extensibility/observability/), désormais automatiquement disponible. OpenTelemetry fournit des mesures, des journaux et des traces pour vous aider à surveiller les performances, à résoudre les problèmes plus rapidement et à optimiser votre storefront. Cette fonctionnalité permet d’obtenir des informations proactives sur l’intégrité du système et améliore la fiabilité pour vos clients.

>[!NOTE]
>
>L’observabilité d’OpenTelemetry nécessite l’utilisation de [!DNL App Builder] ou d’autres offres d’extensibilité hors processus (OOPE).

### Hiérarchiser la tarification pour les règles de prix de catalogue

Vous pouvez désormais combiner des remises de tarification échelonnée avec des remises de règles de catalogue à l’aide de [règles de prix de catalogue](https://experienceleague.adobe.com/fr/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules). Cette amélioration vous permet de créer des stratégies de tarification plus dynamiques et plus concurrentielles, en récompensant les achats en gros tout en appliquant des remises promotionnelles. Il en résulte une plus grande flexibilité pour attirer les clients, augmenter la valeur des commandes et générer des conversions.<!-- See PR #708 in commerce-admin -->

### Améliorations et correctifs

Les améliorations, optimisations et correctifs suivants sont inclus dans cette version :

* Correction d&#39;une erreur qui pouvait se produire lors du chargement d&#39;un fichier dans S3. <!-- CCSAAS-4189 -->

* Correction d’une erreur `User is not entitled to access this instance` qui pouvait se produire lors de la connexion à l’administration Commerce ou de l’accès à l’API REST. <!-- CCSAAS-4324 -->

* Correction d’une erreur qui se produisait lors de la prévisualisation ou de la mise en file d’attente d’une newsletter dans la grille Modèle de newsletter. <!-- CCSAAS-4398 -->

* Correction d’une erreur `404` qui se produisait lorsque l’utilisateur cliquait sur le bouton [!UICONTROL **Recharger les données**] sur le tableau de bord d’administration. <!-- CCSAAS-4468 -->

* Correction d’un problème où les attributs personnalisés du produit n’étaient pas mis à jour via l’API REST lorsque [!DNL AEM Assets integration] était activé et que le produit contenait des images. <!-- ACAP-1178 -->

* Diverses améliorations des performances et de l’optimisation.
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## Novembre 2025

>[!BEGINSHADEBOX]

### Améliorations

* [Gestion des utilisateurs](./user-management.md) — Modification du rôle **Administrateur de produit** dans Admin Console pour mettre automatiquement à jour l’accès des utilisateurs à l’administrateur Commerce. <!-- CCSAAS-3012 -->

* Ajout de la possibilité de charger et de récupérer des pièces jointes de devis négociables ainsi que des fichiers et des images associés aux clients et aux adresses des clients dans Amazon S3 à l’aide d’URL présignées dans [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/) et [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/). Avec REST, vous pouvez également charger des images de catégorie. <!-- CCSAAS-3250 -->

* Ajout des points d’entrée `POST /V1/customers` et `PUT /V1/customers/{customerId}` à l’[API REST](https://developer.adobe.com/commerce/webapi/rest/reference/) pour créer et mettre à jour des clients. Ces points d’entrée nécessitent une autorisation IMS. <!-- CCSAAS-3112 -->

* Ajout de la mutation [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token), qui nécessite une adresse e-mail d’acheteur et un mot de passe à usage unique (OTP), et qui reçoit un jeton client en échange. Cette mutation est généralement utilisée dans les scénarios où un client doit s’authentifier à l’aide d’un mot de passe à usage unique envoyé à son adresse e-mail ou téléphone.

* Si une adresse définie dans l’écran de configuration [!UICONTROL **Stocker les adresses électroniques**] dans l’administrateur contient une valeur se terminant par `example.com`, Commerce n’envoie pas d’e-mails à cette adresse. Au lieu de cela, le système consigne que l’e-mail n’a pas été envoyé.  <!-- CCSAAS-3533 -->

#### Attributs d’ordre personnalisés

* Les utilisateurs administrateurs peuvent désormais afficher et modifier [les attributs de commande personnalisés](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes) directement à partir des écrans Afficher, Modifier et Créer dans le panneau d’administration. Cette amélioration améliore la gestion des données de commande personnalisées créées via GraphQL. <!-- CEXT-5044 -->

>[!ENDSHADEBOX]
