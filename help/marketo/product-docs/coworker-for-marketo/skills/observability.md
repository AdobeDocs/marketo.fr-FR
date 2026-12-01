---
description: Découvrez comment la compétence d’observabilité Collègue répond à des questions en langage simple sur les listes, les personnes, les e-mails, les campagnes et l’activité de synchronisation CRM dans Marketo Engage.
title: Observability
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
source-git-commit: 0785c266cefb455e6ae0d78426837de97bd552fc
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 1%
---
# Observability {#observability}

Posez des questions en langage clair pour comprendre l’activité dans votre environnement Marketo Engage, par exemple, ce qui a changé le champ d’une personne, pourquoi une campagne a agi ou non, comment une personne a rejoint une liste, si un e-mail a été diffusé ou ce qui est prévu d’exécuter.

## À propos de la compétence observabilité {#about-the-observability-skill}

La compétence d’observabilité est disponible à partir du rail de conversation des collègues sur une page Marketo. Il sélectionne une recette de compétence correspondante et exécute cette recette une fois. La recette lit les données Marketo par le biais de `marketo-mcp` outils, gère la pagination et le comptage, et renvoie un résultat compact à expliquer par l’agent.

Les réponses identifient les causes à partir de l’enregistrement de l’activité, par exemple une campagne, une source telle qu’un import, une API, une synchronisation CRM ou un formulaire, un utilisateur Marketo ou une raison enregistrée. L&#39;habileté ne devine pas. Sous **Réponse**, chaque réponse indique l&#39;étape de compétence, la commande et les appels d&#39;outils utilisés.

## Éléments à noter {#things-to-note}

- **Lecture seule :** La compétence lit et explique les données ; elle ne modifie pas les données Marketo.
- **Historique des activités :** Marketo conserve l’activité pendant environ 90 jours. Les modifications plus anciennes peuvent ne pas être visibles ; la réponse l’indique lorsque la fenêtre temporelle est importante.
- **Fuseau horaire :** fois dans les réponses sont en UTC. Le rail de conversation peut les afficher dans votre fuseau horaire local.
- **Temps de réponse :** La plupart des réponses prennent quelques secondes de temps d&#39;outil. Les ajouts et suppressions de listes par semaine peuvent prendre environ 20 secondes.

## Éléments sur lesquels vous pouvez enquêter {#what-you-can-investigate}

| Zone | Questions que vous pouvez poser | Exemple du résultat |
| --- | --- | --- |
| **Listes** | L’existence ou non d’une liste statique, les listes créées au cours d’une période, les détails de la liste et le nombre de membres, les personnes figurant sur une liste, les ajouts et suppressions au fil du temps et la manière dont les personnes ont été ajoutées. | Un nombre de membres, un tableau hebdomadaire des ajouts/suppressions ou des ajouts regroupés par campagne, importation et API. |
| **Personnes** | Qui ou quoi a modifié un champ ? Pourquoi une note a-t-elle changé ? Comment une personne a-t-elle été créée ou ajoutée à une liste ? Quel est le statut de désabonnement et d’e-mail non valide ? Si un remplissage de formulaire a été traité ? Qui a supprimé des personnes ? | Action de campagne et de flux qui a modifié un champ, avec l’heure et la source. |
| **E-Mails** | Si un e-mail a été envoyé à une personne, remis ou retourné, pourquoi il a été retourné et pourquoi il a été envoyé plus d’une fois. | Détails de la diffusion ou du bounce et, le cas échéant, le motif de rejet enregistré. |
| **Campagnes** | Pourquoi une campagne a agi ou a ignoré une personne ; quel déclencheur a déclenché ; règles de campagne et critères non satisfaits ; dernière étape de flux atteinte ; durée de la campagne nécessaire à l’action ; ce qui se passe après une étape d’attente ; et exécutions planifiées. | Pourquoi une personne correspond-elle à un déclencheur sans s’exécuter à nouveau (une règle de qualification, par exemple) ? |
| **Synchronisation CRM** | Si l’intégration de Salesforce crée toujours des utilisateurs et quand la dernière personne est arrivée. | Indique si une personne a été créée, la date de la dernière arrivée et les résultats regroupés par Source de lead. |
| **Imports, API et intégrations** | Échecs des Webhook lors d’une fenêtre temporelle, y compris les erreurs et les campagnes associées. | Échecs regroupés par erreur et campagne, ou confirmation qu&#39;aucun échec n&#39;a été trouvé dans la période demandée. |

## Utilisation {#how-to-use}

1. Dans Marketo Engage, cliquez sur l’icône **Coworker** pour accéder au rail de conversation de Coworker.

   ![](assets/observability-1.png)

1. Posez une question en langage simple. Incluez le nom ou l’ID exact de la personne, de la campagne, de la liste ou de l’e-mail lorsque vous le pouvez.

1. Consultez la réponse et ses **détails sur la manière dont elle a été traitée** pour voir l’étape de compétence, la commande et les appels d’outil.

1. Renseignez-vous si vous avez besoin de plus de détails. Les réponses peuvent fournir des informations connexes, telles que les étapes de flux d’une campagne.

>[!TIP]
>
>Invites marquées **(Ouvrir la liste en premier)** utilisez la liste ouverte en regard du chat. Ouvrez la liste correspondante avant de poser la question.

## Exemples de prompts {#example-prompts}

Remplacez le texte entre crochets par vos propres valeurs. Dans la mesure du possible, utilisez des noms, identifiants, champs et fenêtres temporelles exacts.

### Listes {#lists}

- Existe-t-il une liste statique appelée « [list name] » ?
- Quelles listes statiques ont été créées en [mois] ?
- Ouvrez la liste [list ID] dans Marketo.
- Montrez-moi cette liste. **(Ouvrez la liste en premier.)**
- Combien de personnes figurent sur cette liste ? **(Ouvrez la liste en premier.)**
- Qui est sur cette liste ? **(Ouvrez la liste en premier.)**
- Qui a été ajouté ou supprimé de cette liste depuis [date], par semaine ? **(Ouvrez la liste en premier.)**
- Comment les personnes sont-elles entrées dans cette liste : quelles campagnes, importations ou appels d’API les ont-elles ajoutées ? **(Ouvrez la liste en premier.)**

### Personnes {#people}

- Qui a modifié le champ [1&rbrace; pour l’adresse électronique [3&rbrace; et quelle en était la source ?]]
- Pourquoi le score du prospect de [l&#39;adresse e-mail] a-t-il augmenté de [nombre] ?
- Quel système a modifié le dernier [champ] pour [l&#39;adresse e-mail] : une synchronisation CRM, une importation, un formulaire ou l&#39;API ?
- Comment l&#39;[adresse e-mail] a-t-elle été créée : par un formulaire, une importation, l&#39;API ou une synchronisation CRM ?
- Pourquoi [l&#39;adresse e-mail] a-t-elle été ajoutée à la liste [nom de la liste] ?
- La personne [ID de personne] est-elle désabonnée ou l’adresse e-mail marquée comme non valide ?
- Le remplissage du formulaire de [adresse e-mail] a-t-il été traité ? Quelle campagne a-t-elle déclenchée ?
- Qui a supprimé des personnes au cours des 90 derniers jours, et quand ?

### E-mails {#emails}

- L’e-mail « [nom de l’e-mail] » a-t-il été envoyé à la personne [ID de personne] et a-t-il été remis ou a-t-il été retourné ?
- Pourquoi la personne [ID de personne] a-t-elle reçu l’e-mail « [nom de l’e-mail] » [numéro] fois le [date] ?
- Pourquoi l’e-mail « [nom de l’e-mail] » envoyé à la personne [ID de la personne] a-t-il été retourné ?

>[!TIP]
>
>Si le nom de l’e-mail utilise le format Marketo `Program.Email`, il se peut que la personne doive réessayer en utilisant son propre nom ou son propre ID, ou vous demander de choisir parmi les e-mails correspondants. Fournir l’ID d’e-mail à l’avance peut éviter cette ambiguïté.

### Campagnes {#campaigns}

- Pourquoi « [nom de la campagne] » a-t-il agi sur [adresse électronique] ? Quel déclencheur a été déclenché ?
- Pourquoi « [nom de la campagne] » n’a-t-il pas agi sur [adresse e-mail] lorsqu’ils ont [action] la deuxième fois ?
- Pourquoi [l’e-mail A] s’est-il qualifié pour « [nom de campagne] », mais pas [l’e-mail B] ?
- Quelles sont les règles pour « [nom de campagne] » et lesquelles [adresse e-mail] ne répond-elle pas ?
- Pourquoi « [nom de campagne] » a-t-il ignoré [adresse électronique] la deuxième fois ? Était-ce la règle de qualification ou les limites de communication ?
- Quelle étape de « [nom de campagne] » [adresse e-mail] a-t-elle atteinte pour la dernière fois et quand ?
- Combien de temps après que [adresse e-mail] a rempli le formulaire « [nom de campagne] » a-t-il agi sur eux ?
- L’étape suivante pour [adresse e-mail] dans « [nom de campagne] » est-elle une attente et quand doit-elle se terminer ?
- Chaque campagne par lots planifiée pour aujourd’hui s’est-elle exécutée ?
- Quelles campagnes sont planifiées pour s’exécuter au cours des 7 prochains jours ?

### Synchronisation CRM, imports et intégrations {#crm-sync-imports-and-integrations}

- Notre intégration Salesforce crée-t-elle toujours de nouvelles personnes ? Quand est arrivé le dernier ?
- Quels webhooks ont échoué au cours des [dernières ] heures, avec quelles erreurs et dans quelles campagnes ?

## Obtenir de meilleures réponses {#get-better-answers}

- **Nommez la personne et la campagne.** Utilisez l’adresse e-mail ou l’ID de la personne ainsi que le nom exact de la campagne. Cela permet à la question de fonctionner dans une nouvelle conversation à partir de n’importe quelle page.
- **Spécifiez le champ ou la fenêtre temporelle.** Par exemple, demandez « `Lead Status` », « depuis le 7 août » ou « les 90 derniers jours ».
- **Demandez la cause.** Des questions telles que « pourquoi » et « quel système » permettent d’identifier la source enregistrée dans l’activité.
- **Suivre les informations proposées.** Si la réponse propose des informations connexes, telles que les étapes de flux de la campagne, demandez-les.
- **Cochez les notes « Modifications après ».** Certaines réponses changent après une date connue, par exemple lorsqu’une étape d’attente se termine.
