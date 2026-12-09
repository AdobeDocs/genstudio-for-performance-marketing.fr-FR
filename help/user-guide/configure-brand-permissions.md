---
title: Configuration des autorisations de marque
description: Découvrez comment configurer l’accès à l’éditeur de projet et le profil de produit System Manager afin que les utilisateurs puissent créer, modifier et publier des marques dans les projets auxquels ils sont destinés.
level: Intermediate
feature: Brand Personalization, Generative AI
exl-id: fc33ecd3-4403-4045-87af-012a0377226c
TQID: 'https://experienceleague.adobe.com/13RaDoLWSm8KjpzgsMkxAUOULez15KTUj6xF3QSb3vE'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: fee2c7a9-112e-463c-b451-44aaecaa6966
    internal-label: Brand personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a0d4a8acdaa8d6af9530ef03e8121a92627ef831
workflow-type: tm+mt
source-wordcount: '776'
ht-degree: 3%
---
# Attribuer les autorisations [!DNL Brand]

Avec le contrôle d’accès basé sur un projet dans [!DNL GenStudio for Performance Marketing], un projet peut contenir une ou plusieurs marques. Les utilisateurs qui répondent aux deux exigences ci-dessous peuvent créer des marques dans n’importe quel projet pour lequel ils sont invités en tant qu’éditeurs. Un projet distinct nommé `Adobe GenStudio Brands` n&#39;est pas requis.

Pour créer, modifier et publier des marques dans un projet, l’utilisateur a besoin des deux éléments suivants :

* Une invitation au projet avec l&#39;autorisation de projet **[!UICONTROL Éditeur]**.
* L’appartenance à un groupe d’utilisateurs a affecté le profil de produit **[!UICONTROL gestionnaire de système Adobe GenStudio]**.

Le profil de produit et l’autorisation de projet ont des objectifs différents. L’affectation du profil de produit System Manager ne remplace pas l’invitation de l’utilisateur ou de son groupe au projet prévu en tant qu’éditeur.

>[!NOTE]
>
>Ces conseils s’appliquent aux organisations pour lesquelles le contrôle d’accès basé sur un projet est activé. Si votre organisation n’a pas effectué de transition, confirmez la configuration applicable avec votre équipe de compte Adobe.

Un administrateur système Adobe gère les groupes d’utilisateurs et les profils de produits dans le [Adobe Admin Console](https://helpx.adobe.com/fr/enterprise/using/admin-console.html#Overview). Suivez les étapes ci-dessous pour préparer un groupe et donner à ses membres un accès au projet dans lequel ils géreront les marques.

## Étape 1 : créer un groupe d’utilisateurs

Utilisez un groupe d’utilisateurs existant pour vos chefs de marque ou créez-en un pour les personnes qui ont besoin du même profil de produit et du même accès au projet.

**Pour créer un groupe d&#39;utilisateurs** :

1. Connectez-vous à Admin Console et accédez à **[!UICONTROL Utilisateurs]** > **[!UICONTROL Groupes d’utilisateurs]**.

1. Cliquez Sur **[!UICONTROL Nouveau Groupe D’Utilisateurs]**. La fenêtre contextuelle _Créer un groupe d’utilisateurs_ s’ouvre.

1. Ajoutez un nom de groupe d’utilisateurs informatif au champ **[!UICONTROL Nom du groupe d’utilisateurs]** pour identifier l’objectif du nouveau groupe. Par exemple, `Brand managers`.

1. Vous pouvez éventuellement ajouter une description du groupe et de son objectif.

1. Cliquez sur **[!UICONTROL Enregistrer]**. Admin Console ouvre la fenêtre contextuelle _Nouveau groupe_, avec le nom du groupe nouvellement créé.

Voir [Gérer les groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html) dans le _guide d’administration des entreprises et des équipes_.

## Étape 2 : affecter le profil de produit au groupe d’utilisateurs {#step-2-assign-a-genstudio-system-manager-profile-to-the-user-group}

Affectez le profil de produit **[!UICONTROL gestionnaire de système Adobe GenStudio]** au groupe d’utilisateurs. Les membres doivent également disposer d’un accès en éditeur au projet prévu avant de pouvoir y créer, modifier et publier des marques.

**Pour affecter un profil au groupe d&#39;utilisateurs** :

1. Accédez au groupe d’utilisateurs et sélectionnez l’onglet **[!UICONTROL Profils de produit attribués]**.

1. Select **[!UICONTROL Attribuer un profil]**. La fenêtre contextuelle **[!UICONTROL Attribuer des produits et des profils]** s’ouvre.

1. Select **[!UICONTROL Adobe GenStudio]** de la liste **[!UICONTROL Produits Select]**.

1. Sélectionnez **[!UICONTROL Appliquer]**. La fenêtre contextuelle **[!UICONTROL Profils de produit Select]** s’ouvre.

1. Select **[!UICONTROL gestionnaire système Adobe GenStudio]**.

1. Sélectionnez **[!UICONTROL Appliquer]**. La fenêtre contextuelle **[!UICONTROL Attribuer des produits et des profils]** affiche le profil de produit sélectionné.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

Voir [Attribuer des profils de produit à des groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html) dans le _guide d’administration des entreprises et des équipes_.

## Étape 3 : ajouter des utilisateurs au groupe d’utilisateurs

Ajoutez les utilisateurs qui géreront les marques au groupe avec le profil de produit System Manager. L’appartenance à un groupe fournit le profil de produit ; l’accès au projet est configuré séparément.

**Pour ajouter des utilisateurs au groupe d&#39;utilisateurs** :

1. Dans _Admin Console_, accédez à **[!UICONTROL Utilisateurs]** > **[!UICONTROL Groupes d’utilisateurs]**.

1. Select nom du groupe d’utilisateurs. La fenêtre contextuelle _Ajouter des utilisateurs à ce groupe d’utilisateurs_ s’ouvre.

1. Ajoutez un utilisateur nouveau ou existant en utilisant le nom d’utilisateur ou l’adresse électronique. Lorsque vous saisissez un nom ou une adresse e-mail pour un utilisateur existant, ce champ est automatiquement renseigné avec les noms correspondants pour les utilisateurs connus qui appartiennent à cette organisation Adobe. Découvrez la gestion des groupes d’utilisateurs dans [Gérer les groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html) dans _le guide d’administration d’entreprise et d’équipes_.

L’ajout d’utilisateurs au groupe ne remplace pas l’invitation au projet de l’étape 5.

## Étape 4 : choisir le projet {#step-4-create-a-brands-project}

Choisissez le projet qui contiendra les marques. Utilisez un projet existant ou créez-en un pour le travail de votre équipe, si nécessaire. Aucun nom de projet spécifique n’est requis.

Voir [Gérer les projets](https://helpx.adobe.com/fr/enterprise/using/projects-in-business-storage.html) dans le _Guide d’administration des entreprises et des équipes_.

## Étape 5 : inviter un groupe d’utilisateurs à rejoindre le projet

Invitez le groupe avec le profil de produit System Manager dans le projet où ses membres créeront, modifieront et publieront des marques. Vous pouvez également inviter des membres de groupes individuels au projet en tant qu’éditeurs.

**Pour inviter le groupe d&#39;utilisateurs au projet** :

1. Ouvrez la boîte de dialogue **[!UICONTROL Inviter des personnes]** du projet prévu.

1. Ajoutez le groupe d’utilisateurs avec le profil de produit System Manager.

1. Select **[!UICONTROL Editor]** comme autorisation de projet.

1. Select **[!UICONTROL Inviter en tant qu&#39;éditeur]**.

Vérifiez que les utilisateurs prévus appartiennent au groupe et que l’éditeur a accès au projet approprié. Il peut ensuite sélectionner ce projet dans [!DNL GenStudio for Performance Marketing] pour créer, modifier et publier des marques.

Voir [Utilisation de projets](work-with-projects.md) pour la sélection de projet, [Marques](guidelines/brands.md) pour obtenir des conseils sur la marque et [Rôles utilisateur et autorisations](user-roles.md#project-access) pour la distinction entre les rôles de produit et l’accès au projet.
