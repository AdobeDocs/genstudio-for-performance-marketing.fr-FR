---
title: Configuration des autorisations de marque
description: Découvrez comment attribuer des droits aux créateurs et aux éditeurs de GenStudio for Performance Marketing [!DNL Brand].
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
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 4%
---
# Attribuer les autorisations [!DNL Brand]

>[!IMPORTANT]
>
>Cette procédure et sa vidéo sont obsolètes pour les organisations disposant d’un contrôle d’accès basé sur un projet. Les étapes de configuration des autorisations de marque ci-dessous ne sont plus nécessaires pour ce modèle.

Grâce au contrôle d&#39;accès basé sur un projet dans [!DNL GenStudio for Performance Marketing], les responsables système peuvent créer et publier des directives de marque dans n&#39;importe quel projet auquel ils ont accès. Les utilisateurs peuvent voir les marques publiées dans les projets auxquels ils sont invités.

Utilisez [les rôles utilisateur et les autorisations](user-roles.md#project-access), [l&#39;utilisation des projets](work-with-projects.md) et [les marques](guidelines/brands.md) pour obtenir des conseils actuels basés sur le projet. Pour la transition d’une organisation existante, consultez [Migrer vers le contrôle d’accès basé sur un projet](migrate-project-access-control.md).

Les étapes restantes décrivent la configuration héritée avant le contrôle d’accès basé sur un projet. Ne les utilisez pas pour une organisation activée. Si votre organisation n’a pas effectué de transition, confirmez la configuration applicable avec votre équipe de compte Adobe.

L’ajout d’utilisateurs et de groupes d’utilisateurs est une tâche de base commune à tous les produits Adobe avec des droits gérés via Admin Console. Consultez [Utilisateurs de Adobe Admin Console](https://helpx.adobe.com/fr/enterprise/using/users.html) dans le _Guide d’administration des entreprises et des équipes_ pour obtenir un aperçu de la gestion des utilisateurs et des procédures d’ajout d’utilisateurs et de groupes d’utilisateurs.

La vidéo obsolète n’est plus incorporée ici. Utilisez plutôt les conseils liés basés sur le projet .

## Étape 1 : créer un groupe d’utilisateurs

**Pour créer un groupe d&#39;utilisateurs** :

1. Connectez-vous à Admin Console et accédez à **[!UICONTROL Utilisateurs]** > **[!UICONTROL Groupes d’utilisateurs]**.

1. Cliquez Sur **[!UICONTROL Nouveau Groupe D’Utilisateurs]**. La fenêtre contextuelle _Créer un groupe d’utilisateurs_ s’ouvre.

1. Ajoutez un nom de groupe d’utilisateurs informatif au champ **[!UICONTROL Nom du groupe d’utilisateurs]** pour identifier l’objectif du nouveau groupe. Par exemple, « Brand Manager ».

1. Vous pouvez éventuellement ajouter une description du groupe et de son objectif.

1. Cliquez sur **[!UICONTROL Enregistrer]**. Admin Console ouvre la fenêtre contextuelle _Nouveau groupe_, avec le nom du groupe nouvellement créé.

Voir [Gérer les groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html) dans le _guide d’administration des entreprises et des équipes_.

## Étape 2 : affecter un profil de gestionnaire système GenStudio au groupe d’utilisateurs

Une fois que vous avez créé un nouveau groupe d’utilisateurs et ajouté des utilisateurs, vous pouvez affecter le profil **gestionnaire de système Adobe GenStudio** à ce groupe. Le droit associé au profil affecté donne à tous les utilisateurs de ce groupe les autorisations GenStudio [!DNL Brands] (créer, mettre à jour et supprimer des marques).

**Pour affecter un profil au groupe d&#39;utilisateurs** :

1. Accédez au groupe d’utilisateurs nouvellement créé et cliquez sur l’onglet _Profils de produit attribués_.

1. Dans l’onglet _Profils de produit attribués_, cliquez sur **[!UICONTROL Attribuer le profil]**. La fenêtre contextuelle _Attribuer des produits et des profils_ s’ouvre.

1. Select `Adobe GenStudio` de la liste _Produits Select_.

1. Cliquez sur **[!UICONTROL Appliquer]**. La fenêtre contextuelle _Profils de produit Select_ s’ouvre, affichant les profils de produit associés à Adobe GenStudio.

1. Sélectionnez `Adobe GenStudio system manager`.

1. Cliquez sur **[!UICONTROL Appliquer]**. La fenêtre contextuelle _Attribuer des produits et des profils_ s’ouvre, affichant le profil de produit du groupe d’utilisateurs nouvellement créé.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

Voir [Attribuer des profils de produit à des groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html) dans le _guide d’administration des entreprises et des équipes_.

## Étape 3 : ajouter des utilisateurs au groupe d’utilisateurs

Pour attribuer aux utilisateurs l’autorisation de créer, modifier et publier [!DNL Brands], ajoutez-les au groupe d’utilisateurs nouvellement créé.

>[!NOTE]
>
>Vous devez ajouter au moins un utilisateur à ce groupe d’utilisateurs avant d’ajouter le groupe à votre projet.

**Pour ajouter des utilisateurs au groupe d&#39;utilisateurs** :

1. Dans _Admin Console_, accédez à **[!UICONTROL Utilisateurs]** > **[!UICONTROL Groupes d’utilisateurs]**.

1. Select nom du groupe d’utilisateurs que vous avez créé précédemment. La fenêtre contextuelle _Ajouter des utilisateurs à ce groupe d’utilisateurs_ s’ouvre.

1. Ajoutez un utilisateur nouveau ou existant en utilisant le nom d’utilisateur ou l’adresse électronique. Lorsque vous saisissez un nom ou une adresse e-mail pour un utilisateur existant, ce champ est automatiquement renseigné avec des noms correspondants pour les utilisateurs connus qui appartiennent à cette organisation IMS. Découvrez la gestion des groupes d’utilisateurs dans [Gérer les groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html) dans _le guide d’administration d’entreprise et d’équipes_.

Les utilisateurs disposent des autorisations [!DNL Brand] de création, de modification et de publication des responsables système d’Adobe GenStudio lorsqu’ils sont ajoutés au groupe. Les utilisateurs reçoivent également une invitation par e-mail automatisée pour modifier le projet Adobe GenStudio for Performance Marketing [!DNL Brands].

## Étape 4 : créer un projet [!DNL Brands]

Un _projet_ fournit un emplacement de stockage où certains utilisateurs peuvent enregistrer des ressources (dans ce cas, [!DNL Brands] ressources).

**Pour créer un projet [!DNL Brands] à partir de l’onglet _Stockage_** :

1. Accédez à l’onglet _Stockage_ dans Admin Console.

1. Cliquez sur **[!UICONTROL Projets]** dans la navigation latérale. L’onglet _Projets_ s’ouvre.

1. Cliquez Sur **[!UICONTROL Créer Un Projet]**. La fenêtre contextuelle _Nouveau projet_ s’ouvre.

1. Saisissez `Adobe GenStudio Brands` dans le champ du nom du projet. Saisissez le nom de ce projet tel qu&#39;il est affiché ici. N’insérez pas d’espaces supplémentaires et ne modifiez pas la casse.

1. Cliquez sur **[!UICONTROL Créer]**. La fenêtre contextuelle _Inviter au projet_ s’ouvre.

Voir [Gérer les projets](https://helpx.adobe.com/fr/enterprise/using/projects-in-business-storage.html) dans le _Guide d’administration des entreprises et des équipes_.

## Étape 5 : inviter un groupe d’utilisateurs à rejoindre le projet

Vous êtes maintenant prêt à ajouter le groupe d&#39;utilisateurs que vous venez de créer au projet `Adobe GenStudio [!DNL Brands]`.

**Pour inviter le groupe d&#39;utilisateurs au projet nouvellement créé** :

1. Dans la fenêtre contextuelle _Inviter au projet_, ajoutez le groupe d’utilisateurs que vous venez de créer à ce projet.

1. Sélectionnez l’option **Peut modifier** les autorisations.

1. Cliquez Sur **[!UICONTROL Inviter]**.
