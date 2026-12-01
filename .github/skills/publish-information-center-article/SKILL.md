---
name: publish-information-center-article
description: Préparez et publiez des articles sur les informations et les conseils du centre d’informations Adobe Commerce à partir des tickets d’entrée Jira, y compris les articles soumis dans le cadre d’une épique. À utiliser lorsque vous êtes invité à exécuter le pipeline de publication du centre d’informations, à préparer un article d’entrée pour publication ou à publier un article d’informations et de conseils. Conservez le contenu envoyé, validez les directives d’Experience League, générez des rapports de révision, validez les modifications de la portée et ouvrez une demande d’extraction avec le libellé de nouvelle rubrique.
argument-hint: "Jira article ticket URL or key, and optional epic key"
source-git-commit: a1d0cb477b877620a08e5b247837f7114bd1b685
workflow-type: tm+mt
source-wordcount: '1773'
ht-degree: 0%
---

# Pipeline de publication d’articles du Centre d’informations

## Entrées et garanties

- Exiger une URL ou une clé de ticket d&#39;article. Lisez sa description, le matériel source, les pièces jointes, l’emplacement suggéré, les détails de l’auteur, les réviseurs et le moment de la publication.
- Si une épique est fournie, identifiez ses tickets d’article et exécutez ce pipeline pour chaque article demandé. N&#39;inventez pas de billets épiques ou ne traitez pas les billets non demandés.
- Inspectez la branche, le guide de référentiel et l’arborescence de travail avant de les modifier. Conservez les modifications non liées et transférez uniquement les fichiers appartenant à cette publication.
- Utilisez une branche d’article dédiée. Confirmez avec l’utilisateur la durée de publication ou de branche cible si l’article décrit une fonctionnalité non publiée.
- Conservez le contenu envoyé, les revendications, les exemples, la commande et la voix de l’auteur. Ne réécrivez pas pour le style, ne raccourcissez, ne développez pas ou ne réorganisez pas le contenu sans approbation explicite.
- Corrigez les erreurs de syntaxe ou de grammaire claires. Corriger les inexactitudes techniques seulement avec des preuves faisant autorité ; demander si une correction pourrait changer le sens ou si les preuves ne sont pas concluantes.
- Avant d&#39;agir sur les commentaires de révision, présentez les modifications proposées et demandez à l&#39;utilisateur qui les appliquer. Ne modifiez pas, ne répondez pas et ne résolvez pas les threads automatiquement. Laissez les questions différées sur le contenu ouvertes pour l’expert ou l’experte et enregistrez les décisions de l’utilisateur ou de l’utilisatrice dans le rapport de modification du contenu.
- Renseignez-vous sur les informations manquantes ou ambiguës. Ne déduisez pas les titres de l’auteur, les autorisations de photo, les métadonnées non prises en charge, l’approbation de la source, le statut de lancement ou les corrections de fond.
- conserver les sources et rapports internes dans l’espace de travail de la session, sauf si l’utilisateur demande un autre emplacement approprié ; Ne placez jamais d’URL internes, d’informations d’identification, de détails d’entrée ou de contenu non approuvé dans le contenu publié ou les descriptions publiques de relations publiques.
- Utilisez les outils authentifiés disponibles pour récupérer la source. Si l’accès échoue, demandez la connexion au fichier source ; ne remplacez jamais l’article envoyé par une page de connexion, un résumé de recherche ou un brouillon reconstruit.
- Chargez la structure de document Adobe applicable, la syntaxe Markdown, le style éditorial, l’optimisation du moteur de recherche (SEO) et la découverte, la localisation, la cohésion du contenu et les compétences du glossaire Commerce avant de créer ou valider.

## Processus

### Étape 1 : créer le fichier Markdown d’article

1. Récupérez l’article envoyé réel, et pas seulement la description de l’entrée. Conservez une copie source dans l’espace de travail de la session à des fins de comparaison.
1. Lisez les articles représentatifs et les conseils de gouvernance interne dans `help/information-center/guidance-and-insights/`.
1. Utilisez l’**emplacement suggéré** du ticket pour sélectionner le sous-dossier sous `help/information-center/guidance-and-insights/`. Demandez si elle est absente ou ambiguë.
1. Si la source est Markdown, créez un article Markdown à cet emplacement. Sinon, convertissez la source en Markdown à l’aide de modèles d’article existants sans modifier sa signification ni supprimer le contenu.
1. Utilisez un nom de fichier descriptif, en minuscules et avec des traits d’union. Ajoutez les métadonnées de titre et de description requises, ainsi qu’un H1 de phrase.
1. Suivez les modèles de métadonnées vérifiés sans copier les identifiants générés tels que `exl-id`, `TQID` ou vérifier les dates et heures. Utilisez uniquement des valeurs de taxonomie vérifiées.

### Étape 2 : mettre à jour la présentation et la table des matières

1. Ajoutez un lien d’article descriptif et un résumé basé sur la source à l’index d’article **Commencer à explorer** dans `help/information-center/guidance-and-insights/overview.md`. Conservez l’en-tête ainsi que chaque entrée et résumé d’article existant ; ne remplacez pas l’index et ne supprimez pas les entrées, sauf approbation explicite de l’utilisateur.
1. Ajoutez l’article sous Informations et conseils dans `help/information-center/TOC.md`, en suivant la syntaxe, la mise en retrait et le classement existants.
1. Conservez les ID et entrées de section existants. Vérifiez que l’article n’est répertorié qu’une seule fois dans les tables des matières et qu’il ne comporte aucun lien local rompu.
1. Comparez l’index de présentation à la branche de base : toutes les entrées existantes doivent rester et le nouvel article doit apparaître exactement une fois. Vérifiez que la branche push contient également l’index complet. Distinguer la version publiée ou publiée dépubliée de la page active ; la nouvelle entrée n’apparaîtra pas en production tant que les modifications de la publication n’auront pas été fusionnées et déployées.
1. Demandez avant d’ajouter une nouvelle section de navigation de niveau supérieur, qui nécessite une révision de l’architecture des informations.

### Étape 3 : générer et ajouter la bannière

1. Inspectez les bannières d’informations et de conseils existantes pour les dimensions, la palette, la composition et le balisage de l’article.
1. Générez une bannière originale inspirée de l’article envoyé. Un SVG autonome est adapté lorsqu’il correspond à des modèles existants.
1. Stockez-le dans `help/information-center/assets/guidance-and-insights/` avec un nom de fichier descriptif et référencez-le à partir de l’article.
1. Copiez les chiffres de l’article fourni dans le même dossier de ressources sans modifier les originaux. Renommez les copies en fonction de leur contenu, en utilisant des noms avec tirets bas, et mettez à jour chaque référence d’article. Vérifiez les copies identiques à l’octet avant de les valider. Si un hook de référentiel existant les optimise sans perte, vérifiez les dimensions identiques et les pixels décodés par la suite ; demandez-le avant d’accepter toute modification visuelle.
1. Ajoutez un texte de remplacement descriptif. Conservez les ressources dans les limites de taille d’Experience League, évitez les dépendances externes ou le contenu exécutable de SVG et conservez la source modifiable le cas échéant.
1. Effectuez le rendu et examinez la bannière pour en vérifier la lisibilité, l’écrêtage, le contraste et la cohérence. Ne demandez pas la validation visuelle si seules des vérifications de source ou XML étaient possibles.
1. Posez des questions sur le branding incertain, les images, les autorisations ou le traitement de texte.

### Étape 4 : ajouter la signature de création

1. Suivez le modèle d’article existant pour l’emplacement de la signature et le tableau HTML.
1. Utilisez le nom de l’auteur et le titre de la publication vérifiés. Demandez si le rôle fourni est abrégé ou si le titre public prévu n’est pas clair.
1. Recherchez `help/information-center/assets/guidance-and-insights/` le portrait de l’auteur.
1. Si l’image est manquante, demandez à l’utilisateur de l’ajouter ; n’inventez pas un portrait ou ne remplacez pas l’image d’une autre personne.
1. Si le suivi du portrait approprié n’est pas effectué ou si son approbation n’est pas claire, vérifiez qu’il s’agit de la ressource de publication prévue avant de l’inclure.
1. Utilisez un texte de remplacement de portrait descriptif et faites correspondre les dimensions d’image existantes.

### Étape 5 : valider et générer un rapport

Générez un rapport de validation Experience League initial avant de corriger les résultats. Enregistrez-le dans l’espace de travail de session et faites-le apparaître à l’utilisateur.

Pour chaque constatation, indiquez la gravité, le dossier et la ligne, les preuves citées, la règle ou la source technique pertinente, la correction proposée et si l&#39;approbation de l&#39;utilisateur est nécessaire.

Vérifier :

- Métadonnées requises, valeurs de champ documentées, limites de titre et de description, alignement H1 et identifiants générés.
- Hiérarchie d’en-tête, ancres, prise en charge de Markdown et d’HTML, mise en forme de liste, plages de code et syntaxe de composant ExL.
- Navigation, liens entrants, chemins d’accès locaux, liens externes, références d’image, texte secondaire, tailles des ressources et rendu de bannière/signature.
- Grammaire, orthographe, ponctuation, majuscules, terminologie, balises de localisation, clarté et cohérence du contenu.
- Réclamations techniques concernant la documentation officielle du produit ou le matériel source approuvé, y compris la disponibilité et le calendrier de lancement.
- Fidélité à la source envoyée : aucune omission, allégation ajoutée, modification involontaire de la signification ou modifications sans rapport.

Distinguer les bloqueurs de publication des résultats de style consultatif. Signalez les problèmes de style sans réécrire l’article en silence. Utiliser les outils de validation existants, le cas échéant ; identifier explicitement les contrôles manuels et les contrôles non disponibles. Ne considérez pas le rendu d’aperçu comme une preuve de compatibilité Experience League.

### Étape 6 : corriger les résultats

1. Corrigez sans ambiguïté les erreurs de grammaire, de syntaxe, de mise en forme, de lien, de métadonnées et de câblage des ressources, sans en modifier la signification.
1. Demandez à l&#39;utilisateur des modifications substantielles, des corrections techniques incertaines, des preuves manquantes ou des réécritures stylistiques.
1. Revalidez les surfaces affectées et comparez-les à la source conservée.
1. Mettez à jour le rapport avec des résultats fixes, approuvés, différés et bloqués. Ne marquez pas l’article comme prêt pour la publication tant que les bloqueurs restent.

### Étape 7 : valider l’article préparé

1. Vérifiez que les modifications de l&#39;article défini sont prêtes et que tout travail non lié est exclu.
1. Ne modifiez que l’article, la présentation, la table des matières, les ressources approuvées et la compétence de publication s’ils ont été créés ou mis à jour pour cette tâche.
1. Validez avec l’ID de ticket d’article et un message descriptif. Incluez la bande-annonce de co-auteur requise.
1. Laissez les hooks de référentiel existants se terminer. Inspectez leurs résultats et revalidez toutes les ressources transformées avant de continuer.

### Étape 8 : vérifier les modifications validées

1. Passez en revue toutes les modifications validées pour cette publication, y compris l’article complet, la présentation, la table des matières, la signature, la bannière et les modifications de workflow.
1. Examinez par rapport à la source conservée et aux conseils ExL applicables, et pas seulement au résumé diff.
1. Créez un rapport de révision des modifications validées dans l’espace de travail de la session avec des preuves, des erreurs et des limitations de validation.
1. Présenter les constatations et les modifications proposées à l&#39;utilisateur avant d&#39;appliquer les corrections de révision. Appliquer uniquement les corrections approuvées ; ne pas présumer.
1. Revalidez les correctifs et mettez à jour le rapport.

### Étape 9 : valider les corrections de révision

Validez toutes les nouvelles corrections de la portée avec un message descriptif et la bande-annonce de co-auteur requise. Si aucune correction n’était nécessaire, enregistrez ce résultat au lieu de créer une validation vide.

### Étape 10 : générer le corps de la requête de tirage

1. Appelez `create-pr-body`.
1. Comparer les modifications de branche validées par rapport à la base confirmée ; exclure les modifications d’arborescence de travail non liées.
1. Respectez le modèle de RP du référentiel et les exigences de contribution. Appelez `exl-construct-product-url` pour les pages Experience League affectées.
1. Incluez l’objectif basé sur la source, les URL complètes des pages concernées, l’ID de ticket nu, le statut de validation et tous les points de contrôle de lancement ou de révision en attente.
1. Incluez la liste de contrôle de libellé `new-topic` requise et qualifiez le résumé Quoi de neuf ? Conservez les URL internes en dehors du corps de la requête de tirage.
1. Enregistrez le corps généré dans l’espace de travail de la session.

### Étape 11 : valider les modifications restantes et envoyer les notifications push

1. Validez toutes les modifications de portée restantes. Ne créez pas de rapports de session de validation vides simplement pour satisfaire cette étape.
1. Si le contenu validé est modifié après la génération du corps, régénérez le corps PR.
1. Vérifiez le contenu final de la branche et poussez la branche dédiée vers la télécommande appropriée sans forcer.
1. N’incluez pas de fichiers non suivis non liés et ne modifiez pas les validations existantes sans approbation explicite.

### Étape 12 : créer la requête de tirage

1. Appelez `create-pull-request` et créez la requête de tirage en utilisant le corps généré et la branche de base confirmée.
1. Ajoutez le libellé `new-topic` exact et vérifiez qu&#39;il est présent.
1. Vérifiez la tête, la base, le corps, les libellés et le statut de validation de la requête distante. Signaler avec précision les vérifications en attente ou ayant échoué
1. Renvoyez le lien PR, les liens du rapport de validation et de révision, ainsi que les points de contrôle de publication restants.
1. Ne fusionnez pas automatiquement ou ne représentez pas la création de relations publiques comme publication de production.

### Étape 13 : joindre les rapports de publication à Jira

1. Créez deux rapports Markdown distincts pour le ticket d’article :
   - **Correctifs de validation ExL :** erreurs de liste réellement corrigées, avec avant/après la preuve et la vérification. Distinguer les contrôles manuels des résultats de pipeline ou de ligne automatisée. Séparer les résultats non résolus ; ne jamais répertorier un problème différé comme résolu.
   - **Modifications de contenu et questions relatives aux experts :** comparez la source envoyée à l’article actuel. Enregistrez les modifications apportées à la prose, aux métadonnées, à l’en-tête, au formatage, à la signature, à l’image et au texte de remplacement. Distinguer les modifications de pipeline des modifications ultérieures des contributeurs et marquer les modifications de signification et les commentaires de révision non résolus pour l’approbation de l’expert.
1. Incluez le lien PR, le chemin d’accès à l’article, la validation révisée, le statut de validation, les décisions des utilisateurs et les points de contrôle de publication/disponibilité générale en suspens. Ne prétendez pas que l&#39;article est inchangé ou entièrement approuvé si des validations ultérieures ont changé sa signification.
1. Enregistrez les rapports dans l’espace de travail de la session ; ne validez pas les rapports de révision interne dans le contenu publié.
1. Vérifiez les pièces jointes et les commentaires des tickets existants pour éviter de dupliquer les rapports. Joignez les deux rapports au ticket d’article à l’aide d’un outil Jira authentifié.
1. Ajoutez un commentaire Jira expliquant l’objectif de chaque rapport, nommant les pièces jointes et demandant des réponses aux questions en suspens relatives aux PME. Indiquez explicitement la conservation de fusion.
1. Vérifiez que les pièces jointes et le commentaire explicatif ont été stockés. Si un chargement expire, vérifiez les pièces jointes avant de réessayer.
1. Si des modifications ultérieures affectent les rapports, joignez des mises à jour avec contrôle de version clair et identifiez les rapports précédents qu&#39;elles remplacent. Affichez les liens du rapport et les questions restantes à l’utilisateur.
