---
title: Préparer la page de connexion à Commerce Storefront
description: Ajoutez la remise OAuth 2.0 pour les agents AI aux blocs de connexion et de création de compte du storefront Commerce optimisé par [!DNL Edge Delivery Services].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Préparer la page de connexion à Commerce Storefront

La page de connexion est l’endroit où l’agent envoie l’acheteur. La page reçoit les paramètres de requête OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) dans sa chaîne de requête.

Sur le storefront Commerce optimisé par [!DNL Edge Delivery Services], le transfert OAuth 2.0 s’exécute dans les blocs `commerce-login` et `commerce-create-account`. Si votre storefront est basé sur la norme [Commerce standard](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491), suivez [Connectez-vous ou créez un compte pour les agents AI avec OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/) pour mettre à jour ces blocs.

## Étape suivante {#next-step}

Revenez à [Configurer l’authentification de l’acheteur](../authentication.md#activate) et activez le MCP de l’acheteur.
