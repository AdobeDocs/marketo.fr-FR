---
description: Découvrez comment la migration d’AWS affecte votre abonnement à Marketo Engage, notamment le planning, l’impact attendu sur le service et les étapes de préparation recommandées.
title: Migration d’AWS
feature: Getting Started
exl-id: a4bb6c23-ec63-43ec-9fbe-b1cb3928f233
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
source-git-commit: 3d6924894c5de2b13e55051eb7cb8a7544304e8a
workflow-type: tm+mt
source-wordcount: '1459'
ht-degree: 5%
---
# Migration d’AWS {#aws-migration}

Au cours des prochains mois, tous les abonnements Marketo Engage seront migrés d’un centre de données privé vers le cloud public d’AWS afin d’améliorer la fiabilité, l’évolutivité et la vitesse.

Vous recevrez un e-mail ainsi qu’une notification in-app environ 30 jours avant [votre migration](#identify). Utilisez ce guide pour vous préparer.

## Actions recommandées {#actions}

Pendant la période de migration, tous les services Marketo Engage ne seront pas disponibles. Nous vous recommandons de prendre les mesures suivantes pour atténuer tout impact sur votre entreprise.

* **Évitez de créer ou de mettre à jour des prospects/personnes** ou d’exécuter des processus qui modifient les enregistrements de personne.

* **Ne déclenchez pas de processus de suivi**, car toutes les campagnes planifiées seront suspendues.

* **Désactivez temporairement les intégrations** qui envoient ou reçoivent des données vers ou depuis Marketo Engage.

* **Évitez d&#39;exécuter** des importations ou des exportations de données, ou toute campagne majeure de génération de leads/personnes.

* **Vérifiez et mettez à jour les places sur la liste autorisée IP** pour la connexion, l’accès à l’API, l’envoi d’e-mails, le tracking web et les intégrations (telles que la synchronisation CRM et les Webhooks).

* **Ajoutez de nouvelles adresses IP** et conservez vos adresses IP actuelles en l’état. Consultez le tableau [ci-dessous](#ip-addresses) pour connaître les adresses IP à ajouter.

## Impacts attendus sur le service {#impacts}

Les impacts ci-dessous ne nécessitent aucune action de votre part.

* **Les intégrations CRM et les services LaunchPoint** seront désactivés, mais devraient reprendre automatiquement par la suite.
* **Les pages de destination, les formulaires et la collecte de données** ne seront pas disponibles et un message de maintenance s’affichera (voir ci-dessous).

  ![Message que vos clients voient lorsqu’ils accèdent à vos pages de destination Marketo Engage pendant le temps d’arrêt](assets/maintenance-in-progress.png)

>[!IMPORTANT]
>
>Si vous utilisez des [formulaires externes](/help/marketo/product-docs/demand-generation/forms/form-actions/embed-a-form-on-your-website.md){target="_blank"} et souhaitez éviter de perdre les données d’envoi de formulaire collectées alors que Marketo Engage n’est pas disponible pendant votre période de migration, contactez [l’assistance d’Adobe](https://experienceleague.adobe.com/fr/support){target="_blank"} **au moins deux jours ouvrables** à l’avance et fournissez l’ID de formulaire et l’ID de Munchkin de votre abonnement.

## Identifier votre datacenter/pod {#identify}

Avant de passer en revue le planning ci-dessous, [découvrez comment identifier](/help/marketo/getting-started/things-to-know/system-status-notifications.md#identify){target="_blank"} le centre de données et le pod/serveur où se trouve votre abonnement.

## Planning {#schedule}

De nouvelles dates et informations sur le datacenter/pod sont régulièrement ajoutées ou modifiées. Surveillez donc ce planning pour les mises à jour. Vous n’avez pas la possibilité de vous exclure ou de demander le déplacement de votre migration vers une autre date.

Si, pour une raison quelconque, une migration échoue, vous en serez informé et Adobe la replanifiera.

+++calendrier 2026

### Juillet 2026 {#july-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Centre de données/pod</th>
   <th style="width:25%">Heure</th>
   <th style="width:25%">Statut</th>
  </tr>
  <tr>
   <td>8 juillet 2026</td>
   <td>AB69<br>
   AB64</td>
   <td>17 h (HAP)<br>
   18 h (HAP)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
   <td>9 juillet 2026</td>
   <td>AB70</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>11 juillet 2026</td>
   <td>AB46</td>
   <td>10 h (heure du Pacifique)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>13 Juillet 2026</td>
   <td>NLD101</td>
   <td>10 h (heure du Pacifique)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>15 juillet 2026</td>
   <td>NLD102<br>
   NLD104</td>
   <td>10 h (heure du Pacifique)<br>
   11 h (heure du Pacifique)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
   <td>17 juillet 2026</td>
   <td>NLD103<br>
   NLD105</td>
   <td>10 h (heure du Pacifique)<br>
   11 h (heure du Pacifique)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
   <td>21 juillet 2026</td>
   <td>AB54</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>23 juillet 2026</td>
   <td>AB48</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>31 juillet 2026</td>
   <td>AB43</td>
   <td>15 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  </tbody>
</table>

### Août 2026 {#aug-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Centre de données/pod</th>
   <th style="width:25%">Heure</th>
   <th style="width:25%">Statut</th>
  </tr>
  <tr>
   <td>12 Août 2026</td>
   <td>AB61<br>
   AB17</td>
   <td>15 h (HAP)<br>
   16 h (HAP)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
  <td>13 Août 2026</td>
   <td>AB68</td>
   <td>16 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>20 Août 2026</td>
   <td>AB42</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>26 Août 2026</td>
   <td><i>AB40</i><br>
   AB50</td>
   <td><i>17 h PDT</i><br>
   18 h (HAP)</td>
   <td><i>Reporté (date à déterminer)</i><br>
   Terminé</td>
  </tr>
  <tr>
   <td>28 Août 2026</td>
   <td><i>AB53</i><br>
   AB56</td>
   <td><i>15 h PDT</i><br>
   16 h (HAP)</td>
   <td><i>Reporté (date à déterminer)</i><br>
   Terminé</td>
  </tr>
  </tbody>
</table>

### Septembre 2026 {#sep-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Centre de données/pod</th>
   <th style="width:25%">Heure</th>
   <th style="width:25%">Statut</th>
  </tr>
  <tr>
   <td>8 septembre 2026</td>
   <td>AB01<br>
   AB02</td>
   <td>17 h (HAP)<br>
   18 h (HAP)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
   <td>10 septembre 2026</td>
   <td>AB03</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>15 septembre 2026</td>
   <td>AB05</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>17 septembre 2026</td>
   <td>AB07</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>22 septembre 2026</td>
   <td>AB09</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>25 septembre 2026</td>
   <td><i>AB10</i><br>
   AB11</td>
   <td><i>16 h PDT</i><br>
   17 h (HAP)</td>
   <td><i>Reporté (date à déterminer)</i><br>
   Terminé</td>
  </tr>
  <tr>
   <td>29 septembre 2026</td>
   <td><i>AB14</i></td>
   <td><i>18 h (HAP)</i></td>
   <td><i>Reporté (date à déterminer)</i></td>
  </tr>
  </tbody>
</table>

### Octobre 2026 {#oct-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Centre de données/pod</th>
   <th style="width:25%">Heure</th>
   <th style="width:25%">Statut</th>
  </tr>
  <tr>
   <td>1er octobre 2026</td>
   <td>AB16</td>
   <td>18 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>9 Octobre 2026</td>
   <td>AB19<br>
   AB22</td>
   <td>16 h (HAP)<br>
   17 h (HAP)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
   <td>16 Octobre 2026</td>
   <td>AB23</td>
   <td>16 h (HAP)</td>
   <td>Terminé</td>
  </tr>
   <tr>
   <td>21 Octobre 2026</td>
   <td>AB38</td>
   <td>17 h (HAP)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>22 Octobre 2026</td>
   <td>AB51<br>
   AB52</td>
   <td>17 h (HAP)<br>
   18 h (HAP)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  <tr>
   <td>28 Octobre 2026</td>
   <td>AB15<br>
   AB25</td>
   <td>17 h (HAP)<br>
   18 h (HAP)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  </tbody>
</table>

### Novembre 2026 {#nov-26}

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Centre de données/pod</th>
   <th style="width:25%">Heure</th>
   <th style="width:25%">Statut</th>
  </tr>
  <tr>
   <td>6 novembre 2026</td>
   <td>AB18</td>
   <td>16 h (heure du Pacifique)</td>
   <td>Terminé</td>
  </tr>
  <tr>
   <td>18 Novembre 2026</td>
   <td><i>SJ14</i></td>
   <td><i>17 h (heure du Pacifique)</i></td>
   <td><i>Reporté (date à déterminer)</i></td>
  </tr>
  <tr>
   <td>20 Novembre 2026</td>
   <td>AB44<br>
   SJ38</td>
   <td>17 h (heure du Pacifique)<br>
   18 h (heure du Pacifique)</td>
   <td>Terminé<br>
   Terminé</td>
  </tr>
  </tbody>
</table>

+++

<table>
 <tbody>
  <tr>
   <th style="width:25%">Date</th>
   <th style="width:25%">Centre de données/pod</th>
   <th style="width:25%">Heure</th>
   <th style="width:25%">Statut</th>
  </tr>
  <tr>
   <td>14 janvier 2027</td>
   <td>SJ01<br>
   ABQ</td>
   <td>16 h (heure du Pacifique)<br>
   17 h (heure du Pacifique)</td>
   <td>Prévu<br>
   Selon le calendrier</td>
  </tr>
  <tr>
   <td>20 janvier 2027</td>
   <td>AB04<br>
   SJ19</td>
   <td>16 h (heure du Pacifique)<br>
   17 h (heure du Pacifique)</td>
   <td>Prévu<br>
   Selon le calendrier</td>
  </tr>
  <tr>
   <td>22 janvier 2027</td>
   <td>SJ27<br>
   AB21</td>
   <td>16 h (heure du Pacifique)<br>
   17 h (heure du Pacifique)</td>
   <td>Prévu<br>
   Selon le calendrier</td>
  </tr>
  <tr>
   <td>27 janvier 2027</td>
   <td>SJ03<br>
   AB12</td>
   <td>16 h (heure du Pacifique)<br>
   17 h (heure du Pacifique)</td>
   <td>Prévu<br>
   Selon le calendrier</td>
  </tr>
  <tr>
   <td>29 janvier 2027</td>
   <td>SJ39<br>
   SJ29</td>
   <td>16 h (heure du Pacifique)<br>
   17 h (heure du Pacifique)</td>
   <td>Prévu<br>
   Selon le calendrier</td>
  </tr>
  </tbody>
</table>

## Adresses IP à ajouter {#ip-addresses}

Si votre entreprise utilise une liste autorisée IP, un pare-feu, une liste de contrôle d’accès, un groupe de sécurité ou tout autre serveur ou service tiers configuré pour accepter les connexions à partir de Marketo Engage, contactez votre service informatique pour ajouter les adresses IP répertoriées dans le tableau ci-dessous pour votre centre de données.

<table>
<tbody>
<tr>
  <th style="width:25%">Centre de données</th>
  <th style="width:75%">Adresses IP</th>
</tr>
<tr>
  <td>AB</td>
  <td>54.160.246.246<br>
  54.237.141.197<br>
  52.20.211.99</td>
</tr>
<tr>
  <td>NLD</td>
  <td>34.247.24.245<br>
18.200.201.81<br>
54.220.138.65</td>
</tr>
<tr>
  <td>SJ</td>
  <td>54.212.167.17<br>
35.165.244.220<br>
44.235.171.179</td>
</tr>
</tbody>
</table>

## Mises à jour et assistance {#support}

Pour obtenir les dernières informations, mettez un signet sur cette page.

Pour les mises à jour de statut, vous pouvez [vous abonner pour les recevoir](https://experienceleague.adobe.com/fr/docs/marketo/using/getting-started/things-to-know/system-status-notifications){target="_blank"} au début et à la fin de la migration. Vous pouvez également consulter [status.adobe.com](https://status.adobe.com/fr){target="_blank"} pendant votre période de migration.

Pour toute question, contactez l’assistance Adobe via le portail d’assistance d’Admin Console ou [Experience League](https://experienceleague.adobe.com/fr/support){target="_blank"}.

## Questions fréquentes {#faq}

**Où les données sont-elles stockées ?**

Toutes les données utilisateur de Marketo sont stockées sur Amazon Web Services (AWS). Marketo a migré son infrastructure depuis ses datacenters physiques vers la plateforme cloud de niveau entreprise d’AWS.

**Où les données personnelles sont-elles stockées ?**

Les données personnelles sont stockées dans Amazon Aurora, le service de base de données relationnelle entièrement géré d&#39;AWS. Aurora reproduit les données de six façons sur trois zones de disponibilité distinctes dans la région AWS afin de protéger les données personnelles contre les défaillances matérielles, la dégradation du stockage et les événements d&#39;infrastructure localisés.

**À qui appartient l&#39;environnement de stockage ?**

L’infrastructure de stockage est détenue et exploitée par Amazon Web Services (AWS). Adobe (Marketo) fonctionne comme un client d’AWS selon un modèle de responsabilité partagée : AWS est responsable de la sécurité et de la disponibilité de l’infrastructure sous-jacente, tandis qu’Adobe est responsable de la sécurité des données et des applications qu’il contient.

**Quels sont les détails complets sur la production, les emplacements de sauvegarde/reprise après sinistre et la technologie de stockage ?**

Marketo utilise Amazon Aurora, un moteur de base de données relationnelle natif dans le cloud entièrement géré par AWS, comme principale technologie de base de données. Aurora découple le calcul et le stockage, répliquant automatiquement les données de six façons sur trois zones de disponibilité dans la région de production et exigeant un quorum de quatre copies pour confirmer toute opération d&#39;écriture.

Aurora effectue également des sauvegardes automatiques continues vers Amazon S3 en temps réel, permettant la récupération instantanée (PITR) à n’importe quelle seconde dans la fenêtre de conservation configurée.

Actuellement, le déploiement de Marketo Aurora fonctionne dans une seule région AWS, sans réplication inter-régions. Les données de production restent au sein de l&#39;infrastructure régionale désignée, et la reprise après sinistre est assurée par la redondance du stockage multi-AZ d&#39;Aurora et des sauvegardes continues plutôt que par le basculement géographique vers une région secondaire. Cela peut être évalué plus en détail à mesure que l’infrastructure AWS de Marketo se développe.

**Comment les désabonnements sont-ils gérés pendant les temps d&#39;arrêt ?**

Les désabonnements standard et de liste (clients de messagerie) sont toujours reçus et seront traités peu de temps après la migration.

**Existe-t-il d’autres solutions que la suspension des campagnes ?**

Oui. Si vous souhaitez empêcher les utilisateurs d’avancer sans perdre les données entrantes, tenez compte des options suivantes :

* Ajouter une étape de choix : au lieu de désactiver votre campagne, laissez-la active, mais ajoutez une [étape de flux d’attente](https://experienceleague.adobe.com/fr/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/wait/wait-overview){target="_blank"} ou une étape « Ne rien faire » immédiate tout en haut du flux. Définissez une [règle de choix](https://experienceleague.adobe.com/fr/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/use-add-choice-in-a-flow-step){target="_blank"} qui dirige vos personnes vers cet état en pause, puis mettez à jour les règles de choix lorsque vous êtes prêt.
* Supprimer du flux : si des personnes ont déjà rejoint la campagne, mais que vous devez arrêter leur progression, utilisez l’action [Supprimer du flux](https://experienceleague.adobe.com/fr/docs/marketo/using/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/remove-from-flow){target="_blank"} pour les extraire sans désactiver définitivement le déclencheur de la campagne.
* Alternative par lots : envisagez de convertir les campagnes de déclenchement en campagnes par lots si vous n’avez pas besoin de routage instantané ou de réponses et que vous souhaitez simplement traiter les personnes du jour au lendemain ou à des intervalles planifiés.
