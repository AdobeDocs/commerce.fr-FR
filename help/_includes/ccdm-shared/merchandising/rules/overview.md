---
source-git-commit: d437ba8855e08e8bb0303b98bfa329b3416b2ca8
workflow-type: tm+mt
source-wordcount: '1398'
ht-degree: 0%
---
Les règles de marchandisage associent une logique à des actions pour déterminer comment les produits apparaissent dans les **résultats de recherche**, dans les **listes de produits par défaut** via la **règle de recherche par défaut** et sur les **pages de catégorie**. Vous pouvez booster, enterrer, épingler ou masquer des produits et appliquer un **classement intelligent** afin que les annonces reflètent les objectifs de votre entreprise. Utilisez les **règles de suppression de la recherche** pour empêcher les requêtes de recherche correspondantes de renvoyer des résultats.

Chaque **règle de recherche** comporte trois composants principaux :

- **Conditions** - Exigences basées sur des requêtes qui déclenchent une action lorsque la recherche de l’acheteur correspond.
- **Événements** - Actions qui ont lieu lorsque les conditions sont remplies (classement manuel et événements associés).
- **Détails** - Nom de la règle, période facultative et description.

**Les règles de catégorie** utilisent la **sélection de catégorie** au lieu des conditions de requête de recherche ; le classement intelligent et le classement manuel fonctionnent de la même manière que pour la recherche, avec des différences signalées dans [Créer et gérer des règles](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add).

Vous pouvez combiner plusieurs conditions et actions pour les règles de recherche et planifier des règles actives pendant une période. Les règles de suppression de recherche utilisent des conditions de requête pour bloquer les résultats plutôt que pour classer les produits. Utilisez une **règle de recherche par défaut** pour le classement de recherche par défaut et une **[règle de catégorie par défaut](#default-category-rule)** pour les catégories sans règle de catégorie spécifique.

## Règles de suppression des recherches {#search-suppression-rules}

Les règles de suppression de recherche sont un type de règle de marchandisage qui bloque les résultats pour les requêtes d’acheteurs correspondantes. Ces recherches ne renvoient aucun produit sur le storefront. Une fois la règle activée, vérifiez la présentation réelle du storefront sans résultats.

Utilisez la suppression de la recherche pour les restrictions de recherche réglementaires, les restrictions de marque ou des termes spécifiques qui ne doivent pas renvoyer de résultats. Prise en charge des conditions **La requête est**, **La requête contient**, **La requête commence par** et **La requête se termine par**. Pour connaître les étapes de configuration et de gestion, voir [Créer et gérer des règles de suppression de recherche](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). Pour consulter des exemples, voir [Bonnes pratiques](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/best-practice#search-suppression-best-practices).

La suppression des recherches affecte uniquement l’expérience de recherche. Elle ne modifie pas la visibilité du produit par le biais de la navigation par catégorie, des pages de marchandisage, des recommandations ou des URL de produit directes. Il ne remplace ni la visibilité des produits ni les contrôles d’accès à l’échelle du catalogue.

### Interaction avec d’autres fonctionnalités de marchandisage

| Fonctionnalité | Interaction avec la suppression de la recherche |
| --- | --- |
| Règles de recherche | Pour une requête mise en correspondance par une règle de suppression de recherche active, le storefront affiche une page de résultats de recherche sans produits. Les actions de classement d’une règle de recherche ne remplacent pas la suppression. Les requêtes qui ne sont pas bloquées continuent d’utiliser les règles de marchandisage applicables. |
| Règles de catégorie | La navigation par catégorie et le marchandisage par catégorie ne sont pas affectés par la suppression de la recherche. Un produit peut rester visible dans une catégorie même lorsqu’une requête est bloquée pour le rechercher. |
| Règle de recherche par défaut | La suppression de la recherche bloque les requêtes correspondantes, tandis que la règle de recherche par défaut définit le classement par défaut et les exclusions de produit. Le classement par défaut ne restaure pas les résultats d’une requête bloquée. |
| Événements de marchandisage basés sur les attributs | Ces événements appliquent des actions aux produits qui correspondent aux conditions d’attribut, comme décrit dans [Classement des attributs](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#attribute-ranking). À la place, la suppression de la recherche bloque les résultats d’une requête correspondante, quels que soient les produits qui correspondraient autrement. |

Les produits exclus par la **règle de recherche par défaut**, par le biais d’exclusions manuelles ou de **événements de marchandisage basés sur les attributs** avec une action **Masquer**, sont également exclus des **suggestions de recherche et de la saisie automatique**. Cela permet de maintenir la cohérence des exclusions de produits à travers l’expérience de recherche et est distinct du blocage d’une requête avec une règle de suppression de la recherche.

## Règles de catégorie {#category-rules}

**Les règles de catégorie** contrôlent la commande des produits sur les **pages de catégorie**. Vous sélectionnez une ou plusieurs catégories, puis appliquez un classement intelligent (par exemple, les plus consultés, en tendance) et des actions manuelles telles que épingler, booster et enterrer. Ils n’utilisent pas les conditions de requête de recherche. Pour connaître les étapes de configuration, les types de règle et la manière dont le classement s&#39;applique à la catégorie par rapport à la recherche, consultez [Créer et gérer des règles](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add).

### Règle de catégorie par défaut {#default-category-rule}

Une **règle de catégorie par défaut** applique la logique de classement et de marchandisage à toutes les catégories qui n&#39;ont pas de règle de catégorie spécifique. Vous pouvez définir une règle de catégorie par défaut unique au lieu de créer et de gérer une règle distincte pour chaque catégorie. Aucun sélecteur de catégorie ne s’affiche et vous n’avez pas besoin de sélectionner des catégories ni de configurer des conditions de requête de recherche.

Si une catégorie comporte une règle de catégorie explicite, cette règle est prioritaire. Une seule règle s’applique par catégorie : la règle de catégorie par défaut et une règle spécifique à une catégorie ne s’empilent pas ou ne se mettent pas en cascade. Les règles de catégorie existantes conservent leur comportement.

La règle de catégorie par défaut est distincte de la **règle de recherche par défaut** et ne nécessite pas de sélectionner ou d’exporter une catégorie racine Adobe Commerce. Utilisez-la pour une stratégie de catégorie à l’échelle du catalogue, par exemple pour booster les produits entre les catégories, tout en conservant les règles spécifiques aux catégories pour les exceptions. Pour obtenir des instructions de configuration, voir [Créer et gérer une règle de catégorie par défaut](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add#default-category-rule).

## Conditions requises

Une simple **règle de recherche** peut avoir une seule condition et un seul événement, tandis qu’une règle complexe peut avoir jusqu’à dix conditions qui déclenchent jusqu’à 25 événements. **Les règles de catégorie** suivent les mêmes limites d&#39;événement pour le classement manuel ; elles n&#39;utilisent pas de conditions de requête.

Les règles peuvent avoir :

- Jusqu’à dix **conditions** (règles de recherche uniquement)
- Jusqu’à 25 **événements**

Le texte de la requête peut contenir :

- Caractères alphanumériques (lettres et chiffres)
- Caractères majuscules ou minuscules. La majuscule est ignorée.

## Opérateurs logiques

Les opérateurs logiques `AND` et `OR` réunissent deux conditions et renvoient des résultats différents. Tous les opérateurs logiques utilisés dans une règle avec plusieurs conditions sont identiques. Il n&#39;est pas possible d&#39;utiliser à la fois `AND` et `OR` dans la même règle.

### Faire correspondre les opérateurs

Les opérateurs Correspondance `All` et `Any` déterminent l’opérateur logique utilisé pour joindre plusieurs conditions dans la règle et peuvent être utilisés pour modifier l’opérateur existant.

- `All` : utilise l&#39;opérateur logique `AND` pour joindre plusieurs conditions. Une règle qui utilise l’opérateur de correspondance `All` ne peut avoir qu’une seule condition `Search query is`.
- `Any` : utilise l&#39;opérateur logique `OR` pour joindre plusieurs conditions.

Lors de la composition d’une règle complexe, il peut être utile de l’écrire avec une mise en retrait pour décrire les conditions, les événements associés, les noms de produit ou les SKU qui sont nécessaires pour renvoyer les résultats que vous souhaitez atteindre. Créez ensuite la règle et testez le résultat.

## Règle par défaut

Vous pouvez définir une **règle de recherche par défaut** qui s’applique lorsqu’aucun terme de recherche n’est fourni ou qu’aucune autre règle de recherche ne peut être appliquée. Si vous définissez la règle par défaut sur « Les plus achetés », les requêtes sont définies par défaut sur ce type de classement, sauf si elles sont remplacées par un terme de recherche plus spécifique. Aucun terme de recherche ne peut être défini pour la règle par défaut.

Pour les pages de catégorie, utilisez une **[règle de catégorie par défaut](#default-category-rule)** pour définir la logique de marchandisage et de classement de secours. Une règle spécifique à une catégorie est prioritaire par rapport à cette valeur par défaut pour ses catégories affectées.

## Ordre de priorité avec plusieurs règles

Cette section explique comment les règles de recherche de classement s’appliquent à la requête d’un acheteur et interagissent les unes avec les autres. Le classement des règles de recherche ne remplace pas la suppression de la recherche : lorsqu’une règle de suppression active correspond à une requête, le storefront ne renvoie aucun produit pour cette recherche. Les règles de catégorie utilisent une priorité distincte : une règle de catégorie explicite prévaut sur la règle de catégorie par défaut et les deux règles ne sont pas combinées. Voir [Créer et gérer des règles](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/add) pour plus d’informations sur les types de règles.

Une seule règle de recherche est appliquée à la fois à un terme de recherche.
Si plusieurs règles s’appliquent à une expression de recherche, toutes ces règles sont appliquées. S’il existe une collision entre deux règles—`rule 1` qui amplifie le SKU1 mais que `rule 2` masque le même SKU—, la dernière règle appliquée (`rule 2`) est prioritaire.

- Les règles sont triées selon l’horodatage « Dernière modification ». La règle la plus récemment modifiée est appliquée en premier, puis les règles plus anciennes, dans l’ordre d’horodatage.
- La condition `query is` est prioritaire sur les autres conditions. Si une nouvelle règle contient une condition `query contains`, mais qu’une ancienne règle comporte une condition `query is`, la règle `query is` est appliquée.

### Requêtes de storefront

Si une règle active contenant une condition `query is` correspond à l’expression de recherche, elle est appliquée. S’il existe plusieurs règles correspondantes avec une condition `query is`, la règle active la plus récemment mise à jour est appliquée.
Dans le cas contraire, la règle active la plus récemment mise à jour est appliquée.

### Prévisualisation des requêtes

Les requêtes effectuées dans la prévisualisation fonctionnent légèrement différemment. Lors de la prévisualisation, toutes les règles sont appliquées, y compris celles expirées et planifiées.

- Si la règle prévisualisée comporte une condition `query is`, elle est appliquée.
- Si la règle en cours de prévisualisation ne comporte pas de condition `query is` et qu’une règle correspondante active suivante avec une condition `query is` est trouvée, la règle `query is` est appliquée.
- Si la règle en cours de prévisualisation ne comporte pas de condition `query is` et qu’aucune autre règle comportant une condition `query is` n’est trouvée, la règle en cours de prévisualisation est appliquée.
