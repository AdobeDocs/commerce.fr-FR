---
source-git-commit: 09c4e7afffa9cc12bcd7b61bd0678815093d43e6
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.fr-FR/blob/main/help/_includes/ccdm-shared/merchandising/facets/type.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Types de facettes

Les facettes sont de différents types et apparaissent dans la liste *Filtres* uniquement lorsque cela est pertinent. La liste des facettes disponibles change en fonction des produits renvoyés. Les caractéristiques suivantes affectent leur présentation et leur comportement :

- Facettes épinglées : les facettes les plus couramment utilisées peuvent être épinglées en haut de la liste. Les facettes restantes sont répertoriées dans l’ordre *Type de tri* après les facettes épinglées.
- Facettes dynamiques : attributs de produit que [Adobe AI](https://business.adobe.com/fr/ai.html) trouve les plus pertinents pour un ensemble de produits et une requête. Le calcul prend en compte les métadonnées d’attribut de l’ensemble du catalogue et détermine au moment de la requête les facettes les plus pertinentes pour la requête.
- Facettes de prix : renvoie les produits par gamme de prix. Dans l’espace de travail [*Paramètres*](https://experienceleague.adobe.com/fr/docs/commerce/optimizer/settings), spécifiez le nombre de sélections et la valeur d’intervalle pour chaque plage de prix. Les valeurs par défaut sont 8 sélections avec une valeur d’intervalle de 5. Il faut environ 15 minutes pour que les paramètres mis à jour apparaissent sur le storefront.

## Libellés de facettes

Vous pouvez modifier les libellés de facettes dans l&#39;espace de travail de facettes [3](https://experienceleague.adobe.com/fr/docs/commerce/optimizer/merchandising/facets/workspace).

## Type de tri

Toutes les facettes rendues pour le storefront sont triées par ordre alphabétique ou par nombre.

| Type de tri | Description |
|--- |--- |
| Alphabétique | Dans la liste *Filtres* de storefront, les facettes sont triées par ordre alphabétique. |
| Nombre | Les facettes peuvent également être triées en fonction du nombre de valeurs trouvées par facette dans l’ensemble actuel de produits renvoyés. |
