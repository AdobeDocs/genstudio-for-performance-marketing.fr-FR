---
title: Configuration d’Adobe GenStudio for Performance Marketing
description: Découvrez comment configurer le produit GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI
role: Admin
exl-id: 7a9f8de1-79e7-455c-ae0f-e7646febc483
TQID: https://experienceleague.adobe.com/cAOdJx0J4GtlITBp0dd-gJqDwM55ynoZNfN2eYWd5SI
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '595'
ht-degree: 1%
---
# Configuration d’Adobe GenStudio for Performance Marketing

Un administrateur système Adobe effectue les tâches d’approvisionnement initiales dans le [Adobe Admin Console](https://helpx.adobe.com/fr/enterprise/using/admin-console.html#Overview). Depuis Admin Console, un administrateur système Adobe peut accéder au profil de produit GenStudio et attribuer des licences de produit disponibles aux utilisateurs.

>[!NOTE]
>
>Seuls les administrateurs système Adobe peuvent implémenter des tâches d’activation nécessitant un accès à Adobe Admin Console.

>[!IMPORTANT]
>
>N’ajoutez pas de nouveaux profils de produit, ni ne modifiez ou ne supprimez pas les profils existants. La modification des profils de produit par défaut peut perturber gravement votre déploiement GenStudio for Performance Marketing.

## Étape 1 : accéder au profil de produit dans Adobe Admin Console

Dans Admin Console, le profil de produit définit les règles et les profils utilisateur qui sont uniques à la création et à la gestion de marques et de campagnes dans GenStudio for Performance Marketing.

**Pour accéder au profil de produit GenStudio**

1. Cliquez sur le lien **Commencer** de votre e-mail de bienvenue pour accéder au [Adobe Admin Console](https://helpx.adobe.com/fr/enterprise/using/admin-console.html#Overview).

1. Connectez-vous à Admin Console à l’aide de votre Adobe ID.

   Une fois la connexion établie, l’onglet _Aperçu_ du Adobe Admin Console s’affiche.

1. Accédez à l’onglet _Produits_. Cet onglet affiche tous les produits Adobe achetés par votre organisation.

1. Select **[!UICONTROL GenStudio]** dans la liste des produits. La console affiche le profil de produit GenStudio, qui contient des informations essentielles sur les licences de produit achetées par votre entreprise. Il propose également des options pour gérer ces licences.

Vous êtes maintenant prêt à attribuer des licences aux utilisateurs (configuration) de GenStudio for Performance Marketing. Si vous vous êtes connecté à la mauvaise organisation, basculez vers la bonne organisation avant d’essayer d’attribuer des droits aux utilisateurs. Pour modifier votre organisation, cliquez sur le nom de l’organisation dans le coin supérieur droit et sélectionnez l’organisation **GenStudio**.

## Étape 2 : configurer les utilisateurs

L’attribution de privilèges d’accès aux utilisateurs dans Admin Console est le processus d’attribution de licences de produit aux utilisateurs. Ces utilisateurs doivent appartenir à l’organisation IMS spécifiée dans le profil de produit. Vous pouvez mettre en service des utilisateurs pour votre organisation GenStudio for Performance Marketing de la même manière que vous mettez en service des utilisateurs pour d’autres produits Adobe. Vous pouvez ajouter des utilisateurs manuellement ou importer des utilisateurs en bloc.

>[!TIP]
>
>Attribuez-vous les droits de gestionnaire système de GenStudio pour effectuer des tâches de gestion système dans GenStudio for Performance Marketing.

**Conditions Préalables** :

Préparez le provisionnement en identifiant d’abord les informations de base :

* Prénom et nom
* Adresse e-mail de l’entreprise
* Type des droits à attribuer aux utilisateurs

Voir [Rôles utilisateur et autorisations](user-roles.md) pour obtenir des conseils sur l’attribution de rôles utilisateur GenStudio for Performance Marketing.

Vous pouvez ajouter des utilisateurs individuellement ou importer des informations de compte pour plusieurs utilisateurs :

* [Gérer les utilisateurs individuellement](https://helpx.adobe.com/fr/enterprise/using/manage-users-individually.html#add-users)

* [Gérer plusieurs utilisateurs et utilisatrices/chargement CSV en bloc](https://helpx.adobe.com/fr/enterprise/using/bulk-upload-users.html?lang=fr)

Une fois que vous avez intégré les utilisateurs à GenStudio for Performance Marketing de votre organisation, un gestionnaire de système GenStudio peut [configurer les directives relatives à la marque et aux médias de votre organisation](get-started.md).

## Contrôle d’accès basé sur un projet

Pour les organisations qui passent au contrôle d’accès basé sur un projet, coordonnez la configuration du projet et les vérifications d’accès avec l’équipe de votre compte Adobe. La mise en service des produits n’est qu’une partie de la préparation de votre organisation au travail basé sur des projets.

Voir [Migration vers le contrôle d’accès basé sur un projet](migrate-project-access-control.md) pour la préparation de l’administrateur et [Utilisation de projets](work-with-projects.md) pour la sélection quotidienne de projets. Continuez à utiliser les profils de produit standard décrits ci-dessus.

Lors de la révision d’un groupe d’utilisateurs dans Admin Console, utilisez **[!UICONTROL Profils de produit attribués]** pour vérifier son affectation de profil. Cet exemple montre un profil de produit Collaborateurs affecté au groupe Collaborateurs du projet A. Le nom d&#39;un groupe ne remplace pas la vérification de ses affectations réelles.

![Onglet Profils de produit attribués pour les collaborateurs du projet A affichant le profil des collaborateurs d’Adobe GenStudio](/help/assets/project-access-group-product-profile.png){width="700" zoomable="yes"}
