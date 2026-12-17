---
title: Outil d’évaluation de la migration
description: Découvrez comment lire un rapport d’évaluation de la migration PaaS Adobe Commerce, interpréter les signaux de complexité du storefront et de l’arrière-plan et utiliser les outils de développement Adobe AI pour commencer à créer des extensions pour Adobe Commerce as a Cloud Service.
feature: Cloud, Migration
role: Developer, Admin
level: Intermediate
autotag-review: '2026-06-18T16:09:41.112Z'
TQID: 'https://experienceleague.adobe.com/-OrsBVtHRcEV5EzgHzzP0JVf0aQWfSO2Fu1R5F5jtAw'
product_v2:
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e8818fe6-9c8b-4bc0-9ef8-377a10b7bc75
    internal-label: Architecture
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
subfeature_v2:
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 26c68c75f9b96aeef811b4310540cc34e602266f
workflow-type: tm+mt
source-wordcount: '2869'
ht-degree: 0%
---

# Outil d’évaluation de la migration

>[!IMPORTANT]
>
> L’évaluation de la migration est disponible uniquement lors de la migration de [!DNL Adobe Commerce on Cloud Infrastructure] ou [!DNL Adobe Commerce on-premises] projets vers [!DNL Adobe Commerce as a Cloud Service].

Une évaluation de la migration Commerce est une analyse automatisée de votre mise en œuvre Adobe Commerce existante. Les outils d’Adobe analysent votre base de code Commerce et génèrent un rapport structuré qui répertorie tout ce qui a été créé, personnalisé ou modifié. Le rapport indique ensuite comment les personnalisations apportées à votre codebase affectent votre migration vers [!DNL Adobe Commerce as a Cloud Service].

Une fois votre base de code traitée, le rapport d’évaluation est lié à votre identifiant d’organisation IMS et partagé avec [!DNL Adobe Experience Cloud]. Aucun accès à votre environnement de production n’est requis, à l’exception du partage initial de la base de code du projet.

Tout membre de votre organisation IMS peut consulter l’évaluation partagée à l’adresse : https://experience.adobe.com/commerce-migration-assessment/shared-assessments.

>[!NOTE]
>
> Vous devez être connecté à Adobe Experience Cloud avec un profil utilisateur lié à la même organisation IMS que celle utilisée pour votre évaluation de la migration pour afficher le rapport partagé.

**L&#39;évaluation fournit :**

- Un inventaire complet de chaque module personnalisé de votre magasin, organisé par type et niveau d’impact
- Indice de complexité de migration (Élevé, Medium ou Faible) calculé à partir des mesures prédictives des risques
- Une vue hiérarchisée des zones principales et storefront les plus impactantes nécessitant une planification de la migration
- Une description de chaque module personnalisé, que vous pouvez utiliser comme entrée directe pour les outils de développement de l’IA Adobe

## Demander une évaluation de la migration

Pour demander un rapport d’évaluation de la migration, remplissez le formulaire [Demande d’évaluation de la migration Adobe Commerce](https://forms.cloud.microsoft/r/PA6H3FLbJw). Les clients [!DNL Commerce on Cloud Infrastructure] doivent fournir leur ID de projet cloud lors de l’envoi du formulaire.

**Trouver l’ID de votre projet cloud**

Les clients [!DNL Adobe Commerce on Cloud Infrastructure] doivent fournir leur [ID de projet cloud](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/project/overview#project-overview). [!DNL Adobe Commerce on-premises] clients peuvent entrer `N/A`.

1. Connectez-vous à [[!DNL Cloud Console]](https://console.adobecommerce.com).
1. Select votre projet depuis la liste **[!UICONTROL All projects]**.
1. Copiez l’ID de projet de 13 caractères répertorié en regard de la région.

Vous pouvez également exécuter la commande `magento-cloud project:list` pour répertorier vos projets.

**Rechercher l’ID d’organisation IMS**

L’identifiant d’organisation IMS est facultatif, mais il permet à Adobe d’associer le rapport d’évaluation à votre organisation.

1. Se connecter à [[!DNL Adobe Experience Cloud]](https://experience.adobe.com).
1. Appuyez sur **Ctrl+i** pour ouvrir la boîte de dialogue modale Outils de profil utilisateur.
1. Dans l’onglet **[!UICONTROL User Information]**, copiez la valeur **[!UICONTROL Current Org ID]**.

Les administrateurs peuvent également [trouver l’ID d’organisation](https://experienceleague.adobe.com/fr/docs/core-services/interface/administration/organizations#view-your-organization-id) dans l’URL [[!DNL Adobe Admin Console]](https://adminconsole.adobe.com).

## Accès à l’évaluation de la migration

Adobe connecte une évaluation de migration terminée à l’organisation Adobe IMS de votre entreprise. Une fois l’évaluation connectée, tout utilisateur de cette organisation peut accéder au rapport à l’adresse https://experience.adobe.com/commerce-migration-assessment/shared-assessments.

## Présentation du rapport d’évaluation de la migration

Le rapport est organisé en trois onglets : **[!UICONTROL Summary]**, **[!UICONTROL Module Reports]** et **[!UICONTROL Report Reliability]**.

>[!NOTE]
>
>Toutes les sections du rapport ne s’appliquent pas à chaque magasin. L’évaluation est conçue pour être exhaustive et couvrir tous les types de personnalisation et facteurs de complexité possibles, mais votre boutique ne comporte qu’un sous-ensemble des sections répertoriées ici.

## Onglet Résumé

L’onglet **[!UICONTROL Summary]** donne un aperçu des signaux clés organisés en ces zones :

- Complexité de la migration
- Répartition du type de fichier
- Modules à fort impact
- Pilotes de migration
- Répartition de la personnalisation

### Complexité de la migration

La section Complexité de la migration contient l’évaluation de votre boutique dans son ensemble. Il explique comment le score a été calculé et met en évidence vos principaux facteurs de risque.

**Score de complexité et de complexité de la migration**

![Section sur la complexité de la migration présentant le score pondéré, les principaux facteurs de risque et les mesures clés](../assets/assessment-migration-complexity.png){width="600" zoomable="yes"}

Le score de complexité pondère chaque entrée en fonction de la difficulté de la migration. Le score correspond à une évaluation de la complexité de migration à l’aide de seuils fixes :

| Évaluation | Plage de scores | Approche standard de la migration |
| --- | --- | --- |
| Faible | 150 ou moins | Migration standard : migration directe avec coordination des fournisseurs de services de paiement et migration des données en tant que flux de travail parallèles. |
| Medium | 151-375 | Migration modulaire : migrée par segments, triant des modules personnalisés à fort impact. |
| Élevée | Plus De 375 | Une migration progressive, qui durera probablement de 12 à 24 mois. |

**Rapport de modules personnalisés**

![Ligne de mesures de ratio de modules personnalisés indiquant le pourcentage de modules personnalisés, les modules tiers, le nombre de thèmes personnalisés, les points d&#39;extension critiques, le nombre total de fichiers et la taille de la base de code PHP](../assets/assessment-custom-module-ratio.png){width="600" zoomable="yes"}

Pourcentage de vos modules qui ont été créés spécifiquement pour votre implémentation. Une proportion plus élevée signifie qu’un plus grand nombre de codes personnalisés doit être audité et migré. Le ratio moyen de modules personnalisés du client est d’environ 62 %.

>[!TIP]
>
>Custom Module Ratio est un signal de portée, pas un signal de complexité. Un magasin avec 80 % de modules personnalisés isolés et à faible risque peut être plus facile à migrer qu’un magasin avec 40 % de modules personnalisés présentant un risque plus élevé. Utilisez le score de complexité et le nombre de conflits de chaîne pour évaluer la difficulté. Utilisez le rapport de module personnalisé pour estimer le volume.

**Répartition Du Type De Fichier**

![Tableau de répartition des types de fichiers répertoriant les extensions de fichier avec le nombre de fichiers et les lignes de code](../assets/assessment-file-type-breakdown.png){width="600" zoomable="yes"}

Liste du nombre de fichiers dans votre base de code, organisés par type.

**Modules À Impact Maximal**

![Liste des modules à impact le plus élevé affichant les noms, descriptions, évaluations d&#39;impact et nombres de points d&#39;extension des modules](../assets/assessment-highest-impact-modules.png){width="600" zoomable="yes"}

Liste sélectionnée des modules spécifiques de votre magasin qui nécessitent le plus d’attention pour la migration. Ces modules sont souvent des modules qui interagissent avec le passage en caisse, les paiements ou la gestion des commandes. Chaque module à fort impact nécessite son propre plan de migration. Cette liste est le meilleur point de départ pour des conversations avec votre équipe technique.

### Complexité du storefront

![Section sur la complexité du storefront présentant les espaces de noms de thème personnalisés, le nombre total de blocs, les fichiers XML de disposition, les remplacements de descripteur principal et les signaux exploitables](../assets/assessment-storefront-complexity.png){width="600" zoomable="yes"}

La section Complexité du storefront couvre les efforts requis pour migrer la couche de présentation front-end de votre magasin. Ce flux de travail est distinct du flux de travail de migration du code back-end, traité par les développeurs front-end et nécessitant généralement des conversations de planification distinctes.

>[!NOTE]
>
>Un magasin peut avoir une complexité d’arrière-plan faible et une complexité de storefront élevée. Consultez toujours les deux sections avant de définir la portée de l’effort de migration.

- Thème personnalisé - Espace de noms du thème personnalisé de votre boutique (par exemple, BrandName_Theme). La présence d’un thème personnalisé signifie qu’une reconstruction complète du thème est requise pour [!DNL Adobe Commerce as a Cloud Service]. Chaque magasin évalué avec un espace de noms de thème personnalisé doit planifier un flux de travail de migration front-end dédié.

- Nombre total de blocs : nombre de fichiers de bloc et de modèle (.phtml) dans votre magasin. Les blocs sont les principaux artefacts de rendu côté serveur. Chacun d’eux représente une tâche de migration discrète.

| Nombre de blocs | Effort |
| --- | --- |
| Moins De 100 Ans | Ligne de base - effort standard |
| 100-300 | Medium - planifier une vague front-end structurée |
| Plus De 300 | Élevé : hiérarchisez les priorités en tant que flux de travail dédié |

### Pilotes de migration

![Section Pilotes de migration présentant l&#39;empreinte de personnalisation, les modules externes et les observateurs, et les cartes Préférences de classe avec des notes d&#39;effort](../assets/assessment-migration-drivers.png){width="600" zoomable="yes"}

La section Facteurs de migration affiche les principaux facteurs qui déterminent votre évaluation de la complexité.

| Conducteur | Définition |
| --- | --- |
| Empreinte de personnalisation | Le volume global de code personnalisé par rapport à l’implémentation totale |
| Plug-ins et observateurs | Code qui intercepte le comportement de base de la plateforme au moment de l’exécution. |
| Préférences de classe | Un modèle de personnalisation fragile, qui remplace entièrement les classes principales et rompt silencieusement lors des mises à niveau |
| Modèle de données | Structures de base de données personnalisées et modifiées |
| Intégrations | Systèmes externes connectés à votre boutique |

Chaque pilote apparaît avec un effort Élevé, Medium ou Faible. Traitez d’abord les pilotes les mieux notés lors de la définition de la portée et de la planification.

### Modèle de données

![Section Modèle de données présentant le nombre de tables personnalisées, les modifications des tables principales et les attributs EAV critiques](../assets/assessment-data-model.png){width="600" zoomable="yes"}

La section Modèle de données affiche le nombre de tables personnalisées, les modifications apportées aux tables de base de données principales [!DNL Adobe Commerce] et les attributs Entity-Attribute-Value (EAV) critiques.

Les modifications des tables principales constituent la catégorie la plus difficile à migrer, car elles créent des dépendances sur une version de schéma de plateforme spécifique et ont un impact important dans la formule de score de complexité .

>[!TIP]
>
>Si votre rapport répertorie plus de 15 modifications de table de base, planifiez un flux de travail de migration des données dédié avant de définir la portée de la migration du module principal.

## Répartition de la personnalisation

![Section de répartition de la personnalisation répertoriant toutes les catégories de personnalisation avec des nombres et des indicateurs d’impact](../assets/assessment-customization-breakdown.png){width="600" zoomable="yes"}

La section Répartition de la personnalisation fournit des mesures détaillées pour chaque catégorie de personnalisation de votre boutique.

>[!NOTE]
>
>Toutes les sous-sections ne s’affichent pas dans chaque rapport, seules les catégories détectées dans votre base de code s’affichent.
>
>Les sous-sections qui affectent le calque de présentation front-end constituent un flux de travail distinct de la migration du code back-end et nécessitent généralement des conversations de planification distinctes.
>
>Un magasin peut avoir une complexité back-end faible et une complexité front-end élevée. Examinez toujours les sous-sections liées au serveur principal et au storefront avant de définir la portée de l’effort de migration.

### Mise en page XML

Nombre de fichiers XML de disposition et nombre total d’opérations. La disposition XML définit la structure de chaque page, y compris les blocs qui apparaissent, les conteneurs dans lesquels ils apparaissent et les types de page sous lesquels ils se trouvent.

Un nombre de fichiers élevé avec de nombreuses opérations indique une personnalisation importante de la structure de la page qui doit être repensée.

### Remplacements des poignées principales

Nombre d’emplacements où votre code XML de disposition remplace un identificateur de page principal [!DNL Adobe Commerce] (par exemple, `checkout_cart_index` ou `catalog_product_view`). Les remplacements de descripteurs principaux sont le signal de mise en page présentant le risque le plus élevé, car ils modifient la structure de la page au niveau de la plateforme et nécessitent une reconstruction explicite.

| Remplacer le nombre | Effort |
| --- | --- |
| 0 | Aucun remplacement de disposition de base |
| 1-3 | Risque d’exécution : chaque remplacement nécessite une reconstruction de disposition explicite |
| 4 ou plus | Critique : planifiez un sprint de migration de disposition dédié |

### Blocs

Le nombre de fichiers de bloc et de modèle (`.phtml`) dans votre magasin. Les blocs sont les principaux artefacts de rendu côté serveur. Chaque bloc représente une tâche de migration discrète.

| Nombre de blocs | Effort |
| --- | --- |
| Moins De 100 Ans | Ligne de base - effort standard |
| 100-300 | Medium - planifier une vague front-end structurée |
| Plus De 300 | Élevé : hiérarchisez les priorités en tant que flux de travail dédié |

### Blocs à haut risque

Blocs qui touchent les chemins de rendu principaux, tels que le rendu de passage en caisse, l’affichage du panier et des surfaces front-end similaires. Tout bloc à haut risque nécessite une évaluation individuelle de la migration avant la planification.

### Thèmes et modèles d’e-mail

Espace de noms du thème personnalisé de votre magasin (par exemple, `BrandName_Theme`). La présence d’un thème personnalisé signifie qu’une reconstruction complète du thème est requise. Chaque magasin évalué avec un espace de noms de thème personnalisé doit planifier un flux de travail de migration front-end dédié.

### Remplacements de modèles (modification principale)

Nombre de modèles [!DNL Adobe Commerce] `.phtml` principaux qui ont été remplacés. Chaque remplacement de modèle de base crée une dépendance sur une version spécifique de ce modèle. Les mises à jour de Platform qui modifient le modèle interrompent silencieusement le remplacement.

### Migration déroulante requise

[!DNL Adobe Commerce as a Cloud Service] utilise une architecture de composant de dépôt modulaire pour les surfaces de storefront, y compris les détails de passage en caisse, de panier et de produit. Les personnalisations de ces surfaces doivent être reconstruites en tant que composants déroulants. Ces personnalisations peuvent couvrir un large éventail de fonctionnalités, telles que l’ajout d’étapes de passage en caisse personnalisées, la modification de la logique d’affichage du panier ou l’extension de la page des détails du produit.

Le champ [!UICONTROL Drop-in migration required] indique les zones de storefront qui nécessitent des reconstructions par dépôt.

>[!IMPORTANT]
>
>Si **Passage en caisse** est répertorié comme une exigence de migration déroulante, planifiez un flux de travail de passage en caisse dédié. Il s’agit de la tâche de migration de storefront la plus complexe et la plus critique pour l’entreprise.

## Onglet Rapports de module

![Onglet Rapports de module affichant une liste de modules consultable avec des filtres d&#39;impact et un panneau d&#39;analyse de module détaillé](../assets/assessment-module-reports-tab.png){width="600" zoomable="yes"}

L’onglet **[!UICONTROL Module Reports]** contient une entrée dédiée pour chaque module personnalisé de votre magasin. Partagez ces informations avec votre équipe technique.

Pour chaque module, le rapport affiche :

| Nom du champ | Définition |
| --- | --- |
| Ce qu&#39;il fait | Description de l’objectif et de la fonction commerciale du module personnalisé |
| Niveau d&#39;impact | Impact **élevé**, **Medium** ou **faible** en fonction du comportement commercial touché par le module |
| Nombre de crochets | Nombre de webhooks, qui indique le nombre d’emplacements où ce module intercepte le comportement de base de la plateforme |
| Recommandation de migration | **Reconstruire**, **Refactoriser**, **Remplacer** par une fonctionnalité native ou **Supprimer** |
| Dépendances | Avec quels autres modules ce module interagit, ce qui peut informer le séquencement de la migration |

Ouvrez la répartition d’un module pour en afficher les détails complets. Les modules avec une recommandation de migration de **Reconstruction** incluent un bouton **[!UICONTROL Open in Developer Agent]**, qui copie la description du module directement dans [l’agent de développement Commerce](https://developer.adobe.com/commerce/extensibility/developer-agent/) afin que vous puissiez générer un plan directeur pour l’extension de remplacement immédiatement.

**Workflow**

1. Filtrez d&#39;abord les modules **à fort impact**. Ils génèrent le plus d’efforts et de coûts de migration.
1. Pour chaque module personnalisé, déterminez les réponses aux questions suivantes :
   - Ce module est-il toujours utilisé activement ?
   - Le module pourrait-il être remplacé par une fonctionnalité [!DNL Adobe Commerce as a Cloud Service] native ?
   - Si le module doit être reconstruit, quelle fonctionnalité son remplacement doit-il fournir ?
1. Identifiez les modules personnalisés qui peuvent être retirés ou remplacés. Chacune d’elles réduit la portée de la migration avant l’écriture du code.
1. Pour chaque module personnalisé avec une recommandation de migration de **Reconstruction**, vous pouvez effectuer l’une des opérations suivantes :
   - Cliquez sur **[!UICONTROL Open in Developer Agent]** pour générer un plan directeur ou copiez la description du module à l’aide de l’agent Commerce Developer.
   - Copiez la description de chaque module personnalisé avec la recommandation de migration **Reconstruire**. Ces descriptions peuvent être données directement aux outils de développement de l’IA d’Adobe. Pour plus d’informations, consultez [Outils de développement de l’IA pour l’extensibilité de Commerce](#ai-developer-tools-for-commerce-extensibility).

## Référence : termes clés

| Terme | Définition |
| --- | --- |
| **Module** | Un package personnalisé et autonome de fonctionnalités. Votre boutique peut avoir entre vingt modules et des centaines de modules. |
| **Plug-in (intercepteur)** | Code qui intercepte une fonction Commerce et modifie son comportement avant, pendant ou après son exécution. |
| **Observateur** | Code qui écoute un événement de plateforme spécifique, tel que « commande passée », et exécute une logique personnalisée lorsque cet événement se déclenche. |
| **Préférence (remplacement de classe)** | Type de personnalisation fragile qui remplace complètement une classe Commerce de base, qui se rompt silencieusement lorsque la plateforme met à niveau cette classe. |
| **Conflit de chaînes** | Lorsque plusieurs plug-ins interceptent la même fonction et que l’un d’eux ne parvient pas à transmettre le contrôle à l’autre. Cela peut entraîner l’arrêt silencieux du fonctionnement des fonctionnalités, sans message d’erreur. |
| **Modification de la table principale** | Modification structurelle apportée aux tables de base de données intégrées de Commerce, créant une dépendance irréversible sur une version de schéma de plateforme spécifique. Ceux-ci ont le poids le plus élevé dans la formule Score de complexité . |
| **Entity-Attribute-Value (EAV)** | Champ personnalisé flexible ajouté aux produits ou aux clients, par exemple un champ personnalisé « période de garantie ». Un nombre élevé de VAE augmente la complexité de la migration des données. |
| **Densité de crochet** | Nombre moyen de plug-ins et d’observateurs par module. Une densité plus élevée signifie que la personnalisation est plus étroitement tissée dans la plate-forme principale. |
| **Drop-in** | Approche modulaire [!DNL Adobe Commerce's] des composants storefront (y compris les pages de passage en caisse, de panier et de détails du produit). Le comportement de passage en caisse personnalisé sur [!DNL Adobe Commerce on Cloud Infrastructure] ou [!DNL Adobe Commerce on Premises] nécessite généralement une reconstruction par dépôt sur [!DNL Adobe Commerce as a Cloud Service]. |
| **App Builder** | La plateforme d’extensibilité hors processus d’Adobe et la méthode recommandée pour créer une fonctionnalité personnalisée, en remplaçant les extensions PHP en cours de processus. |
| **Mise en page XML** | Fichiers de configuration qui définissent les blocs qui apparaissent sur les pages. La disposition XML personnalisée doit être repensée pour la structure de page [!DNL Adobe Commerce as a Cloud Service's]. |
| **Remplacement du handle principal** | Personnalisation XML de la disposition qui modifie globalement la structure d’une page Commerce principale. Ils présentent le modèle de disposition le plus risqué pour la migration. |

## Outils de développement de l’IA pour l’extensibilité de Commerce

Vous pouvez utiliser les descriptions de module dans l’onglet **[!UICONTROL Module Reports]** comme invites pour l’outil de développement de l’IA Adobe. Cet outil vous aide à créer et déployer une extension de remplacement compatible avec [!DNL Adobe Commerce as a Cloud Service].

### Ce que fournissent les outils

Les [outils de développement de l’IA d’Adobe pour l’extensibilité de Commerce](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/) incluent deux fonctionnalités principales.

- [!DNL Adobe Commerce] [!DNL App Builder] Serveur MCP : intégration du protocole MCP (Model Context Protocol) qui connecte directement les assistants de codage AI à la documentation [!DNL Adobe Commerce], aux API et aux modèles de développement App Builder. Les développeurs peuvent décrire ce qu’ils souhaitent créer et le serveur MCP fournit une génération de code compatible avec Commerce, une orientation de l’architecture et une automatisation du déploiement dans l’IDE.
- Compétences agent : compétences d’IA préconfigurées couvrant les schémas d’extensibilité courants de Commerce, tels que les API REST, les extensions de passage en caisse, les composants de storefront et les intégrations basées sur des événements. Les compétences guident l’IA à travers les étapes d’architecture, d’implémentation, de test et de déploiement spécifiques à [!DNL Adobe Commerce as a Cloud Service] et [!DNL App Builder].

#### Installation des outils d’IA

Consultez la section [Installation des outils de développement de l’IA](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools) pour obtenir des instructions complètes et des configurations d’IDE spécifiques.

**Conditions préalables :** Node.js 22.x, npm 9.0.0 ou version ultérieure, interface de ligne de commande Adobe I/O.

Commande d&#39;installation :

```bash
aio commerce extensibility tools-setup
```

### Créer des invites à partir du rapport d&#39;évaluation

Bien que l’évaluation vous fournisse un plan de développement, les outils d’IA permettent à votre équipe de commencer à créer immédiatement, avant la finalisation d’un plan de migration complet.

1. Ouvrez l’onglet **[!UICONTROL Module Reports]** et recherchez un module à fort impact avec une recommandation **Reconstruire**.
1. Lisez la description du module, par exemple :

```shell-session
Manages custom shipping rate calculations based on customer account tier and order    weight thresholds.
```

1. Cliquez sur **[!UICONTROL Open in Developer Agent]** pour copier la description dans [!DNL Commerce Developer Agent] et générer immédiatement un plan directeur.

   Vous pouvez également ouvrir votre IDE, par exemple Copilote GitHub, Curseur ou Claude, avec le serveur MCP d’extensibilité de Commerce activé, et utiliser la description du module pour demander manuellement à l’agent d’IA de procéder à l’installation.

1. Passez en revue l’application [!DNL App Builder] planifiée et effectuez une itération avec l’agent pour affiner l’implémentation.

## Étapes suivantes

1. Ouvrez l’onglet **[!UICONTROL Summary]**. Passez en revue la complexité de la migration et les modules ayant le plus d’impact, puis consultez les sous-sections Répartition de la personnalisation . Si votre boutique a un thème personnalisé, des blocs à haut risque ou une liste déroulante de passage en caisse, planifiez un flux de travail front-end parallèle à la migration du serveur principal.
1. Partagez l’onglet **[!UICONTROL Module Reports]** avec votre équipe technique ou votre partenaire de développement. Demandez-leur de marquer tous les modules personnalisés qui ne sont plus utilisés activement ou qui pourraient être remplacés par une fonctionnalité [!DNL Adobe Commerce as a Cloud Service].
1. Commencez à créer vos personnalisations. Dans l’onglet **Rapports de module**, ouvrez n’importe quelle répartition de module et sélectionnez **Ouvrir dans l’agent de développement** pour commencer à créer un modèle automatique d’extension compatible directement à partir des données d’évaluation de ce module.
1. Planifiez un appel de présentation avec l’équipe de votre compte Adobe. Adobe peut examiner les résultats avec vous, répondre à toutes les questions sur des modules spécifiques et les signaux storefront et vous aider à mapper l’approche de migration pour votre profil de complexité.

## Ressources

- [!DNL Adobe Commerce as a Cloud Service]
  - [Vue d’ensemble](../overview.md)
  - [Présentation de la migration](./overview.md)
  - [Tutoriel sur l’extension d’évaluations](../tutorials/ratings-extension.md)
  - [Tutoriel sur la méthode d’expédition](../tutorials/shipping-method-extension.md)
- Extensibilité
  - [Vue d’ensemble](https://developer.adobe.com/commerce/extensibility/)
  - [Outils de développement de l’IA](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/)
    - [Bonnes pratiques](https://developer.adobe.com/commerce/extensibility/developer-agent/best-practices)
    - [Configuration](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools)
    - [Compétences et invites](https://developer.adobe.com/commerce/extensibility/developer-agent/skills-and-prompts)
    - [Cas d’utilisation](https://developer.adobe.com/commerce/extensibility/developer-agent/use-cases)
  - [Présentation d’App Builder](https://developer.adobe.com/app-builder/docs/intro_and_overview/)
  - [App Builder pour Adobe Commerce](https://experienceleague.adobe.com/fr/docs/commerce-learn/tutorials/extensibility/adobe-developer-app-builder/introduction-to-app-builder)
  - Kits de démarrage
    - [Kit de démarrage de l’intégration du serveur principal](https://developer.adobe.com/commerce/extensibility/starter-kit/integration/)
    - [Kit de démarrage pour passage en caisse](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/)
- Développement de storefront
  - [Vue d’ensemble](https://experienceleague.adobe.com/en/tools/commerce-storefront/)
  - [Compétences en IA pour Storefront](https://experienceleague.adobe.com/en/tools/commerce-storefront/boilerplate/ai-agent-skills/)

>[!TIP]
>
>Contactez le gestionnaire de compte de votre solution pour demander une évaluation de la migration de votre instance existante.
