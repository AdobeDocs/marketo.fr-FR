---
description: Découvrez comment Surface Insights vous permet de poser des questions en langage clair à Coworker sur les rapports, les analyses, l’utilisation des ressources et l’intégrité de la délivrabilité de Marketo Engage.
title: Informations sur la surface
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 93860bbe8ed1d8396c0d97692fe45609932cc060
workflow-type: tm+mt
source-wordcount: '1250'
ht-degree: 2%
---
# Informations sur la surface {#surface-insights}

Surface Insights vous permet de poser des questions sur vos données Marketo Engage dans le langage courant via Coworker. Utilisez-le pour explorer les rapports et les analyses, étudier l’utilisation des ressources et des campagnes, et résumer les résultats sans créer manuellement un rapport ou effectuer une recherche dans Marketo.

>[!NOTE]
>
>Surface Insights est en lecture seule : il analyse et résume les données, mais ne modifie pas les prospects, les programmes, les campagnes ou les ressources. Les résultats sont limités aux espaces de travail auxquels vous pouvez accéder et les données des rapports sont actualisées quotidiennement.

## Avant de commencer {#before-you-begin}

Assurez-vous que :

- Les informations de surface sont activées pour votre abonnement Marketo Engage.
- Vous êtes connecté à l’abonnement Marketo Engage sur lequel vous souhaitez effectuer une requête. Un collègue doit pouvoir vérifier votre session.
- Vous avez accès aux espaces de travail dont vous souhaitez analyser les données.

La disponibilité et les fonctionnalités activées peuvent varier selon l’abonnement. Si Surface Insights ou une fonctionnalité spécifique n’est pas disponible, contactez votre administrateur Marketo ou l’assistance d’Adobe.

## Comment y accéder {#how-to-access}

1. Dans **Mon Marketo**, sélectionnez la mosaïque **CX Enterprise Coworker pour Marketo Engage**.

1. Dans le groupe de discussion des collègues, posez votre question en langage clair. Incluez une période lorsque cela importe (par exemple, « 90 derniers jours » ou « 1er trimestre 2026 »).

1. Pour appeler explicitement les insights de surface, saisissez `/surface-insights`.

1. Examinez la réponse, qui peut inclure un tableau ou un graphique. Posez une question de suivi pour affiner ou étendre l’analyse (par exemple, « Afficher uniquement les programmes de webinaire maintenant » ou « Ventiler cela par mois »).

## Ce que vous pouvez demander {#what-you-can-ask}

Surface Insights comprend plusieurs types de questions. Les fonctionnalités disponibles dépendent de votre abonnement.

### Rapports et analyses {#reporting-and-analytics}

Renseignez-vous sur les performances et la délivrabilité des e-mails, les programmes, les canaux, le chiffre d’affaires et votre base de données principale. Par exemple :

- « Les 10 premiers e-mails par taux de clic pour ouverture au cours des 90 derniers jours. »
- « Comparez les taux de succès sur l’ensemble des canaux cette année. »
- « Afficher le coût par succès pour les programmes de webinaire. »
- « Quels programmes ont le plus influencé le pipeline ? »
- « Résumer ma base de données de leads : commercialisable, désinscrit ou non valide. »
- « Nouveaux prospects mensuels au cours des 12 derniers mois. »

### Recherche de ressources et de campagnes {#asset-and-campaign-search}

Recherchez l’emplacement où les campagnes intelligentes, les champs, les e-mails, les pages de destination, les formulaires et les fragments de code sont utilisés, ou interrogez-vous sur leur contenu. Cette fonctionnalité est activée séparément pour chaque abonnement. Si les questions sur les ressources ne fonctionnent pas, demandez à votre administrateur Marketo ou à l’assistance Adobe si la recherche de ressources et de campagnes est activée.

Exemples de questions :

- « Quelles campagnes intelligentes déclencher lorsque vous remplissez le formulaire « Nous contacter » ? »
- « Quelles campagnes changent le statut du lead dans leur flux ? »
- « Où le score du prospect du champ est-il utilisé ? »
- « Quels emails avons-nous créés cette semaine ? »
- « Quelles pages de destination mentionnent toujours un ancien domaine ? »

### Questions personnalisées {#custom-questions}

Si un rapport préparé ne répond pas à votre question, Coworker peut créer une analyse à partir de vos données. Chaque analyse est vérifiée avant son exécution et les résultats proviennent de requêtes en lecture seule et validées.

Par exemple : « Quel pourcentage de prospects provenant de webinaires payants au premier trimestre a atteint MQL dans les 90 jours ? »

### Contrôles d’intégrité de la délivrabilité {#deliverability-health-checks}

Demandez un contrôle de l’intégrité de la délivrabilité pour recevoir un verdict sur l’intégrité des envois récents. Les seuils documentés sont les suivants :

| Mesure | Seuil de verdict |
| --- | --- |
| Taux de rebond définitif | **Échec** à 2 % ou plus |
| Taux de plaintes pour spam | **Échec** à 0,1 % ou plus |
| Taux de désinscription | **Avertissement** à 0,5 % ou plus |
| Taux de diffusion | **Avertissement** inférieur à 95 % |

Par exemple, demandez : « Exécuter un contrôle de l’intégrité de la délivrabilité au cours des 30 derniers jours ».

## Obtenir des réponses plus utiles {#get-more-useful-answers}

- **Spécifiez une période.** « 30 derniers jours » ou « 1er trimestre 2026 » est plus clair que « récemment ».
- **Nommez l&#39;élément que vous voulez dire.** Incluez l’e-mail, le programme, le canal ou le nom de la campagne lorsque vous le connaissez.
- **Demandez un décompte lorsque les résultats peuvent être volumineux.** Par exemple : « Combien de campagnes de déclenchement actives utilisent La personne est créée ? »
- **Utilisez des noms provenant de l&#39;interface de Marketo.** Un collègue comprend à la fois « Personne » et « Lead » dans les noms de campagne et de champ.
- **Vérifier l’actualisation des données.** Les données sont actualisées quotidiennement, de sorte que l’activité d’aujourd’hui peut ne pas encore apparaître.
- **Restreindre les questions à l&#39;accès à votre espace de travail.** Si vous ne pouvez pas accéder à tous les espaces de travail actifs, demandez des informations sur un espace de travail auquel vous pouvez accéder plutôt que de demander un rapport couvrant l’ensemble des espaces de travail.

## Accès aux données et limitations {#data-access-and-limitations}

### Accès à Workspace {#workspace-access}

Les résultats incluent uniquement les données des espaces de travail auxquels vous pouvez accéder. Certains rapports couvrent tous les espaces de travail et ne sont disponibles que pour les utilisateurs qui peuvent accéder à chaque espace de travail actif. Si vous n’avez pas accès à tous les espaces de travail, posez une question plus précise pour nommer un espace de travail auquel vous pouvez accéder, ou demandez à un administrateur d’exécuter le rapport.

### Actualisation des données et dates {#data-freshness-and-dates}

- Les résultats reflètent l’actualisation quotidienne la plus récente ; l’activité à partir d’aujourd’hui peut ne pas encore apparaître.
- Les filtres de date de création sont fiables. Les filtres de date mis à jour peuvent être inexacts pour certains types de ressources, y compris les pages de destination et les fragments de code. Pour des questions telles que « créé cette semaine », utilisez un filtre de date de création.
- Les recherches dans Campaign ne filtrent pas selon les modifications récentes. Demandez plutôt des campagnes créées après une date spécifiée.

### Recherche de contenu de ressource {#asset-content-search}

La recherche de texte dans les ressources couvre le contenu de la page de destination. Il ne recherche pas les corps ou les objets des e-mails, et ne trouve pas les jetons de personnalisation. Pour trouver l’utilisation des jetons, demandez à quelles ressources ils correspondent.

Si un collègue indique que les données de ressources ne sont pas encore disponibles, il se peut que les données de ressources de votre abonnement soient toujours en cours de chargement. Réessayez ultérieurement ou contactez l’assistance Adobe.

## Dépannage {#troubleshooting}

| Ce que vous voyez | Solution |
| --- | --- |
| Selon un collègue, les outils de création de rapports sont désactivés dans cet environnement. | Les informations de surface peuvent ne pas être activées pour votre abonnement. Contactez votre administrateur Marketo ou l’assistance Adobe. |
| Un collègue ne peut pas vérifier votre accès à l’abonnement. | Déconnectez-vous de Marketo Engage, reconnectez-vous, puis réessayez. Si le problème persiste, contactez l’assistance Adobe. |
| « Vous n’avez pas accès à l’espace de travail X. » | Demandez à propos d’un espace de travail auquel vous pouvez accéder ou demandez à votre administrateur l’accès nécessaire. |
| « Ce rapport n’est pas encore disponible avec un accès à l’étendue de l’espace de travail. » | Le rapport couvre tous les espaces de travail et nécessite l’accès à chaque espace de travail actif. Posez une question plus précise ou demandez à un administrateur de l’exécuter. |
| « Les données demandées ne sont pas disponibles » ou « L’accès aux données demandées est limité. » | Il se peut que les données ne soient pas disponibles pour votre abonnement. Essayez une autre période ou contactez l’assistance Adobe. |
| « Les données de rapport sont temporairement indisponibles. » | Réessayez dans quelques minutes. |
| Les questions sur les ressources renvoient la valeur « La recherche de ressources n’est pas activée pour cet abonnement ». | Demandez à votre administrateur ou à l’assistance Adobe d’activer la recherche de ressources et de campagnes. |
| Des résultats différents de ce que vous attendiez. | Vérifiez la période et l’espace de travail, confirmez que les données ont été actualisées et comparez-les au même rapport dans Marketo Engage. Si la différence persiste, contactez l’assistance Adobe pour poser votre question et connaître l’heure approximative. |

## Exemples de questions {#example-questions}

Utilisez ces invites comme point de départ. Remplacez les dates et les noms par des valeurs pertinentes pour votre abonnement Marketo Engage.

### Performances et délivrabilité des e-mails {#email-performance-and-deliverability}

- « Affichez l’intégrité de vos e-mails des 90 derniers jours. »
- « Les 10 premiers e-mails par taux de clic pour ouverture au cours des 90 derniers jours. »
- « Exécutez un contrôle d’intégrité de la délivrabilité au cours des 30 derniers jours. »
- « Afficher les taux de rebond et de plainte par domaine de destinataire. »
- « Combien de prospects n’ont pas été engagés en 180 jours ? »

### Programmes, canaux et chiffre d’affaires {#programs-channels-and-revenue}

- « Quels programmes ont obtenu le plus de leads au cours de l&#39;année écoulée ? »
- « Comparez les taux de succès sur l’ensemble des canaux cette année. »
- « Afficher le coût par succès pour les programmes de webinaire. »
- « Quels programmes ont le plus influencé le pipeline ? »

### Base de données du lead {#lead-database}

- « Résumer ma base de données de leads : commercialisable, désinscrit ou non valide. »
- « D&#39;où viennent mes pistes ? »
- « Quelles sources ont les pires taux d’e-mails non valides ? »
- « Nouveaux prospects mensuels au cours des 12 derniers mois. »

### Gouvernance des campagnes, des champs et des ressources {#campaign-field-and-asset-governance}

- « Quelles campagnes intelligentes déclencher lorsque vous remplissez le formulaire « Nous contacter » ? »
- « Quelles campagnes changent le statut du lead dans leur flux ? »
- « Où le score du prospect du champ est-il utilisé ? »
- « Quels emails avons-nous créés cette semaine ? »
- « Quelles pages de destination mentionnent toujours un ancien domaine ? »
