---
title: Notes De Mise À Jour De [!DNL Adobe Commerce Optimizer Connector]
description: Découvrez les notes de mise à jour [!DNL Adobe Commerce Optimizer Connector], y compris les nouvelles fonctionnalités, les correctifs et les problèmes connus pour la synchronisation et l’exportation de catalogues.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/6NeLAfThvIWIyV4Y6OWtL8V9mC7lPy7UH-Zli8E-WEk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: f08fa0de-a550-4acd-b570-f81cf1d03aaf
    internal-label: Commerce ecosystem
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
subfeature_v2:
  - id: dad884f1-e840-49a1-970e-2f965bdbc410
    internal-label: Extensions
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: d5196ad9e89d07f203b04e5a376c57ba7b18ce77
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 0%
---
# Notes de mise à jour du connecteur Adobe Commerce Optimizer

Ces notes de mise à jour décrivent toutes les versions de [!DNL Adobe Commerce Optimizer Connector] et incluent :

![Nouvelles](../assets/new.svg) Nouvelles fonctionnalités
![Correctif](../assets/fix.svg) et améliorations
![Problème connu](../assets/bug.svg) Problèmes connus

## Versions De 2026

### Version 1.2.2

_4 Décembre 2026_

![Correctif](../assets/fix.svg) **Amélioration de la validation de l’URL pour les requêtes API.** Ce correctif réduit le risque d’exposition des informations d’identification à des destinations inattendues. <!--MDEE-1495-->

### Version 1.2.1

_19 Octobre 2026_

![Correction](../assets/fix.svg) **Conservation du comportement de synchronisation des catégories**-Le connecteur Adobe Commerce Optimizer conserve le chemin d’accès à l’URL et le code d’affichage du magasin comme identifiants de flux de catégorie, conservant ainsi une synchronisation correcte. Lorsque des catégories se déplacent dans une arborescence de catégories, les nouveaux chemins sont synchronisés et les chemins précédents sont supprimés.<!--MDEE-1473-->

### Version 1.2.0

_13 Octobre 2026_

![Correctif](../assets/fix.svg) Activer le flux des magasins pour le service de paiement. <!--MDEE-1459-->
![Corriger](../assets/fix.svg) les vidéos de produits sont désormais synchronisées avec [!DNL Adobe Commerce Optimizer], en conservant l’ordre de tri configuré. <!--DATA-7320-->

### Version 1.1.1

_30 Septembre 2026_

![Corriger](../assets/fix.svg) l’ordre des images de produit est conservé dans les expériences commerciales. Le [!DNL Adobe Commerce Optimizer Connector] synchronise désormais l’ordre de tri de chaque image de produit avec Adobe Commerce Optimizer, de sorte que les images de produit s’affichent dans l’ordre prévu.<!--MDEE-1468-->

### Version 1.1.0

_2 Septembre 2026_

![Nouveaux](../assets/new.svg) **Attributs de catégorie désormais inclus dans la synchronisation du catalogue**-Le [!DNL Adobe Commerce Optimizer Connector] synchronise désormais les attributs de catégorie et leurs métadonnées sur [!DNL Adobe Commerce Optimizer], de sorte que les attributs de catégorie personnalisés soient disponibles pour le marchandisage. <!--MDEE-1373-->

### Version 1.0.17

_1Er Septembre 2026_

![Correction](../assets/fix.svg) **D’une synchronisation plus rapide des catalogues pour les magasins avec plusieurs vues de magasin**-Le [!DNL Adobe Commerce Optimizer Connector] filtre désormais les produits et les catégories par vue de magasin avant d’extraire les données de flux, au lieu d’extraire chaque vue de magasin et d’ignorer les résultats non pertinents par la suite. Cette mise à jour réduit considérablement le temps de synchronisation et de resynchronisation des catalogues avec de nombreuses vues de magasin. <!--MDEE-1441-->

### Version 1.0.16

_7 Août 2026_

![Correctif](../assets/fix.svg) **La synchronisation du catalogue ne se bloque plus sur une configuration non valide**-Correction d’un problème en raison duquel la synchronisation du catalogue pouvait s’exécuter indéfiniment si la configuration [!DNL Adobe Commerce Optimizer Connector] était manquante ou non valide. La synchronisation se termine maintenant et consigne un avertissement au lieu de continuer à s’exécuter. <!--MDEE-1413-->

![Correction](../assets/fix.svg) **De requêtes d’administration [!DNL Adobe Commerce Optimizer] plus fiables**-Correction d’un problème en raison duquel [!DNL Adobe Commerce Optimizer Connector] pouvait utiliser une URL incorrecte pour [!DNL Adobe Commerce Optimizer] requêtes d’administration, ce qui pouvait entraîner l’échec de ces requêtes. <!--COMOPT-2288-->

![Correction](../assets/fix.svg) **D’opérations d’actualisation et d’application de correctifs plus fiables**-Correction d’un problème en raison duquel les opérations d’actualisation et d’application de correctifs pouvaient cibler le mauvais environnement, ce qui pouvait entraîner l’échec des requêtes. <!--COMOPT-2288-->

### Version 1.0.15

_10 Juillet 2026_

![Correctif](../assets/fix.svg) Ajout de la prise en charge du tri au flux Catégories . <!--MDEE-1409-->

### Version 1.0.14

_11 Juin 2026_

![Correctif](../assets/fix.svg) **Compatibilité PHP 8.5** - Le [!DNL Adobe Commerce Optimizer Connector] prend désormais en charge PHP 8.5, de sorte que vous puissiez mettre à niveau votre environnement [!DNL Adobe Commerce] sans interrompre les fonctionnalités du connecteur ou la synchronisation du catalogue. <!--MDEE-1388-->

![Correction](../assets/fix.svg) **Les tarifs sont mis à jour après les modifications de devise** - Les prix mis à jour sont automatiquement répercutés dans Adobe Commerce Optimizer après les modifications de devise.. <!--MDEE-1384-->

![Correctif](../assets/fix.svg) **La navigation respecte les catégories parentes désactivées ou masquées** - Les produits des hiérarchies de catégories désactivées ou masquées n’apparaissent plus de manière inattendue dans les expériences de navigation.<!--MDEE-1385-->

![Correction](../assets/fix.svg) **Les URL de catégorie cohérentes après les mises à jour d’évaluation** - Les liens de catégorie et la navigation restent précis après l’application des mises à jour d’évaluation. <!--MDEE-1395-->

### Version 1.0.13

_6 Mai 2026_

![Correctif](../assets/fix.svg) **Amélioration des instructions de configuration de [!DNL Adobe Commerce Optimizer Connector]** - Mise à jour de la page de configuration de [!DNL Adobe Commerce Optimizer] dans Commerce Admin pour créer un lien vers le Guide d’intégration de _[!DNL Adobe Commerce Optimizer Connector]_.
<!--COMOPT-1922-->

![Correction](../assets/fix.svg) **[!DNL Adobe Commerce Optimizer Connector]d’amélioration des métadonnées** - Le [!DNL Adobe Commerce Optimizer Connector] inclut désormais sa version installée dans l’en-tête des métadonnées. Cette amélioration permet aux équipes d&#39;identifier rapidement la version du connecteur utilisée lors des missions de dépannage ou d&#39;assistance.<!--MDEE-1323-->

### Version 1.0.12

_2 Avril 2026_

![Nouveau](../assets/new.svg) **Ajout de la prise en charge du flux Catégories dans la commande `saas:resync`**-Vous pouvez désormais facilement actualiser et afficher vos dernières données de catégorie à l’aide de la commande de l’interface de ligne de commande `saas:resync` :

```shell
bin/magento saas:resync --feed=categories
```

### Version 1.0.11

_10 Mars 2026_

![Correction d’un problème de compatibilité](../assets/fix.svg) qui bloquait l’accès à la page de configuration [!DNL Commerce Services Connector] à partir des menus Commerce Admin **[!UICONTROL System]** et **[!UICONTROL Configuration]** lorsque [!DNL Adobe Commerce Optimizer Connector] est installé sur une instance [!DNL Adobe Commerce].  Désormais, vous pouvez accéder à la page de configuration [!DNL Commerce Services Connector] lorsque les deux extensions sont installées. <!--MDEE-1322-->


### Version 1.0.10

_9 Mars 2026_

![Correctif](../assets/fix.svg) Si vous accédez à la page **[!UICONTROL Data Feed Sync Status]** avant d’avoir terminé la configuration du connecteur, vous êtes désormais automatiquement redirigé vers la page de configuration du connecteur. Ce flux guidé garantit que la configuration du connecteur est terminée et permet d&#39;éviter les erreurs causées par des paramètres de configuration manquants qui pourraient entraîner des éléments d&#39;état en échec ou incomplets.<!--MDEE-1296-->

### Version 1.0.9

_01 Mars 2026_

Version de disponibilité générale de [!DNL Adobe Commerce Optimizer Connector].

>[!NOTE]
>
>Si vous avez participé au programme Beta pour [!DNL Adobe Commerce Optimizer Connector] et qu’une version antérieure de l’extension est installée, effectuez une mise à niveau vers la version de disponibilité générale pour recevoir les dernières mises à jour.
