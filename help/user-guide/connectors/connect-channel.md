---
title: Connexion à un compte de média payant
description: Connectez un compte de média payant pour activer et surveiller vos publicités et médias avec Adobe GenStudio for Performance Marketing.
level: Intermediate
role: Admin, Developer
feature: Reporting and Insights, Delivery and Activation
exl-id: e699041e-b462-45b3-8c4c-4de0d52cf0e6
TQID: 'https://experienceleague.adobe.com/bRZULjpCSNLeF7gVMmP1Kzm2OiWhRZwQ-X-1Z-a7IpY'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: c95c94c1-727b-457a-9184-a4dda4c95ab2
    internal-label: Insights
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: c5a86ad9-9158-4ab1-a7ea-9e29985087b8
    internal-label: Content lifecycle
subfeature_v2:
  - id: a98e0185-3180-4e8c-8f31-f72af4cc21a2
    internal-label: Assets
  - id: dd48f9df-f2e2-49fe-a918-332a8e240ffe
    internal-label: Channels
  - id: e61505eb-ae0c-4fa0-a6cc-9f95313d4431
    internal-label: Reporting and insights
  - id: ee346811-ac0a-4c8b-a4ad-0e52218e112c
    internal-label: Delivery and activation
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '333'
ht-degree: 0%
---
# Connexion à un compte de média payant

Un _compte de média payant_ fait référence à un compte sur une plateforme publicitaire tierce où les entreprises gèrent et exécutent des campagnes publicitaires payantes. Ces comptes sont utilisés pour promouvoir des produits, des services ou des marques par le biais de canaux payants, tels que les plateformes de médias sociaux et les réseaux d’affichage. En connectant un compte de média payant à GenStudio for Performance Marketing, vous pouvez rationaliser l’échange de données, [surveiller les performances des campagnes dans Insights](/help/user-guide/insights/overview.md) et [diffuser de nouveaux emplacements publicitaires avec Activer](/help/user-guide/activation/overview.md).

Si le contrôle d’accès basé sur un projet est activé, vérifiez le [projet actif](/help/user-guide/work-with-projects.md) et le compte connecté prévu. Les comptes connectés peuvent être affectés à un ou plusieurs projets ou rendus disponibles dans [!DNL GenStudio for Performance Marketing]. Ces affectations s’appliquent à la fois aux informations et à l’activation. Voir [Attribuer un compte connecté à des projets](/help/user-guide/work-with-projects.md#assign-a-connected-account-to-projects). Si le compte connecté attendu n’est pas disponible, demandez à votre administrateur de vérifier l’accès.

## Ingestion des données

Dans un premier temps, GenStudio for Performance Marketing importe les données historiques des six derniers mois. Vous disposez ainsi d’informations pertinentes pour analyser les tendances, évaluer les performances et prendre des décisions éclairées. Le processus d’ingestion de données complet peut prendre entre un et cinq jours selon le volume de données présent dans votre compte.

>[!BEGINSHADEBOX]

**Politique d&#39;ingestion et de conservation des données**

GenStudio for Performance Marketing conserve les données de canal pendant 13 mois. Cette politique de conservation comprend les six mois de données ingérées lors de la connexion initiale, assurant une analyse complète des données historiques et la création de rapports.

>[!ENDSHADEBOX]


## Connexion à un compte de média payant

1. Cliquez sur les points de suspension **[!UICONTROL ... Plus]** dans le volet de navigation inférieur gauche.

1. Select **[!UICONTROL Paramètres]** avec l’icône de rouage.

1. Dans _[!UICONTROL Paramètres]_, choisissez un type de connecteur dans la section _[!UICONTROL Connecteurs de données]_, puis cliquez sur **[!UICONTROL Connecter]**.

   Si des comptes connectés existent déjà, vous pouvez cliquer sur _comptes connectés_ pour afficher une liste de noms de comptes, de détails et de statuts.

1. Select le type de connecteur. Consultez la page d’aide spécifique pour le type de connecteur que vous avez sélectionné pour les conditions préalables et pour terminer les étapes de connexion :

   - [Google Campaign Manager 360](google-cm360.md)
   - [LinkedIn](linkedin-ads.md)
   - [Publicités Meta](meta-ads.md)
