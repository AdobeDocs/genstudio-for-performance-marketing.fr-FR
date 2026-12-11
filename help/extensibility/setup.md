---
title: Commencer
description: Commencez à créer des modules complémentaires ou des applications App Builder qui étendent GenStudio for Performance Marketing.
exl-id: 755f1a40-add5-43e3-bf54-eaec36ef1e9a
TQID: https://experienceleague.adobe.com/069NojePrFEaIHs8-jM2w2CfH15X0veKs4XilrmTnlI
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: ad3738c7-91ac-48ed-a914-fd0b03f89396
    internal-label: Compliance
  - id: bfaa655b-e017-428d-80d0-09de2183b296
    internal-label: Extensions
  - id: c7c3a4ab-6b96-4f2f-8931-4d2b360c3d12
    internal-label: Generative AI
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: e5011c95e9536d73b1f09d6bc76bb83f121573cd
workflow-type: tm+mt
source-wordcount: '338'
ht-degree: 7%
---
# Commencer à créer des applications extensibles

Les _modules complémentaires_ de GenStudio for Performance Marketing sont les applications Adobe App Builder que vous créez pour étendre les fonctionnalités du produit afin de prendre en charge la création et la validation de contenu de votre organisation. Dans l’écosystème GenStudio, les termes applications App Builder, extensions et applications extensibles désignent tous des modules complémentaires.

Le framework de module complémentaire GenStudio for Performance Marketing fournit des outils aux organisations pour incorporer leurs propres protocoles de conformité aux réclamations dans le workflow de création de contenu et la validation de GenStudio for Performance Marketing. Avec cet ensemble d’outils, les développeurs et développeuses peuvent créer des applications personnalisées ou des modules complémentaires.

## Vue d’ensemble

Ce guide décrit le processus de création de modules complémentaires pour personnaliser et améliorer les principales fonctionnalités de création de contenu pilotées par l’IA de GenStudio for Performance Marketing.

Les développeurs d’applications extensibles pour GenStudio for Performance Marketing utilisent le framework d’ensemble d’outils de développement d’applications Adobe CX Enterprise standard pour développer et déployer des applications personnalisées, ou modules complémentaires. [Adobe App Builder](https://developer.adobe.com/app-builder/) est au cœur de cet ensemble d’outils de développement.

La création du module complémentaire comprend les tâches de haut niveau suivantes :

* [Création d’un projet App Builder](create-project.md)
* [Création et développement d’une application App Builder](create-app.md)
* [Déploiement de l’application](deploy-app.md)
* [Distribuer votre application](distribute-app.md)

## Configuration de votre environnement

Les développeurs utilisent Adobe App Builder pour créer des modules complémentaires personnalisés pour GenStudio for Performance Marketing. Si vous développez une application personnalisée pour un produit Adobe Creative Experience pour la première fois, familiarisez-vous avec le framework Adobe App Builder. Consultez la [documentation d’App Builder](https://developer.adobe.com/app-builder/docs/overview/) pour obtenir des tutoriels et des discussions.

### Outils de développement

Le développement de modules complémentaires comprend les outils et ressources suivants :

[Adobe App Builder](https://developer.adobe.com/app-builder/)

[SDK d’extensibilité de l’interface utilisateur d’Adobe GenStudio](https://github.com/adobe/genstudio-uix-sdk)

[SDK de l’interface utilisateur d’Adobe](https://github.com/adobe/uix-sdk)

[Spectre React](https://react-spectrum.adobe.com/react-spectrum/getting-started.html)

### Environnement

Adobe App Builder est activé par défaut dans la même organisation IMS que celle dans laquelle GenStudio for Performance Marketing a été configuré.

Après avoir configuré votre environnement, vous pouvez [créer un projet App Builder](create-project.md) et votre application.
