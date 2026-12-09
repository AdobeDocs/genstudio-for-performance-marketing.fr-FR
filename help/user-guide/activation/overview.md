---
title: Vue d’ensemble d’Activate
description: Découvrez comment activer du contenu avec Adobe CX Enterprise et des applications tierces.
level: Beginner
feature: Ad Activation
exl-id: 365fe253-d189-467e-a723-f54cd74ff60b
TQID: https://experienceleague.adobe.com/-Nal0YqjTzKw4g2SM3IuMf0a13e87CWdTqBZPd0dBkU
product_v2:
  - id: c4f2e613-b6a1-4be6-b2fc-6021190d498d
    internal-label: GenStudio for Performance Marketing
feature_v2:
  - id: bffd9bc2-7f41-4bf6-9f08-f14cbd37afd7
    internal-label: Campaigns
  - id: cd5564d5-2a4e-4a5a-8064-57a804f6fd3a
    internal-label: Create
subfeature_v2:
  - id: d87258a7-722c-4afd-b632-adddc447c7aa
    internal-label: Ad activation
  - id: e3878dde-4b87-4290-9e81-ed7ee6eb83fe
    internal-label: Experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 7cc0712af8eb648d4981d1cc0030bc60038796e9
workflow-type: tm+mt
source-wordcount: '462'
ht-degree: 89%
---
# Adobe GenStudio for Performance Marketing Activate

GenStudio for Performance Marketing [!DNL Activate] vous permet de préparer et d’envoyer des expériences publicitaires dans des canaux publicitaires payants, tels que Meta ou LinkedIn. _Activation_ utilise une expérience publicitaire approuvée et ses ressources, applique la configuration requise par un canal spécifique, puis la diffuse directement sur ce canal dans un statut inactif, désactivé. À partir de là, vous pouvez effectuer une révision finale dans le gestionnaire de publicités propre au canal avant que votre publicité ne soit publiée.

[!DNL Activate] diffuse directement votre expérience sur le canal, de sorte que vous n’ayez pas besoin d’exporter des fichiers ou de les charger manuellement dans le gestionnaire de publicités propre au canal.

Une personne gestionnaire ou un éditeur ou une éditrice système GenStudio doit connecter le compte publicitaire de chaque canal publicitaire payant avant que vous puissiez activer une expérience publicitaire sur ce canal.

Si le contrôle d’accès basé sur un projet est activé, confirmez le projet de l’expérience et utilisez un compte connecté affecté à ce projet ou disponible dans [!DNL GenStudio for Performance Marketing]. Les affectations de compte connecté s’appliquent à la fois à Insights et à Activer. Vérifiez l’accès auprès de votre administrateur si le compte connecté attendu n’est pas disponible. Voir [Comptes connectés dans plusieurs projets](/help/user-guide/work-with-projects.md#connected-accounts-across-projects).

## Fonctionnalités d’Activate

Utilisez [!DNL Activate] pour préparer des expériences publicitaires pour leurs canaux publicitaires payants cibles. [Activez des expériences en masse](create-activation.md) sur plusieurs canaux publicitaires payants dans un seul et même tableau d’activation. Ensuite, [gérez vos activations](manage-activations.md) pour afficher le statut et les détails de chaque expérience activée.

>[!VIDEO](https://video.tv.adobe.com/v/3503538?learn=on)

### Activer des expériences approuvées à partir du contenu

Sélectionnez une ou plusieurs expériences approuvées et publiées à partir du [!DNL Content] ou commencez à partir de la page de destination d’[!DNL Activate]. Contrairement aux versions précédentes d’[!DNL Activate], un seul tableau d’activation peut inclure des expériences pour plusieurs canaux publicitaires payants à la fois, organisés par format et canal publicitaire.

>[!NOTE]
>
>[!DNL Content] appelle une destination, telle que Meta ou LinkedIn, un **canal**. [!DNL Activate] appelle la même destination une **plateforme** (par exemple, dans **[!UICONTROL Configuration de la plateforme]**). Les deux termes font référence à la même chose.

### Configurer des détails de configuration de la publicité et de la plateforme

Chaque ligne du tableau d’activation représente une publicité. Les ressources de création, les titres et la copie du corps approuvés sont verrouillés, car ils ont déjà été révisés et approuvés. Vous pouvez modifier les champs restants, tels que le texte d’appel à l’action, l’URL de destination et les détails de configuration de la plateforme comme le compte publicitaire, la campagne et l’ensemble de publicités. Modifiez les champs d’une ligne à la fois ou sélectionnez plusieurs lignes pour modifier des champs partagés en masse.

### Réviser et publier vos expériences sur leurs canaux publicitaires

Vérifiez que chaque ligne indique [!UICONTROL Prêt pour activation]. [!DNL Activate] signale les champs manquants ou non valides, les appels à l’action incompatibles et duplique les identifiants de tracking comme [!UICONTROL Attention requise]. Lorsque chaque ligne est prête, cliquez sur **[!UICONTROL Envoyer à la plateforme]** pour publier toutes les publicités du tableau. [!DNL Activate] indique le statut de chaque publicité en temps quasi réel. Les publicités publiées avec succès incluent un lien profond vers la publicité dans le gestionnaire de publicités natif de la plateforme de destination. Les publicités ayant échoué renvoient un message d’erreur et peuvent faire l’objet d’une nouvelle tentative.
