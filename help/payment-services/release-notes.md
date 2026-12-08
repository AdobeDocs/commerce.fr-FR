---
title: Notes De Mise À Jour De [!DNL Payment Services]
description: Consultez les notes de mise à jour pour plus d’informations sur toutes les versions [!DNL Payment Services].
role: Admin, User
level: Intermediate
exl-id: 104aa2c7-7735-4ac2-8ed1-a03cd9911273
feature: Payments, Release Notes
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
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '5695'
ht-degree: 0%
---

# Notes de mise à jour

Ces notes de mise à jour décrivent les dernières versions de [!DNL Payment Services].

Adobe prend en charge la dernière version de Payments Services. Les notes de mise à jour des anciennes versions sont fournies à titre de référence.

Les mises à jour incluent :

![Nouvelles](../assets/new.svg) Nouvelles fonctionnalités
![Correctif](../assets/fix.svg) et améliorations
![Problème connu](../assets/bug.svg) Problèmes connus

Pour les modifications et correctifs de fonctionnalités publiés en dehors de la version standard de mise à jour des fonctionnalités, passez en revue les sections _Mises à jour de service hébergées_.

Pour en savoir plus sur les prochaines versions, la prise en charge des produits et les versions d’Adobe Commerce qui prennent en charge l’extension [!DNL Payment Services], consultez le [Calendrier des versions](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/planning/schedule) et la [Disponibilité des produits](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/product-availability) d’Adobe Commerce.

## Mises à jour des services hébergés

Ces notes de mise à jour décrivent les modifications et correctifs de fonctionnalités qui se sont produits et ont été publiés en dehors des versions standard des fonctionnalités pour le service hébergé.

+++Mises à jour des services hébergés

_8 Juin 2026_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-6510 --> Pour [!DNL Adobe Commerce as a Cloud Service], l’interface utilisateur du tableau de bord [!DNL Payment Services] dans [!DNL Commerce Admin] permet aux commerçants d’ouvrir le [rapport de transactions](reporting.md#transactions-report-view) directement depuis le tableau de bord. Ce tableau de bord SaaS expose uniquement les rapports **sélectionnés** (pas tous les rapports ou points d’entrée d’accueil disponibles sur Adobe Commerce sur le cloud et sur site) ; voir [[!DNL Payment Services] Accueil](payments-home.md). Pour les notes de mise à jour et le timing de [!DNL Adobe Commerce as a Cloud Service], consultez [Afficher le rapport des transactions de Payment Services](../cloud-service/release-notes.md#view-the-payment-services-transactions-report).

_21 Janvier 2026_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-6374 --> Désormais, le bouton **Paramètres** du tableau de bord [!DNL Payment Services] redirige vers la page de configuration d’administration pour les modes de paiement, fournissant ainsi un workflow plus rationalisé pour gérer les paramètres de paiement.

_19 Janvier 2026_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-6325 --> Désormais, les commerçants peuvent afficher l&#39;ID de vendeur PayPal dans une colonne du rapport [transactions](reporting.md#transactions-report-view) pour faciliter l&#39;identification des transactions qu&#39;un client particulier a effectuées.

_25 Avril 2025_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-6051 --> Désormais, le tableau de bord [!DNL Payment Services] affiche à la fois la version actuelle de l’extension et la version du tableau de bord.

_30 Août 2024_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-5658 --> Désormais, les commerçants peuvent filtrer les transactions en fonction des Détails de paiement dans le [rapport de transactions](reporting.md#transactions-report-view) pour obtenir des données plus détaillées et plus précises sur les modes de paiement.

_15 Juillet 2024_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-5571 --> Désormais, les commerçants peuvent filtrer les transactions par e-mail du client Commerce dans le rapport [transactions](reporting.md#transactions-report-view). Saisissez l’e-mail du client pour filtrer les transactions de cet e-mail spécifique.

_9 Juillet 2024_

![Nouvel événement](../assets/new.svg)<!-- Issue PAY-5488 --> Désormais, les commerçants peuvent afficher l&#39;ID client Commerce dans une colonne du rapport [transactions](reporting.md#transactions-report-view) pour faciliter l&#39;identification des transactions qu&#39;un client particulier a effectuées. En outre, les commerçants peuvent filtrer le rapport des transactions en fonction de cet ID client Commerce pour les commandes associées.

_5 Mars 2024_

![Correction d&#39;un problème](../assets/fix.svg)<!-- Issue PAY-5252 --> Désormais, les commerçants peuvent copier les données des grilles du tableau de bord en sélectionnant le contenu d&#39;une seule cellule.

_10 Octobre 2023_

![Nouvel événement](../assets/fix.svg)<!-- Issue PAY-4888 --> Désormais, les commerçants peuvent filtrer les transactions de carte de crédit et de débit selon les quatre derniers chiffres du numéro de carte dans le rapport [Transactions](reporting.md#transactions-report-view).

_12 Juillet 2023_

![Correction d’un problème](../assets/fix.svg)<!-- Issue PAY-4587 --> Un problème introduit dans la version [!DNL Payment Services] 2.1.0 qui empêchait les vides d’autorisation placés par les versions d’extension précédentes est désormais résolu. Les commerçants utilisant n&#39;importe quelle version de [!DNL Payment Services] peuvent annuler les autorisations.

_9 Juin 2023_

![Nouveau](../assets/new.svg)<!-- Issue PAY-4288 --> Désormais, les commerçants peuvent [configurer _uniquement_ les boutons de paiement PayPal](payments-options.md#use-only-paypal-payment-buttons)—et _ne pas_ utiliser l&#39;option de paiement par carte de crédit PayPal. Cela permet aux commerçants de fournir diverses options de paiement, y compris des boutons de paiement Venmo et PayPal, et d&#39;utiliser un fournisseur de carte de crédit existant au lieu de l&#39;option de paiement par carte de crédit PayPal.

![Nouveau](../assets/new.svg)<!-- Issue PAY-4050 --> Ajout d&#39;une [vue de visualisation des données](payouts.md#payouts-data-visualization-view), qui s&#39;affiche sur la page d&#39;accueil du service de paiement, pour le rapport État du paiement des commandes.

![Correction d&#39;un problème](../assets/fix.svg)<!-- Issue PAY-4486--> Auparavant, le bouton PayPal PayLater n&#39;apparaissait pas dans le passage en caisse pour les commerçants britanniques. Ce problème est résolu.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-4485--> Les vues de visualisation des données de rapport apparaissent désormais sur l’Accueil [!DNL Payment Services] lorsque [!DNL Payment Services] est désactivé.

_25 Janvier 2023_

![Problème connu](../assets/bug.svg)<!-- Issue PAY-4102 --> Les nouvelles installations de [!DNL Payment Services] ne parviennent pas à configurer les services Commerce, ce qui rend [!DNL Payment Services] inutilisable. Pour résoudre ce problème, mettez à jour votre extension [!DNL Payment Services] vers la version 1.5.3.

_12 Septembre 2022_

![Nouveau](../assets/new.svg)<!-- Issue PAY-3705 --> Le `increment_id` peut désormais être utilisé pour rapprocher les paiements dans des systèmes ERP externes. Il est propagé aux `custom_id` _et_ `invoice_id`, visibles dans le webhook PayPal et dans les détails de l’activité du commerçant pour un paiement.

_31 Août 2022_

![Correction d’un problème](../assets/fix.svg)<!-- Issue PAY-3629 --> Lorsqu’un nouveau commerçant accède à l’Accueil [!DNL Payment Services] pour la première fois, la page se charge désormais immédiatement pour afficher le contenu au lieu d’exiger une actualisation de page.

_9 Août 2021_

![Nouveau](../assets/new.svg)<!-- Issue PAY-3420 --> Apple Pay est désormais disponible en tant que bouton intelligent PayPal. Cette [option de paiement](payments-options.md#apple-pay-button) permet aux clients d&#39;utiliser la fonction Touch ID sur leur appareil iOS ou macOS pour sélectionner Apple Pay. Apple Pay traite le paiement à l’aide des informations de paiement par carte de crédit et de débit stockées sur l’appareil.

_28 Juin 2021_

![Nouveaux](../assets/new.svg)<!-- Issue PAY-1720 --> litiges relatifs aux commandes en magasin sont désormais disponibles dans [le rapport État du paiement des commandes](order-payment-status.md#view-disputes). Vous pouvez résoudre les litiges en accédant directement au Centre de résolution PayPal à partir de [!DNL Payment Services].

![Les nouvelles &#x200B;](../assets/new.svg)<!-- Issue PAY-2854 --> améliorations de l’expérience utilisateur de l’accueil [!DNL Payment Services] incluent la possibilité de modifier une configuration au niveau de l’héritage actuel et des améliorations de l’affichage de l’en-tête et de la navigation.

![Nouveau](../assets/new.svg)<!-- Issue PAY-2854 --> Vous pouvez désormais voir des avertissements lorsque vous passez du mode sandbox au mode production et lorsque vous tentez de quitter une vue avec des mises à jour qui n’ont pas été enregistrées.

![Nouveau](../assets/new.svg)<!-- Issue PAY-2761 --> Vous pouvez désormais personnaliser les données qui s&#39;affichent dans le [rapport État du paiement des commandes](order-payment-status.md#show-and-hide-columns) et le [rapport des paiements](payouts.md#show-and-hide-columns) en affichant ou masquant les colonnes à l&#39;aide du contrôle Paramètres des colonnes.

+++

>[!NOTE]
>
> Les versions se produisent fréquemment pour fournir de nouvelles fonctionnalités et de nouveaux correctifs si nécessaire. Le planning de publication n’est pas fixe.

## v2.17.1

_16 Novembre 2026_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.6 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-7254 --> Correction d&#39;un problème en raison duquel la case à cocher des termes et conditions était désactivée après l&#39;approbation du paiement PayPal, empêchant les acheteurs de passer en caisse.

## v2.17.0

_22 Octobre 2026_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.6 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-6722 --> Désormais, les commerçants peuvent configurer une page d&#39;évaluation facultative pour le passage en caisse PayPal Express afin que les acheteurs puissent consulter les quantités totales finales et les conditions générales applicables avant de passer une commande. Consultez la [page de vérification de PayPal Express](payments-options.md#paypal-express-review-page) pour plus d&#39;informations.

![Nouveau](../assets/new.svg)<!-- PAY-6668 --> Les commerçants éligibles ayant un contrat de surcapture PayPal peuvent désormais capturer plus que le montant autorisé à l&#39;origine lors de la facturation d&#39;une commande, dans les limites approuvées par PayPal. Consultez [Overcapture](over-capture.md) pour connaître les exigences et la configuration.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-7062 --> Correction d’un problème en raison duquel le paramètre [!DNL Google Pay] **[!UICONTROL Button Type]** ne modifiait pas le libellé du bouton lors de l’affichage du bouton Google Pay sur la page du paiement.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-7063 --> Correction d’un problème qui empêchait les acheteurs de passer en caisse avec PayPal, Pay Later ou Venmo express après avoir fermé et rouvert la fenêtre de paiement.

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-6952 --> Correction d&#39;une incohérence entre le montant de la taxe d&#39;expédition qui empêchait l&#39;exécution du paiement express PayPal lorsque les acheteurs sélectionnaient une option d&#39;expédition payée.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6939 --> Ajout de la prise en charge des [défis d’authentification sécurisée 3D](security.md#3ds) lorsque les acheteurs paient avec une carte de crédit enregistrée.

## v2.16.1

_10 Août 2026_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.6 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-6769 --> Correction d&#39;un problème intermittent sur les storefronts EDS qui utilisent des boutons intelligents PayPal et qui entraînait l&#39;indisponibilité de certains modes de paiement sur la page de passage en caisse.

## v2.16.0

_27 Juillet 2026_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.6 et ultérieures

![Nouveau problème](../assets/new.svg)<!-- Issue PAY-6510 --> Les commerçants peuvent désormais intégrer en libre-service un autre compte PayPal à la portée du site web directement à partir de [!DNL Commerce Admin]. [!DNL Payment Services] L’Accueil comprend désormais un bouton **[!UICONTROL Connect a different PayPal account for a website]** qui redirige vers la page de configuration d’administration pour les modes de paiement. Voir [Connecter un compte PayPal différent pour un site Web](connect-website-account.md) pour plus d&#39;informations.

## v2.15.0

_15 Juin 2026_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.6 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-6564 --> Désormais, le passage en caisse express [!DNL Google Pay] peut afficher les modes d’expédition sur la feuille de paiement Google à l’aide de rappels d’expédition côté client. Les acheteurs sélectionnent donc l’expédition avant de confirmer le paiement. Les commerçants peuvent afficher ou masquer une étape de révision de Google Pay distincte en utilisant **[!UICONTROL Skip Review]** dans la [configuration de Google Pay](configure-admin.md#google-pay). Lorsque l’étape de révision est ignorée, les options d’expédition restent dans la feuille lorsque l’adresse du portefeuille ou le mode d’expédition change.

![Nouveau](../assets/new.svg)<!-- PAY-6565 --> Désormais, les acheteurs peuvent appliquer un code promotionnel dans la feuille de paie express [!DNL Google Pay], que l&#39;étape de révision de Google Pay apparaisse ou non. Un seul code peut être appliqué par feuille de paie, même dans les magasins qui autorisent plusieurs coupons par commande. Voir [Options de paiement](payments-options.md#google-pay-button) pour plus d&#39;informations.

![Nouveau](../assets/new.svg)<!-- PAY-6567 --> Désormais, le passage en caisse express de [!DNL Apple Pay] est disponible dans Chrome, Firefox et Microsoft Edge, en plus de Safari. Sur l’ordinateur de bureau, les acheteurs peuvent numériser un code QR avec un iPhone exécutant iOS 18 ou une version ultérieure pour effectuer le paiement dans la feuille de paie Apple. Les placements express (par exemple, sur la page des détails du produit) doivent être activés dans la [configuration d&#39;Apple Pay](configure-admin.md#apple-pay).

![Nouveau](../assets/new.svg)<!-- PAY-6566 --> Désormais, les acheteurs peuvent appliquer ou supprimer un seul code de remise dans la feuille de paie express [!DNL Apple Pay] et les totaux sont mis à jour dans la feuille. Créez et activez les règles de prix de panier dans Admin comme d’habitude.

![Nouveau](../assets/new.svg)<!-- PAY-6151 --> Désormais, [!DNL Apple Pay] sur les pages Détails du produit et de passage en caisse Luma s’affiche via le SDK Payments afin que l’expérience corresponde à la dernière intégration PayPal utilisée pour le passage en caisse express.

![Nouveau](../assets/new.svg)<!-- PAY-6611 --> Désormais, la page Détails de la commande [!DNL Adobe Commerce] affiche des détails de paiement supplémentaires pour les transactions traitées via [!DNL Payment Services], y compris [!DNL PayPal] l’ID de transaction, l’ID de débogage PayPal, l’adresse e-mail du payeur, l’éligibilité de la protection du commerçant et les codes de vérification AVS/CVV. Voir [3DS](security.md#3ds) pour plus d’informations.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6513 --> Correction d’un problème en raison duquel un message d’erreur [!DNL Apple Pay] pouvait toujours s’afficher sur la page de succès de la commande après une tentative de paiement ayant échoué et un passage en caisse réussi ultérieurement.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6585 --> Correction d’un problème en raison duquel la feuille de paie [!DNL Apple Pay] express affichait une erreur **[!UICONTROL Please select a state/region]** pour les adresses au Royaume-Uni et en Europe où l’État/la région n’était pas un champ obligatoire.

## v2.14.0

_26 Février 2026_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-6400 --> Ajout d&#39;une configuration **[!UICONTROL Line Items Enabled]** pour activer ou désactiver l&#39;envoi d&#39;éléments de ligne et de la répartition des montants à PayPal. Ce paramètre permet de résoudre les problèmes de passage en caisse lorsque des extensions tierces ajoutent des frais personnalisés qui ne sont pas pris en charge par [!DNL Payment Services]. Voir [Éléments de ligne](line-items.md) pour plus d&#39;informations.

![Nouveau](../assets/new.svg)<!-- PAY-6457 --> Ajout de [boutons de paiement express au début du passage en caisse](payments-options.md#express-checkout-buttons) pour encourager des passages en caisse plus rapides.

![Nouveau](../assets/new.svg)<!-- PAY-6458 --> Ajout de la prise en charge des [méthodes de paiement locales (LPM)](payments-options.md#local-payment-methods) pour les options de paiement locales et spécifiques à la région. Les commerçants peuvent activer ou désactiver les LPM disponibles directement dans [Commerce](configure-admin.md#local-payment-methods).

![Nouveau](../assets/new.svg)<!-- PAY-6377 --> Ajout d’une configuration sandbox [Pays de l’acheteur](sandbox.md#buyers-country) pour simuler l’emplacement de l’acheteur et contrôler les modes de paiement rendus.

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-6458 --> Amélioration de la compatibilité avec les filtres de fraude de PayPal en transmettant les données d&#39;adresse électronique de l&#39;acheteur, améliorant ainsi les fonctionnalités de protection contre la fraude.

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-6413 --> Correction d&#39;un problème en raison duquel le passage en caisse PayPal ne pouvait pas être effectué pour les produits virtuels en raison d&#39;une adresse de livraison manquante.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6450 --> Correction d’un problème en raison duquel les erreurs de passage en caisse du bouton PayPal n’étaient pas gérées correctement sur les pages de détails du produit, le minicart, le panier et le haut de la caisse.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6453 --> La désactivation du flux de rappels d’expédition côté serveur lors de l’extraction de GraphQL afin d’éviter les conflits lors de l’extraction.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6456 --> Mise à jour de la description de la configuration [Apple Pay](configure-admin.md#apple-pay) afin de clarifier le fait qu’Apple rejette les paiements provenant de domaines non vérifiés. Les commerçants doivent vérifier tous les domaines où des boutons Apple Pay sont utilisés. Des restrictions par pays s’appliquent.

## v2.13.3

_14 Janvier 2026_

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6399 --> Correction d’un problème en raison duquel une carte de coffre incorrecte était utilisée lors d’une extraction d’administration. Désormais, la carte sélectionnée est utilisée correctement lors d’une commande.

## v2.13.2

_5 Janvier 2026_

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6390 --> Améliorations et optimisations générales grâce à l’implémentation d’une minimisation JS améliorée.

## v2.13.1

_18 Décembre 2025_

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6355 --> Correction d’un problème en raison duquel les commerçants ne pouvaient pas sélectionner de méthode d’expédition lors du passage en caisse.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6347 --> Amélioration de la résilience de passage en caisse en supprimant les appels API inutiles.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6368 --> Mise en œuvre d’un mécanisme de secours pour charger le SDK Payments lorsque le domaine principal n’est pas disponible, en veillant à ce que les champs de carte de crédit restent accessibles pendant le passage en caisse.

## v2.13.0

_10 Novembre 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-xxxx --> Désormais, [!DNL Payment Services] prend en charge le mode **Paiement unique (OTC)** de PayPal, avec les informations de contact et de livraison intégrées.

![Nouvelle](../assets/new.svg)<!-- PAY-xxxx --> expérience mobile améliorée via l’**authentification du commutateur d’applications PayPal**, ainsi que l’intégration améliorée de l’API pour des parcours d’utilisation plus fluides. Cette fonctionnalité est uniquement disponible pour les clients basés aux États-Unis [!DNL Payment Services].

![Nouveau](../assets/new.svg)<!-- PAY-xxxx --> Ajout de la prise en charge de l’authentification **3D Secure (3DS)** pour Fastlane afin de répondre aux exigences d’**authentification forte du client (SCA)**. Cela permet aux commerçants du Royaume-Uni et de l&#39;UE [!DNL Payment Services] de traiter les transactions avec l&#39;**authentification 3DS**, ce qui améliore la prévention des fraudes et garantit la conformité aux réglementations régionales.

![Nouveau](../assets/new.svg)<!-- PAY-xxxx --> Désormais, [!DNL Payment Services] commerçants peuvent choisir entre **thèmes clairs et sombres** pour le composant Passage en caisse Fastlane, ce qui permet aux pages de passage en caisse de correspondre à la conception de leur site. Si les styles personnalisés ne répondent pas aux normes d’accessibilité, le système rétablit automatiquement les paramètres par défaut.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-xxxx --> de chargeur lors du **passage en caisse de l’administrateur avec le défi 3DS**.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-xxxx --> Amélioration de la **validation lors du stockage de la configuration de paiement** via l’API.

## v2.12.2

_23 Septembre 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-6275 --> Refus de [!DNL Fastlane] transactions en mode de capture : ne plus créer de commandes dans Commerce.

## v2.12.1

_18 Septembre 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Problème corrigé](../assets/fix.svg)<!-- PAY-6164 --> Désormais, [!DNL Payment Services] utilise la devise de base pour les méthodes d’expédition disponibles dans le [rappel d’expédition côté serveur (SSSC) PayPal](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module).

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6267 --> Le bloc **Expédier à** est masqué sur la page de passage en caisse lorsque **l’option de retrait en magasin (ISPU)** est sélectionnée.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-6271 --> Désormais, [!DNL Payment Services] affiche les détails de carte de crédit enregistrés à partir de PayPal PayFlow dans la section **Compte client** > **Modes de paiement stockés**.

## v2.12.0

_20 Août 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-6022 --> [Fastlane](https://experienceleague.adobe.com/fr/docs/commerce/payment-services/payments-checkout/payments-options) offre un achat plus rapide lors des passages en caisse des invités.

![Nouveau](../assets/new.svg)<!-- PAY-6168 --> Ajout de la mutation [`addProductsToNewCart`](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/mutations/) à [!DNL Payment Services] pour permettre des transitions plus fluides et une meilleure réutilisation du panier.

![Nouveau](../assets/new.svg)<!-- PAY-6169 --> Ajout de la mutation [`setCartAsInactive`](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/mutations/) à [!DNL Payment Services] pour améliorer la gestion du cycle de vie des devis.

![Nouveau](../assets/new.svg)<!-- PAY-6227 --> Lors du passage en caisse avec PayPal, [!DNL Payment Services] ignore la fenêtre contextuelle de confirmation de commande pour accélérer le processus d&#39;achat. Cette fonction est activée par le rappel d&#39;expédition côté serveur [&#128279;](payments-options.md#server-side-shipping-callbacks-for-paypal-payment-buttons), qui calcule l&#39;expédition et les totaux directement dans la page de vérification PayPal.

![Nouveau](../assets/new.svg)<!-- PAY-6234 --> Ajout d&#39;une nouvelle fonctionnalité pour l&#39;option de paiement [Payer plus tard](https://experienceleague.adobe.com/fr/docs/commerce/payment-services/payments-checkout/payments-options). Désormais, le configurateur de messagerie BNPL offre plus de flexibilité pour afficher les messages BNPL à payer plus tard sur les pages de passage en caisse des clients.

![Problème résolu](../assets/fix.svg)<!-- PAY-5505 --> Désormais, [!DNL Payment Services] définit le devis comme inactif lorsqu’un pop-up Google Pay ou PayPal est fermé dans la page du produit.

![Problème résolu](../assets/fix.svg)<!-- PAY-5754 --> [!DNL Payment Services] n&#39;autorise plus la création de commandes à partir de devis vides.

## v2.11.1

_14 Mars 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correction d’un problème](../assets/fix.svg)<!-- PAY-5849 --> Correction d’un problème qui affectait [Éléments de ligne](line-items.md) lors du passage en caisse. Désormais, [!DNL Payment Services] a amélioré la fiabilité du processus de passage en caisse pour **Éléments de ligne**. Si vous rencontrez un problème similaire, contactez votre représentant commercial [!DNL Payment Services] pour obtenir de l’aide.

## v2.11.0

_13 Mars 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures


![Nouveau](../assets/new.svg)<!-- PAY-5938 --> Désormais, [!DNL Payment Services] permet aux commerçants de gérer les paramètres de paiement afin de maximiser la flexibilité de leur entreprise. Cette version améliore la possibilité de joindre [plusieurs comptes PayPal](configure-admin.md#use-multiple-paypal-accounts) pour les régions et les marques prises en charge par un commerçant. Notre équipe des ventes peut fournir un lien d’intégration pour configurer votre site web et les portées d’affichage de la boutique.

![Nouveau](../assets/new.svg)<!-- PAY-5968 --> Désormais, [!DNL Payment Services] met à jour la configuration d’administration avec les valeurs **ID de vendeur PayPal** et **Statut de vendeur PayPal**. Ces valeurs offrent aux commerçants une meilleure visibilité sur le statut de leur compte PayPal.

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-5816 --> Restauration de la fonctionnalité de commande normale dans [!DNL Payment Services] en résolvant un problème qui provoquait des erreurs dans tous les emplacements de commande avec la version v2.9.0.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-5825 --> Correction d’un problème en raison duquel le mini-panier Apple Pay utilisait une URL de totaux estimés incorrecte pour les clients connectés. Désormais, [!DNL Payment Services] assure des calculs totaux précis.

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-5826 --> Amélioration de la fiabilité de la gestion des commandes en résolvant un problème qui provoquait une erreur HTTP 500 lors du changement du statut du devis en `inactive`.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-5849 --> Correction d’un problème en raison duquel `LineItemProvider` générait des exceptions pour les quantités décimales inférieures à 1. Désormais, [!DNL Payment Services] offre une meilleure prise en charge des quantités fractionnaires.

![Problème résolu](../assets/fix.svg)<!-- PAY-5868 --> Correction d&#39;une erreur de montant de carte cadeau lors du passage en caisse. [!DNL Payment Services] garantit désormais des valeurs précises pendant le processus de passage en caisse.

![Correction d&#39;un problème](../assets/fix.svg)<!-- PAY-5911 --> Résolution d&#39;erreurs lors de la création d&#39;une expédition pour les commandes passées à l&#39;aide de méthodes de paiement en ligne autres que [!DNL Payment Services], améliorant ainsi la fiabilité globale.

![Problème résolu](../assets/fix.svg)<!-- PAY-5954 --> [!DNL Payment Services] offre désormais une expérience de passage en caisse plus fluide en résolvant un problème où Apple Pay n’avait pas passé de commande lorsqu’une autre carte de crédit a été sélectionnée dans le portefeuille.

![Problème résolu](../assets/fix.svg)<!-- PAY-5971 --> [!DNL Payment Services] ne redirige plus les clients vers la page de révision des commandes en cas d’échec d’Apple Pay, ce qui évite les perturbations inutiles lors du passage en caisse.

## v2.10.3

_24 Février 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correction d’un problème](../assets/fix.svg)<!-- PAY-xxxx --> Amélioration de la stabilité et des performances globales.

![Correction d’un problème](../assets/fix.svg)<!-- PAY-xxxx --> Améliorations et optimisations générales. Correction de bugs critiques dans la version v2.10.2.

## v2.10.2

_21 Février 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Problème connu](../assets/bug.svg)<!-- PAY-xxxx --> : contient des bogues critiques qui peuvent affecter la stabilité et les performances. Adobe recommande d’effectuer une mise à niveau vers la version v2.10.3 au lieu d’utiliser cette version (v2.10.2).

## v2.10.1

_5 Février 2025_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5813 --> Ajout de la prise en charge d’Adobe Commerce 2.4.8 et de PHP 8.4.

## v2.10.0

_13 Décembre 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5702 --> [!DNL Payment Services] prend désormais en charge les points d’entrée GraphQL pour le stockage en chambre forte sans achat, ce qui permet aux clients d’enregistrer leurs modes de paiement sans effectuer de transaction.

![Nouveau](../assets/fix.svg)<!-- PAY-5789 --> [!DNL Payment Services] prend désormais en charge l&#39;authentification sécurisée [3D avec Google Pay](security.md#3ds), ce qui renforce la sécurité des commerçants et des clients lors des transactions de paiement.

![Correctif](../assets/fix.svg)<!-- PAY-5703 --> [!DNL Payment Services] permet aux [&#x200B; clients d&#39;enregistrer leurs cartes directement dans leur **Mon compte**](vaulting.md#vaulting-without-purchase), ce qui améliore la commodité et simplifie les paiements futurs. `Vault without purchase functionality might not be 100% compatible with Adobe Commerce 2.4.4 due to a known issue with` [`GraphQL authorization mechanisms`](https://developer.adobe.com/commerce/webapi/graphql/usage/authorization-tokens).

![Correction](../assets/fix.svg)<!-- PAY-5762 --> d&#39;un problème en raison duquel les codes coupon n&#39;étaient pas appliqués sur la page de révision de la commande lorsque la commande était lancée à partir de la page des détails du produit (PDP).

![Correctif](../assets/fix.svg)<!-- PAY-5792 --> [!DNL Payment Services] affiche désormais les descriptions et les adresses de facturation des [&#x200B; cartes voûtées sur la page de passage en caisse](vaulting.md), ce qui donne aux clients une plus grande visibilité sur leurs modes de paiement enregistrés.

![Correctif](../assets/fix.svg)<!-- PAY-5793 --> [!DNL Payment Services] permet aux commerçants de stocker l&#39;adresse de facturation des cartes voûtées directement à partir de la page de passage en caisse, en veillant à ce que les informations de paiement soient exactes et complètes.

## v2.9.0

_7 Novembre 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5629 --> [!DNL Payment Services] prend désormais en charge une **URL SDK mise à niveau pour Apple Pay**, ce qui améliore l’intégration pour les commerçants utilisant Apple Pay. Cette fonctionnalité est compatible avec macOS 14 et versions ultérieures. Les appareils exécutant des versions antérieures de macOS n’afficheront pas cette fonctionnalité.

![Nouveau](../assets/new.svg)<!-- PAY-5630 --> Mise à jour des pages **Passage en caisse**, **Produit**, **Panier** et **MiniPanier** afin de prendre en charge l’URL SDK **mise à niveau pour Apple Pay**, ce qui améliore l’expérience utilisateur des commerçants qui proposent Apple Pay comme option de paiement.

![Nouveau](../assets/new.svg)<!-- PAY-5635 --> Amélioration des estimations d’expédition **basées sur l’adresse Apple Pay**, ce qui permet aux clients d’afficher des coûts d’expédition précis lors du passage en caisse.

![Correction](../assets/fix.svg)<!-- PAY-5661 --> de divers problèmes **[!DNL Payment Services]lors du passage en caisse**, améliorant la fiabilité du processus de paiement pour les commerçants et les acheteurs.

![Correction](../assets/fix.svg)<!-- PAY-5692 --> d&#39;un problème en raison duquel le prénom et le nom du **client** n&#39;étaient pas ajoutés à la commande lors de l&#39;utilisation de **boutons intelligents pour le passage en caisse express**.

![Correction](../assets/fix.svg)<!-- PAY-5712 --> Correction d&#39;un problème en raison duquel les commerçants **ne pouvaient pas effectuer la commande à l&#39;aide de l&#39;option de paiement de la commande avec un sous-total nul** lorsque le montant total était gratuit.

## v2.8.1

_13 Septembre 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correction](../assets/fix.svg)<!-- PAY-5644 --> d’un problème lié au cache des paramètres SDK lors de l’utilisation de plusieurs portées dans [!DNL Payment Services]. La configuration de SDK est désormais mise en cache séparément pour chaque portée au lieu d’être sous une seule clé. Cela garantit que le cache de chaque portée est invalidé indépendamment, ce qui améliore la fiabilité lors de la gestion de plusieurs portées.

## v2.8.0

_13 Septembre 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5499 --> [!DNL Payment Services] prend désormais en charge l&#39;envoi d&#39;informations de numéro de suivi à PayPal lorsqu&#39;un [numéro de suivi est saisi](track-shipment.md) dans Adobe Commerce.

![Correctif](../assets/fix.svg)<!-- PAY-5626 --> [!DNL Payment Services] a optimisé le processus de requête au registre des commerçants lorsque les clients visitent la page de passage en caisse de Commerce. Auparavant, des demandes distinctes étaient effectuées pour chaque mode de paiement (champs hébergés, Google Pay, Apple Pay et boutons intelligents). Cette amélioration réduit le nombre d’appels et améliore les performances et l’efficacité pendant le processus de passage en caisse.

![Correctif](../assets/fix.svg)<!-- PAY-5645 --> [!DNL Payment Services] empêche désormais l’ouverture de la fenêtre contextuelle PayPal/Google Pay si l’acheteur n’a pas accepté les conditions générales personnalisées créées par le vendeur sur la page de passage en caisse.

![Correctif](../assets/fix.svg)<!-- PAY-5648 -->  [!DNL Payment Services] a résolu un problème lié à la répartition par ligne de la taxe sur le portail PayPal. Si la taxe est associée aux frais d&#39;expédition d&#39;une commande, la taxe sera incluse dans les frais d&#39;expédition et sera visible de cette manière dans les détails de ligne affichés sur le portail PayPal.

## v2.7.0

_2 Août 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-4844 --> [!DNL Payment Services] prend désormais en charge [les données d’élément de ligne au niveau de la commande](line-items.md). Cette fonctionnalité permet aux commerçants de voir des informations détaillées sur les articles d’une commande, telles que les détails du produit, la quantité et le prix (y compris la taxe de vente, les remises et d’autres informations pertinentes).

![Nouveau](../assets/new.svg)<!-- PAY-5380 --> [!DNL Payment Services] améliore la configuration [dans l’expérience d’administration](configure-admin.md#general-configuration) pour les commerçants afin de faciliter et de rendre plus intuitif le processus d’intégration. Cette fonctionnalité permet aux commerçants de réinitialiser leurs [!DNL Payment Services] identifiants.

![Nouveau](../assets/new.svg)<!-- PAY-5255 --> [!DNL Payment Services] inclut une [notification d&#39;échec de paiement](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-payment-failed-emails). Cette fonctionnalité fournit des notifications en temps quasi réel des échecs de paiement aux commerçants, de sorte que les commandes peuvent être enregistrées en contactant l’acheteur et en améliorant potentiellement la résolution des problèmes.

![Correctif](../assets/fix.svg)<!-- PAY-5469 --> Correction d’un problème en raison duquel la fenêtre contextuelle de paiement de **Google était bloquée par Safari**. Les acheteurs peuvent désormais effectuer leurs transactions de paiement Google Pay sur Safari.

![Correctif](../assets/fix.svg)<!-- PAY-5492 --> Correction d’un problème survenant lorsqu’un commerçant ajoute des conditions générales personnalisées à la page de passage en caisse. Lors d’une [commande express](payments-options.md#standard-vs-advanced-payments-experience), un acheteur peut désormais accepter ces conditions générales pour finaliser la commande sans problème.

![Correction](../assets/fix.svg)<!-- PAY-5532 --> de l&#39;amélioration des fonctionnalités de retrait en magasin (ISPU) avec **InstantPurchase**. Les **méthodes de livraison ISPU** ne s&#39;affichent plus lorsqu&#39;un acheteur passe une commande avec **InstantPurchase**.

![Correctif](../assets/fix.svg)<!-- PAY-5606 --> Correction d’un problème dans le sélecteur de pays **Page de configuration** qui se produisait lorsque le pays du commerçant était défini sur **Allemagne**.

## v2.6.0

_4 Juin 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-4877 --> Désormais, [!DNL Payment Services] prend en charge les [fonctionnalités de tarification L2/L3](levels-card-payment-transactions.md#level-2-and-level-3). Cette fonctionnalité est uniquement disponible pour les clients [!DNL Payment Services] pour lesquels le prix IC++ est activé. Si vous souhaitez utiliser les données de traitement L2/L3 pour [!DNL Payment Services], contactez votre gestionnaire de compte [!DNL Payment Services].

![Le correctif](../assets/fix.svg)<!-- PAY-5455 -->[!DNL Payment Services] vous permet d’activer Apple Pay directement à partir de l’extension sans télécharger et héberger le fichier d’association de domaine [&#128279;](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).

## v2.5.0

_23 Avril 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Le correctif](../assets/fix.svg)<!-- Issue PAY-5396 -->[!DNL Payment Services] prend désormais en charge les [instructions Adobe Commerce pour le paramètre `--db-prefix`](https://experienceleague.adobe.com/fr/docs/commerce-operations/installation-guide/advanced#install-from-the-command-line) pour Adobe Commerce versions 2.4.7 et ultérieures.

## v2.4.3

_16 Avril 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correction](../assets/fix.svg)<!-- Issue PAY-5106 --> d&#39;un problème qui renseignait incorrectement les totaux des montants des commandes lors du passage en caisse entre PayPal et Adobe Commerce. Désormais, les commerçants peuvent s’assurer que les totaux des montants des commandes sont corrects lors de la commande.

## v2.4.2

_11 Avril 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue xxx --> Prise en charge ajoutée d’Adobe Commerce 2.4.7.

## v2.4.1

_4 Avril 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correctif](../assets/fix.svg)<!-- PAY-5322 --> Correction d’un problème de compatibilité PCI avec les versions plus récentes d’Adobe Commerce. Désormais, [!DNL Payment Services] est adapté aux exigences de passage en caisse dans Adobe Commerce en tant qu’option de paiement.

![Fix](../assets/fix.svg)<!-- PAY-5323 --> PayLater et Venmo s’affichent correctement dans Adobe Commerce. Correction d’une erreur qui empêchait l’administrateur d’afficher les options de basculement PayLater et Venmo.

## v2.4.0

_20 Mars 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Les nouveaux](../assets/new.svg)<!-- PAY-4868 --> commerçants peuvent [configurer Google Pay tout au long de l&#39;expérience d&#39;achat](payments-options.md), comme les autres boutons de paiement dans [!DNL Payment Services] via l&#39;administrateur.

![Nouveau](../assets/new.svg)<!-- PAY-4381 --> [Payment Services prend en charge Google Pay via GraphQL](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/), ce qui permet aux commerçants de bénéficier d’une expérience Commerce découplée grâce au mode de paiement Google Pay.

![Nouveau](../assets/new.svg)<!-- PAY-4878 --> Désormais, la fonctionnalité de passage en caisse de base [!DNL Payment Services] est proposée aux commerçants Adobe Commerce et Magento Open Source.[!DNL Payment Services] peut désormais prendre en charge les commerçants ayant des activités dans 200 zones géographiques à travers le monde.[!DNL Payment Services] Le paiement de base fournit des options de débit/crédit, PayPal, Venmo (le cas échéant) et PayLater (le cas échéant) dans une intégration en libre-service.

![Correction](../assets/fix.svg)<!-- PAY-5291 --> La réception de la confirmation de paiement pour certaines transactions peut être retardée. Dans ce cas, les commerçants peuvent désormais obtenir un statut de paiement mis à jour pour une commande. [Les services de paiement détectent le statut en attente d&#39;une transaction de paiement](order-payment-status.md#payment-status-updates) dans une commande en détectant les transactions en attente et en surveillant de manière proactive ces transactions et en mettant à jour le moment où le statut en attente a été capturé.

## v2.3.4

_1Er Mars 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5244 --> Correction de la compatibilité de passage en caisse asynchrone.

![Correction](../assets/fix.svg)<!-- PAY-5253 --> d&#39;une erreur qui empêchait la suppression d&#39;un jeton de coffre n&#39;appartenant pas à [!DNL Payment Services].

## v2.3.3

_14 Février 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5048 --> Ajout de la prise en charge de PHP 8.3

![Correction](../assets/fix.svg)<!-- PAY-5048 --> d&#39;une erreur avec l&#39;indicateur `is_deleted`. Désormais, les commandes n’échouent pas en raison du statut `Rejected` envoyé à partir de l’extension.

## v2.3.2

_26 Janvier 2024_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correction](../assets/fix.svg)<!-- PAY-5183 --> de problèmes de performances REST/GraphQL. Désormais, le bouton de carte de crédit s’affiche lors de la récupération via l’API.

## v2.3.1

_7 Décembre 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-5047 --> Le type de marque de carte de crédit/débit ou de mode de paiement est désormais disponible à partir des emplacements suivants :

- la page des commandes client sur le storefront
- e-mail de confirmation de commande envoyé à l’acheteur
- dans la vue [détails de la commande](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/order-management/orders/order-processing#view-an-order) de l’administrateur Commerce.

## v2.3.0

_1Er Décembre 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-4381 --> [Les services de paiement prennent désormais en charge l’intégration de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/payment-services-extension/). Avec la prise en charge par GraphQL des boutons de paiement PayPal, des champs hébergés et d&#39;Apple Pay,[!DNL Payment Services] prend désormais en charge une configuration Commerce découplée.

## v2.2.1

_27 Septembre 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

<!-- Issue PAY-4870 --> Correction d’un problème qui renseignait incorrectement le nouvel attribut d’en-tête dans Storefront lors de l’envoi de la version de l’extension avec la dernière version. Auparavant, avec la version `1.3.0` du connecteur Commerce Services, vous ne pouviez pas étendre `User-Agent header` à partir de l’extension [!DNL Payment Services].

## v2.2.0

_30 Août 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- PAY-4638 --> Ajout d’une intégration [avec Signifyd](fraud-protection.md), qui fournit des services automatisés de protection contre la fraude.

![Nouveau](../assets/new.svg)<!-- PAY-3981 --> [Apple Pay promu vers une option de paiement distincte](payments-options.md#apple-pay-button), en dehors des boutons de paiement PayPal, pour augmenter la visibilité de l&#39;option de paiement pour l&#39;acheteur et permettre aux commerçants de contrôler l&#39;emplacement et le style d&#39;Apple Pay.

![Nouveau](../assets/new.svg)<!-- PAY-4002 --> Amélioration de l’expérience utilisateur lors du passage en caisse des champs de carte de crédit, y compris des améliorations du style, telles que l’ajout d’icônes de paiement, afin de réduire la charge cognitive de l’acheteur et d’augmenter les conversions.

![Nouvelle](../assets/new.svg)<!-- PAY-4002 --> Fonctionnalité ajoutée pour permettre aux commerçants de [trier l&#39;ordre de leurs options de paiement](configure-admin.md#paypal-payment-buttons) afin de donner la priorité à certaines options de paiement. Cette fonctionnalité encourage un taux de conversation de passage en caisse plus élevé.

![Les nouveaux commerçants](../assets/new.svg)<!-- PAY-4035 --> peuvent désormais surveiller efficacement l&#39;intégrité de leurs magasins et identifier tout problème de transaction à l&#39;aide du nouveau [rapport de transactions](reporting.md#transactions-report-view) disponible sur la page d&#39;accueil de l&#39;administrateur[!DNL Payment Services]. Le rapport présente également des données sur les taux d’autorisation des transactions et les tendances négatives des transactions.

## v2.1.0

_9 Juin 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue xxx --> Ajout de la prise en charge d’Adobe Commerce 2.4.7-bêta1.

![Nouveau](../assets/new.svg)<!-- Issue xxx --> Ajout de [disponibilité dans les pays suivants et les devises associées](compatibility.md#standard-vs-advanced-payment-services-experience) : Australie, France, Royaume-Uni.

![Nouveau](../assets/new.svg)<!-- Issue PAY-4296 --> ajout de [ressources étendues pour les rôles d&#39;administrateur](configure-admin.md#configure-roles) afin de garantir que les utilisateurs administrateurs puissent créer et gérer des commandes pour les clients et puissent voir[!DNL Payment Services] dans le menu Ventes.

![Nouveau](../assets/new.svg)<!-- Issue PAY-4236 --> ajouté [l&#39;annulation automatique pour les commandes qui entraînent des erreurs lors du passage en caisse](checkout.md#order-auto-voided-if-error).

![Nouvelle](../assets/new.svg)<!-- Issue PAY-4183 --> fonctionnalité créée pour [afficher le bouton d&#39;option de paiement par carte de crédit/débit](payments-options.md#paypal-debit-or-credit-card-button) sur la page de passage en caisse.

## v2.0.0

_10 Mars 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue PAY-4152 --> Ajout de la prise en charge de PHP 8.2 et Adobe Commerce 2.4.6. Non compatible avec PHP 7.x.

## v1.6.1

_10 Mars 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.4 et ultérieures

![Correctif](../assets/fix.svg)<!-- Issue PAY-4226 --> Correction d’un problème qui empêchait les nouveaux commerçants [!DNL Payment Services] d’utiliser le passage en caisse dans l’administrateur.[!DNL Payment Services] utilisait précédemment l’ID de client Commerce, qui n’existe pas pour les nouveaux clients.

![Correction](../assets/fix.svg)<!-- Issue PAY-4205 --> d&#39;un problème en raison duquel l&#39;état de l&#39;adresse de livraison spécifiée était remplacé par l&#39;état dans les paramètres de taxe par défaut lors du passage en caisse à l&#39;aide de l&#39;option [PayPal](payments-options.md#paypal-payment-buttons). Désormais, les clients peuvent faire expédier leurs commandes vers un état autre que celui configuré par défaut dans les paramètres fiscaux du commerçant.

![Correction](../assets/fix.svg)<!-- Issue PAY-4202 --> d&#39;un problème empêchant les clients d&#39;utiliser le coffre-fort par carte pour effectuer un achat ou supprimer un mode de paiement avec coffre-fort pour un magasin [&#x200B; à l&#39;aide de l&#39;action de paiement `Authorize and Capture`](production.md#set-payment-services-as-payment-method). Auparavant, une erreur « Identifiant de coffre du fournisseur introuvable » s’affichait lorsque le client tentait d’utiliser ou de modifier ses cartes de crédit protégées.

## v1.6.0

_17 Février 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue PAY-3540 --> Ajout de la fonctionnalité de conformité [PCI 3DS pour les commerçants effectuant des transactions dans l&#39;Union européenne (UE) et en Grande-Bretagne](security.md#3ds). Cette couche de sécurité supplémentaire, qui exige que les acheteurs s&#39;authentifient auprès de leur émetteur de carte de crédit, aide à prévenir la fraude en ligne et fait partie des règlements de conformité de l&#39;Union européenne (UE).

![Nouveau](../assets/new.svg)<!-- Issue PAY-3609 --> Ajout de la possibilité d’[activer le coffre de cartes dans l’administrateur](vaulting.md#use-vaulting-in-the-admin). Cela permet aux commerçants de créer une commande pour les clients de l’administrateur à l’aide de leurs méthodes de paiement voûtées.

## v1.5.4

_29 Janvier 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- Issue PAY-4110 --> Correction d&#39;un problème qui empêchait les acheteurs de passer une commande à l&#39;aide de boutons de paiement sur la page du produit, le mini panier et le panier. Les acheteurs peuvent désormais passer des commandes avec succès.

## v1.5.3

_25 Janvier 2023_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- Issue PAY-4102 --> Correction d&#39;un problème connu rétrocompatible. Cette version verrouille la version de l’extension d’ID de service sur la dernière version stable, ce qui réactive les nouvelles installations [!DNL Payment Services] pour configurer les services Commerce.

## v1.5.2

_22 Décembre 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- Issue PAY-3992 --> Amélioration de la facturation dans [!DNL Payment Services] lorsqu&#39;un mode de paiement est refusé.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-3999 -->[!DNL Payment Services] affiche désormais correctement les boutons de paiement PayPal pour les commerçants à l&#39;aide du modèle personnalisé [Fire Checkout](https://commercemarketplace.adobe.com/swissup-firecheckout.html){target=_blank} pour la page de paiement. Auparavant, le mini-art affichait les boutons par intermittence.

## v1.5.1

_23 Novembre 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue PAY-3923 -->[!DNL Payment Services] inclut désormais le numéro de version dans l’en-tête de l’agent utilisateur afin que les requêtes puissent suivre, filtrer ou rendre obsolètes les points d’entrée inutilisés.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-3968 -->[!DNL Payment Services] affiche désormais correctement les données de commande lorsqu&#39;une commande est passée à partir de la page produit à l&#39;aide de boutons de paiement.

## v1.5.0

_18 Novembre 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue PAY-3880 --> Un acheteur peut désormais [mettre en chambre forte (enregistrer) ses informations de carte de crédit lors du passage en caisse](vaulting.md) pour les utiliser lors d&#39;un achat ultérieur pour le même magasin ou un autre magasin au sein du même compte commercial.

![Les nouveaux](../assets/new.svg)<!-- Issue PAY-3950 --> commerçants peuvent désormais activer la fonctionnalité de [Commerce d’achat instantané](https://experienceleague.adobe.com/fr/docs/commerce-admin/stores-sales/point-of-purchase/checkout-instant-purchase) pour leurs magasins afin que les acheteurs puissent (utiliser les [informations de carte de crédit voûtées](vaulting.md)) accélérer le passage en caisse.

## v1.4.1

_14 Octobre 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Correction](../assets/fix.svg)<!-- Issue PAY-3766 --> Lorsque le mode de paiement d&#39;un client est refusé, le message d&#39;erreur visible est plus explicite. Il conseille au client de saisir à nouveau les informations de paiement et d&#39;essayer à nouveau, d&#39;essayer un autre mode de paiement ou de contacter sa banque au sujet de la transaction refusée.

## v1.4.0

_30 Septembre 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Nouveau](../assets/new.svg)<!-- Issue PAY-784 -->[!DNL Payment Services] offre désormais la possibilité de configurer un compte marchand pour [utiliser plusieurs comptes professionnels PayPal](configure-admin.md#use-multiple-paypal-accounts). Cela permet au commerçant d’exploiter vos magasins dans plusieurs pays à l’aide de différentes devises ou d’utiliser Adobe Commerce pour une partie de votre entreprise.

![Les nouveaux](../assets/new.svg)<!-- Issue PAY-3231 --> commerçants peuvent [ajouter un [!UICONTROL Soft Descriptor]](configure-admin.md) à la configuration des sites web ou des affichages de magasin individuels qui s’affiche sur les relevés bancaires de transaction du client pour délimiter les marques, les magasins ou les lignes de produits.

![Nouveau](../assets/new.svg)<!-- Issue PAY-3707 --> [Activez ou désactivez les champs de carte de crédit et les boutons de paiement PayPal](configure-admin.md#paypal-payment-buttons) pour le paiement dans les paramètres[!DNL Payment Services].

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-3546 --> Lorsqu’un client clique sur **[!UICONTROL Edit cart]**, la page redirige vers la page du panier et affiche les articles mis à jour au lieu d’afficher un panier vide.

## v1.3.1

_6 Septembre 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Correction d&#39;un problème](../assets/fix.svg)<!-- Issue PAY-3663 --> Désormais, lorsque la boutique d&#39;un commerçant capture une commande autorisée avec une devise non globale, le processus de capture se termine et aucune erreur ne s&#39;affiche.

## v1.3.0

_9 Août 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![La nouvelle version de disponibilité générale](../assets/new.svg)<!-- Issue PAY-XX -->—[!DNL Payment Services] est désormais [prise en charge par [!DNL Adobe Commerce] et [!DNL Magento Open Source] les versions 2.4.0 à 2.4.5](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/product-availability).

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-x --> Apple Pay est désormais compatible avec le navigateur Safari v15.5 pour mobiles et ordinateurs de bureau.

## v1.2.0

_29 Juin 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![Problème connu](../assets/bug.svg)<!-- Issue PAY-x --> Apple Pay n’est pas compatible avec le navigateur Safari v15.5 pour mobiles et ordinateurs de bureau. Lors de l’utilisation de Safari version 15.5, vous ne pouvez pas terminer le passage en caisse avec Apple Pay.

![Problème](../assets/fix.svg)<!-- Issue PAY-3264 --> Auparavant, lorsqu’un utilisateur connecté sélectionnait une adresse de facturation/d’expédition autre que l’adresse par défaut pour son compte, le passage en caisse échouait. Désormais, l’adresse de facturation/d’expédition sélectionnée est envoyée (au lieu de l’adresse enregistrée par défaut) et le passage en caisse est terminé avec succès.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-3314 --> Si vous désactivez les boutons de paiement PayPal pour le passage en caisse, aucune erreur ne s&#39;affiche.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-3330 --> Les paiements n’échouent plus lors du passage en caisse lorsqu’un utilisateur invité saisit un numéro de téléphone qui comprend des tirets.

![Correction d’un problème](../assets/fix.svg)<!-- Issue PAY-3338 PAY-2502 --> lorsque les informations d’identification des services Commerce ne sont pas valides,[!DNL Payment Services] vous avertit désormais en affichant une erreur d’informations d’identification à partir de l’Accueil [!DNL Payment Services] dans l’administration.

![Problème connu](../assets/bug.svg)<!-- Issue PAY-0 --> [!DNL Payment Services] est incompatible avec `commerce-data-export` v101.20 et les versions ultérieures, ce qui le rend incompatible avec l’extension [[!DNL Channel manager] 3&rbrace; (arrêtée).](https://experienceleague.adobe.com/fr/docs/discontinued/using/commerce-channels)

## v1.1.0

_31 Mars 2022_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![La nouvelle version de disponibilité générale](../assets/new.svg)<!-- Issue PAY-2127 -->—[!DNL Payment Services] est désormais [prise en charge par [!DNL Adobe Commerce] et [!DNL Magento Open Source] les versions 2.4.0 à 2.4.4](https://experienceleague.adobe.com/fr/docs/commerce-operations/release/product-availability).

![Nouveau](../assets/new.svg)<!-- Issue PAY-2682 --> L&#39;extension [!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] est maintenant disponible pour les commerçants canadiens. Les commerçants peuvent afficher la configuration des paiements en [français](compatibility.md##standard-vs-advanced-payment-services-experience) ou [anglais](compatibility.md#standard-vs-advanced-payment-services-experience).

![Nouveau](../assets/new.svg)<!-- Issue PAY-2681 --> [!DNL Payment Services] prend en charge [les dollars canadiens (CAD)](compatibility.md#standard-vs-advanced-payment-services-experience) pour les cartes de crédit et les transactions PayPal.

![Les nouveaux](../assets/new.svg)<!-- Issue PAY-2680 --> commerçants peuvent [intégrer [!DNL Payment Services]](onboard.md) l&#39;extension en anglais ou en français.

![Les nouveaux](../assets/new.svg)<!-- Issue PAY-2678 --> commerçants peuvent désormais consulter les rapports financiers, à la fois les [rapports de statut du paiement de la commande](order-payment-status.md) et les [rapports de paiements](payouts.md), en dollars canadiens (CAD).

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-2710 -->[!DNL Payment Services] désormais compatible avec [PHP 8.1](https://www.php.net/releases/8.1/en.php).

![Correction d’un problème](../assets/fix.svg)<!-- Issue PAY-3017 --> Amélioration de l’alerte du mode Sandbox afin d’afficher les alertes appropriées avec plusieurs magasins.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-2742 --> Vous pouvez désormais activer et désactiver les modes de paiement disponibles, tels que Venmo, au niveau de la vue du magasin. Auparavant, vous pouviez uniquement configurer les modes de paiement par site web.

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-2277 --> Vous pouvez désormais activer ou désactiver de manière sélective les boutons de paiement PayPal[&#128279;](configure-admin.md#paypal-payment-buttons).

![Problème résolu](../assets/fix.svg)<!-- Issue PAY-2561 --> Les produits précédemment supprimés n’apparaissent pas dans le panier sur la page _Vérifier la commande_.

![Problème connu](../assets/bug.svg)<!-- Issue PAY-2842 --> Les transactions de carte de crédit de test [&#x200B; peuvent échouer avec PayPal](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-26825) lors du traitement des paiements dans un environnement sandbox.

## v1.0.0

_29 Novembre 2021_

[!BADGE Pris en charge]{type=Informative tooltip="Pris en charge"} Adobe Commerce versions 2.4.0 et ultérieures

![La nouvelle version de disponibilité générale](../assets/new.svg)<!-- Issue PAY-2127 -->—[[!DNL Payment Services]](https://commercemarketplace.adobe.com/magento-payment-services.html) est désormais prise en charge par [!DNL Adobe Commerce] et [!DNL Magento Open Source] versions 2.4.0 à 2.4.3-p1.

![Nouveau](../assets/new.svg)<!-- Issue PAY-124 --> L’extension [!DNL Payment Services] pour [!DNL Adobe Commerce] et [!DNL Magento Open Source] peut être installée pour [[!DNL Adobe Commerce] sur une infrastructure cloud](install.md#adobe-commerce-on-cloud-infrastructure) ou [sur site](install.md#on-premises-and-other-configurations). Ces méthodes nécessitent l’utilisation d’une interface de ligne de commande.

![Nouveau](../assets/new.svg)<!-- Issue PAY-1986 --> [!DNL Payment Services] prend en charge un [compte sandbox](sandbox.md) qui permet aux commerçants d’évaluer l’extension en mode test.

![Les nouveaux](../assets/new.svg)<!-- Issue PAY-666 --> commerçants peuvent [configurer l’extension Payment Services](configure-admin.md) avec des comportements de paiement de base, tels que l’utilisation de [`Authorize and Capture`](production.md#set-payment-services-as-payment-method) pour basculer entre les sandbox ou les environnements de production.

![Nouveau](../assets/new.svg)<!-- Issue PAY-780 --> Vos acheteurs peuvent passer en caisse avec [!DNL Payment Services] ou via la [création manuelle de commande](create-order.md).

![Nouveau](../assets/new.svg)<!-- Issue PAY-1856 --> Des rapports complets, via [les rapports de statut des paiements de commande](order-payment-status.md) et [les rapports de paiements](payouts.md), sont disponibles pour [!DNL Payment Services] afin de vous donner une vue claire des commandes de votre magasin et des paiements associés.

![Nouveau](../assets/new.svg)<!-- Issue PAY-311 --> [!DNL Payment Services] prend en charge une tarification échelonnée flexible, basée sur le volume de traitement total, adaptée à tout commerçant.

![Nouveau](../assets/new.svg)<!-- Issue PAY-1443 --> Vous pouvez facilement [personnaliser l&#39;apparence](payments-options.md) des boutons de paiement PayPal et des champs de carte de crédit pour l&#39;extension [!DNL Payment Services].

![Problème connu](../assets/bug.svg)<!-- Issue PAY-2473 --> L’utilisation de [clés de compositeur incorrectes](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-26826) lors de l’installation de l’extension empêche l’utilisateur de [s’authentifier](https://experienceleague.adobe.com/fr/docs/commerce-operations/installation-guide/prerequisites/authentication-keys) avec la bonne `MAGEID`.

![Problème connu](../assets/bug.svg)<!-- Issue PAY-2474 --> [!DNL Payment Services] rapports [&#x200B; ne se synchronisent peut-être pas immédiatement](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-26837).

![Problème connu](../assets/bug.svg)<!-- Issue PAY-2475 --> Votre [compte sandbox PayPal](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-26836) pour [!DNL Payment Services] ne peut pas être vérifié si vous créez ce compte lors de l’intégration.
