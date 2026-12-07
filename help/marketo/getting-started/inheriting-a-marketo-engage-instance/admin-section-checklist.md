---
description: Liste de contrôle d’administration d’instance héritée - Documents Marketo - Documentation du produit
title: Liste de contrôle d’administration d’instance héritée
feature: Getting Started
exl-id: 088f3ce9-bf3d-4323-9cde-c39fec06c20e
TQID: 'https://experienceleague.adobe.com/FCMSgPqv3eJh4Etqe3J7305tnfQbVrghY8nc2Im6Ww8'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: ea90ebee-5c84-42d9-8b21-006bdabc95a3
    internal-label: Reporting
  - id: 7bfc0dc0-0151-5cd6-9a7c-88bf3d0d493c
    internal-label: Getting Started
subfeature_v2:
  - id: a8c137b3-8aa5-433e-bdc9-0a216c2a11c1
    internal-label: Custom activities
  - id: c942e9f6-ed06-481a-abdd-1195363d1452
    internal-label: Dynamic Chat
  - id: e5d29014-8a81-4c0c-845b-2adc7a5d6258
    internal-label: Campaign Inspector
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
  - id: efc9a24a-a6a4-449d-a3e6-44f6c74dfd46
    internal-label: Adobe Identity Management
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
  - id: f7d2c504-7d5f-4a94-b77e-7fce7ef46c22
    internal-label: Audit trail
  - id: fc5c4f1e-5467-43ac-94e9-0acfa71c517d
    internal-label: Users and roles
  - id: fc9b09fe-b844-4544-887b-e420c3b82065
    internal-label: Webhooks
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: f3418961b6e4611317b38dcd54a76871e9f2560d
workflow-type: tm+mt
source-wordcount: '2030'
ht-degree: 4%
---
# Instance héritée : liste de contrôle de la section d’administration {#inherited-instance-admin-section-checklist}

Les listes de contrôle ci-dessous (les listes de contrôle suivantes mentionnées au bas de chaque article) ont été créées par Adobe Professional Services avec la contribution de Marketo Champions pour vous aider à vous mettre rapidement à niveau. Vous pouvez également [télécharger les listes de contrôle](/help/marketo/getting-started/inheriting-a-marketo-engage-instance/assets/adobe-marketo-engage-inherited-instance-admin-checklist.xlsx) et suivre votre progression.

>[!TIP]
>
>Si vous êtes un nouvel utilisateur ou une nouvelle utilisatrice de Marketo Engage et ne connaissez pas la plupart des termes, consultez le [Glossaire Marketo Engage](/help/marketo/getting-started/things-to-know/marketo-engage-glossary.md){target="_blank"}.

## Adobe Identity Management {#adobe-identity-management}

>[!NOTE]
>
>Cela s’applique uniquement aux abonnements Marketo Engage intégrés à [Adobe Identity Management System (IMS)](/help/marketo/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.md){target="_blank"}. Si votre abonnement n’a pas encore intégré Adobe IMS, poursuivez avec l’expérience [rôles et autorisations d’utilisateur hérités](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md){target="_blank"} dans Marketo Engage > Admin > Utilisateurs et rôles.

<table>
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Administrateur de produit d’abonnement et de Marketo Engage</td>
   <td><li>Votre abonnement Marketo Engage a-t-il déjà été migré vers <a href="/help/marketo/product-docs/administration/marketo-with-adobe-identity/adobe-identity-management-overview.md" target="_blank">Adobe IMS</a> ?
<br/> Si oui, votre rôle d’« administrateur système de Adobe Admin Console » vous a-t-il été accordé ? Si vous ne savez pas qui, dans votre organisation, dispose de privilèges d’administrateur dans la console, contactez l’<a href="https://helpx.adobe.com/fr/contact.html" target="_blank">Assistance clientèle d’Adobe</a>.</li>
<li>Avez-vous accepté l’invitation « Marketo Engage Product Admin » ? L’e-mail est envoyé lorsque le rôle est attribué dans le Adobe Admin Console.
<br/> Dans le cas contraire, recherchez l’<a href="/help/marketo/product-docs/administration/marketo-with-adobe-identity/admin-setup.md#initial-setup" target="_blank">e-mail de bienvenue</a> dans votre boîte de réception et acceptez l’invitation à activer votre Adobe ID.</li></td>
  </tr>
  <tr>
   <td>Profil produit</td>
   <td><li>Tous les utilisateurs appropriés sont-ils affectés au profil de produit Marketo Engage dans Adobe Admin Console ?
<br/> Dans le cas contraire, veillez à <a href="/help/marketo/product-docs/administration/users-and-roles/add-or-remove-a-user.md" target="_blank">ajouter et/ou supprimer des utilisateurs</a> des profils de produit Marketo Engage dans le Adobe Admin Console. Vous ne pouvez pas affecter les rôles des utilisateurs dans Marketo Engage &gt; Admin &gt; Utilisateurs et rôles s’ils sont ajoutés à un profil de produit.</li>
<p><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : si un utilisateur indésirable est ajouté à plusieurs profils de produit, vous devez le supprimer de tous les profils de produit. Sinon, ils auront toujours accès à Marketo Engage.</td>
  </tr>
  <tr>
   <td>API User Management</td>
   <td><li>Votre abonnement utilise-t-il des API User Management de Marketo ?
<br/> Si tel est le cas, vous devrez utiliser <a href="https://www.adobe.io/apis/experienceplatform/umapi-new.html" target="_blank">les API Adobe IMS</a> pour inviter, mettre à jour et supprimer des utilisateurs à l’avenir.</li>
<p><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : la « gestion des rôles » reste dans Marketo Engage et les API User Management de Marketo peuvent toujours être utilisées pour la gestion des rôles.</td>
  </tr>
 </tbody>
</table>

## Utilisateurs et rôles {#users-and-roles}

<table>
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Utilisateurs et utilisatrices</td>
   <td><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : si votre abonnement se trouve déjà dans Adobe IMS, passez à la révision de la gestion des utilisateurs dans Adobe Admin Console. Sinon, accédez à Admin &gt; Utilisateurs et rôles &gt; Utilisateurs dans Marketo Engage.
   <p>
   <li>Combien d’utilisateurs y a-t-il ?</li>
<li>Y a-t-il des utilisateurs qui doivent être <a href="/help/marketo/product-docs/administration/users-and-roles/add-or-remove-a-user.md#remove-a-user" target="_blank">supprimés</a> ?</li>
<li>Votre entreprise applique-t-elle des politiques concernant la suppression d’utilisateurs ?</li>
<li>Combien d’utilisateurs disposent de <a href="/help/marketo/product-docs/administration/users-and-roles/descriptions-of-role-permissions.md" target="_blank">autorisations d’administrateur</a> ?</li>
<li>L'un de ces utilisateurs doit-il être remplacé par <a href="/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md" target="_blank">autres rôles ?</a></li>
</td>
  </tr>
  <tr>
   <td>Rôles</td>
   <td><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : que vous utilisiez Marketo avec Adobe Identity ou non, passez en revue les autorisations des rôles dans Marketo Engage sous Admin &gt; Utilisateurs et rôles &gt; Rôles.
   <p><li>Combien y a-t-il de rôles ?</li>
<li>De quels <a href="/help/marketo/product-docs/administration/users-and-roles/descriptions-of-role-permissions.md" target="_blank">droits/accès</a> chaque rôle dispose-t-il ? Devrait-on en ajuster?</li>
<li>Combien d’utilisateurs y a-t-il par rôle ?</li>
<li>À quelle fréquence les utilisateurs <a href="/help/marketo/product-docs/administration/audit-trail/user-login-history.md" target="_blank">se connectent-ils</a> ?</li>
<li>Chaque utilisateur de l’API possède-t-il son <a href="/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md" target="_blank">propre rôle d’utilisateur</a> ? Si ce n’est pas le cas, envisagez de mettre en œuvre ceci pour faciliter le dépannage.</li>
<li>Vos rôles utilisateur et autorisations s’alignent-ils sur vos politiques de confidentialité des données d’entreprise pour assurer la conformité à la réglementation (par exemple, <a href="https://gdpr-info.eu/" target="_blank">RGPD</a>) ? Les politiques de confidentialité <a href="/help/marketo/product-docs/core-marketo-concepts/miscellaneous/privacy-management.md" target="_blank">des données d’entreprise</a> permettent-elles aux utilisateurs de télécharger et de partager des données utilisateur Marketo Engage ? L’activité d’autorisation est-elle nécessaire ?</li></td>
  </tr>
  <tr>
   <td>Utilisateurs du support technique</td>
   <td><li>Avez-vous configuré les <a href="/help/marketo/getting-started/initial-setup/setup-steps.md#set-up-your-authorized-support-contacts" target="_blank">contacts autorisés</a> appropriés sur le portail d’assistance ?</li></td>
  </tr>
  <tr>
   <td>Documentation interne</td>
   <td><li>Les utilisateurs et les rôles sont-ils clairement définis dans votre organisation ?</li>
<li>Quel est votre processus d’ajout d’un nouvel utilisateur/administrateur ?</li></td>
  </tr>
  <tr>
   <td>Sandbox (le cas échéant)</td>
   <td><li>Avez-vous une <a href="/help/marketo/product-docs/core-marketo-concepts/miscellaneous/marketo-sandbox.md" target="_blank">instance de sandbox</a> ?
   <br/> Si tel est le cas, passez en revue les catégories ci-dessus pour votre sandbox.</li>
<li>L’importation de programme <a href="/help/marketo/product-docs/core-marketo-concepts/programs/working-with-programs/import-a-program.md" target="_blank">1</a> est-elle liée à votre sandbox ?</li></td>
  </tr>
 </tbody>
</table>

## Journal d’audit {#audit-trail}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Journal d’audit</td>
   <td><li><a href="/help/marketo/product-docs/administration/audit-trail/audit-trail-overview.md" target="_blank">Qui travaille</a> dans l'instance ?</li></td>
  </tr>
 </tbody>
</table>

## Espaces de travail &amp; Divisions {#workspaces-and-partitions}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Espaces de travail &amp; Divisions</td>
   <td><li>Combien d’espaces de travail et/ou de partitions <a href="/help/marketo/product-docs/administration/workspaces-and-person-partitions/understanding-workspaces-and-person-partitions.md" target="_blank"> avez-vous ?</a></li>
<li>Quel est l’objectif principal de chaque Workspace et partition ?</li>
<li>Vos <a href="/help/marketo/product-docs/administration/workspaces-and-person-partitions/edit-a-workspace.md" target="_blank">espaces de travail</a> ou <a href="/help/marketo/product-docs/administration/workspaces-and-person-partitions/edit-an-existing-person-partition.md" target="_blank">partitions</a> doivent-ils être audités/modifiés ?</li>
<li>Quelle est la relation entre vos espaces de travail et vos partitions ?</li>
<li>Combien d’utilisateurs <a href="/help/marketo/product-docs/administration/workspaces-and-person-partitions/allow-user-access-to-a-workspace.md" target="_blank">ont accès</a> à chaque Workspace ?</li></td>
  </tr>
  <tr>
   <td>Documentation interne</td>
   <td><li>Comment les espaces de travail et les partitions sont-ils définis ?</li>
<li>Quel est votre processus pour ajouter des espaces de travail à votre instance ou ajouter des utilisateurs à un Workspace ?</li></td>
  </tr>
 </tbody>
</table>

## Campagnes intelligentes {#smart-campaigns}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Campagnes intelligentes</td>
   <td><li><a href="/help/marketo/product-docs/administration/email-setup/enable-person-restrictions-for-smart-campaigns.md" target="_blank">Avez-vous une restriction</a> sur la taille de la campagne intelligente ?
   <br/> Si ce n'est pas le cas, envisagez d'en ajouter un. Nous vous recommandons de limiter les limites de Smart Campaign à 25 % de votre base de données afin d’éviter toute surcommunication ou traitement de l’ensemble de votre base de données dans les workflows. Cela permet non seulement de protéger votre marque, mais également de protéger les performances de votre instance.</li></td>
  </tr>
 </tbody>
</table>

## Limites de communication {#communication-limits}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Limites de communication</td>
   <td><li>Y a-t-il <a href="/help/marketo/product-docs/administration/email-setup/enable-communication-limits.md" target="_blank">des limites de communication</a> en place ? Votre entreprise dispose-t-elle de politiques dans lesquelles des limites de communication peuvent être nécessaires ?</li>
<p><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : nous vous recommandons de limiter votre communication à 1 par jour et 3 par période de 7 jours, avec les e-mails <b>non</b>-<a href="/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md" target="_blank">opérationnels</a> bloqués.</td>
  </tr>
 </tbody>
</table>

## Balises {#tags}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Balises</td>
   <td><li><a href="/help/marketo/product-docs/core-marketo-concepts/programs/working-with-programs/understanding-tags.md" target="_blank">Combien y a-t-il de balises</a> ? Combien de balises sont utilisées ? Faut-il en ajouter ?</li>
<li>Les balises sont-elles requises dans vos programmes ?</li></td>
  </tr>
  <tr>
   <td>Canaux</td>
   <td><li><a href="/help/marketo/product-docs/administration/tags/create-a-program-channel.md" target="_blank">Combien de canaux</a> y a-t-il ? Combien sont en cours d'utilisation ?</li>
<li>Les statuts de tous les <a href="/help/marketo/product-docs/administration/tags/hide-unhide-a-program-channel.md" target="_blank">programmes de canal sont-ils appropriés</a> ? Est-ce qu'il y a une progression dans le programme?</li>
<li>Vos canaux sont-ils liés à des types de programmes spécifiques ?</li>
<li>Quels états sont considérés comme une réussite pour chaque canal ? Est-ce que cela correspond à vos objectifs de marketing?</li>
<li>Le canal opérationnel est-il utilisé de manière appropriée ?</li>
<li>Pour Advanced Report Builder (Revenue Cycle Explorer/RCE), le comportement d’analyse des canaux est-il défini pour s’aligner sur les pratiques de votre programme en incorporant le coût de la période ?</li></td>
  </tr>
  <tr>
   <td>Calendrier marketing (le cas échéant)</td>
   <td><li>Combien y a-t-il de <a href="/help/marketo/product-docs/core-marketo-concepts/marketing-calendar/understanding-the-calendar/navigating-the-marketing-calendar.md" target="_blank">types d'entrées de calendrier</a> ? Sont-elles toutes toujours pertinentes ?</li></td>
  </tr>
 </tbody>
</table>

## Gestion de la base de données {#database-management}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Gestion des champs</td>
   <td><li>Combien y a-t-il de champs ?
   <br/> Cliquez sur <a href="/help/marketo/product-docs/administration/field-management/export-a-list-of-all-marketo-api-field-names.md" target="_blank">Exporter les noms de champ</a> pour consulter la liste de vos champs, champs personnalisés et leurs noms d’API.</li>
<li>Combien de <a href="/help/marketo/product-docs/administration/field-management/create-a-custom-field-in-marketo.md" target="_blank">champs personnalisés</a> y a-t-il ?</li>
<li>Combien de champs sont utilisés ?
<br/> Exportation de Select <a href="/help/marketo/product-docs/administration/field-management/export-used-by-data-for-a-field.md" target="_blank"> utilisée par</a> dans la liste déroulante Actions de champ pour passer en revue les ressources associées d’un champ.</li>
<li>Combien de champs sont synchronisés entre Marketo Engage et votre CRM ?</li>
<li>Les champs du CRM sont-ils synchronisés avec les objets appropriés ?</li>
<li>Existe-t-il un <a href="/help/marketo/product-docs/administration/settings/creating-a-custom-tab-for-the-person-detail-page.md" target="_blank">ensemble d'affichages personnalisés</a> pour les détails de la personne ? Devrait-il y en avoir ?</li>
<li>Avez-vous une convention de nommage pour vos champs basée sur la source ?
<br/> Dans le cas contraire, envisagez d'implémenter ceci.</li>
<li>Certains champs <a href="/help/marketo/product-docs/administration/field-management/block-updates-to-a-field.md" target="_blank">sont-ils bloqués</a> ?
<br/> Si c'est le cas, assurez-vous de comprendre pourquoi.</li></td>
  </tr>
  <tr>
   <td>Activités personnalisées</td>
   <td><li>Existe-t-il des <a href="/help/marketo/product-docs/administration/marketo-custom-activities/understanding-custom-activities.md" target="_blank">activités personnalisées</a> ?
<br/> Si tel est le cas, cliquez dessus pour identifier les activités qui ne sont pas liées à un formulaire Marketo, un e-mail ou une landing page.</li></td>
  </tr>
  <tr>
   <td>Objets personnalisés</td>
   <td><li>Combien y a-t-il de <a href="/help/marketo/product-docs/administration/marketo-custom-objects/understanding-marketo-custom-objects.md" target="_blank">objets personnalisés</a> ? Comment sont-ils synchronisés avec votre CRM ?</li>
<li>Comment ces objets personnalisés sont-ils utilisés par vos programmes et requêtes de liste ?</li></td>
  </tr>
 </tbody>
</table>

## E-mail {#email}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Paramètres par défaut des e-mails</td>
   <td><li>Dans Admin &gt; E-mail, tous vos paramètres par défaut sont-ils à jour (par exemple, e-mail/libellé <a href="/help/marketo/product-docs/administration/email-setup/change-the-default-from-email-and-from-label.md" target="_blank">« from »</a>, <a href="/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/edit-your-default-branding-domain.md" target="_blank">domaine de branding</a>, <a href="/help/marketo/product-docs/administration/email-setup/edit-the-unsubscribe-message.md" target="_blank">message de désabonnement</a>, etc.) ?</li></td>
  </tr>
 </tbody>
</table>

## Intégrations {#integrations}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>CRM</td>
   <td><li>À quel CRM effectuez-vous une synchronisation ? SALESFORCE ? MS Dynamics ? Veeva ?</li>
<li>Utilisez-vous une <a href="https://nation.marketo.com/t5/product-blogs/instructions-for-creating-a-custom-sync-rule/ba-p/242758" target="_blank">synchronisation personnalisée</a> ?</li>
<li>[Salesforce uniquement] Votre instance dispose-t-elle de filtres de synchronisation personnalisés implémentés ?
<p><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : contactez l’assistance Adobe pour identifier les filtres de synchronisation personnalisés ou demander l’implémentation d’une règle de synchronisation personnalisée.</li></td>
  </tr>
  <tr>
   <td>Pages de destination</td>
   <td><li>Quel est le domaine <a href="/help/marketo/product-docs/administration/settings/edit-landing-page-settings.md" target="_blank"> défini en tant que</a> ?</li>
   <li>En quoi la page d’accueil est-elle définie ?</li>
<li>Quel est le jeu de secours <a href="/help/marketo/product-docs/administration/settings/set-a-fallback-page.md" target="_blank"> en tant que</a> ?</li>
<li>Le préremplissage de formulaire est-il activé ?</li>
<li>Les <a href="/help/marketo/product-docs/demand-generation/landing-pages/personalizing-landing-pages/enable-personalized-urls-for-your-account.md" target="_blank">URL personnalisées</a> sont-elles activées ?</li>
<li>Existe-t-il des règles configurées pour les <a href="/help/marketo/product-docs/demand-generation/landing-pages/landing-page-actions/redirect-a-marketo-landing-page-to-another-page.md" target="_blank">redirections</a> ?</li>
<li>Avez-vous des alias de domaine en place ? Effectuez-vous un suivi de la manière dont vous utilisez les alias de domaine ?</li>
<li><a href="https://nation.marketo.com/t5/knowledgebase/setting-up-secured-domains-for-marketo-landing-pages-first-time/ta-p/250370" target="_blank">Les domaines sécurisés pour les pages de destination</a> sont-ils activés ?
<br/> Vérifiez si les ressources de votre page de destination contiennent une URL « http ».</li></td>
  </tr>
  <tr>
   <td>Munchkin</td>
   <td><li>Votre <a href="/help/marketo/product-docs/administration/additional-integrations/add-munchkin-tracking-code-to-your-website.md" target="_blank">code de suivi Munchkin</a> se trouve-t-il sur votre site web (et non sur une page de destination Marketo Engage) ?</li>
<li>Une requête de navigateur <a href="/help/marketo/product-docs/administration/settings/edit-do-not-track-browser-support-settings.md" target="_blank">Ne pas suivre</a> est-elle activée ?</li>
<li>Votre <a href="https://experienceleague.adobe.com/fr/docs/marketo-developer/marketo/javascriptapi/leadtracking/lead-tracking" target="_blank">API Munchkin</a> est-elle configurée ?
<p><img src="assets/tip-icon.png" alt="icône d’astuce">CONSEIL : si vous ne disposez pas de la documentation sur l'emplacement du code munchkin sur votre site Web, vous pouvez afficher toutes les URL en créant un <a href="/help/marketo/product-docs/reporting/basic-reporting/report-types/web-page-activity-report.md" target="_blank">rapport d'activité de page Web</a>.</li></td>
  </tr>
  <tr>
   <td>Services Web</td>
   <td><li>Les restrictions <a href="/help/marketo/product-docs/administration/additional-integrations/create-an-allowlist-for-ip-based-api-access.md" target="_blank">IP</a> sont-elles activées ? Devraient-ils l'être ?</li>
<li>Quels utilisateurs/applications effectuent des appels API dans votre instance ?</li>
<li>Atteignez-vous ou êtes-vous sur le point d’atteindre votre limite d’API ?
<br/> Si tel est le cas, envisagez de l’augmenter ou d’auditer votre instance pour réduire ces appels API.</li></td>
  </tr>
  <tr>
   <td>Adobe Dynamic Chat (le cas échéant)</td>
<td>Pour effectuer les étapes ci-dessous, vous devez accéder au <a href="https://adminconsole.adobe.com/" target="_blank">Adobe Admin Console</a>. Si vous n’avez pas encore configuré d’Adobe ID, <a href="https://helpx.adobe.com/fr/manage-account/using/create-update-adobe-id.html" target="_blank">découvrez comment faire ici</a>.
<br/>
<li>Avez-vous accepté l’invitation <a href="/help/marketo/product-docs/demand-generation/dynamic-chat/setup-and-configuration/initial-setup.md" target="_blank">Administrateur de produit Dynamic Chat</a> ? L’e-mail est envoyé lorsque Dynamic Chat est activé dans votre instance Marketo Engage et que vous êtes désigné comme administrateur système.
<br/> Dans le cas contraire, recherchez l’e-mail de bienvenue dans votre boîte de réception et acceptez l’invitation à configurer votre Adobe ID.</li>
<li>Avez-vous ajouté les <a href="/help/marketo/product-docs/demand-generation/dynamic-chat/setup-and-configuration/add-or-remove-chat-users.md#add-a-chat-user" target="_blank">utilisateurs souhaités</a> au profil de produit Dynamic Chat dans Adobe Admin Console ?
<li>Assurez-vous que les utilisateurs éligibles disposent du profil de produit Dynamic Chat ajouté à leur identité Adobe. Vous ne pouvez pas affecter de rôles « Accéder à Dynamic Chat » dans Marketo Engage &gt; Admin &gt; Utilisateurs et rôles s’ils sont ajoutés à un profil de produit.</li>
<li>Dans l’onglet « Profils de produit », les autorisations de profil par défaut sont-elles alignées avec les besoins de votre organisation ?<br/>
Dans le cas contraire, modifiez les autorisations pour le profil spécifique. </li>
<li>Si vous disposez de plusieurs abonnements, vos utilisateurs sont-ils ajoutés aux bons abonnements ?</li>
<br>
Une fois l’audit des paramètres Utilisateurs et rôles terminé, connectez-vous à Dynamic Chat pour poursuivre l’audit.
<li>Avez-vous <a href="/help/marketo/product-docs/demand-generation/dynamic-chat/integrations/adobe-marketo-engage.md" target="_blank">connecté votre instance Marketo Engage</a> à Dynamic Chat ?</li>
<li>Les cinq profils par défaut avec des autorisations prédéfinies s’appliquent-ils à votre organisation ?<br/>
     Sinon, vous pouvez <a href="/help/marketo/product-docs/demand-generation/dynamic-chat/setup-and-configuration/permissions.md#edit-existing-permissions" target="_blank">les modifier dans Dynamic Chat</a>. Vous pouvez également <a href="/help/marketo/product-docs/demand-generation/dynamic-chat/setup-and-configuration/permissions.md#create-a-profile" target="_blank">créer un profil personnalisé</a> avec un ensemble personnalisé d’autorisations.</li>
<li>Pour fournir à vos utilisateurs l’accès à Dynamic Chat, avez-vous coché « Accéder à Dynamic Chat » pour le rôle Marketo Engage applicable sous Admin &gt; Utilisateurs et rôles &gt; Rôles ?
<br/><img src="assets/note-icon.png" alt="icône de note"> REMARQUE : les rôles « Admin » et « Utilisateur marketing » doivent avoir accès à Dynamic Chat.</li>
</td>
  </tr>
  <td>Marketo Sales Insight (le cas échéant)</td>
   <td><li>Le package <a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md" target="_blank">MSI a-t-il été installé</a> ?</li>
<li>Avez-vous <a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/upgrading/upgrading-your-msi-package.md" target="_blank">effectué une mise à niveau vers la dernière version de Sales Insight</a> ?</li>
<li>Avez-vous terminé la configuration de Sales Insight ? <br/> Utilisateurs Grands comptes/Illimités <a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/configuration/configure-marketo-sales-insight-in-salesforce-enterprise-unlimited.md" target="_blank">cliquez ici</a>, Utilisateurs professionnels <a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/configuration/configure-marketo-sales-insight-in-salesforce-professional-edition.md" target="_blank">cliquez ici</a>.</li>
<li>Avez-vous <a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/configuration/add-sales-insight-permission-set.md" target="_blank">donné un accès à vos utilisateurs</a> en fonction du nombre de places achetées ?</li>
<li>Les <a href="/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/features/stars-and-flames/customize-stars-and-flames.md" target="_blank">étoiles et flammes</a> sont-elles personnalisées ?</li></td>
  </tr>
  <tr>
   <td>Point de lancement (le cas échéant)</td>
   <td><li>Quels services avez-vous configurés (par exemple <a href="/help/marketo/product-docs/administration/additional-integrations/add-webex-as-a-launchpoint-service.md" target="_blank">BrightTALK</a>, <a href="/help/marketo/product-docs/administration/additional-integrations/connect-brighttalk-to-marketo.md" target="_blank">Zoom</a>, etc.) ? Y en a-t-il qui arrivent à expiration ?</li>
<li><a href="https://nation.marketo.com/t5/knowledgebase/viewing-your-number-of-api-calls-to-marketo/ta-p/254256" target="_blank">Combien d’appels API</a> vos intégrations utilisent-elles ?</li>
<li>Avez-vous mis en place les intégrations appropriées pour vos cas d’utilisation ?</li></td>
  </tr>
  <tr>
   <td>Webhooks (le cas échéant)</td>
   <td><li><a href="/help/marketo/product-docs/administration/additional-integrations/create-a-webhook.md" target="_blank">Quelles connexions</a> avez-vous configurées ?</li>
<li>Les modèles ne sont-ils plus utilisés ?</li></td>
  </tr>
  <tr>
   <td>Applications mobiles (le cas échéant)</td>
   <td><li>De quelles <a href="/help/marketo/product-docs/mobile-marketing/admin/add-a-mobile-app.md" target="_blank">applications mobiles</a> disposez-vous ?</li>
<li>Avez-vous ajouté <a href="/help/marketo/product-docs/mobile-marketing/push-notifications/adding-a-new-test-device.md" target="_blank">appareils de test</a> ?</li></td>
  </tr>
 </tbody>
</table>

## Coffre au trésor {#treasure-chest}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Coffre au trésor</td>
   <td><li>Qu'est-ce qui est activé dans le <a href="/help/marketo/product-docs/administration/settings/enable-or-disable-treasure-chest-features.md" target="_blank">coffre au trésor</a> ?</li>
<li>Certaines fonctionnalités doivent-elles être activées ou désactivées ?</li></td>
  </tr>
  <tr>
   <td>Inspecteur de campagne</td>
   <td><li><a href="/help/marketo/product-docs/administration/settings/campaign-inspector.md" target="_blank">L’Inspecteur de campagne</a> est-il activé ?
<br/>Si ce n'est pas le cas, envisagez de l'activer pour identifier facilement les campagnes actives, synchronisées avec votre CRM et/ou supprimant des enregistrements.</li></td>
  </tr>
 </tbody>
</table>

## alertes et mises à jour ; {#alerts-and-updates}

<table style="table-layout:auto">
 <tbody>
  <tr>
   <th style="width:20%">Zone</th>
   <th>Vérifier le focus</th>
  </tr>
  <tr>
   <td>Mises à jour du statut de Marketo Engage</td>
   <td><li>Votre instance est-elle abonnée aux <a href="https://nation.marketo.com/t5/knowledgebase/how-to-subscribe-to-status-page-notifications/ta-p/296749" target="_blank">mises à jour de statut de Marketo Engage</a> ?</li></td>
  </tr>
  <tr>
   <td>Alertes</td>
   <td><li>Y a-t-il <a href="/help/marketo/product-docs/core-marketo-concepts/smart-campaigns/flow-actions/send-alert.md" target="_blank">des alertes actives</a> envoyées à des équipes internes depuis Marketo Engage ?</li>
<li>Si oui, ces alertes fonctionnent-elles correctement ?</li></td>
  </tr>
  <tr>
   <td>Notifications</td>
   <td><li>Êtes-vous abonné aux <a href="/help/marketo/product-docs/core-marketo-concepts/miscellaneous/understanding-notifications.md" target="_blank">notifications</a> appropriées de l’administrateur ?</li></td>
  </tr>
 </tbody>
</table>
