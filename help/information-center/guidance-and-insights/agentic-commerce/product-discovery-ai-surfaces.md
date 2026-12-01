---
title: Découverte de produits sur les surfaces d’IA
description: Découvrez comment les faits sur les produits Adobe Commerce et le contenu axé sur les acheteurs aident les systèmes d’IA à découvrir, à comprendre et à recommander des produits qui correspondent à l’intention d’achat.
role: Admin, Developer, Leader, User
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3d590bd443912e9986d5df3f89f8a25d969335de
workflow-type: tm+mt
source-wordcount: '2241'
ht-degree: 0%
---

# Découverte de produits sur les surfaces d’IA

![Les faits du catalogue de produits et les récits axés sur l’acheteur relient l’enrichissement du PDP et de celui du catalogue à la découverte assistée par l’IA](../../assets/guidance-and-insights/agentic-commerce-product-discovery-hero.svg "Découverte de produits sur des surfaces d’IA"){width="800"}

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="Portrait de Alex Jose" src="../../assets/guidance-and-insights/alex-jose-profile-pic.png" width="96"><br><strong>Alex Jose</strong><br><em>Chef De Produit Principal</em></td>
</tr>
</table>

## Transformer les données du catalogue de produits en une ressource stratégique pour la découverte de l’IA et l’acquisition de clients

Imaginez un acheteur à la recherche d&#39;un nouveau canapé. Plutôt que de visiter plusieurs sites Web de meubles, de parcourir les catégories et de comparer les spécifications du produit, ils demandent à un assistant d’IA :

>[!BEGINSHADEBOX]

« J&#39;ai besoin d&#39;un canapé confortable et résistant aux taches pour un petit appartement qui peut résister à deux chiens, coûte moins de 1 500 $ et est disponible en gris clair. »

>[!ENDSHADEBOX]

En quelques secondes, l’acheteur reçoit un ensemble organisé de recommandations de produits.

Votre catalogue peut contenir exactement ce dont cet acheteur a besoin. Cependant, si l’assistant d’IA n’accède pas aux caractéristiques de votre produit ou ne comprend pas comment elles répondent aux besoins de l’acheteur, votre produit peut ne jamais entrer dans l’ensemble de considérations.

L’opportunité d’influencer une décision d’achat peut être perdue avant même que l’acheteur ne visite votre vitrine.

[Une étude d’Adobe](https://business.adobe.com/fr/blog/ai-traffic-higher-revenue-per-visit-retail-holiday) d’octobre 2026 montre que le trafic référencé par l’IA vers les sites web de vente au détail aux États-Unis a augmenté de 71 % sur un an en septembre 2026. Ces visites ont généré 83 % de revenus supplémentaires par visite par rapport au trafic provenant de sources non IA.

Pour les entreprises commerciales, cela représente plus qu’une source émergente de trafic. Elle introduit un nouvel environnement concurrentiel dans lequel la capacité des systèmes d’IA à découvrir, comprendre et recommander des produits devient de plus en plus importante pour l’acquisition de clients.

## Les acheteurs décrivent les problèmes. L’IA découvre des produits

La découverte de produits traditionnels nécessite souvent que les acheteurs traduisent leurs besoins en terminologie produit. Ils identifient une catégorie, recherchent des mots-clés, appliquent des filtres et évaluent des produits individuels.

L’IA dédiée à la conversation modifie cette dynamique. Les acheteurs peuvent décrire le résultat souhaité, les circonstances personnelles, les préférences et les contraintes sans nécessairement savoir quels produits ou spécifications techniques s’y rapportent.

![Une infographie de comparaison à deux colonnes met en contraste la découverte traditionnelle de produits basée sur des mots-clés avec la découverte basée sur l&#39;IA pour les chaussures de randonnée imperméables. Les panneaux bleu et orange affichent une comparaison manuelle des produits par rapport à un filtre d&#39;assistant d&#39;IA pour l&#39;imperméabilisation, l&#39;adaptabilité au sentier, le support de la cheville et un prix inférieur à 150 $, avec une bannière inférieure notant la responsabilité croissante pour l&#39;adaptabilité du produit.](../../assets/guidance-and-insights/agentic-commerce-keyword-vs-intent-discovery.png){width="800" zoomable="yes"}

*Figure 1. De la recherche par mot-clé à la découverte pilotée par l&#39;intention.*

Considérez comment cela se manifeste dans différents secteurs d&#39;activité :

- Chaque requête combine plusieurs dimensions de l’intention : exigences fonctionnelles, utilisation prévue, conditions environnementales, préférences personnelles et contraintes commerciales.
- L’acheteur n’a plus besoin de comprendre le catalogue de produits pour trouver le bon produit. L’assistant d’IA doit plutôt comprendre le catalogue de produits pour servir l’acheteur.

Cela déplace une partie importante de l&#39;évaluation des produits de l&#39;acheteur à l&#39;assistant d&#39;IA.

## Découverte de produits sans marque : étendre votre audience adressable

L’une des opportunités commerciales les plus importantes dans la découverte de produits basée sur l’IA réside dans les requêtes sans marque.

Lorsqu’un acheteur recherche une marque ou un produit spécifique, il a déjà établi un certain niveau de sensibilisation. Lorsqu’ils décrivent un problème sans spécifier de marque, le jeu de considérations reste ouvert.

Tenez compte des deux requêtes suivantes :

- Marque : « Quel canapé de la marque A est le mieux pour les propriétaires d&#39;animaux de compagnie ? »
- Sans marque : « Quel est le meilleur canapé modulaire pour une maison avec deux grands chiens ? »

La deuxième requête crée une opportunité pour les marques dont l’acheteur n’a peut-être jamais entendu parler.

![Infographic compare la découverte de marque (bleue) à la découverte sans marque (pêche) pour montrer comment les recherches étendues sur les canapés peuvent aider les acheteurs à trouver des options au-delà des marques connues. Les flèches tracent chaque chemin : Les recherches de la marque A montrent trois canapés au prix de 1 299 $ à 1 699 $, tandis qu&#39;une requête de canapé modulaire pour un foyer avec deux grands chiens recouvre des options pour animaux de plusieurs marques, au prix de 1 399 $ à 1 599 $.](../../assets/guidance-and-insights/agentic-commerce-branded-vs-unbranded-discovery.png){width="800" zoomable="yes"}

*Figure 2. Comparaison entre la découverte de marque et la découverte sans marque.*

Pour les marques émergentes, cela crée des opportunités de rivaliser au-delà de la reconnaissance de marque établie. Pour les entreprises établies, cela crée des occasions d&#39;atteindre de nouveaux segments de clients et d&#39;introduire des produits existants dans des scénarios d&#39;achat qu&#39;ils n&#39;ont pas toujours ciblés.

Un fabricant qui vend de l&#39;équipement commercial durable, par exemple, pourrait devenir pertinent pour un propriétaire de petite entreprise qui comprend ses besoins opérationnels, mais qui ne connaît pas les fabricants qui desservent ce marché.

Les caractéristiques des produits et leur pertinence par rapport à l’intention des acheteurs deviennent d’importants facteurs de différenciation concurrentiels.

Mais saisir cette opportunité nécessite de combler deux lacunes fondamentales dans la façon dont les informations sur les produits sont communiquées à l&#39;IA.

## Deux défis limitant la découverte de produits sur les surfaces d’IA

### Les informations sur les produits sont visibles pour les acheteurs, mais pas nécessairement pour l’IA

Les entreprises Commerce investissent massivement dans la création d’expériences storefront riches et interactives. Les pages Détails du produit contiennent souvent des informations détaillées réparties sur plusieurs variantes de sélecteurs, des sections extensibles, des guides de dimensionnement, des outils de configuration, des fenêtres contextuelles et des ressources liées.

Ces expériences fonctionnent bien pour les acheteurs humains. Cependant, les robots d&#39;exploration d’IA peuvent ne pas interagir avec ces composants ou récupérer de la même manière les informations chargées dynamiquement.

Envisagez un four à convection commercial configurable.

Sa page des détails du produit contient des informations sur les configurations électriques, les tailles de bac de tôle compatibles, la capacité, les dimensions et les accessoires disponibles. Certaines informations s’affichent uniquement après avoir sélectionné une configuration, tandis que d’autres spécifications sont disponibles par le biais de sections extensibles.

Un robot d&#39;exploration d’IA peut récupérer le nom, la description et le prix du produit sans accéder aux détails spécifiques à la configuration.

![Une maquette comparant les informations sur les produits visibles pour les acheteurs avec les données qu&#39;un robot d&#39;exploration d&#39;IA peut récupérer pour un four à convection commercial de 1 499 $. La vue Acheteur indique une capacité de 208 V et de demi-largeur, tout en explorant les marques de données « Introuvable » sur la tension et la compatibilité des plateaux, ce qui génère un avertissement indiquant que des détails importants sont manquants.](../../assets/guidance-and-insights/agentic-commerce-product-information-ai-accessibility.png){width="800" zoomable="yes"}

*Figure 3. Lorsque les informations sur les produits sont visibles pour les acheteurs, mais pas pour l&#39;IA.*

Lorsqu&#39;un propriétaire de café demande un four de comptoir compatible avec une connexion électrique de 208 V, l&#39;assistant peut passer à côté d&#39;un produit par ailleurs approprié, car il ne peut pas établir si la configuration requise existe.

Le vendeur n&#39;a pas de problème d&#39;assortiment de produits. Ils ont un problème d’accessibilité des informations sur les produits.

Les données structurées traditionnelles restent importantes, mais les commerçants devraient également se demander si la profondeur de l&#39;information exposée représente fidèlement la complexité de leurs produits.

Cette complexité devient importante pour les entreprises disposant de produits configurables, de combinaisons de variantes étendues ou de catalogues riches en spécifications.

### Les spécifications du produit ne communiquent pas toujours la valeur du produit

Même lorsque les systèmes d&#39;IA peuvent accéder aux informations sur les produits, un deuxième défi demeure : comprendre pourquoi le produit est pertinent pour un acheteur particulier.

Les catalogues de produits sont souvent organisés autour des caractéristiques techniques, des classifications opérationnelles et des attributs normalisés. Les acheteurs, cependant, expriment leur demande par le biais de problèmes, d&#39;expériences et de résultats souhaités.

Considérez le produit de meubles suivant :

Nom du produit original : Canapé modulaire trois places

Attributs de produit :

- Largeur : 82 pouces
- Revêtement : tissu de performance
- Couvertures : Amovibles et lavables à la machine
- Configuration : modulaire
- Couleur : gris clair

Un acheteur peut demander :

>[!BEGINSHADEBOX]

« Je déménage dans un petit appartement et j&#39;ai besoin d&#39;un canapé facile à nettoyer et qui peut s&#39;adapter si je déménage dans une maison plus grande. »

>[!ENDSHADEBOX]

Une description de produit qui communique cette relation peut indiquer :

>[!BEGINSHADEBOX]

« Un canapé modulaire compact conçu pour les espaces de vie plus petits, avec des couvertures amovibles et lavables à la machine pour un nettoyage quotidien plus facile. Sa configuration modulaire offre la possibilité de réorganiser les sièges à mesure que votre espace de vie change. »

>[!ENDSHADEBOX]

![Cette infographie à trois colonnes montre comment les attributs de produit d&#39;un canapé modulaire gris clair se traduisent par la valeur de l&#39;acheteur, en passant de « attributs de produit » à « intention de l&#39;acheteur » en passant par « signification de ces attributs ». Les panneaux bleus et orange relient des détails tels que la largeur de 82 pouces, le tissu performant, les couvertures amovibles, la lavabilité de la machine et la configuration modulaire aux avantages tels que l&#39;adaptation à de petits espaces et l&#39;adaptation à des besoins changeants, pour finir avec un client à la recherche d&#39;un canapé facile à nettoyer pour un petit appartement.](../../assets/guidance-and-insights/agentic-commerce-product-attributes-shopper-value.png){width="800" zoomable="yes"}

*Figure 4. Des attributs techniques à la valeur de l&#39;acheteur.*

Le produit sous-jacent n’a pas changé. Ce qui a changé, c’est la manière dont sa valeur est explicitement communiquée.

Cette distinction est importante. Les systèmes d’IA ne devraient pas avoir à se fier entièrement à l’inférence pour déterminer les problèmes qu’un produit résout. Des descriptions de produits claires et factuelles peuvent réduire l’ambiguïté et améliorer la manière dont les produits sont adaptés aux besoins pertinents.

L’objectif n’est pas de générer des descriptions plus longues ou d’ajouter d’autres mots-clés. Il s’agit de communiquer des relations significatives entre les caractéristiques du produit, les avantages et l’utilisation prévue.

## Approche en deux volets de la découverte de produits axée sur l’IA avec Adobe Commerce

Une stratégie de découverte de produits efficace nécessite à la fois des faits produits accessibles et des récits de produits significatifs.

Adobe Commerce répond à ces exigences complémentaires par le biais de deux fonctionnalités natives : l’enrichissement de la page des détails du produit (PDP) et l’enrichissement du catalogue.

![Une infographie à trois panneaux explique comment l&#39;enrichissement PDP bleu améliore l&#39;accessibilité du produit et l&#39;enrichissement du catalogue orange améliore la compréhension du produit pour la découverte de produits pilotée par l&#39;IA, avec un catalogue Adobe Commerce au centre. Les cartes bleue et orange répertorient les faits, les attributs, les variantes, les prix, les stocks, les descriptions axées sur l&#39;acheteur, les avantages et les mises à jour des révisions des produits ; une bannière inférieure indique que les faits accessibles et les récits significatifs améliorent la découverte.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-enrichment.png){width="800" zoomable="yes"}

*Figure 5. Deux approches complémentaires pour la découverte de produits pilotée par l&#39;IA.*

### Enrichissement PDP : permet de découvrir les caractéristiques de votre produit

[Enrichissement de la page des détails du produit](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment) permet aux robots d&#39;exploration de l’IA d’accéder à une représentation plus complète des informations disponibles dans votre catalogue commercial.

Adobe Commerce génère une payload de données de produit structurée contenant des informations telles que les attributs de produit, les spécifications, les variantes, les options et les relations de catégorie.

Grâce à la technologie Optimize d’Edge, ces informations sont accessibles aux robots d&#39;exploration d’IA sans modifier l’expérience de storefront visible par l’homme.

Prenons l’exemple d’un marchand de chaussures qui vend une chaussure de trail running présentant des configurations multiples en termes de taille, de couleur et de matériau.

Plutôt que de s’appuyer sur un robot d&#39;exploration d’IA pour interagir avec des sélecteurs de variantes individuels, l’enrichissement PDP fournit une représentation structurée des caractéristiques et des configurations des produits pertinents.

![Une infographie à trois panneaux montre comment l’enrichissement du PDP rend les données de produit Adobe Commerce accessibles à l’IA tout en préservant l’expérience de storefront des acheteurs humains. Les panneaux bleu et orange tracent les faits concernant les chaussures de course TrailGuard (des données masquées sur les produits aux détails structurés des produits) à l&#39;aide de flèches pour afficher les vues inchangées des acheteurs et l&#39;accès d&#39;un robot d&#39;exploration d&#39;IA aux attributs tels que le prix, le matériau et l&#39;inventaire.](../../assets/guidance-and-insights/agentic-commerce-pdp-enrichment-ai-accessibility.png){width="800" zoomable="yes"}

*Figure 6. L’enrichissement PDP rend les faits du produit accessibles à l’IA.*

Pour les commerçants, cela permet de :

- Optimisez l’accessibilité des informations sur les produits aux robots d&#39;exploration d’IA.
- Améliorer la représentation des produits complexes et de leurs configurations disponibles.
- Permettre aux systèmes d’IA d’évaluer les produits par rapport aux exigences plus détaillées des acheteurs sans reconcevoir le storefront.

### Enrichissement du catalogue : connexion des caractéristiques du produit au mode d’achat

[L’enrichissement du catalogue](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment) aide les commerçants à mieux comprendre les produits en transformant les informations existantes sur les produits en noms et descriptions axés sur les acheteurs.

Cette fonctionnalité utilise des informations de catalogue pour générer du contenu qui communique les avantages du produit, les fonctionnalités et les applications réelles.

Prenons le cas d&#39;un marchand qui vend un four à convection commercial. Ses attributs techniques comprennent un format de comptoir, une compatibilité de panneau de feuille demi-taille et une configuration électrique de 208 V.

Une description enrichie peut indiquer explicitement qu’elle convient aux cuisines commerciales disposant d’un espace d’installation limité et d’une infrastructure électrique compatible.

Cela rend l’application potentielle du produit plus claire pour les acheteurs et les assistants d’IA sans introduire de revendications de produit non prises en charge.

Contrairement à l’enrichissement PDP, les modifications d’enrichissement de catalogue approuvées sont écrites directement dans le catalogue Adobe Commerce. Les vitrines et les autres canaux de vente qui utilisent ces champs communiquent le même contenu de produit amélioré.

Les commerçants conservent le contrôle du processus en examinant, modifiant et approuvant les modifications suggérées avant le déploiement.

![Cette infographie compare une liste de produits avant et après l&#39;enrichissement du catalogue, montrant un four à convection demi-taille avec une puissance de 208 V, une capacité de demi-plaque et une construction en acier inoxydable. Les panneaux bleu et orange contrastent avec les spécifications éparses avec une description détaillée pour les cuisines à espace limité, soulignant comment des détails de produit plus clairs relient les besoins de l&#39;acheteur à la valeur du produit.](../../assets/guidance-and-insights/agentic-commerce-catalog-enrichment-shopper-intent.png){width="800" zoomable="yes"}

*Figure 7. L’enrichissement du catalogue améliore la compréhension des produits.*

## Faire de la découverte de produits une discipline de marchandisage permanente

Les besoins des acheteurs ne sont pas statiques. Les événements saisonniers, les préférences changeantes, les cas d’utilisation émergents et les nouveaux produits créent continuellement des opportunités de découverte.

Un marchand de meubles qui se prépare pour la rentrée des classes peut donner la priorité à des bureaux compacts et à des sièges adaptés aux logements étudiants. Un marchand de chaussures qui se prépare pour l&#39;hiver peut se concentrer sur des produits dont les caractéristiques de résistance aux intempéries sont vérifiées.

[La gouvernance de la marque](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/catalog-enrichment/brand-governance) permet aux commerçants de définir les exigences relatives au contenu de catalogue généré, notamment le ton, la terminologie, la casse et les règles spécifiques aux campagnes. Adobe Commerce permet aux commerçants de donner la priorité à l’enrichissement par le biais de signaux de trafic agentiques ou de sélectionner manuellement des produits pour des initiatives commerciales spécifiques.

Cela fait de l’enrichissement du produit une activité continue contrôlée par le commerçant, plutôt qu’un exercice unique d’optimisation du contenu.

![Le diagramme infographique présente le cycle de vie de la découverte de produits comme un workflow continu, contrôlé par les commerçants, pour la découverte de produits pilotée par l&#39;IA. Les flèches bleues relient six étapes (Identification, Génération, Révision, Modification, Déploiement et Validation), tandis que les panneaux latéraux mettent en évidence les signaux de trafic publicitaires, l&#39;enrichissement, la gouvernance de marque et la hiérarchisation des campagnes saisonnières et des SKU à forte intention par les commerçants.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-lifecycle.png){width="800" zoomable="yes"}

*Figure 8. La découverte de produits est une discipline de marchandisage permanente.*

## Commencer à préparer votre storefront pour la découverte de produits pilotée par l&#39;IA

Explorez les [fonctionnalités d’Adobe Commerce](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/guide-overview) pour commencer :

- [Enrichissement de la page des détails du produit](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment) : rendez les caractéristiques structurées du produit accessibles aux robots d&#39;exploration d’IA.
- [Enrichissement du catalogue](https://experienceleague.adobe.com/fr/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment) : améliorez les noms et descriptions des produits pour mieux vous aligner sur l’intention de l’acheteur.

Les entreprises Commerce peuvent commencer par évaluer leurs catalogues en fonction de trois questions fondamentales :

- *Visibilité de l’IA* : les robots d&#39;exploration d’IA peuvent-ils récupérer les faits et configurations de produit qui différencient votre assortiment ? Pour valider la quantité de contenu de votre PDP qui peut être analysée par l’IA, installez [[!DNL AI Content Visibility Checker powered by Adobe Brand Visibility]](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc?hl=en).
- *Pertinence* : Les noms et descriptions de produits communiquent-ils clairement les problèmes que vos produits résolvent et les acheteurs qu’ils desservent ?
- *Préparation opérationnelle* : votre entreprise peut-elle améliorer continuellement le contenu des produits à grande échelle tout en préservant la précision et la cohérence de la marque ?
