---
title: Rôles utilisateur et autorisations Adobe GenStudio for Performance Marketing
description: Découvrez les rôles utilisateur et les autorisations de GenStudio for Performance Marketing.
level: Beginner
feature: Generative AI, Guidelines
role: Admin
exl-id: 33ebcf9c-e5f8-4011-b449-5f73d151f221
TQID: https://experienceleague.adobe.com/H1MbYm5RniRbZBous-F4nBi-2h5RD1AG4IgydlP22-c
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: f71bd2fc-e9ca-4cb6-8088-82e250211e32
    internal-label: Guidelines
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4341ae8f03a44401315cc3935571ee46699db4c0
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 10%
---
# Rôles utilisateur et autorisations

La création et le déploiement de campagnes marketing modernes nécessitent une collaboration entre les parties prenantes ayant des responsabilités et des compétences variables. _Les rôles utilisateur_ contrôlent l’accès des parties prenantes aux nombreuses fonctionnalités de GenStudio for Performance Marketing. Le rôle d’utilisateur affecté détermine les tâches que vous pouvez effectuer à l’aide de cette plateforme. Un administrateur système Adobe vous affecte un rôle dans le profil de produit GenStudio du Adobe Admin Console. L’e-mail de bienvenue identifie le rôle qui vous a été attribué.

>[!NOTE]
>
>Les descriptions administratives et les tableaux d’autorisations par défaut de cette page décrivent les organisations sans contrôle d’accès basé sur un projet. Pour les organisations activées, vérifiez également [le contexte du projet et l&#39;accès](#project-access). N’utilisez pas les descriptions héritées comme modèle d’autorisation complet de la portée du projet.

>[!NOTE]
>
>Avant l’attribution des privilèges d’accès à ces rôles aux utilisateurs, un administrateur système Adobe doit être désigné dans Adobe Admin Console pour effectuer des tâches de configuration ponctuelles. Ce rôle d’administrateur Adobe ne fonctionne que dans le cadre de Adobe Admin Console. Il n’a aucun rôle dans l’interface de la plateforme GenStudio for Performance Marketing. Un administrateur système Adobe qui a besoin de droits de gestionnaire système doit se configurer en tant que gestionnaire système GenStudio dans Adobe Admin Console. Voir [Approvisionnement De GenStudio for Performance Marketing](product-provisioning.md).

## Administrateur système Adobe vs gestionnaire système GenStudio

Ces titres de rôle d’utilisateur peuvent sembler similaires, mais ils identifient des rôles uniques qui fournissent des droits dans différents environnements.

**Les administrateurs système d’Adobe** disposent de droits d’utilisateur avancé dans Adobe Admin Console et effectuent toutes les tâches de gestion des utilisateurs, telles que l’ajout ou la suppression d’utilisateurs. Ce rôle d’administrateur système ne fournit aucun privilège dans l’application GenStudio for Performance Marketing, ce qui explique pourquoi les administrateurs système Adobe n’ont pas besoin de licence pour GenStudio. Les administrateurs système d’Adobe utilisent généralement Admin Console pour ajouter et supprimer des comptes d’utilisateurs des déploiements de GenStudio et attribuer ou supprimer des droits, ou autorisations, d’utilisateurs individuels ou de groupes d’utilisateurs.

**Les gestionnaires de système GenStudio** sont des utilisateurs expérimentés de GenStudio for Performance Marketing mais n&#39;ont pas l&#39;autorisation d&#39;effectuer des tâches dans Adobe Admin Console. Ce rôle de gestionnaire système nécessite une licence de produit GenStudio et correspond à un utilisateur avancé dans la [description du produit Adobe GenStudio for Performance Marketing](https://helpx.adobe.com/fr/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html). Les gestionnaires système de GenStudio disposent de droits complets sur les fonctionnalités de GenStudio for Performance Marketing, notamment la création, la suppression, la mise à jour et la publication de [!DNL Brands], [!DNL Persona] et [!DNL Product]. [Description du produit Adobe GenStudio for Performance Marketing](https://helpx.adobe.com/fr/legal/product-descriptions/adobe-genstudio-for-performance-marketing---product-description.html) explique comment les rôles utilisateur GenStudio se rapportent aux licences de produit.

Voir [Rôles administratifs](https://helpx.adobe.com/fr/enterprise/using/admin-roles.html#enterprise) dans le _guide d’administration d’entreprise et d’équipes_.

## Droits

_Les droits_ accordent l’autorisation d’effectuer des tâches spécifiques et d’accéder à des ressources protégées. Les droits, ou autorisations, sont définis dans le rôle utilisateur au sein du profil de produit et les utilisateurs reçoivent ces droits lorsqu’ils sont affectés à ce rôle.

>[!IMPORTANT]
>
>N’ajoutez pas de nouveaux profils de produit, ni ne modifiez ou ne supprimez pas les profils existants. La modification des profils de produit par défaut peut perturber gravement votre déploiement GenStudio for Performance Marketing.

## Rôles d’utilisateur ou d’utilisatrice

Trois types de rôles utilisateur de GenStudio for Performance Marketing prennent en charge cette diversité de rôles organisationnels. Les droits sont adaptés à chacun de ces types d’utilisateurs et prennent en charge les responsabilités de chaque utilisateur dans l’organisation marketing. Ces trois types de rôles utilisateur sont les suivants :

* **Les éditeurs GenStudio** utilisent [!DNL GenStudio for Performance Marketing] pour créer des ressources de campagne marketing, demander la révision et l’approbation du contenu et publier les brouillons approuvés de ce contenu. Dans les organisations avec contrôle d’accès basé sur un projet, l’enregistrement d’une ressource dans [!DNL Content] ne la rend pas disponible pour chaque utilisateur de l’organisation. Les éditeurs sont des utilisateurs expérimentés dans [!DNL GenStudio for Performance Marketing].

* Les **collaborateurs de GenStudio** représentent le plus large éventail d’utilisateurs de GenStudio for Performance Marketing. Les collaborateurs peuvent afficher et approuver du contenu. Ils constituent une partie essentielle du workflow pour s’assurer que le contenu que vous générez correspond aux besoins et aux normes de votre entreprise. Les collaborateurs GenStudio sont des _utilisateurs collaborateurs_ dans GenStudio for Performance Marketing.

* **Les gestionnaires système de GenStudio** disposent du jeu de droits ou d’autorisations le plus large dans GenStudio for Performance Marketing. Les responsables système effectuent la tâche d’intégration essentielle consistant à établir les mécanismes de sécurisation fondamentaux pour la création et le déploiement des ressources de campagne. Les responsables système implémentent ces mécanismes de sécurisation en chargeant des informations spécifiques à la marque et à l’organisation, telles que les [directives relatives à la marque](./guidelines/overview.md). Les responsables système sont autorisés à créer et publier [!DNL Brands], mais n&#39;ont aucun droit d&#39;administration des utilisateurs. Les gestionnaires de système GenStudio sont des utilisateurs expérimentés dans GenStudio for Performance Marketing.

### Éditeurs GenStudio

Les _éditeurs_, ou les créateurs de contenu, utilisent les directives de la marque et les ressources de campagne pour créer des ressources et des expériences marketing. Leur rôle de produit n’accorde pas d’autorisations de création ou de publication de marque. [!DNL GenStudio for Performance Marketing] prend en charge la création rapide de centaines d’éléments de contenu. Ces utilisateurs peuvent générer des fragments de contenu ou des expériences complètes qui orchestrent du contenu approuvé pour des campagnes marketing spécifiques.

Les éditeurs interagissent avec les technologies d’IA génératives de GenStudio for Performance Marketing via _invite_. Le tiroir d’invites de la zone de travail fournit des outils permettant de placer des invites dans le contexte des directives d’une campagne spécifique. Par conséquent, la qualité et le succès du contenu généré dépendent en partie de la qualité des directives de marque que votre organisation a chargées et de la spécificité de votre invite. Voir [Écrire des invites efficaces](effective-prompts.md).

Le tableau suivant affiche les autorisations d’éditeur par défaut :

| Fonctionnalité | Créer | Mettre à jour | Supprimer | Afficher |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | non | non | non | oui |
| [!DNL Campaigns] | oui | oui | oui | oui |
| [!DNL Content] | oui | oui | oui | oui |
| [!DNL Create] | oui | oui | oui | oui |
| [!DNL Insights] | configuration des connecteurs uniquement |    |     | oui |
| [!DNL Personas] | oui | oui | oui | oui |
| [!DNL Products] | oui | oui | oui | oui |
| [!DNL Reviews and approvals] | oui | oui | oui | oui |
| [!DNL Templates] | non | non | non | oui |

Dans les organisations sans contrôle d&#39;accès basé sur un projet, les responsables système de GenStudio peuvent autoriser les éditeurs à modifier et supprimer un [!DNL Brand].

### Collaborateurs GenStudio

_Les collaborateurs_ peuvent afficher des ressources dans GenStudio for Performance Marketing, mais ne peuvent ni les créer, ni les modifier, ni les supprimer. Par exemple, les collaborateurs voient un message « *Vous n’avez pas accès à ce contenu* » lorsqu’ils tentent d’accéder à [[!DNL Create]](/help/user-guide/create/overview.md).

Les collaborateurs incluent les parties prenantes qui sont essentielles au succès du processus de révision et d’approbation du contenu, mais qui n’ont pas besoin de créer ou de modifier directement le contenu. Les experts juridiques et les gestionnaires de contenu créatif sont des exemples de collaborateurs potentiels. Les collaborateurs GenStudio for Performance Marketing peuvent être autorisés à créer et afficher des ressources dans d’autres produits Creative Cloud.

Le tableau suivant affiche les autorisations de collaborateur par défaut :

| Fonctionnalité | Créer | Mettre à jour | Supprimer | Afficher |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | non | non | non | oui |
| [!DNL Campaigns] | oui | oui | oui | oui |
| [!DNL Content] | non | non | non | oui |
| [!DNL Create] | non | non | non | oui |
| [!DNL Insights] | non | non | non | oui |
| [!DNL Personas] | oui | oui | oui | oui |
| [!DNL Products] | oui | oui | oui | oui |
| [!DNL Reviews and approvals] | non | non | non | oui |
| [!DNL Templates] | non | non | non | oui |

### Gestionnaires système de GenStudio

_Les gestionnaires système de GenStudio_ disposent de l’ensemble d’autorisations le plus puissant dans GenStudio for Performance Marketing. Ces utilisateurs avancés effectuent la tâche d’intégration essentielle consistant à établir les mécanismes de sécurisation fondamentaux pour la création et le déploiement de ressources de campagne. Les responsables système implémentent ces mécanismes de sécurisation en chargeant des informations spécifiques à la marque et à l’organisation, telles que les [directives relatives à la marque](./guidelines/overview.md). Les responsables système sont autorisés à créer et publier [!DNL Brands], mais n&#39;ont aucun droit d&#39;administration des utilisateurs.

Le tableau suivant affiche les autorisations de gestionnaire système par défaut :

| Fonctionnalité | Créer | Mettre à jour | Supprimer | Afficher |
|-----------|----------------|----------------|----------------|----------------|
| [!DNL Brands] | oui | oui | oui | oui |
| [!DNL Campaigns] | oui | oui | oui | oui |
| [!DNL Content] | oui | oui | oui | oui |
| [!DNL Insights] | oui | oui | oui | oui |
| [!DNL Personas] | oui | oui | oui | oui |
| [!DNL Products] | oui | oui | oui | oui |
| [!DNL Reviews and approvals] | oui | oui | oui | oui |
| [!DNL Templates] | oui | oui | oui | oui |

Les responsables système peuvent également charger des modèles.

Consultez la section [Prise en main d’Adobe GenStudio for Performance Marketing](get-started.md) pour obtenir un aperçu des tâches de configuration préliminaire.

## Contexte du projet et accès {#project-access}

Pour les organisations dont le contrôle d’accès basé sur un projet est activé, distinguez votre rôle de produit de l’accès à un projet ou à un élément particulier. Le rôle de produit décrit les fonctionnalités du produit ; l’accès aux projets et aux éléments fournit le contexte du travail que vous pouvez effectuer. N’utilisez pas les tableaux par défaut ci-dessus comme description complète des autorisations étendues au projet.

Examinez ces concepts d’accès distincts avec votre administrateur :

| Concept | Éléments à vérifier |
| --- | --- |
| Droits du produit | Si l&#39;utilisateur a accès à [!DNL GenStudio for Performance Marketing]. |
| Rôle du produit | Le rôle de responsable système, d’éditeur ou de collaborateur de l’utilisateur. |
| Accès au projet et rôle | Projets auxquels l’utilisateur peut accéder et autorisations prévues dans chaque projet. |
| Accès aux éléments | Accès à la ressource particulière nécessaire pour la tâche. |

Les responsables système peuvent créer et publier des directives de marque dans tous les projets auxquels ils ont accès. Les utilisateurs peuvent voir les marques publiées dans les projets auxquels ils sont invités. Les marques ne sont donc pas mises à la disposition des utilisateurs en dehors de ces projets.

Si un projet, un élément ou une tâche n’est pas disponible, demandez à votre administrateur de vérifier l’accès applicable. Consultez [Utilisation des projets](work-with-projects.md) pour obtenir des conseils quotidiens et [Migrer vers le contrôle d’accès basé sur les projets](migrate-project-access-control.md) pour la préparation de l’administrateur.
