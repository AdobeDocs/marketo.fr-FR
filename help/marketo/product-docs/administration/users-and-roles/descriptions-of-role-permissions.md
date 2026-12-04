---
unique-page-id: 6848747
description: Liste de référence de toutes les autorisations de rôle dans Marketo, y compris Access Admin, l’API Access et d’autres groupes d’autorisations que vous pouvez attribuer lors de la création ou de la modification de rôles.
title: Descriptions des autorisations de rôles
exl-id: 00963cd9-2d53-455f-bc6f-42a573468ff9
feature: Users and Roles
TQID: https://experienceleague.adobe.com/3n-kUApPaDh4HNYgYPGgo94S04tjxqrTgA7UxdwY1h4
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: d65b4a73-87a3-4d56-b638-74e74d9939ce
    internal-label: Design Studio
  - id: ed6be6bb-75bb-4ea9-9a42-3bcaa65e1bcc
    internal-label: Personalization
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
subfeature_v2:
  - id: a1d50dda-6d94-4e16-8c30-5eb7181c4650
    internal-label: Segmentation
  - id: a8c137b3-8aa5-433e-bdc9-0a216c2a11c1
    internal-label: Custom activities
  - id: ea4e3ff5-e7b9-4b4c-a5a0-dc27cc3f4275
    internal-label: Custom objects
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
  - id: f7d2c504-7d5f-4a94-b77e-7fce7ef46c22
    internal-label: Audit trail
  - id: fc5c4f1e-5467-43ac-94e9-0acfa71c517d
    internal-label: Users and roles
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b7516e5be62107018699918237adcb7777f71777
workflow-type: tm+mt
source-wordcount: '1384'
ht-degree: 20%
---
# Descriptions des autorisations de rôles {#descriptions-of-role-permissions}

Vous trouverez ci-dessous une liste de toutes les autorisations disponibles que vous pouvez attribuer à vos rôles. Les autorisations sont généralement associées à des zones fonctionnelles spécifiques dans Marketo et peuvent vous aider à contrôler les zones et fonctionnalités auxquelles différents utilisateurs ont accès.

Informations supplémentaires sur les autorisations :

* L’autorisation « Accès » donne au rôle l’autorisation d’afficher et parfois de modifier cette partie de l’application.
* Pour qu’un rôle ait accès aux sous-autorisations (« Créer », « Supprimer », etc.), il doit disposer de l’autorisation « Accès » à cette partie de l’application. Par exemple, si vous souhaitez accorder à une personne l’autorisation de modifier les campagnes, elle doit disposer de l’autorisation globale d’accéder aux activités marketing.
* Il se peut que vous puissiez voir des actions ou des ressources que vous n’êtes pas autorisé à utiliser. Cependant, si vous tentez d’y accéder, un message vous avertit de votre accès limité.

## Autorisations disponibles {#available-permissions}

Lorsque vous [créez ou modifiez un rôle](/help/marketo/product-docs/administration/users-and-roles/managing-user-roles-and-permissions.md), vous pouvez sélectionner l&#39;une des autorisations suivantes pour autoriser ce rôle en cochant les cases appropriées.

![](assets/descriptions-of-role-permissions-1.png)

## Accès administrateur  {#access-admin}

Affichez et modifiez les paramètres dans la section Mon compte de l’administrateur.

* Accéder à Adobe Connect : permet aux utilisateurs d’accéder à l’écran Adobe Connect.
* Accéder à Adobe Experience Manager : permet aux utilisateurs d’accéder à l’écran Adobe Experience Manager.
* Accéder au mappage d’organisation Adobe - Permet aux utilisateurs d’accéder à l’écran Mappage d’organisation Adobe.
* Accéder au journal d’audit d’administration - Permet aux utilisateurs d’accéder à l’écran Journal d’audit d’administration
* Accéder au journal d&#39;audit - Donne aux utilisateurs un accès à Access Audit Trail
* Accéder au journal d’audit : permet aux utilisateurs d’accéder au journal d’audit des ressources et au journal d’audit administrateur
* Accéder à CAPTCHA - Accès à l’écran CAPTCHA
* Canaux d’accès : permet aux utilisateurs de modifier uniquement la balise du canal, et non d’autres balises personnalisées
* Limite de communication d’accès - Donne aux utilisateurs l’accès pour activer une limite de communication dans Admin
* Accéder au CRM : permet aux utilisateurs d’accéder au CRM, par exemple [!DNL Salesforce] ou [!DNL Microsoft Dynamics], dans Admin
* Accès à `Data.com` : donne aux utilisateurs l’accès à l’action de flux Data.com.
* Accéder à l’administrateur de messagerie : permet aux utilisateurs d’accéder à l’administrateur de messagerie pour modifier les paramètres par défaut, tels que le désabonnement et les domaines de marque
* Accéder aux partenaires d’événement : permet aux utilisateurs d’accéder à LaunchPoint dans Admin.
* Partage d’audiences Access Experience Cloud : permet aux utilisateurs de synchroniser une audience d’Adobe Experience Cloud vers Marketo Engage
* Gestion des champs d’accès - Permet aux utilisateurs d’accéder à la gestion des champs dans Admin
* Accéder au téléchargement de fichier : permet aux utilisateurs de télécharger des images et des fichiers dans Design Studio
* Accéder aux pages de destination : permet aux utilisateurs d’accéder aux pages de destination dans Admin
* Emplacement d’accès : permet aux utilisateurs d’accéder à l’emplacement dans l’administrateur pour définir la langue, les paramètres régionaux, le fuseau horaire et la devise par défaut
* Accéder à l’historique de connexion : permet aux utilisateurs d’accéder à l’historique de connexion dans le journal d’audit
* Accéder aux paramètres de connexion : permet aux utilisateurs d’accéder aux paramètres de connexion dans Admin pour la sécurité, les restrictions d’adresse IP et les paramètres de rapport de liste dynamique.
* Accéder à la nouvelle expérience : donne aux utilisateurs accès à l’écran Nouvelle expérience.
* Accéder à l’activité personnalisée Marketo - Permet aux utilisateurs d’accéder aux activités personnalisées Marketo dans Admin
* Accéder à l’objet personnalisé Marketo - Permet aux utilisateurs d’accéder aux objets personnalisés Marketo dans Admin
* Accès à [!DNL Munchkin] - Donne aux utilisateurs l’accès à [!DNL Munchkin] dans Admin, pour la définition du code de suivi, le suivi des personnes et l’activation de la configuration de l’API
* Accéder aux audiences prédictives : permet aux utilisateurs d’accéder à l’écran Audiences prédictives
* Accéder à Revenue Cycle Analytics : permet aux utilisateurs d’accéder à Revenue Cycle Analytics dans Admin pour définir le résumé de la synchronisation et l’attribution.
* Accéder aux rôles : permet aux utilisateurs et utilisatrices d’accéder à la gestion et à la modification des rôles, mais pas aux utilisateurs et utilisatrices
* Accéder à Sales Insight : permet aux utilisateurs de gérer Sales Insight dans Admin, pour définir le statut, la configuration de l’API, la notation de la personne, etc.
* Accéder à l’authentification unique : permet aux utilisateurs et utilisatrices d’accéder à la gestion de l’authentification unique dans l’administration pour activer SAML et utiliser les paramètres SAML et les URL de page de redirection.
* Accéder à Smart Campaign : permet aux utilisateurs d’accéder à Smart Campaign dans Admin pour restreindre les limites sur les personnes qualifiées
* Accéder à l’API SOAP : permet aux utilisateurs de gérer les API SOAP dans les services web d’Admin.
* Balises d’accès : permet aux utilisateurs d’accéder à toutes les balises personnalisées, à l’exception de la balise de canal
* Accéder au coffre au trésor - Donne aux utilisateurs accès aux fonctionnalités expérimentales du coffre au trésor dans Admin
* Accéder aux utilisateurs - Permet aux utilisateurs d’accéder à la modification et à la gestion des utilisateurs (mais pas des rôles) dans Admin
* Accéder aux Webhooks : permet aux utilisateurs d’accéder aux Webhooks dans l’administration pour définir les détails et les mappages de réponse
* Accéder aux espaces de travail et aux partitions : permet aux utilisateurs de créer, modifier et supprimer des espaces de travail et des partitions dans Admin

## Accéder à l’API  {#access-api}

Permet aux utilisateurs disposant de l’API **Rôle** Role **&#x200B;**&#x200B;d’accéder aux API individuelles répertoriées ci-dessous.

* Accéder à l’API User Management
* Activer la campagne
* Approuver les ressources
* Désactiver la campagne
* Exécuter la campagne
* Activité en lecture seule
* Métadonnées d’activité en lecture seule
* Ressources en lecture seule
* Campagne en lecture seule
* Société en lecture seule
* Objet personnalisé en lecture seule
* Type d’objet personnalisé en lecture seule
* Compte nommé en lecture seule
* Liste de comptes nommés en lecture seule
* Opportunité en lecture seule
* Individu en lecture seule
* Mesures Insight De Platform En Lecture Seule
* Règles Redirect en lecture seule
* Commercial en lecture seule
* Activité en lecture/écriture
* Métadonnées d’activité en lecture/écriture
* Ressources accessibles en lecture/écriture
* Campagne accessible en lecture/écriture
* Société accessible en lecture/écriture
* Objet personnalisé accessible en lecture/écriture
* Compte nommé en lecture / écriture
* Liste de comptes nommés en lecture/écriture
* Opportunité accessible en lecture/écriture
* Individu accessible en lecture / écriture
* Règles Redirect en lecture et écriture
* Commercial accessible en lecture/écriture
* Champ personnalisé de schéma en lecture-écriture
* Champ Standard Du Schéma En Lecture-Écriture

## Accès Analytics {#access-analytics}

Donne aux utilisateurs l’accès aux onglets Analytics, aux Insights d’e-mail, aux rapports et aux trois éléments ci-dessous, sauf s’ils sont décochés.

* Accéder à l’Explorateur de revenus - La désélection supprime l’accès de l’utilisateur à l’Explorateur de revenus
* Créer un rapport : permet aux utilisateurs et utilisatrices d’accéder à la création, au clonage, à la lecture, à la mise à jour et au déplacement de ressources de rapport dans les activités Analytics et marketing, ainsi qu’aux ressources Modeler du cycle de revenus.
* Supprimer le rapport : la désélection supprime la possibilité de supprimer des rapports pour l’utilisateur ou l’utilisatrice
* Exportation de données Analytics : la désélection supprime la possibilité pour l’utilisateur d’exporter des données Analytics

## Accéder aux présentations du calendrier {#access-calendar-presentations}

Donne aux utilisateurs l’accès aux présentations du calendrier - active l’affichage du bouton Présentations au bas de la page.

* Modifier les présentations du calendrier - Permet aux utilisateurs de modifier des présentations dans le calendrier

## Accès au studio de conception {#access-design-studio}

Permet aux utilisateurs d’accéder à l’onglet Design Studio et à la vue de l’arborescence, mais pas aux détails.

* Accès aux e-mails
  * Modifier l’e-mail - Donne aux utilisateurs l’autorisation de modifier, créer et cloner des e-mails
    * Créer et modifier des e-mails opérationnels - Donne aux utilisateurs l’autorisation de créer et/ou de modifier des e-mails opérationnels. Voir : [Rendre un email opérationnel](/help/marketo/product-docs/email-marketing/general/functions-in-the-editor/make-an-email-operational.md)

    * Approuver l’e-mail - Permet aux utilisateurs d’approuver les e-mails.
    * Supprimer l’e-mail - Permet aux utilisateurs de supprimer des e-mails.
    * Définir un domaine de marque : permet aux utilisateurs de travailler avec des domaines de marque. Voir : [Ajouter un domaine de marque supplémentaire](/help/marketo/product-docs/administration/email-setup/add-multiple-branding-domains/add-an-additional-branding-domain.md)

* Accès au modèle d&#39;e-mail

  * Approuver le modèle d&#39;e-mail
  * Supprimer le modèle d&#39;e-mail
  * Modifier le modèle d’e-mail - Modifiez, créez et clonez des modèles d’e-mail

* Accès au formulaire

  * Approuver le formulaire
  * Supprimer le formulaire
  * Modifier le formulaire - Modifier, créer et cloner des formulaires

* Accès aux images

  * Supprimer l&#39;image
  * Télécharger l&#39;image

* Accès à la page de destination

  * Approuver la page de destination
  * Supprimer la page de destination
  * Modifier la page de destination : modifiez, créez et clonez des pages de destination

* Accéder au modèle de page de destination

  * Approuver le modèle de page de destination
  * Supprimer le modèle de page de destination
  * Modifier le modèle de page de destination : modifiez, créez et clonez des modèles de page de destination

* Accès à l&#39;extrait

  * Approuver l&#39;extrait
  * Supprimer l’extrait
  * Modifier l’extrait

* Accès à l&#39;application sociale

  * Approuver l&#39;application sociale
  * Supprimer l&#39;application sociale
  * Modifier l&#39;application sociale

## Accès à la base de données {#access-database}

Affichez la base de données et affichez et modifiez les listes dynamiques/statiques.

* Accès à la segmentation

  * Approuver la segmentation
  * Supprimer la segmentation
  * Modifier la segmentation

* Supprimer une personne
* Créer une liste
  * Accès à la création d’une ressource de liste dans les activités de base de données et marketing
  * Accès à la création d’une ressource de liste dynamique dans les activités de base de données et marketing
* Supprimer une liste
* Modifier une personne - Empêche la modification manuelle et l’exécution d’étapes de flux unique ; vous pouvez toujours modifier des personnes en exécutant des campagnes sur elles
* Exporter des personnes : exportez des feuilles de calcul à partir des listes de votre base de données.
* Importer l’objet personnalisé
* Importer la liste
* Fusionner les personnes
* Exécuter des actions de flux uniques - Permet aux utilisateurs d’exécuter l’étape de flux **Modifier la valeur des données** sur les personnes de la base de données

* Afficher les données d’opportunité - Masque les informations d’opportunité sur la page des détails de la personne

## Accès aux activités marketing {#access-marketing-activities}

Affichez l’onglet Activités marketing, les campagnes et les dossiers de campagne.

* Accéder à un message SMS

  * Approuver un message SMS
  * Supprimer un message SMS
  * Modifier un message SMS

* Accéder à la notification Push

  * Approuver la notification Push
  * Supprimer la notification Push
  * Modifier la notification Push

* Accéder aux récompenses
* Activer la campagne à déclencheurs
* Approuver le programme de messagerie électronique
* Reproduire une ressource marketing
* Supprimer la ressource marketing
* Modifier les restrictions de la campagne
* Modifier la ressource marketing
* Exporter l&#39;activité de campagne
* Importer le programme
* Importer une liste
* Programmer une campagne par lot

## Ciblage et personnalisation {#targeting-and-personalization}

* Gérer une personnalisation Web
* Éditeur de campagnes CRE
* Outil de lancement de campagnes CRE
* Éditeur de campagnes Web
* Outil de lancement de campagnes Web

Gestion de l&#39;espace de travail

* Accès administrateur pour un Workspace spécifique (uniquement si les espaces de travail sont activés)
* Déplacer des ressources entre les espaces de travail (uniquement si les espaces de travail sont activés)
