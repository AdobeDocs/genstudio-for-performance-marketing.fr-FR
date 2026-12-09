---
title: Utilisation de modèles
description: Découvrez comment utiliser efficacement les modèles pour rationaliser votre processus de création dans Adobe GenStudio for Performance Marketing.
level: Intermediate
role: Developer
feature: Media Templates
exl-id: 7705bb79-19ca-4c16-8f8b-95bf8687e96d
TQID: 'https://experienceleague.adobe.com/kXXSni5VZMFH615A-Re1-QjLooEyfXcMwVBwXnxp58s'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e65b668e-f73f-400b-be97-cb6a0ed5e208
    internal-label: Media templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1696'
ht-degree: 2%
---
# Utilisation de modèles

Si le contrôle d’accès basé sur un projet est activé, [sélectionnez votre projet](/help/user-guide/work-with-projects.md) et vérifiez que le modèle requis est disponible avant de créer une expérience. Ne supposez pas qu’un modèle partagé appartient au projet actif ou que le changement de projet modifie son partage.

GenStudio for Performance Marketing permet aux créateurs de contenu de produire rapidement du contenu marketing sur la marque cohérent à l’aide de _modèles_. Un modèle réduit considérablement le temps et les efforts requis pour générer un nouveau contenu en fournissant un point de départ qui inclut des dispositions et des éléments de conception préconfigurés. Pour commencer, chargez un modèle personnalisé dans [!DNL Content] ou utilisez un modèle de démarrage dans [!DNL Create]. Les [modèles de démarrage](/help/user-guide/templates/starter-templates.md) offrent un moyen rapide de commencer par une conception standard, tandis qu’un modèle personnalisé vous permet d’utiliser vos conceptions et mises en page uniques.

Bien que GenStudio for Performance Marketing ne prenne pas en charge la création directe de modèles dans l’application, vous pouvez facilement concevoir et préparer des modèles à l’aide d’outils de conception courants, tels qu’Adobe InDesign, Illustrator ou Express. Une fois la conception terminée, vous pouvez l’adapter pour l’utiliser dans GenStudio for Performance Marketing. Commencez à utiliser des modèles en procédant comme suit :

1. **Concevoir votre modèle** : utilisez votre outil de conception préféré pour créer la disposition visuelle de votre [modèle avec des éléments](#template-elements) tels qu’un pré-titre, un titre, un corps, un CTA, des images et un pied de page.

2. **Codez votre modèle** : convertissez votre conception en HTML et en CSS intégré pour vous assurer qu’il est propre et réactif sur différents appareils. Tenez compte des [consignes d’accessibilité](accessibility-for-templates.md) pour atteindre plus facilement le maximum d’audience prévue.

3. **Préparer pour GenStudio for Performance Marketing** : adaptez votre modèle HTML à l’aide du langage de modèle Handlebars. Insérez des espaces réservés pour indiquer où GenStudio for Performance Marketing doit générer du contenu dynamiquement. Découvrez comment [personnaliser un modèle](customize-template.md) pour GenStudio for Performance Marketing.

En suivant ces étapes, vous pouvez créer des modèles professionnels et efficaces, prêts à être utilisés dans GenStudio for Performance Marketing, ce qui vous permet de produire rapidement et efficacement du contenu intégré à la marque.

## Éléments de modèle

Un modèle est un ensemble d’instructions définies avec HTML et un CSS intégré qui peut être utilisé pour produire un e-mail, une publicité sur les réseaux sociaux ou une expérience d’affichage des annonces. Les éléments de modèle fournissent la structure pour la création de contenu.

Voici une liste des éléments utilisés dans les modèles et quelques détails sur leurs caractéristiques :

| **Élément** | **Canal** | **Description** |
|----------------------|------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Pré-Titre** | E-mail | Une ligne d’objet secondaire dans un e-mail, généralement entre 40 et 50 caractères, qui améliore la ligne d’objet principale. Il est visible dans la boîte de réception à côté de l’objet avant l’ouverture de l’e-mail. |
| **En-tête** | E-mail | La section supérieure de l’e-mail que le destinataire voit lors de l’ouverture de l’e-mail donne le ton et fournit un contexte pour le contenu inclus. |
| **Titre** | Annonce Meta, Bannières et affichages, LinkedIn | Le premier contenu que le destinataire voit doit être attrayant pour capter son intérêt. |
| **Sous-titre** | E-mail, bannière et publicité display | Un élément de texte secondaire qui prend en charge le titre. Il est généralement concis et conçu pour compléter le titre principal, attirant l&#39;attention du lecteur plus loin dans le contenu. |
| **Texte d&#39;introduction** | LinkedIn | Le message principal transmet le message principal, comme la copie du corps. Il peut utiliser jusqu’à 150 caractères, y compris les espaces, quatre émoticônes au maximum et la ponctuation. |
| **Corps** | E-mail, publicité Meta, bannières et publicités display | Le texte principal de l’annonce véhicule le message principal. Il doit être engageant, informatif et persuasif pour encourager l&#39;action souhaitée de la part du public. |
| **CTA** | E-mail, publicité Meta, bannières et publicités display, LinkedIn | Un bouton call-to-action utilise une expression et un lien pour encourager le destinataire à effectuer une action spécifique, comme cliquer sur un lien ou effectuer un achat. |
| **Images** | E-mail, publicité Meta, bannières et publicités display, LinkedIn | Améliorez l’attrait visuel, fractionnez le texte et prenez en charge le message. Les images doivent être de haute qualité et accrocheuses. |
| **Pied de page** | E-mail | La section inférieure de l’e-mail contient du contenu supplémentaire, tel que des coordonnées, des liens vers les médias sociaux, des clauses de non-responsabilité et des options de désabonnement. |
| **Superposition de texte** | Annonce Meta | Texte placé sur une image pour prendre en charge et améliorer le titre et le contenu du corps. |

>[!TIP]
>
>Affichez les [noms de champ reconnus](customize-template.md#recognized-field-names) pris en charge par GenStudio for Performance Marketing pour les modèles de chaque type de canal.

## Personnaliser le modèle

Vous [personnalisez votre modèle](customize-template.md) pour l’utiliser dans GenStudio for Performance Marketing en insérant des espaces réservés de contenu, ou des champs, que l’IA générative utilise pour insérer du contenu. GenStudio for Performance Marketing reconnaît certains champs, tels que le champ `body`, et adhère aux instructions de canal configurées pour la marque sélectionnée.

>[!TIP]
>
>Suivez les [consignes d’accessibilité](accessibility-for-templates.md) et les [bonnes pratiques](/help/user-guide/templates/best-practices-for-templates.md) afin de toucher davantage d’audiences et d’offrir une expérience optimale.

## Gérer les modèles

La galerie _[!DNL Templates]_&#x200B;affiche votre inventaire de modèles personnalisés pour la génération d’expériences dans GenStudio for Performance Marketing.

### Rechercher des modèles

Chaque vue [!DNL Content] fournit des options de filtre pour affiner votre recherche de la ressource, de l’expérience ou du modèle idéal. Il existe des filtres basés sur [des directives](/help/user-guide/guidelines/overview.md), [des mots-clés](../content/asset-details.md#user-defined-metadata) et [des catégories d’attributs](/help/user-guide/insights/attributes.md#categories) pour limiter les résultats de recherche.

Par exemple, vous pouvez rechercher un modèle d’un type de canal ou d’un format spécifique que vous avez créé :

- **[!UICONTROL Créé par]** : limite la liste _[!UICONTROL Modèles]_ pour n’afficher que les modèles créés par vous-même ou par une personne spécifique.
- **[!UICONTROL Format]** : limite la liste _[!UICONTROL Modèles]_ à l’affichage de modèles conçus pour un format spécifique.

Les émissions suivantes filtrent par type de canal, comme les e-mails, les publicités display, les publicités Meta et les publicités LinkedIn.

![Liste des modèles de contenu](/help/assets/content-templates-filter.png "Recherchez les modèles LinkedIn"){width="650" zoomable="yes"}

La fonctionnalité de recherche de modèles est disponible lors de la [!UICONTROL Création] lors de la sélection d’un modèle pour les médias propriétaires ou payants. Si certaines options de filtre ne sont pas visibles, cela indique qu’aucun modèle du référentiel ne correspond aux critères de métadonnées correspondants. Assurez-vous que les modèles sont correctement balisés avec des métadonnées afin de les rendre détectables via ces filtres.

### Ajouter un modèle

Avant de charger un modèle, assurez-vous qu’il est entièrement préparé et prêt à être utilisé dans GenStudio for Performance Marketing en suivant les instructions de la section [Personnaliser les modèles](customize-template.md).

**Pour ajouter un modèle** :

1. Dans _[!DNL Content]_, sélectionnez la section **[!UICONTROL Modèles HTML]**&#x200B;dans la barre supérieure.

1. Cliquez sur **[!UICONTROL + Ajouter un modèle]**.

1. Dans le volet _[!UICONTROL Ajouter votre modèle approuvé]_, choisissez le type de modèle. Recherchez ensuite le fichier de modèle HTML ou faites glisser le fichier de modèle HTML vers l’espace de dépôt. Cliquez sur **[!UICONTROL Suivant]**.

   ![Types de modèles dans le volet](/help/assets/template-choose-type.png){width="500" zoomable="yes"}

1. Dans le volet _[!UICONTROL Vérifier les champs détectés]_, passez en revue les champs. Vérifiez que vous utilisez le modèle correct et que tous les détails sont conformes aux attentes.

   >[!TIP]
   >
   >Si les détails du modèle ne sont pas corrects, cliquez sur **[!UICONTROL Précédent]** et revenez à l&#39;étape précédente. Chargez le fichier de modèle corrigé. Vous pouvez également utiliser l’[éditeur de code de modèle](/help/user-guide/templates/code-editor.md) pour apporter des corrections simples.

1. Examinez les champs détectés automatiquement. Dans l’affichage à deux panneaux Aperçu/Code, le panneau de gauche affiche un aperçu en direct du modèle avec des zones détectées en surbrillance colorée.La barre latérale droite affiche la liste des champs de tous les champs détectés avec leur état d’emplacement actuel. Les champs sont balisés avec la notation handlebars (par exemple, `{{headline}}`, `{{body}}`, `{{image}}`) visible dans l’onglet Code .

   Exemple de prévisualisation pour un modèle d’e-mail :

   ![Champs de prévisualisation détectés](/help/assets/template-detected-fields.png){width="650" zoomable="yes"}

1. Si une zone n’a pas été détectée automatiquement, passez la souris dessus dans le panneau d’aperçu pour voir la fonctionnalité **survoler pour baliser**. Cliquez sur pour attribuer une balise handlebars et définir l&#39;état d&#39;emplacement correct.

   ![Fonctionnalité de survol à l’étiquetage affichant les états d’emplacement pour un champ de logo](/help/assets/template-slot-state.png){width="500" zoomable="yes"}

   >[!TIP]
   >
   > **États d’emplacement**
   >
   > Pour chaque champ détecté, attribuez l’état d’emplacement approprié :
   >
   > | **État de l’emplacement** | **Description** | **Utiliser pour** |
   > |---|---|---|
   > | **Autre (modifiable)** | L’IA génère du contenu pour ce champ au moment de l’exécution ou permet la modification manuelle d’un champ personnalisé. | Headlines, body copy, CTA — partout où une variation d&#39;IA est souhaitée. Ou des champs personnalisés pour la modification manuelle ou les permutations de fragments de contenu. |
   > | **Corrigé** | Le champ ne peut pas être modifié par l’IA ou les utilisateurs. | Avertissements juridiques, notes de bas de page réglementaires, liens de désabonnement. |

1. Vous pouvez également modifier manuellement l’HTML dans l’onglet Code et cliquer sur le bouton **[!UICONTROL Détecter automatiquement les champs]** pour réexécuter la détection et mettre à jour la liste des champs.

1. Cliquez sur **[!UICONTROL Suivant]** lorsque vous êtes satisfait de l&#39;aperçu du modèle.

1. Dans _[!UICONTROL Fournir des détails de modèle et charger]_, nommez votre modèle et sélectionnez un type **[!UICONTROL Canal]**.

   Le nom du modèle et le type de canal sont obligatoires. Les exigences supplémentaires peuvent inclure :

   - **Meta** : nécessite des proportions
   - **Bannière et publicité display** : nécessite des dimensions

1. Ajoutez autant de détails que possible pour améliorer l’identification du modèle dans les recherches et le filtrage.

1. Cliquez sur **[!UICONTROL Terminé]**.

### Actualiser le modèle

Les modèles peuvent inclure des fichiers statiques, tels que des icônes ou des logos. [Le contenu statique](/help/user-guide/templates/customize-template.md#static-content) n&#39;est pas stocké après la création de l&#39;aperçu du modèle. GenStudio for Performance Marketing continue de référencer le lien source fourni dans le modèle. Utilisez l’option Actualiser pour mettre à jour l’aperçu du modèle avec les dernières versions de ces ressources.

**Pour actualiser le modèle** :

1. Dans _[!DNL Content]_, sélectionnez la section **[!UICONTROL Modèles]**.

2. Cliquez sur un modèle pour obtenir une vue complète et une liste de détails.

3. Cliquez sur **[!UICONTROL Actualiser]** (flèches tournantes) dans le coin supérieur droit pour actualiser toutes les ressources utilisées dans le modèle.

### Création d’une expérience avec un modèle

Recherchez et utilisez un modèle existant dans GenStudio for Performance Marketing pour créer d’autres expériences.

**Pour créer une expérience avec un modèle** :

1. Dans _[!DNL Content]_, sélectionnez la section **[!UICONTROL Modèles]**.

2. Cliquez sur un modèle pour obtenir une vue complète et une liste de détails.

3. Cliquez sur **[!UICONTROL Créer une expérience]** (pinceau) dans le coin supérieur droit pour utiliser le modèle.

4. Continuer à [créer](/help/user-guide/create/overview.md#create-use-cases) une expérience.

## Modèles AJO et Marketo

Vous pouvez charger un modèle que vous avez créé dans Adobe Journey Optimizer (AJO) ou Marketo. GenStudio for Performance Marketing détecte les modèles spécifiques à l’application et les ignore, préservant ainsi le formulaire d’origine pour une utilisation continue dans AJO ou Marketo. Vous n’avez pas besoin de modifier la syntaxe d’origine d’AJO ou de Marketo.

Pour utiliser les modèles AJO de votre bibliothèque Journey Optimizer dans GenStudio (y compris l’onglet **[!UICONTROL Modèle AJO]** lorsque vous créez des expériences d’e-mail), votre entreprise doit installer et configurer l’application [Journey Optimizer pour GenStudio](/help/extensibility/journey-optimizer-for-genstudio.md) à partir d’Adobe Exchange.

Pour utiliser les modèles Marketo de votre bibliothèque Marketo Engage dans GenStudio (y compris l’onglet **[!UICONTROL Modèles Marketo]** lorsque vous créez des expériences d’e-mail), votre entreprise doit installer et configurer [Marketo pour GenStudio](/help/extensibility/marketo-for-genstudio.md) à partir d’Adobe Exchange.

Les modèles d’application reconnus sont les suivants :

- **AJO** : `{{profile.*}}`, `{{context.*}}`
- **Marketo** : `{{my.*}}`, `{{lead.*}}`, `{{system.*}}`

>[!BEGINSHADEBOX]

**Conditions préalables**

- L’application (AJO, Marketo) et GenStudio for Performance Marketing doivent appartenir à la même organisation IMS pour l’intégration
- Les utilisateurs doivent avoir le rôle « Collaborateur » (niveau le plus bas) ou un niveau supérieur

>[!ENDSHADEBOX]

Ensuite, [personnalisez votre modèle](/help/user-guide/templates/customize-template.md) avec des espaces réservés pour indiquer où GenStudio for Performance Marketing doit générer du contenu pour vous. [Ajoutez votre modèle](#add-a-template) au référentiel [!DNL Content] et validez le modèle. Effectuez des corrections mineures à l’aide de l’éditeur de code.
