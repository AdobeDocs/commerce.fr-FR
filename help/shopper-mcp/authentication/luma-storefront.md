---
title: Préparer la page de connexion à Luma Storefront
description: Autorisez les acheteurs à se connecter aux agents AI sur un storefront Luma à l’aide d’une page de connexion [!DNL Adobe Commerce] et d’un écran de consentement.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Configuration de la connexion à un storefront Luma

[!BADGE PaaS uniquement]{type=Informative url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement aux projets Adobe Commerce on Cloud (infrastructure PaaS gérée par Adobe) et aux projets On-premise."}

Sur un storefront Luma, l’acheteur se connecte sur une page [!DNL Adobe Commerce]. La connexion utilise donc la session client [!DNL Adobe Commerce] :

1. Dans les [paramètres du storefront](../authentication.md#storefront-settings), conservez le **[!UICONTROL Sign-in URL]** suggéré, la page de connexion native (`customer/account/login`) ou saisissez une autre page de connexion de votre storefront Luma. La page doit connecter l’acheteur à la session client [!DNL Adobe Commerce].

1. Après s’être connecté, l’acheteur revient à la demande d’autorisation et approuve l’accès demandé sur un écran de consentement. L’écran de consentement ne s’affiche pas à nouveau pour les portées que l’acheteur a déjà approuvées pour le client.

## Étape suivante {#next-step}

Revenez à [Configurer l’authentification de l’acheteur](../authentication.md#activate) et activez le MCP de l’acheteur.
