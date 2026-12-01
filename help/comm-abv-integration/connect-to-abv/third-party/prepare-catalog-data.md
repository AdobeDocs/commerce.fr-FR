---
title: Préparation Des Données Du Catalogue
description: Planifiez comment mapper des données de produits tiers au catalogue [!DNL Adobe Commerce Optimizer] afin que [!DNL Adobe Brand Visibility] puisse générer un enrichissement de haute qualité.
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# Préparation des données du catalogue

[!DNL Adobe Brand Visibility] ne peut utiliser que les données envoyées. Un catalogue complet dans [!DNL Adobe Commerce Optimizer] produit un meilleur enrichissement et aide les agents d’IA à faire correspondre les produits aux requêtes des acheteurs. Envoyez autant de données de produit que vous en avez, et pas seulement les champs obligatoires.

## Mapper trois types d’informations sur les produits {#map-information}

Les agents d’IA recherchent trois types d’informations sur les produits. Planifiez le mappage pour couvrir chacun des éléments suivants :

| Type | Ce qu’il couvre | Exemples | [!DNL Adobe Commerce Optimizer] champs |
| --- | --- | --- | --- |
| Noyau | Faits de base | Nom, prix, disponibilité, description, marque, catégorie | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Signification et intention | Qu’est-ce que le produit et à qui il est destiné | Audience, matériau, couleur, ajustement, soin, compatibilité, cas d’utilisation | `attributes` (un par caractéristique), `description` |
| Relations | Association des produits | Variantes, produits similaires, accessoires, lots | `configurations`, `links`, `bundles` |

Commencez avec un paramètre régional et un ensemble limité de produits dans un sandbox [!DNL Adobe Commerce Optimizer], puis développez.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## Organisation des données de catalogue par [!DNL Adobe Commerce Optimizer] {#how-aco-organizes-data}

- Toutes les données sur les produits et les prix sont stockées dans un seul catalogue de base.
- Chaque produit est envoyé une fois par source de catalogue, identifié par `source.locale`, par exemple `en-US`. Si vous vendez dans plusieurs langues, envoyez une version de chaque produit par paramètre régional.
- Avant d’envoyer des produits, définissez les attributs de chaque paramètre régional, notamment le code, le libellé, le type de données et le comportement de la recherche et de la liste.
- Les catégories, les catalogues de prix et les prix sont envoyés séparément des produits.
- Les vues et politiques de catalogue, créées dans l&#39;interface utilisateur [!DNL Adobe Commerce Optimizer], contrôlent la source de catalogue, les calques et les sous-ensembles de données renvoyés lors de la lecture du catalogue.
- L’ingestion est asynchrone. L’API accepte votre requête (`{"status": "ACCEPTED", "acceptedCount": n}`) et la traite en arrière-plan. Utilisez la page [!UICONTROL Data Sync] pour confirmer que les données sont arrivées.

>[!IMPORTANT]
>
>Envoyez les entités dans cet ordre : métadonnées d’attribut, catégories, produits, tarifs et prix. Attributs et catégories de référence des produits. Prix des livres de prix de référence.

Pour plus d’informations, consultez la [[!DNL Adobe Commerce Optimizer] documentation de l’API Data Ingestion](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

## Étape suivante {#next-step}

[Étape 1 : ingestion du catalogue](ingest-catalog.md)
