---
title: Migrer vers le contrôle d’accès basé sur un projet
description: Découvrez comment les administrateurs préparent l’accès aux projets, coordonnent la transition avec Adobe, examinent les dépendances des ressources et valident l’accès après la migration.
level: Intermediate
role: Admin
feature: Content Management
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '1512'
ht-degree: 0%
---
# Migrer vers le contrôle d’accès basé sur un projet

Le contrôle d&#39;accès basé sur un projet organise le travail dans [!DNL GenStudio for Performance Marketing] autour des projets auxquels les utilisateurs peuvent accéder. Pour une organisation existante, planifiez à la fois la transition initiale et toute réorganisation ultérieure du contenu.

>[!NOTE]
>
>Coordonnez l’activation et l’approche de migration avec votre équipe de compte Adobe. Ce guide s’applique aux organisations existantes qui passent au contrôle d’accès basé sur un projet, et non à chaque nouveau déploiement.

Pour la sélection quotidienne de projets, l&#39;affectation provisoire et les conseils [!DNL Insights], consultez [Utilisation de projets](work-with-projects.md). Pour accéder au produit dans un nouveau déploiement, commencez par [Approvisionnement du produit](product-provisioning.md).

## Responsabilités de configuration initiale et de migration {#bootstrap-and-migration-responsibilities}

La transition comporte deux parties avec des propriétaires différents :

| Phase | Propriétaire | Rôle |
| --- | --- | --- |
| Configuration initiale | Adobe, en coordination avec vos administrateurs | Définissez le projet par défaut et l’accès initial pour une organisation existante avant d’activer le contrôle d’accès basé sur un projet. |
| Réorganisation | Vos administrateurs et propriétaires de ressources, avec des conseils Adobe si nécessaire | Définissez la structure de projet prévue, accordez l’accès et réorganisez les ressources prises en charge après avoir vérifié les dépendances. |

Le projet par défaut est un contexte de travail initial, et non une obligation de déplacer immédiatement chaque objet. Il n&#39;y a pas de date limite pour le vider. Vous pouvez conserver votre travail et le renommer en fonction des besoins de votre entreprise.

Ne supposez pas que tous les types d&#39;objet sont déplacés physiquement lors de la configuration initiale. Confirmez le traitement des ressources de votre organisation avec Adobe et validez l’accès après l’activation.

La liste des projets Admin Console vous permet de passer en revue les projets existants avec votre structure cible. Cet exemple inclut un projet par défaut et des projets d’équipe distincts. Les noms affichés sont des exemples de noms qui ne sont pas obligatoires. Le projet hérité de Marques n’est pas une nouvelle exigence de configuration.

![Liste de projets Admin Console affichant les valeurs par défaut de GenStudio, le projet A et le projet B](/help/assets/project-access-admin-console-projects.png){width="700" zoomable="yes"}

## Préparation de votre organisation

Avant l’activation, identifiez les personnes, les ressources et les limites d’accès impliquées.

Choisissez des projets autour des équipes et travaillez avec un accès séparé. Un projet peut contenir du travail pour un client, une unité opérationnelle, une marque ou une région. Planifiez l’appartenance au projet séparément des marques et des autres ressources utilisées par les utilisateurs.

1. Confirmez les identifiants d’organisation Adobe dans la portée avec l’équipe de votre compte Adobe.
1. Nommez l’administrateur système Adobe et [!DNL GenStudio for Performance Marketing] le responsable système qui coordonnera la transition.
1. Définissez la structure du projet cible, par exemple des projets par marque, client ou région.
1. Répertoriez les utilisateurs et les groupes qui ont besoin de chaque projet, y compris les partenaires externes.
1. Inventaire des marques, produits, personnages, campagnes, ressources, expériences, modèles, brouillons et connexions de médias payants existants.
1. Identifiez les dépendances entre ces ressources et affectez des propriétaires pour les vérifier.
1. Acceptez la fenêtre d’activation et l’approche de validation avec Adobe.

Incluez un administrateur Workfront lorsque votre entreprise utilise Workfront Planning. Si ce n’est pas le cas, demandez à votre équipe de compte Adobe de confirmer la configuration et l’approche de migration applicables avant de restructurer les ressources de planification.

## Planifier l’accès aux produits et l’appartenance à un projet

Examinez l’approvisionnement du produit et l’appartenance au projet lors de la planification du travail basé sur le projet. Enregistrez le rôle de produit et l’accès au projet destinés à chaque utilisateur.

Planifiez des groupes d’utilisateurs pour les personnes ayant les mêmes besoins d’accès. Passez en revue les profils de produit et les projets prévus avec votre administrateur, y compris les affectations directes des utilisateurs et les appartenances à des groupes. Confirmez la configuration prise en charge pour votre déploiement avant de modifier l’accès.

Préparez un mappage des groupes d’utilisateurs, des profils de produit, des projets et des tâches prévues. Incluez un utilisateur représentatif pour chaque modèle d’accès. Ne pas déduire qu’un rôle de projet seul active toutes les fonctionnalités du produit.

Les responsables système peuvent créer et publier des directives de marque dans tous les projets auxquels ils ont accès. Les utilisateurs peuvent parcourir les marques publiées dans les projets auxquels ils sont invités. La navigation dans les projets n’ajoute pas automatiquement de référence de marque au projet actuel.

Voir [Approvisionnement du produit](product-provisioning.md), [Rôles et autorisations d’utilisateur](user-roles.md) et [Gestion des projets dans le stockage de l’entreprise](https://helpx.adobe.com/fr/enterprise/using/projects-in-business-storage.html) pour les tâches d’administration correspondantes.

Dans la boîte de dialogue **[!UICONTROL Inviter des personnes]**, vérifiez le groupe et le rôle de projet sélectionnés avant d’envoyer une invitation. Les exemples suivants présentent une invitation de l’éditeur et une invitation du commentateur.

![Boîte de dialogue Inviter des personnes avec les éditeurs du projet A sélectionnés et le bouton Inviter en tant qu’éditeur](/help/assets/project-access-invite-editor-group.png){width="600" zoomable="yes"}

![Boîte de dialogue Inviter des personnes avec les collaborateurs du projet A sélectionnés et le bouton Inviter en tant que commentateur](/help/assets/project-access-invite-commenter-group.png){width="600" zoomable="yes"}

Ces exemples illustrent des invitations de projet, et non une matrice complète d’autorisations de produit. Confirmez le profil de produit et l’accès au projet prévus séparément avec votre administrateur.

## Activation de la coordination

Définissez la portée de la configuration initiale gérée par Adobe avant de modifier votre organisation existante.

1. Examinez les utilisateurs, groupes, profils de produit et inventaires de ressources existants avec Adobe.
1. Confirmez l’accès et la propriété par défaut prévus pour le projet.
1. Informer les utilisateurs sur la sélection de projets et le traitement des brouillons existants : les brouillons dans la zone de travail Adobe Express sont conservés, mais les brouillons d’expériences créées avec des modèles HTML ne le sont pas.
1. Une fois l’activation d’Adobe confirmée, vérifiez les utilisateurs et les workflows représentatifs avant de commencer une réorganisation plus large.

Ne considérez pas un accès administrateur réussi comme la preuve que les utilisateurs ordinaires disposent des autorisations appropriées. Testez avec des utilisateurs et utilisatrices représentatifs ne disposant pas de rôles d’administration.

## Examen des ressources avant réorganisation

Les différentes ressources ont des exigences de stockage et de dépendance différentes. Confirmez l’opération prise en charge et les autorisations requises pour chaque type d’objet avant de le déplacer.

| Ressource | Préparation et contrôles |
| --- | --- |
| Utilisateurs et groupes | Établir l’accès au projet de destination avant de réorganiser les ressources. Vérifiez qui doit conserver l’accès au projet par défaut. |
| Marques | Identifiez les projets et les utilisateurs qui ont besoin de chaque marque publiée. Utilisez [Ajouter une référence](work-with-projects.md#share-a-brand-with-the-current-project) à partir du projet de destination pour partager une marque accessible sans la déplacer. Vérifiez les brouillons et les expériences dépendants avant de modifier l’emplacement ou les références de la marque. |
| Produits, personnages, campagnes et schémas | Pour les déploiements de Workfront Planning, coordonnez l’espace de travail et la restructuration des enregistrements avec votre administrateur Workfront et Adobe. Ne supposons pas qu&#39;un déplacement de contenu migre également les enregistrements de planification liés. |
| Assets et expériences | Vérifiez l’accès au projet de destination et aux ressources de marque et de planification requises. Vérifiez le contenu et ses métadonnées après tout déplacement pris en charge. |
| Modèles | Vérifiez la disponibilité dans le workflow de création prévu. Ne supposez pas que le déplacement d’une expérience déplace également son modèle ou modifie le partage de modèles. |
| Brouillons | Les brouillons existants dans la zone de travail Adobe Express sont conservés pendant la migration du stockage et peuvent nécessiter une affectation de projet. Les brouillons d’expériences existants créés avec des modèles HTML ne sont pas conservés et ne sont plus disponibles après la migration du stockage. |
| Comptes connectés | Vérifiez les comptes connectés affectés au projet ou disponibles dans [!DNL GenStudio for Performance Marketing]. [Les affectations de compte connecté](work-with-projects.md#connected-accounts-across-projects) s’appliquent à la fois à Insights et à Activer. Ne supposez pas que le déplacement de contenu transfère l’accès au compte connecté ou l’historique de rapports. |

### Vérifier une proposition de déplacement

Avant de déplacer une marque ou un contenu, enregistrez son emplacement actuel et la destination prévue. Confirmez la méthode prise en charge avec votre administrateur ou l’équipe du compte Adobe.

Vérifiez que :

* Le projet de destination existe et les utilisateurs et les groupes prévus peuvent y accéder.
* La personne qui effectue l’opération dispose des autorisations requises pour ce type d’objet.
* Les marques, modèles, produits, rôles et enregistrements de campagne requis sont disponibles pour les utilisateurs et utilisatrices ciblés.
* Les propriétaires ont identifié les brouillons et les expériences dépendants.
* Les effets de l’opération prise en charge sur le partage, les références, les métadonnées et les horodatages sont compris.
* Vous avez accepté une approche de récupération avant de modifier des ressources importantes.

Commencez avec un petit ensemble représentatif et validez-le avant de continuer. Ne partez pas du principe qu’un déplacement en bloc prend en charge chaque type d’objet, conserve chaque dépendance ou peut toujours être inversé. Une campagne et ses ressources associées ne sont pas nécessairement une seule unité mobile.

### Aider les utilisateurs avec les brouillons existants

Indiquez aux propriétaires des brouillons conservés dans la zone de travail Adobe Express quel projet choisir pour chaque équipe ou campagne. Si un brouillon conservé apparaît comme **[!UICONTROL Non affecté]** dans **[!UICONTROL Récents]**, son propriétaire doit suivre [Affecter un brouillon existant à un projet](work-with-projects.md#assign-an-existing-draft-to-a-project).

Les brouillons d’expériences existants créés avec des modèles HTML ne sont pas conservés et ne sont plus disponibles après la migration du stockage. La procédure d’affectation ne s’applique pas à ces brouillons.

Demandez aux propriétaires de vérifier le projet nommé dans la boîte de dialogue d’affectation avant de confirmer. Coordonnez les modifications apportées à la disponibilité de la marque avec les propriétaires des brouillons en cours.

## Validation de l’accès et des workflows

Validez la configuration initiale pilotée par Adobe et chaque réorganisation ultérieure pilotée par le client par rapport à la conception d’accès prévue.

1. Vérifiez que les utilisateurs du représentant peuvent se connecter et voir les projets dont ils ont besoin.
1. Vérifiez que les utilisateurs ne peuvent pas accéder aux projets en dehors de leur portée prévue.
1. Vérifiez que les utilisateurs peuvent parcourir les marques publiées dans les projets auxquels ils sont invités, sans exposer les marques de projets inaccessibles.
1. Vérifiez que les références de marque requises sont ajoutées aux projets de destination prévus.
1. Vérifiez que les utilisateurs peuvent trouver le contenu, les modèles et les ressources de planification attendus.
1. Testez la création de contenu, ouvrez un brouillon conservé dans la zone de travail Adobe Express, demandez une révision et enregistrez le contenu approuvé.
1. Testez une activation représentative et les vues [!DNL Insights] de la portée du projet disponibles avec les comptes connectés affectés au projet ou disponibles dans [!DNL GenStudio for Performance Marketing].
1. Comparez le nombre de ressources, les métadonnées, les liens et l’accès à l’inventaire, le cas échéant.
1. Vérifiez que les ressources et les utilisateurs qui restent dans le projet par défaut sont intentionnels.

Vérifiez à la fois les tâches que les utilisateurs doivent être en mesure d’effectuer et les tâches qu’ils ne doivent pas être en mesure d’effectuer. Enregistrez les problèmes d&#39;accès avant d&#39;étendre la migration à d&#39;autres équipes.

## Obtenir de l’aide

Contactez votre équipe de compte Adobe pour toute question sur la configuration initiale, les opérations non prises en charge ou les ressources manquantes après la transition. Incluez le projet, le type de ressource et le workflow concernés.

Les utilisateurs qui ne peuvent pas accéder à un projet requis doivent contacter l’administrateur de leur entreprise. Un administrateur doit vérifier l’approvisionnement du produit et l’appartenance au projet avant de modifier ou de recréer du contenu.
