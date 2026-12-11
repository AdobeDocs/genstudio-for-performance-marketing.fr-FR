---
name: polish-release-notes
description: 'Passe de polissage éditorial pour les notes de mise à jour d’Adobe GenStudio for Performance Marketing : permet d’affiner uniquement les sous-sections ### ajoutées récemment sous le bloc ## YYYY.MM {#latest} actuel dans help/user-guide/release-notes.md. Ton de rédacteur (avantage, énergie mais précision), 2-3 phrases par paragraphe, pas de procédure à suivre. Conserve les numéros courts et les liens vers les documents ExL.'---

# Notes de mise à jour de la version polonaise de GenStudio

**Fichier cible canonique :** [help/user-guide/release-notes.md](../../../help/user-guide/release-notes.md)

**Exemples :** [exemples.md](examples.md)

**Workflow de rédaction (amont) :** [generate-release-notes](../generate-release-notes/SKILL.md)

## Portée (obligatoire)

Polonais **uniquement** le contenu que l&#39;utilisateur identifie comme **nouvellement ajouté** ce tour :

- **Dans le fichier :** `###` sous-sections sous l’en-tête unique `## YYYY.MM {#latest}` dans `help/user-guide/release-notes.md`.
- **Ne modifiez pas** le titre de la page, le paragraphe d’introduction, le sujet principal ou tout texte sous **les notes de mise à jour antérieures** (blocs `+++` réductibles).
- **Ne modifiez pas** les `##` blocs mensuels précédents ou les `###` préexistants dans la même section `{#latest}`, sauf si l’utilisateur **le demande explicitement**.
- Si les `###` nouveaux ne sont pas clairs, **demandez** ou utilisez **git diff** / modifier le contexte avant de changer de prose.
- **Contenu collé :** ne polit le markdown que lorsque l’utilisateur ou l’utilisatrice confirme qu’il correspond à ces **mêmes** nouvelles sous-sections (ne traitez pas le collage sans rapport comme inclus dans la portée).

Conserver les différences **minimales** : le libellé et les sauts de paragraphe uniquement, sans refactorisation dynamique ailleurs dans le fichier.

## Voix et tonalité

- Écrivez en tant que **rédacteur** pour les notes de mise à jour des produits : **concis**, **scannable** et **dynamisé** autour de **nouvelle valeur**—dirigez avec des résultats et «qu’avez-vous à y gagner», utilisez des verbes forts et un langage clair.
- **Soyez précis :** aucune revendication au-delà de ce que la fonctionnalité offre ; répondez au ton Experience League/Adobe (confiant et clair, pas sensationnaliste).
- **Générez de l’excitation** avec des avantages et des deltas **spécifiques** (ce que les spécialistes marketing peuvent faire maintenant, quelle friction est supprimée), et non du battage publicitaire ou des superlatifs non corroborés.

## Règles de paragraphe

- Chaque paragraphe : **2-3 phrases**. **Ne jamais dépasser trois phrases** dans un paragraphe ; si vous en avez besoin, commencez un **nouveau paragraphe**.
- Facultatif : si un paragraphe s’exécute toujours plus de **~3 lignes** dans les documents rendus à une longueur de ligne standard, fractionnez davantage.

## Ne pas ajouter

- **Procédure à suivre** : étapes numérotées, « cliquez sur **[!UICONTROL ...]** puis... », procédures pas à pas complètes de l’interface utilisateur ou expressions du tutoriel. Les notes de mise à jour résument **ce qui a été livré** et **pourquoi cela compte**, pas les leçons pratiques.
- Contenu enfreignant les [Contenu interdit](../generate-release-notes/SKILL.md#prohibited-content) sur la compétence générée (pas de clés Jira, URL internes uniquement, wiki-as-proof, etc.).

## Supprimer pendant le polissage (planification des versions)

Les brouillons incluent parfois des **lignes en italique** (`_…_` ou `*…*`) à propos de la **disponibilité**, par exemple une version limitée, le timing du Summit, la disponibilité générale, un déploiement plus large ou Beta **windows**. Cette langue fait partie de la **gestion de versions**, et non des notes polies destinées aux clients de cette page.

- **Supprimez entièrement** ces **lignes italiques** ou **clauses italiques de fin** lorsque leur **objectif principal** est la planification ou le statut de déploiement (y compris **GA**, **version limitée**, **Summit** ou similaire).
- **Ne pas** supprimer les phrases ordinaires (non italiques) qui décrivent le comportement du produit, mais uniquement la copie de planification définie en **italiques** comme clause de non-responsabilité.
- **Conserver** le bloc **[!BADGE Beta]** lorsque la fonctionnalité est Beta ; le badge est le modèle pris en charge pour Beta, et non une ligne de planification italique distincte.
- Après la suppression, **resserrez la prose environnante** si un paragraphe commence ou se termine mal ; ne remplacez pas l’italique supprimé par de nouvelles phrases de planification, sauf si l’utilisateur le demande explicitement.

## Conserver (ne pas supprimer ni réécrire structurellement)

- `[!DNL …]`, `[!UICONTROL …]`, `[!BADGE …]` et autres codes courts ExL.
- Liens de documentation et modèles d’ancrage **relatifs** existants : `[phrase](/help/...)` sur le texte d’ancrage significatif.
- Le badge Beta bloque exactement comme utilisé dans les [exemples generate-release-notes](../generate-release-notes/examples.md).

## Liste de contrôle des workflows

1. [ ] Confirmez **quels** `###` sous `## … {#latest}` sont dans la portée (nouveau ce tour).
2. [ ] Pour chaque élément de la portée `###`, resserrez la copie par [règles de voix et de ton](#voice-and-tone) et [règles de paragraphe](#paragraph-rules).
3. [ ] Supprimez ou raccourcissez les **instructions pratiques** ; conservez **résultats utilisateur**.
4. [ ] Supprimez la planification et la disponibilité **italique (ou de style italique)** lignes par [Supprimez-les pendant le polissage (planification de la version)](#remove-during-polish-release-scheduling).
5. [ ] Vérifiez les liens et les codes courts toujours valides. Exécutez une analyse rapide pour rechercher les identifiants internes ou les modèles interdits par [contrôles de qualité](#quality-checks).

## Contrôles de qualité

- [ ] Seuls les **nouveaux** blocs `###` convenus sous `{#latest}` ont été modifiés ; les archives et les mois précédents n’ont pas été touchés.
- [ ] Aucun nouvel identifiant de style Jira, URL de wiki interne ou langue « voir le ticket ».
- [ ] Pas de **clause de non-responsabilité en italique pour la planification uniquement** (disponibilité générale, version limitée, déploiement au sommet, etc.) conserver les `{#latest}` sous-sections affinées ; celles-ci ont été supprimées par [Supprimer pendant l’affinage (planification des versions)](#remove-during-polish-release-scheduling) ; les blocs de badge Beta conviennent le cas échéant.
- [ ] Les paragraphes contiennent **2-3 phrases** chacune (trois phrases maximum par paragraphe).
- [ ] La copie reste **factuelle** et alignée sur la fonctionnalité décrite.

## Ressources supplémentaires

- [exemples.md](examples.md) — modèles avant/après.
- [generate-release-notes](../generate-release-notes/SKILL.md) — rédaction, archivage, badges Beta, liaison.
source-git-commit: ee2875f35035e23e2577adbde5f408702b77d233
workflow-type: tm+mt
source-wordcount: 680
ht-degree: 0%
---
