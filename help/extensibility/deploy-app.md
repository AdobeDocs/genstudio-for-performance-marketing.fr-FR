---
title: Déploiement de l’application App Builder
description: Déployez votre application App Builder, ou module complémentaire, pour GenStudio for Performance Marketing.
feature: Extensibility
exl-id: 51888ab7-7772-4ac8-838d-26db3019e9b0
TQID: 'https://experienceleague.adobe.com/7Z4Fb-jPi4FHrTeOgHxxO4fl982sqri-7uEDoylFF-s'
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: ad3738c7-91ac-48ed-a914-fd0b03f89396
    internal-label: Compliance
  - id: bfaa655b-e017-428d-80d0-09de2183b296
    internal-label: Extensions
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
  - id: e0aa398c-6185-4e77-8cf7-2561c578c181
    internal-label: Integrations
subfeature_v2:
  - id: d1558755-1618-43a0-bf5d-134ebe62e93b
    internal-label: Extensibility
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: da3860b0-d637-47df-bef0-273751180266
    internal-label: Digital asset management
source-git-commit: 4d35c796d2968255c3e1f525215cfe71434f8e23
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 0%
---
# Déploiement de l’application

L’exécution de votre application offre un instantané préliminaire du comportement de votre module complémentaire avant son déploiement. Cela peut aider au débogage.

## Exécuter l’application

Exécutez l’application dans `https://localhost:9080` :

```bash
aio app run
```

## Déploiement de l’application

1. Accédez à l’espace de travail de déploiement :

   ```bash
   aio app use -w [deployment_workspace]
   ```

2. Déployez l’application :

   ```bash
   aio app deploy
   ```

## Forcer le redéploiement

Vous pouvez forcer une version et le déploiement de votre application sans la soumettre à nouveau pour approbation.

>[!NOTE]
>
>Le fait de forcer une version et un déploiement remplace votre déploiement existant. **Testez d&#39;abord minutieusement votre application** dans un environnement de test.

```bash
aio app build --force-build
```

```bash
aio app deploy --force-deploy
```

## Créer et déployer simultanément

```bash
aio app deploy --force-build --force-deploy
```

## Trouver votre nouvelle application

Après le déploiement, vous pouvez afficher la nouvelle application dans GenStudio for Performance Marketing.

### Afficher avec une URL

Affichez la nouvelle application en ajoutant un paramètre `query` à l’URL de GenStudio for Performance Marketing :

```txt
https://experience.adobe.com/?ext=https://<my-deployed-add-on>.adobeio-static.net/index.html#/@<ims-org>/genstudio/create
```

### Afficher dans l’interface utilisateur

Les nouvelles extensions se trouvent à différents emplacements dans l’interface utilisateur, selon le type d’extension que vous avez déployé. Les points d’extension actuellement disponibles sont les suivants :

* Extension de conformité, qui inclut :
  * [*points d’extension d’invite*](#find-prompt-extensions), qui permettent aux clients d’ajouter un contexte supplémentaire à la génération de LLM, et
  * [*points d’extension de validation*](#find-validation-extensions), qui permettent aux clients de valider le contenu généré à partir du LLM. La validation est souvent associée à l’extension d’invite pour s’assurer que le contenu généré avec une invite étendue est conforme aux exigences du client (par exemple, réclamations relatives à des médicaments ou demandes juridiques)
* [Extension de la gestion des ressources numériques (DAM)](#find-dam-extensions)
* [Extension de modèle](#find-template-extensions)
* [Extension de traduction](#find-translation-extensions)
* [Extension de fragment de contenu](#find-content-fragment-extension)

### Rechercher des extensions d&#39;invite

Les extensions d’invite se trouvent dans la liste déroulante **Modules complémentaires**, dans la section **paramètres** d’un modèle.

![Extensions de l’invite](./select-prompt-ext.png){width="600" zoomable="yes"}

La boîte de dialogue du module complémentaire s’ouvre, vous permettant de sélectionner le contexte supplémentaire à ajouter pour la génération LLM.

![Liste déroulante de l’extension de l’invite](./select-prompt-dropdown.png){width="600" zoomable="yes"}

### Rechercher des extensions de validation

Les extensions de validation se trouvent après une génération d’invite, dans le volet latéral droit affiché avec les résultats.

![Extensions de validation](./validation-ext.png){width="600" zoomable="yes"}

Exécutez l’extension sélectionnée pour valider le contenu généré.

![Validation Valide](./validation-valid.png){width="600" zoomable="yes"}

En cas d’erreur, vous pouvez utiliser l’extension pour mettre à jour la copie des expériences par programmation. Cliquez sur le bouton **[!UICONTROL Copier]** pour copier le texte suggéré dans le presse-papiers. Cliquez sur le bouton **[!UICONTROL Appliquer]** pour appliquer le texte à une zone de texte spécifique dans l’expérience générée.

![Erreur de validation affichant les boutons Copier et Appliquer](./validation-copy-apply.png){width="600" zoomable="yes"}

### Rechercher des extensions de gestion des ressources numériques

Des extensions de gestion des ressources numériques (DAM) sont trouvées lors de la sélection de contenu dans la section **paramètres** d’un modèle. Consultez le bas de la liste déroulante **Emplacement Select** pour afficher les modules complémentaires.

![Extensions DAM](./dam-ext.png){width="600" zoomable="yes"}

### Rechercher des extensions de modèle

Les extensions de modèle se trouvent dans l&#39;onglet **Application de modèle externe** lors de la sélection d&#39;un modèle. Cet onglet s’affiche uniquement lorsqu’il existe des modèles d’application à sélectionner.

![Extensions de modèle](./template-ext.png){width="600" zoomable="yes"}

### Rechercher des extensions de traduction

Utilisez les points d’extension de traduction pour amener votre propre service de traduction via un proxy au lieu d’utiliser la traduction par défaut de GenStudio.
Il n’existe aucun emplacement d’interface utilisateur pour ces extensions.

Si l’extension est enregistrée, le service de traduction fourni est utilisé. Sinon, le service de traduction GenStudio par défaut est utilisé.

### Rechercher l’extension de fragment de contenu

L’extension Fragment de contenu dans [!DNL GenStudio for Performance Marketing] remplace le texte dans les expériences d’e-mail générées sur la zone de travail [!DNL Create] par des entrées d’un référentiel tiers connecté (3P). Après avoir configuré et déployé l’extension, vous permutez la copie de la zone de travail sans quitter votre workflow.

>[!NOTE]
>
>La permutation de l’extension de fragment de contenu est disponible aujourd’hui pour **les expériences d’e-mail** sur la zone de travail. La prise en charge du canal **Horizon** sera bientôt disponible.

**Pour permuter du texte à l’aide de l’extension de fragment de contenu** :

1. Sur la zone de travail, cliquez sur un champ de texte modifiable dans une variante d’e-mail générée.
1. Cliquez Sur **[!UICONTROL Permuter]**.
   ![Permuter le texte](./subject-line-swap.png){width="400" zoomable="yes"}
1. Select votre référentiel tiers. Votre organisation contrôle les référentiels qui s’affichent et le comportement de l’interface utilisateur du référentiel.
1. Select de la réclamation que vous souhaitez utiliser comme texte de remplacement pour le champ.

Si vous êtes satisfait de votre module complémentaire, vous êtes prêt à le distribuer sans le paramètre `query`.

Vous pouvez maintenant [distribuer votre application](distribute-app.md).
