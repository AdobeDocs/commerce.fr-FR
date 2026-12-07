---
title: Arrêtez le trafic indésirable grâce à une sécurité avancée
description: Découvrez la sécurité avancée pour Adobe Commerce sur les infrastructures cloud, ce qu’elle protège et ne protège pas et pourquoi elle doit être configurée pour être efficace.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="PaaS uniquement" type="Informative" url="https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions" tooltip="S’applique uniquement à Adobe Commerce sur les projets cloud (infrastructure PaaS gérée par Adobe)."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# Sécurité avancée : arrêtez le trafic indésirable avant qu’il n’atteigne votre boutique

Adobe Commerce Advanced Security est un module complémentaire facultatif qui permet de protéger votre storefront Adobe Commerce on Cloud Infrastructure contre le trafic automatisé et à volume élevé. Ce trafic peut perturber les ventes, ralentir votre site et mettre en danger les clients et leurs données. Advanced Security ajoute trois protections à la périphérie du réseau, avant que le trafic n&#39;atteigne votre magasin : gestion des robots, limitation de débit avancée et protection DDoS de couche 7 (couche applicative). La sécurité avancée est optimisée par Fastly, le réseau de diffusion de contenu (CDN) qui diffuse déjà votre Commerce sur le storefront cloud.

Cette page explique, au niveau de l’entreprise, ce que fait Advanced Security, ce qu’il ne fait pas et ce que vous devez faire pour en tirer le meilleur parti. Pour plus d’informations techniques, consultez le guide [Sécurité avancée Adobe Commerce](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security).

>[!BEGINSHADEBOX]

**Trois choses à savoir avant de commencer**

1. **La sécurité avancée est disponible pour Adobe Commerce sur les infrastructures cloud (PaaS) uniquement.** Il nécessite un abonnement Commerce on Cloud Infrastructure actif et est disponible moyennant un coût supplémentaire.

1. **L&#39;activation est la première étape, pas la dernière.** La sécurité avancée commence par une base de protection. Pour être efficace pour votre storefront, vos règles de gestion des robots et de limitation de débit doivent être configurées pour votre trafic et votre cas d’utilisation.

1. **Il s&#39;agit d&#39;une couche de sécurité, mais pas de l&#39;ensemble de votre sécurité.** Une sécurité avancée protège votre storefront du trafic des robots s&#39;il est configuré avec des défis de limitation de débit, dynamiques ou de navigateur en fonction du modèle de trafic. Il fonctionne avec vos autres protections et pratiques de sécurité et ne les remplace pas.

>[!ENDSHADEBOX]

## Fonctionnement d’Advanced Security

La sécurité avancée se concentre sur le trafic qui arrive sur votre vitrine, et sur le choix de l’utilisation à en faire avant qu’il n’atteigne votre boutique.

- **Gestion des robots** : fait la distinction entre les visiteurs automatisés utiles, tels que les robots d&#39;exploration de moteurs de recherche, et les visiteurs nuisibles, et décide comment gérer chacun d’eux : autoriser, bloquer, contester ou limiter. Il facilite les tentatives de connexion automatisées, la prise de contrôle de compte et la création de faux comptes, les tests de carte, le raclage de contenu, l’accumulation d’inventaire et les robots d&#39;exploration d’IA indésirables.

- **Limitation de débit avancée** : limite la fréquence à laquelle un visiteur peut répéter des requêtes à des pages, API et ressources spécifiques. Il est particulièrement utile lorsque le trafic indésirable est réparti sur de nombreuses adresses et ne peut pas être arrêté en bloquant les adresses IP individuelles.

- **Protection DDoS de couche 7**—Absorbe les flots de requêtes conçues pour submerger votre storefront, travaillant automatiquement à la périphérie. Cela s’appuie sur la protection DDoS de couche 3 et 4 déjà incluse avec Commerce sur les infrastructures cloud.

## La première étape consiste à activer la sécurité avancée {#enabling-advanced-security-is-the-first-step}

Lorsqu’Adobe active la sécurité avancée dans votre projet, le service est activé et une politique de base est appliquée. Cela inclut le blocage du trafic qui est classé comme un bot suspect dans `sigsci_tags`, que vous pouvez afficher dans New Relic. Si un autre trafic doit être bloqué en fonction de `sigsci_tags`, des règles supplémentaires doivent être ajoutées.

La gestion des robots et la limitation du débit sont différentes et doivent être personnalisées. Chaque vitrine a son propre trafic, ses propres pages et ses propres risques. Pour obtenir la protection attendue, ces règles doivent être adaptées aux vôtres, par exemple :

- Les pages et API qui attirent le trafic le plus indésirable, telles que les pages de connexion, de création de compte, de passage en caisse, de recherche ou de produit.

- Type d’activité affiché, comme les tentatives de connexion répétées, le grattage de contenu ou les fausses inscriptions à un compte.

- Comment vous souhaitez que chaque type de trafic soit géré : bloqué, contesté, limité ou autorisé.

- Comment vous souhaitez traiter les robots d&#39;exploration d’IA et les récupérateurs qui accèdent à votre contenu.

Tant que cette configuration n’est pas terminée, votre boutique ne dispose que d’une protection de base et il se peut que du trafic indésirable subsiste. La sécurité avancée n&#39;est pas un interrupteur que l&#39;on allume et oublie. Revoyez-le régulièrement, car les schémas d&#39;attaque changent au fil du temps.

La protection DDoS de couche 7 fonctionne automatiquement et n&#39;a pas besoin de configuration.

>[!NOTE]
>
>**Fonctionnement de la configuration aujourd’hui et éléments prévus.** Actuellement, vous demandez des modifications de configuration par le biais d’un [ticket d’assistance Adobe Commerce](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket), que l’équipe d’assistance met en œuvre. Début 2027, Adobe prévoit de publier une interface en libre-service dans le module Fastly pour Adobe Commerce, afin que vous puissiez gérer vos propres règles de robots.

## Utilisation d’une sécurité avancée

1. **Évaluez vos besoins.** Utilisez l’application [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) dans New Relic pour examiner votre trafic et vos modèles de robots, et discutez avec l’équipe de votre compte Adobe de la compatibilité de la sécurité avancée.

1. **Achat.** Contactez votre équipe de compte Adobe ou votre représentant commercial Adobe.

1. **Demande d’activation.** Envoyez un ticket d’assistance qui comprend votre identifiant de projet Commerce on Cloud Infrastructure et les environnements à activer, par exemple la production et l’évaluation. L’activation est généralement effectuée en quelques jours ouvrables et Adobe confirme les protections actives.

1. **Demande de configuration pour votre cas d’utilisation.** Envoyez un ticket d’assistance qui décrit ce que vous voyez et ce que vous souhaitez protéger : les pages ou les API affectées, le type d’activité et la manière dont vous souhaitez qu’elle soit gérée. L’assistance configure les règles avec vous.

1. **Surveiller et affiner.** Les événements de sécurité apparaissent dans les journaux CDN transférés à votre compte [New Relic](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management). Examinez-les régulièrement et soumettez un ticket chaque fois que vous avez besoin d&#39;ajuster les règles. Une fois l’interface en libre-service disponible, vous pouvez effectuer ces modifications vous-même.

>[!TIP]
>
>Lorsque vous demandez une configuration, incluez des exemples de vos journaux New Relic et des dates et pages affectées. Des détails spécifiques aident l’assistance à configurer des règles adaptées à votre storefront.

## Ce qui est inclus et ce qui ne l’est pas

La sécurité avancée n’est qu’une couche d’une approche de sécurité plus large. Les tableaux suivants regroupent les fonctionnalités en fonction de ce qu’Advanced Security ajoute, de ce qui est déjà inclus dans Commerce sur les infrastructures cloud et de ce qui reste en dehors de l’offre. Elles sont sommaires et ne sont pas exhaustives.

### Ajouté par la Sécurité avancée (coût supplémentaire, PaaS uniquement)

| Fonctionnalité | Ce que cela apporte à votre boutique | Action requise de votre part |
|---|---|---|
| **Gestion des robots** | Identifie le trafic automatisé, sépare les robots utiles des robots nuisibles et peut les autoriser, les bloquer, les défier ou les limiter. | **Oui.** Une règle de base qui bloque les robots suspects est ACTIVÉE par défaut. D’autres règles sont configurées avec la prise en charge d’Adobe pour votre storefront.<br><br>La règle par défaut bloque uniquement le trafic lié à `suspected-bad-bot`. |
| **Gestion des robots d’IA** | Détecte les robots d&#39;exploration d’IA et les récupérateurs, et vous permet de définir des politiques relatives à leur gestion. | Vérifiez les `sigsci_tags` dans les journaux New Relic pour les requêtes mappées à un robot d&#39;exploration d’IA et ajoutez-les en tant que règle pour le blocage ou la limitation de débit. |
| **Limitation de débit avancée** | Limite les requêtes répétées à des pages, des API et des ressources spécifiques, y compris lorsque le trafic provient de nombreuses adresses. | Oui. Configuré avec la prise en charge d’Adobe pour les pages et les API que vous souhaitez protéger.<br><br>Vous devez fournir l&#39;URL ou le chemin d&#39;accès qui doit être limité par le débit. Si une limitation de débit globale est nécessaire, elle peut être basée sur l’agent utilisateur, le domaine, la regex de chemin d’accès, l’adresse IP, etc. |
| **Défis dynamiques** | Choisit automatiquement un défi approprié pour les visiteurs suspects, avec peu d&#39;impact sur les acheteurs réels. | **Oui, là où nécessaire.** Configuré avec la prise en charge d’Adobe.<br><br>Le cas d’utilisation permettant d’opter pour un défi de navigateur ou un défi dynamique se présente lorsqu’il existe des attaques distribuées sur les URL qui ont des paramètres de requête variables, comme `?query=1&size=5`. |
| **Protection DDoS de couche 7** | Absorbe le flot de requêtes de la couche applicative à la périphérie avant qu’elles n’atteignent votre magasin. | Non. Fonctionne automatiquement une fois activé. |

### Déjà inclus dans Adobe Commerce sur les infrastructures cloud

| Fonctionnalité | Ce que cela apporte à votre boutique | Action requise de votre part |
|---|---|---|
| **Protection DDoS de couches 3 et 4** | Protège contre les attaques au niveau du réseau. Activé automatiquement avec le réseau CDN Fastly. | Non. |
| **Pare-feu d’application web (WAF)** | Gestion de la protection contre les attaques courantes des applications web, y compris le top dix d’OWASP. Disponible dans les environnements de production. | Non. Géré par Adobe. |
| **Contrôles Fastly VCL existants** | Règles personnalisées telles que le blocage d’adresses IP, géographiques et user-agent. La sécurité avancée ne les modifie pas et ils continuent à travailler en parallèle. | Facultatif. Vous gérez vos propres règles. |

### Ne fait pas partie de la sécurité avancée

| Fonctionnalité | Ce que cela apporte à votre boutique | Action requise de votre part |
|---|---|---|
| **Prévention de la fraude** | La sécurité avancée protège le trafic en périphérie. Elle n&#39;évalue pas les paiements ou les opérations frauduleuses. | Utilisez une solution dédiée à la prévention des fraudes. |
| **Gestion des identités et des accès client** | La gestion de la manière dont les clients et les administrateurs se connectent et de ce à quoi ils peuvent accéder fait toujours partie de la configuration de votre boutique. | Utilisez vos pratiques et outils de gestion des identités et des accès. |
| **Pratiques et conformité en matière de sécurité des applications** | Le développement sécurisé, les tests de vulnérabilité et les programmes de conformité aux réglementations ne relèvent pas de la sécurité avancée. | Utilisez des outils et des processus dédiés. |

>[!NOTE]
>
>Aucun produit de sécurité n&#39;arrête toutes les menaces. La sécurité avancée est conçue pour réduire l&#39;impact du trafic automatisé et à volume élevé sur votre storefront. Ce n&#39;est pas un substitut à un programme de sécurité complet. Pour une vue d’ensemble complète de la responsabilité d’Adobe et des clients, consultez le [modèle de responsabilité partagée](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility).

## Exemples d’options de trafic et de réglage de robots

Vous trouverez ci-dessous quelques exemples d’utilisation des options de réglage en fonction du modèle de trafic observé.

| Modèle de trafic | Éléments à vérifier | Fonctionnalités disponibles | Référence |
|---|---|---|---|
| Une seule adresse IP ou un ensemble d’adresses IP identifiables envoyant un grand nombre de requêtes | S’il s’agit d’une adresse IP unique, vérifiez s’il existe une analyse. Si ce n&#39;est pas légitime, utilisez le bloc de code pays ou le bloc IP avec les VCL normaux. | Mise à jour VCL<br>Blocs de codes pays<br>Règle de blocs de signaux spécifiques | [Définir des conditions de règle](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[Utiliser des signaux système](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| Attaques automatisées sur les points d’entrée de l’API REST sans authentification appropriée | Vérifiez les points d’entrée de l’API et les points d’entrée de chemin spécifiques. | Limitation du débit en fonction de :<br>IP<br>Agents utilisateurs<br>Région<br>Chemin d’accès | [Utilisation des règles de limitation de débit avancées](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| Attaques de démantèlement de cache utilisant des paramètres de requête manipulés | Vérifiez si le démantèlement du cache est dû à une navigation filtrée ou à des modifications des paramètres de requête, tels que `?size=9&color=red`. | Défi de navigateur ou défi dynamique | [Types de défis](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| Robots d&#39;exploration ou récupérateurs d’IA indésirables accédant à votre contenu | Vérifiez si le trafic est balisé en tant que robot d&#39;exploration d’IA, vérifié par les robots, etc. | Bloquer en fonction du signal marqué avec `sigsci_tags` | [Utilisation des signaux système](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Vitrines découplées.** Si votre storefront est hébergé ou fourni par un fournisseur de storefront distinct, collaborez avec ce fournisseur pour évaluer les fonctionnalités de gestion des robots et de sécurité disponibles pour les pages storefront. La sécurité avancée s’applique au trafic diffusé par l’intermédiaire de votre projet d’infrastructure Commerce on Cloud.

## Questions fréquentes

**La sécurité avancée est-elle disponible pour toutes les offres Adobe Commerce ?**

Non. Il est disponible uniquement pour les projets Adobe Commerce on Cloud Infrastructure (PaaS).

**Ma boutique sera-t-elle entièrement protégée dès que la sécurité avancée sera activée ?**

Vous obtenez une protection de base et une protection DDoS de couche 7 automatique. Pour que la gestion des robots et la limitation de débit soient efficaces dans votre cas d’utilisation, ils doivent être configurés pour votre storefront. Voir [Activer la sécurité avancée est la première étape](#enabling-advanced-security-is-the-first-step).

**Puis-je modifier les paramètres moi-même ?**

Pas encore. Aujourd’hui, les modifications de configuration sont effectuées par l’assistance Adobe Commerce via un ticket d’assistance. Adobe prévoit de publier une interface en libre-service dans le module Fastly pour Adobe Commerce début 2027.

**La sécurité avancée remplace-t-elle le pare-feu d&#39;application web ?**

Non. Il fonctionne avec le WAF et la protection DDoS de couche 3 et 4 déjà incluse avec Commerce sur les infrastructures cloud.

**La sécurité avancée empêche-t-elle la fraude ?**

Non. La sécurité avancée protège votre storefront contre le trafic automatisé indésirable. Il n’inclut pas la prévention des fraudes liées aux paiements ou aux transactions. Utilisez donc une solution de prévention de la fraude dédiée à cet effet.

**Puis-je voir ce que la sécurité avancée bloque ?**

L’activité des règles de gestion des robots et de limitation de débit apparaît dans les journaux CDN transférés à votre compte New Relic. Des détails sur le trafic bloqué par la protection DDoS de couche 7 sont disponibles sur demande auprès de l’assistance d’Adobe Commerce.

## Ressources supplémentaires

Consultez les ressources suivantes pour plus d’informations sur la sécurité avancée et les conseils de sécurité associés.

### Sécurité avancée

- [Sécurité avancée Adobe Commerce](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [Demander une sécurité avancée](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### Conseils de sécurité associés

- [Service de pare-feu d’application web (WAF)](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [Protection DDoS des couches 3 et 4](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [Modèle de responsabilité partagée](https://experienceleague.adobe.com/en/docs/commerce-operations/security-and-compliance/shared-responsibility)

### Support technique

- [Envoi d’un ticket d’assistance Adobe Commerce](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
