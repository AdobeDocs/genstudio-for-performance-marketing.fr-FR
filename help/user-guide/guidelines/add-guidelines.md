---
title: Ajout de consignes à Adobe GenStudio for Performance Marketing
description: Découvrez comment ajouter des instructions en tant que paramètres pour vos invites dans Adobe GenStudio for Performance Marketing.
feature: Brand Personalization, Product Personalization, Persona Personalization, Variant Generation, Generative AI
role: User
level: Beginner
exl-id: cb893b5d-b535-42f6-8dd8-8bd779d80a4f
TQID: https://experienceleague.adobe.com/ZBEIHvBGmsFQ42jATObuO7IeANKc3CXCmhJ20p5-QCs
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: ad3738c7-91ac-48ed-a914-fd0b03f89396
    internal-label: Compliance
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: afc6e550-6640-4eb4-a143-75ec86d23a66
    internal-label: Product personalization
  - id: be495d08-ecd1-455f-951e-c22de504e667
    internal-label: Content generation
  - id: cec71013-cf14-4e28-b808-3d3060935bcb
    internal-label: Persona personalization
  - id: f54ee13b-9545-4d68-9842-a12026e60aaf
    internal-label: Variant generation
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '3065'
ht-degree: 1%
---
# Ajouter des directives

GenStudio for Performance Marketing vous permet de définir des directives définies par l’utilisateur pour vous assurer que tout contenu généré par l’IA est personnalisé pour s’aligner sur l’identité d’une marque. Cette page fournit des instructions pour définir et utiliser chaque consigne disponible spécifique. Pour une explication générale, consultez la [présentation des directives](/help/user-guide/guidelines/overview.md).

L’ajout d’instructions à GenStudio for Performance Marketing est une étape importante du processus de création. Les directives guident le processus de création de contenu, ainsi que les invites définies par l&#39;utilisateur, les [contrôles d&#39;accessibilité et de contenu](overview.md#compliance), et la technologie d&#39;IA générative d&#39;Adobe, afin de créer des ressources percutantes.

Si le contrôle d’accès basé sur un projet est activé, [sélectionnez le projet prévu](/help/user-guide/work-with-projects.md) avant d’ajouter des instructions relatives au projet. Les responsables système peuvent créer et publier des directives de marque dans tous les projets auxquels ils ont accès. Les utilisateurs peuvent voir les marques publiées dans les projets auxquels ils sont invités.

Les directives peuvent être définies par l’utilisateur ou exister en tant que directives par défaut, telles que les [directives par défaut [!DNL Brand] relatives aux canaux](/help/user-guide/guidelines/brands.md#default-channel-guidelines).

Lors de la création de variantes à partir d’un modèle avec des instructions de canal prédéfinies (comme [!DNL Brands], [!DNL Personas] ou [!DNL Products]), ces instructions s’appliquent aux variantes. Vous pouvez les modifier si vous le souhaitez.

{{in-academy}}

## Ajouter des marques

Pour ajouter une [!DNL Brand], [chargez un guide de marque](#upload-a-brand), [créez manuellement une marque](#manually-add-brand) ou [créez une marque à partir d’une URL](#creating-a-brand-from-url). Lorsque vous chargez des fichiers ou ajoutez une marque manuellement, sélectionnez des directives et saisissez les détails de votre marque. [Publiez un  [!DNL Brand]](#publish-brand) dans [!DNL Content] pour le rendre disponible pour une utilisation dans une génération de contenu ultérieure.

Dans la zone de navigation de gauche, cliquez sur **[!DNL Brands]** dans la liste _Partagé_.

![Consignes dans GenStudio for Performance Marketing](/help/assets/guidelines.png){width="650" zoomable="yes"}

Si vous téléchargez des directives de marque écrites dans une langue autre que l’anglais (ou si vous créez manuellement une marque à l’aide d’une langue autre que l’anglais), GenStudio for Performance Marketing les affiche dans la même langue.

>[!TIP]
>
>Chaque marque fonctionne indépendamment sans aucune relation hiérarchique. Pour créer des sous-marques sous une marque parent, incluez les informations de la marque parent pendant le processus de création.

### Charger une marque

Vous pouvez charger vos propres documents de directives de marque (jusqu’à trois fichiers PDF ou DOC) dans GenStudio for Performance Marketing pour créer automatiquement une marque.

Consultez [[!DNL Brands]](/help/user-guide/guidelines/brands.md).

**Pour charger des documents de marque** :

1. Dans le panneau _[!DNL Brands]_, sélectionnez le bouton **[!UICONTROL Ajouter une marque]**.
1. Choisissez **[!UICONTROL Charger des PDF]** et saisissez un nom de marque dans la fenêtre contextuelle _Choisir un moyen d’ajouter votre marque_.
1. Sélectionnez **[!UICONTROL Continuer]**.
1. Recherchez et joignez ou faites glisser vos documents de directives de marque dans la fenêtre contextuelle _[!UICONTROL Ajouter votre marque]_.

   Vous pouvez joindre jusqu’à cinq fichiers PDF pour un maximum de 500 Mo.

1. Select **[!UICONTROL Ajouter une marque]**.

   À l’aide de la technologie d’IA générative d’Adobe, GenStudio for Performance Marketing extrait des informations de vos documents chargés et commence à créer votre marque. Les informations sur la marque, telles que les directives relatives à la voix, au canal et à l’image de la marque, sont renseignées à mesure que chaque directive de vos documents de marque est assemblée.

La vue de votre nouvelle marque s’ouvre, affichant les détails des directives de marque extraits de vos documents. Une fenêtre contextuelle vous informe _que « Votre marque est prête à passer en revue »_ et vous rappelle de passer en revue le contenu extrait et d’apporter les modifications nécessaires.

### Ajouter manuellement une marque

Vous pouvez ajouter manuellement des détails sur la marque, au lieu de charger des documents de marque existants, pour renseigner une nouvelle [marque](brands.md).

**Pour ajouter manuellement une marque** :

1. Select du bouton **[!UICONTROL Ajouter une marque]**.
1. Choisissez **[!UICONTROL Charger manuellement]** et saisissez un nom de marque dans la fenêtre contextuelle _Choisir un moyen d’ajouter votre marque_.
1. Select **[!UICONTROL Ajouter une marque]**.

   Une nouvelle marque vierge est créée et affichée.

1. Renseignez diverses informations sur la marque, des directives et des images pour créer votre marque dans les sections appropriées (onglets dans la partie supérieure).

   Vous pouvez ajouter des instructions directement à partir de la vue de la page d’accueil de votre nouvelle marque _ou_ vous pouvez les ajouter dans les sections à onglets individuelles (qui incluent des _infobulles d’affichage_ informatives pour vous guider) en haut.

   ![Marques](/help/assets/brands.png){width="600" zoomable="yes"}

   - _Quand utiliser cette marque_ : cliquez sur **[!UICONTROL Ajouter]** (ou cliquez dans le champ de texte pour modifier le texte existant) et saisissez un aperçu et des informations d’utilisation sur la marque. Cliquez sur **[!UICONTROL Enregistrer les modifications]**.
   - [_[!DNL Brand] instructions relatives à la voix _](brands.md#brand-voice-guidelines): ajoutez des informations applicables dans chaque champ d’instructions.

     ![Ajouter [!DNL Brand] instructions vocales ](/help/assets/brand-voice-add.png){width="500" zoomable="yes"}

   - [_Instructions relatives à l’image_](brands.md#image-guidelines) : cliquez sur **[!UICONTROL Ajouter une catégorie]** pour ajouter des catégories d’instructions telles que « Instructions générales relatives à l’art » ou « Photographie de produit ». Renseignez les directives dans chaque catégorie ajoutée.
   - [_Instructions relatives aux canaux_](brands.md#channel-guidelines) : cliquez sur chaque canal disponible et ajoutez les instructions appropriées.
   - [_Logos_](brands.md#logos) : cliquez sur **[!UICONTROL Ajouter un logo]** pour effectuer un glisser-déposer ou parcourir pour charger un logo.
   - [_Couleurs_](brands.md#colors) : cliquez sur **[!UICONTROL Ajouter une couleur]** pour utiliser un code de couleur hexadécimal ou RGB, ou sur le sélecteur de couleurs, pour ajouter des couleurs individuelles.

     ![Couleurs de marque](/help/assets/colors.png){width="600" zoomable="yes"}

Pour voir votre [!DNL Brands] créé, cliquez sur la flèche vers l’arrière située en haut du panneau _[!UICONTROL Marques]_ pour revenir à l’accueil _[!UICONTROL Marques]_.

Vous n’avez pas à [publier](#publish-brand) votre [!DNL Brand] pour rendre les informations accessibles. Toute information ajoutée manuellement est disponible immédiatement après son ajout. Pour que d&#39;autres membres de votre organisation puissent utiliser les informations [!DNL Brand] dans GenStudio for Performance Marketing, vous devez les publier. Un [!DNL Brand] créé est en version brouillon jusqu&#39;à sa publication.

### Créer une marque à partir d&#39;une URL

**Conditions préalables :** consultez les [conseils pour l’ajout à partir d’une URL](#guidance-when-adding-from-a-url).

**Créer une marque à partir d&#39;une URL :**

1. Accédez à **[!DNL Brands]** dans GenStudio, puis cliquez sur le bouton **[!UICONTROL +Ajouter une marque]**.
1. Lorsque vous êtes invité à _Choisir un moyen d&#39;ajouter votre marque_, sélectionnez **[!UICONTROL via l&#39;URL]**.
1. Saisissez l&#39;URL de la marque dans le champ fourni.
1. Le système lit la page et génère automatiquement des directives de marque. Ce processus prend généralement moins d’une minute.
1. Consultez la carte des directives de marque générée et modifiez les champs selon vos besoins.
1. Cliquez sur **[!UICONTROL Enregistrer]**. La marque est désormais disponible pour la génération de contenu.

### Modifier la miniature de la marque

Après avoir ajouté manuellement une [!DNL Brand], vous pouvez modifier l’image miniature pour vous assurer qu’elle est facilement reconnaissable dans votre liste [!DNL Brands].

Si un [!DNL Brand] est créé avec l’extraction de document (au lieu d’être ajouté manuellement), un logo disponible dans ces documents est automatiquement implémenté comme image miniature.

**Modifiez manuellement l’image miniature d’une[!DNL Brand]** :

1. Select **[!UICONTROL Modifiez la miniature]** à partir du menu d’actions.
1. Chargez une nouvelle image dans l’onglet _Charger_.
1. Dans _[!UICONTROL Modifier la miniature]_, modifiez l’image chargée.
1. Select **[!UICONTROL Mettez à jour]** pour enregistrer l’image en tant qu’image miniature [!DNL Brand].

Vous pouvez sélectionner un logo [!DNL Brand] existant dans la vue de l’onglet [!UICONTROL Logos] pour un [!DNL Brand]. Cliquez pour ouvrir un logo et sélectionnez **[!UICONTROL Utiliser comme miniature de marque]** dans le menu d’action.

### Publier la marque

Avant de publier un brouillon [!DNL Brand], cliquez sur toutes les sections d’instructions pour passer en revue toutes les informations renseignées. Apportez les modifications nécessaires aux directives de la marque.

Dans _[!DNL Brands]_, tout brouillon ou [!DNL Brands] publié s’affiche sous forme de mosaïque. Un badge d’état_ Publié&#x200B;_ou_ Brouillon _—et la dernière fois que la marque a été modifiée s’affiche au bas de chaque mosaïque.

>[!TIP]
>
>Si vous souhaitez afficher uniquement les marques que vous avez créées, sélectionnez **[!UICONTROL Créé par vous]** dans le filtre [!DNL Brands] (icône funnel).

**Pour publier un brouillon de marque** :

1. Dans la zone de navigation de gauche, cliquez sur **[!UICONTROL [!DNL Brands]]**.
1. Cliquez sur une vignette pour ouvrir un brouillon [!DNL Brand] existant.
1. Cliquez sur le bouton **[!UICONTROL Publier]** (disponible uniquement pour les brouillons).
1. Dans la fenêtre contextuelle _Publier la marque_, vérifiez qui a accès à l’affichage et à l’utilisation des [!DNL Brand] publiées.
1. Dans la fenêtre contextuelle _Publier la marque_ qui s’affiche, sélectionnez **[!UICONTROL Publier]**.

   La fenêtre contextuelle confirme que le [!DNL brand] est publié—« {Brand} est maintenant prêt ».

1. Cliquez sur **[!UICONTROL Terminé]** pour quitter la fenêtre contextuelle.

Le [!DNL brand] affiche un point vert et le bouton « Publié » adjacent au nom, et un bouton **[!UICONTROL Modifier le[!DNL brand]]** apparaît à la place du bouton **[!UICONTROL Publier]**.

**Pour dépublier un[!DNL brand]** publié, cliquez sur la marque pour l’ouvrir et cliquez sur **[!UICONTROL Dépublier]** dans le menu d’actions (icône des trois points).

La marque publiée peut désormais être utilisée dans [_[!DNL Create]_](/help/user-guide/create/overview.md) et [_[!DNL Content]_](/help/user-guide/content/overview.md).

### Gestion des marques

Dans l&#39;accueil _[!DNL Brands]_, vous pouvez cliquer pour ouvrir une marque déjà créée afin de la gérer ou de la publier.

Pour **afficher les informations sur la marque**, cliquez sur **[!UICONTROL [!DNL Brands]]** dans la zone de navigation de gauche, puis sur pour ouvrir une marque existante.

**Pour modifier une marque** dans la vue [!DNL Brands] :

1. Dans **[!DNL Brands]**, cliquez pour ouvrir une marque définie.
1. Pour afficher des détails individuels ou modifier des instructions, cliquez sur [**[!UICONTROL Instructions relatives à la voix de la marque]**](brands.md#brand-voice-guidelines), [**[!UICONTROL Instructions relatives aux images]**](brands.md#image-guidelines), [**[!UICONTROL Instructions relatives aux canaux]**](brands.md#channel-guidelines), [**[!UICONTROL Logos]**](brands.md#logos) ou [**[!DNL Colors]**](brands.md#colors) en haut.
1. Pour gérer un logo de marque, cliquez sur [**[!UICONTROL Logos]**](brands.md#logos) en haut et cliquez sur le menu d&#39;action (trois points).
   1. Select **[!UICONTROL Affichez les détails]** pour afficher des informations pour [!DNL Brand] telles que le _format_ et la _taille_.
   1. Select **[!UICONTROL Télécharger]** pour télécharger le logo.
   1. Select [**[!UICONTROL Utilisez comme miniature de marque]](#change-brand-thumbnail) pour définir le logo comme image miniature.
   1. Select **[!UICONTROL Renommer]** pour renommer le logo.
   1. Select **[!UICONTROL Supprimer]** pour supprimer le logo.
1. Pour renommer une marque existante, cliquez dans le titre et saisissez un nouveau titre.
1. Pour dupliquer une marque existante, sélectionnez **[!UICONTROL Dupliquer]** dans le menu d’action _[!DNL Brands]_.
   1. Saisissez un nom de marque dans la fenêtre contextuelle _Marque en double_ et cliquez sur **[!UICONTROL Dupliquer la marque]**.

      La fenêtre contextuelle confirme la duplication de la marque : « Nouvelle marque créée ». La marque dupliquée est initialement en mode _Dépublié_.

   1. Personnalisez la marque dupliquée, puis [publiez-la](#publish-brand) pour la rendre disponible.
1. Pour supprimer une marque, sélectionnez **[!UICONTROL Supprimer]** dans le menu d’actions [!DNL Brands].

## Ajouter [!DNL Personas]

Pour ajouter une persona, [chargez une persona](#upload-a-persona), [créez manuellement une persona](#manually-add-persona) ou [ajoutez des personas à partir d&#39;une URL](#adding-personas-from-url). Lorsque vous téléchargez des fichiers ou ajoutez un persona manuellement, sélectionnez des directives et saisissez les détails de votre persona.

Dans la zone de navigation de gauche, cliquez sur **[!DNL More]** puis sur **[!DNL Personas]** dans la liste _Partagé_.

![Consignes dans GenStudio for Performance Marketing](/help/assets/guidelines.png){width="650" zoomable="yes"}

Vous pouvez ajouter un [!DNL Persona] dans GenStudio for Performance Marketing pour cibler le contenu que vous créez sur l’audience idéale.

Consultez [[!DNL Personas]](personas.md).

### Charger une persona

Vous pouvez charger vos propres documents personnels pour remplir de nouveaux rôles.

Consultez [[!DNL Personas]](/help/user-guide/guidelines/personas.md).

1. Dans le panneau _[!DNL Personas]_, sélectionnez le bouton **[!UICONTROL Ajouter une personne]**.
1. Choisissez **[!UICONTROL Charger des fichiers]** et saisissez un nom de persona dans la fenêtre contextuelle _Choisir un moyen d&#39;ajouter votre persona_.
1. Sélectionnez **[!UICONTROL Continuer]**.
1. Recherchez et joignez ou faites glisser vos documents de directives personnelles dans la fenêtre contextuelle _[!UICONTROL Ajouter votre persona]_.

   Vous pouvez joindre jusqu’à cinq fichiers PDF ou DOC pour un maximum de 500 Mo.

1. Select **[!UICONTROL Ajouter des personnes]**.

   À l’aide de la technologie d’IA générative d’Adobe, GenStudio for Performance Marketing extrait les informations de vos documents chargés et commence à créer votre persona. À mesure que chaque consigne de vos documents personnels est assemblée, des détails tels que les consignes relatives à la voix, au canal et aux images de la personne sont renseignés.

   La vue de votre nouveau persona s’ouvre, affichant les détails des directives personnelles extraits de vos documents. Une fenêtre contextuelle vous informe _que « Votre persona est prêt à réviser »_ et vous rappelle de réviser le contenu extrait et d’apporter les modifications nécessaires.

### Ajouter manuellement des personas

Vous pouvez ajouter manuellement des détails de persona, au lieu de charger des documents de persona existants, pour renseigner un nouveau [persona](personas.md).

**Pour ajouter manuellement un persona** :

1. Select le bouton **[!UICONTROL Ajouter un persona]** et choisissez **[!UICONTROL Ajouter manuellement]**.
1. Cliquez sur **[!UICONTROL Continuer]**.

   Vous pouvez remplir différentes instructions et images facultatives pour créer votre persona.

1. Cliquez sur **[!UICONTROL Nouveau nom de personnage]** et saisissez un nom pour [!DNL Persona].
1. Ajoutez des informations sur votre [!DNL Persona] dans la section _Description_.

   ![Ajouter un [!DNL Persona]](/help/assets/personas-add.png){width="650" zoomable="yes"}

1. Cliquez dans _Description_ et saisissez une description de ce(tte) [!DNL Persona].
1. Cliquez dans _Préférences de messagerie_ et saisissez les détails de messagerie pour [!DNL Persona].
1. Pour modifier la miniature, pointez sur la miniature de l’image et, dans le menu d’actions, sélectionnez **[!UICONTROL Modifier la miniature]**.
   1. Sélectionnez une image dans la galerie dans l’onglet _Galerie_ _ou_ chargez une nouvelle image dans l’onglet _Télécharger_.

      Vous pouvez également supprimer ou recadrer une image miniature existante dans l’onglet _Charger_.

   1. Cliquez sur **[!UICONTROL Utiliser l&#39;image]**.
1. Pour modifier l’image de la couverture, pointez sur la couverture et, dans le menu d’actions, sélectionnez **[!UICONTROL Modifier la couverture]**.
   1. Sélectionnez une image dans la galerie dans l’onglet _Galerie_ _ou_ chargez une nouvelle image dans l’onglet _Télécharger_.
   1. Cliquez sur **[!UICONTROL Utiliser l&#39;image]**.
   1. Pour repositionner l&#39;image de couverture, cliquez sur **[!UICONTROL Repositionner]** dans le menu d&#39;actions, faites glisser l&#39;image à la position souhaitée, puis cliquez sur **[!UICONTROL Enregistrer]**.

   Pour voir votre [!DNL Personas] créé, cliquez sur la flèche vers l’arrière près du haut de la vue _Persona_ pour revenir à la page d’accueil _[!DNL Personas]_.

### Ajout de [!DNL Personas] à partir de l&#39;URL

**Conditions préalables :** consultez les [conseils pour l’ajout à partir d’une URL](#guidance-when-adding-from-a-url).

**Pour ajouter des personnes à partir d&#39;une URL :**

1. Accédez à **[!DNL Personas]** dans GenStudio, puis cliquez sur le bouton **[!UICONTROL +Ajouter une personne]**.
1. Lorsque vous êtes invité à _Choisir un moyen d&#39;ajouter votre persona_, sélectionnez **[!UICONTROL via l&#39;URL]**.
1. Saisissez l&#39;URL de la marque dans le champ fourni.
1. Consultez la liste des segments d’audience affichés à partir de la page. Supprimez les segments qui ne s’appliquent pas, renommez-les si nécessaire et ajoutez ceux qui manquent.
1. Confirmez la liste. Le système commence à générer des cartes personnelles complètes pour chaque segment confirmé.
1. Les cartes personnelles apparaissent dans la bibliothèque au fur et à mesure qu’elles se terminent. Examinez et modifiez chaque persona avant de l’utiliser pour la génération de contenu.

### Gérer les [!DNL Personas]

Dans la page d&#39;accueil _[!DNL Personas]_, vous pouvez **ouvrir un[!DNL Persona]**déjà créé pour le modifier ou le réviser, ou **supprimer un persona**de la liste :

- Select **[!UICONTROL Ouvrez]** à partir du menu d’actions [!DNL Personas] pour vérifier un persona existant.
- Select **[!UICONTROL Supprimer]** du menu d’actions [!DNL Personas] pour **Supprimer** une personne.
- Select **[!UICONTROL Renommez]** à partir du menu d’actions [!DNL Personas] en **Renommez** une personne.

## Ajouter [!DNL Products]

Pour ajouter un produit :

1. Dans la zone de navigation de gauche, cliquez sur **[!DNL More]** puis sur **[!DNL Products]** dans la liste _Partagé_.
   ![Consignes dans GenStudio for Performance Marketing](/help/assets/guidelines.png){width="650" zoomable="yes"}
1. Dans le panneau _[!DNL Products]_, sélectionnez **[!UICONTROL Ajouter un produit]**.
1. Choisissez de [charger un produit](#upload-a-product), [créer manuellement un produit](#manually-add-a-product) ou [ajouter des produits à partir d’une URL](#adding-products-from-url). Lorsque vous téléchargez des fichiers ou ajoutez un produit manuellement, sélectionnez Recommandations et saisissez les détails du produit.

![Ajouter un [!DNL Product]](/help/assets/products-add.png){width="650" zoomable="yes" align="center"}

Vous pouvez inclure un [!DNL Product] dans GenStudio for Performance Marketing afin de mieux adapter le contenu que vous créez pour un produit spécifique.

Consultez [[!DNL Products]](products.md).

### Chargement d’un produit

Vous pouvez charger vos propres documents de produit pour renseigner de nouveaux produits.

Consultez [[!DNL Products]](/help/user-guide/guidelines/products.md).

1. Select du bouton **[!UICONTROL Ajouter un produit]**.
1. Choisissez **[!UICONTROL Charger des fichiers]** et saisissez un nom de produit dans la fenêtre contextuelle _Choisir un moyen d’ajouter votre produit_.
1. Sélectionnez **[!UICONTROL Continuer]**.
1. Recherchez et joignez ou faites glisser vos documents de directives produit dans la fenêtre contextuelle _[!UICONTROL Ajouter votre produit]_.

   Vous pouvez joindre jusqu’à cinq fichiers PDF ou DOC pour un maximum de 500 Mo.

1. Select **[!UICONTROL Ajouter des produits]**.

   À l’aide de la technologie d’IA générative d’Adobe, GenStudio for Performance Marketing analyse vos documents chargés pour créer votre profil de produit. Au fur et à mesure que chaque consigne de vos documents produit est traitée, des informations telles que les descriptions des produits, les propositions de valeur et les préférences de messagerie sont renseignées.

   La vue de votre nouveau produit s’ouvre et affiche les détails des directives produit extraits de vos documents. Une fenêtre contextuelle vous informe _que « Votre produit est prêt à être révisé »_ et vous rappelle de vérifier le contenu extrait et d’apporter les modifications nécessaires.

### Ajout manuel d’un produit

Vous pouvez ajouter manuellement des détails de produit, au lieu de charger des documents de produit existants, pour renseigner un nouveau [produit](products.md).

**Pour ajouter manuellement un produit** :

1. Select le bouton **[!UICONTROL Ajouter un produit]** et choisissez **[!UICONTROL Ajouter manuellement]**.
1. Cliquez sur **[!UICONTROL Continuer]**.

   Vous pouvez renseigner diverses informations facultatives pour créer votre produit.

1. Cliquez sur **[!UICONTROL Nouveau nom de produit]** et saisissez un nom pour [!DNL product].
1. Ajoutez des informations sur votre [!DNL product] dans la section _Description_.
1. Cliquez dans _Description_ et saisissez une description de ce(tte) [!DNL Product].
1. Cliquez dans _Proposition de valeur_ et saisissez les détails de la proposition de valeur pour positionner correctement votre [!DNL Product].
1. Cliquez dans _Préférences de messagerie_ et saisissez les détails de messagerie pour [!DNL product].
1. Pour modifier la miniature, pointez sur la miniature de l’image et, dans le menu d’actions, sélectionnez **[!UICONTROL Modifier la miniature]**.
   1. Sélectionnez une image dans la galerie dans l’onglet _Galerie_ _ou_ chargez une nouvelle image dans l’onglet _Télécharger_.

      Vous pouvez également supprimer ou recadrer une image miniature existante dans l’onglet _Charger_.

   1. Cliquez sur **[!UICONTROL Utiliser l&#39;image]**.
   1. Pour modifier l’image de la couverture, pointez sur la couverture et, dans le menu d’actions, sélectionnez **[!UICONTROL Modifier la couverture]**.
   1. Sélectionnez une image dans la galerie dans l’onglet _Galerie_ _ou_ chargez une nouvelle image dans l’onglet _Télécharger_.
   1. Cliquez sur **[!UICONTROL Utiliser l&#39;image]**.
   1. Pour repositionner l&#39;image de couverture, cliquez sur **[!UICONTROL Repositionner]** dans le menu d&#39;actions, faites glisser l&#39;image à la position souhaitée, puis cliquez sur **[!UICONTROL Enregistrer]**.

   Pour afficher votre [!DNL Products] créé, cliquez sur la flèche vers l’arrière située en haut de la vue _Produit_ pour revenir à la page d’accueil _[!DNL Products]_.

### Ajout de produits à partir d’une URL

**Conditions préalables :** consultez les [conseils pour l’ajout à partir d’une URL](#guidance-when-adding-from-a-url).

**Pour ajouter [!DNL Products] à partir d&#39;une URL :**

1. Accédez à **[!DNL Products]** dans GenStudio, puis cliquez sur le bouton **[!UICONTROL +Ajouter le produit]**.
1. Lorsque vous êtes invité à _Choisir un moyen d&#39;ajouter votre produit_, sélectionnez **[!UICONTROL via l&#39;URL]**.
1. Saisissez une URL. Utilisez la page d’accueil de la marque pour obtenir une large liste de produits ou une page de catégorie pour définir la portée des résultats.
1. Examinez la liste des produits affichés à partir de la page. Supprimez les éléments qui n’appartiennent pas, renommez-les si nécessaire et ajoutez les produits qui n’appartiennent pas.
1. Confirmez la liste. Le système commence à générer des détails complets sur chaque produit confirmé.
1. Les produits apparaissent dans la bibliothèque. Examinez et modifiez chaque produit avant de l’utiliser pour la génération de contenu.

### Gérer les [!DNL Products]

Dans l’accueil _[!DNL Products]_, vous pouvez **ouvrir un[!DNL Product]**déjà créé pour le modifier ou le réviser, ou **supprimer un produit**de la liste :

- Select **[!UICONTROL Ouvrez]** à partir du menu d’actions [!DNL Products] pour vérifier un produit existant.
- Select **[!UICONTROL Supprimer]** du menu d’actions [!DNL Products] vers **Supprimer** un produit.
- Select **[!UICONTROL Renommer]** du menu d’actions [!DNL Products] en **Renommer** un produit.

## Ajouter [!DNL Audiences]

>[!NOTE]
>
>La fonctionnalité [!DNL Audiences] nécessite l’intégration de l’équipe Adobe pour apparaître dans GenStudio. Si _[!DNL Audiences]_n’apparaît pas dans les paramètres du modèle, contactez votre représentant Adobe.

[!DNL Audiences] fournit des segments de clients ciblés à partir d’Adobe Real-Time Customer Data Platform (RTCDP), apportant des données de ciblage précises dans votre workflow de génération de contenu. GenStudio for Performance Marketing exploite les définitions d’audience pour vous aider à créer du contenu marketing personnalisé aligné sur des segments de clientèle spécifiques.

[!DNL Audiences] apparaît sous forme de liste déroulante dans le volet des paramètres, dans [le workflow _[!DNL Create]_](../create/overview.md#templates)._[!DNL Audiences]_ peut ajouter de la spécificité à _[!DNL Personas]_lorsque les deux directives sont utilisées, mais peut également être utilisé efficacement indépendamment.

Lors de l’intégration, les définitions d’audience sont importées et transformées dans un format compatible avec GenStudio. Ce processus prend généralement quelques jours. Contactez votre équipe Adobe pour le lancer.

**Conditions Préalables** :

- Accès de l’organisation à Adobe Real-Time Customer Data Platform
- Audiences existantes déjà configurées dans les sandbox RTCDP
- L&#39;intégration _[!DNL Audience]_nécessite un processus d&#39;intégration manuel par l&#39;équipe d&#39;Adobe

**Pour sélectionner une audience** :

1. Dans [le _[!DNL Create]_workflow](../create/overview.md#templates), sélectionnez un modèle et cliquez sur le bouton **[!UICONTROL Utiliser]**pour ouvrir le brouillon.
1. Dans la liste des paramètres, cliquez sur la liste déroulante _[!UICONTROL Audience]_ pour afficher toutes les audiences disponibles.
   ![Liste déroulante Audience dans le volet Paramètres de persona](./audience-dropdown.png){width=450}
1. Select une audience à attribuer à partir de la liste. Le système suggère des audiences recommandées qui s’alignent sur les [!DNL Persona] que vous avez sélectionnés, si un [!DNL Persona] est sélectionné.
1. Cliquez sur **[!UICONTROL Voir les détails de l’audience]** pour afficher la description développée et les préférences de messagerie générées pour l’audience sélectionnée. Les détails de l’audience informent la génération du contenu, en veillant à ce que votre contenu créatif s’aligne sur les caractéristiques et préférences spécifiques de votre segment cible.
   ![Volet Détails de l’audience](./audience-details.png){width=450}

## Conseils pour l’ajout depuis une URL

Lorsque vous choisissez d’ajouter un élément [!DNL Brand], [!DNL Product] ou [!DNL Persona] à partir d’une URL dans [!DNL GenStudio for Performance Marketing], tenez compte des informations ci-dessous.

**Conditions préalables pour les workflows basés sur des URL** :

- Vous disposez d’un **compte [!DNL GenStudio for Performance Marketing] actif** avec des autorisations de Brand Manager ou supérieures.
- L&#39;URL **est accessible au public**. Les pages protégées par mot de passe ou par nom d’utilisateur génèrent un résultat limité.
- **Pour de meilleurs résultats, utilisez l&#39;URL du site Web de la marque** (une page d&#39;accueil ou une page de produit/catégorie) au lieu d&#39;un retailer, d&#39;un revendeur ou d&#39;un agrégateur.

**Types d’URL et sorties attendues** :

| Type d’URL | À quoi s’attendre ? |
| --- | --- |
| Page d’accueil de la marque | Vous obtenez des directives complètes sur la marque et le système affiche une large couverture produit et personnelle. |
| Page de catégorie de produits | Les produits et les rôles sont inclus dans la catégorie représentée sur cette page. |
| Page de destination de Campaign | Les signaux personnels sont particulièrement utiles, mais la sortie de la marque peut refléter la campagne au lieu de la marque complète. |
| Retailer ou page de partenaire | Le système donne la priorité au contenu tiers, de sorte que la sortie sera limitée. |
| Page bloquée/avec connexion obligatoire | Le contenu de la page n’étant pas disponible, la sortie sera conservatrice. |
