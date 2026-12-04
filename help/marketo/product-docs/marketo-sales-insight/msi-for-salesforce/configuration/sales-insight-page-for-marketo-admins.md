---
unique-page-id: 42762409
description: En savoir plus sur la page Sales Insight pour les administrateurs Marketo. Accédez aux paramètres Configuration des actions et MSI .
title: Page Informations sur les ventes pour les administrateurs et administratrices Marketo
exl-id: d98bc9d8-1a72-405f-b1d7-b71ad88c8493
feature: Marketo Sales Insights
TQID: 'https://experienceleague.adobe.com/FTOgWRDvY14tovIUclyWrED5DBXcHXH8APcprG-DlK4'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
  - id: 62f69a42-2389-532a-9af6-0e08fdaa397f
    internal-label: Marketo Sales Insights
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '413'
ht-degree: 2%
---
# Page [!DNL Sales Insight] pour les administrateurs Marketo {#sales-insight-page-for-marketo-admins}

Les administrateurs Marketo disposent de certains privilèges dans [!DNL Sales Insight]. Découvrez-les ci-dessous.

## Configuration de l’API Soap {#soap-api-configuration}

Ces informations d’identification sont utilisées pour connecter votre compte [!DNL Salesforce] à votre instance Marketo, afin d’utiliser MSI dans [!DNL Salesforce].

![](assets/one-1.png)

## Configuration de l’API REST {#rest-api-configuration}

Ces informations d’identification sont utilisées pour connecter votre compte [!DNL Salesforce] à votre instance Marketo, afin d’utiliser le tableau de bord MSI Insights dans [!DNL Salesforce].

![](assets/two-1.png)

## Paramètres de score de la personne {#person-score-settings}

* **[!UICONTROL Étoiles]** : les étoiles représentent le score total du prospect par rapport aux autres prospects.
* **[!UICONTROL Flammes]** : les flammes représentent l’urgence, c’est-à-dire l’évolution récente du score d’un prospect.

Par défaut, [!DNL Marketo Sales Insight] utilise le champ Score du lead pour calculer les étoiles et les flammes. Mais si vous souhaitez sélectionner un autre champ, procédez comme suit :

1. Dans la zone **[!UICONTROL Admin]** de Marketo, cliquez sur **[!UICONTROL Insight des ventes]**.

   ![](assets/four.png)

1. Sous [!UICONTROL Paramètres de notation des leads], cliquez sur **[!UICONTROL Modifier]**.

   ![](assets/five.png)

1. Select le champ que vous souhaitez utiliser pour les étoiles.

   ![](assets/six.png)

1. Select le champ que vous souhaitez utiliser pour les flammes.

   ![](assets/seven.png)

1. Cliquez sur **[!UICONTROL Enregistrer]**. Le recalcul de Sales insight prendra un certain temps. Vous pouvez vérifier votre CRM plus tard pour voir les étoiles et les flammes.

   ![](assets/eight.png)

   >[!TIP]
   >
   >Si vous ne disposez pas déjà de vos champs de score personnalisés, voici comment [les créer](/help/marketo/product-docs/administration/field-management/create-a-custom-field-in-marketo.md).

   >[!MORELIKETHIS]
   >
   >[Étoiles et flammes](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/features/stars-and-flames/customize-stars-and-flames.md)

## Paramètres {#settings}

![](assets/nine.png)

**Paramètres De Désabonnement :**

Vous pouvez choisir parmi les paramètres de désabonnement suivants pour [!UICONTROL Aucun modèle], [!UICONTROL E-mails standard] et [!UICONTROL E-mails opérationnels]

* [!UICONTROL Paramètre Respecter Le Désabonnement]
* [!UICONTROL Respecter les paramètres de désabonnement lorsque plus d&#39;un destinataire]
* [!UICONTROL Respecter les paramètres de désabonnement lorsque plus de 5 destinataires]
* [!UICONTROL Ignorer les paramètres de désabonnement]

**Activer la possibilité de verrouiller les modèles :**

Lorsqu&#39;ils sont activés, les utilisateurs MSI ne pourront pas modifier les modèles lors de l&#39;envoi d&#39;e-mails provenant de [!DNL Salesforce]

**Activer le flux RSS :**

Lorsqu&#39;ils sont activés, les utilisateurs de MSI peuvent afficher leur flux de leads dans un flux RSS (en plus du flux de leads dans [!DNL Salesforce]). Le flux RSS ne peut fonctionner que si la fonction « [!UICONTROL Expiration du jeton] » est désactivée.

**Expiration Du Jeton :**

L’expiration des jetons est contrôlée dans le Gestionnaire de fonctionnalités. Pour l’activer/désactiver, contactez l’assistance technique de [Marketo](https://experienceleague.adobe.com/support/v2/?lang=fr). Lorsqu’ils sont activés, tous les jetons Marketo expirent dans les 10 minutes. Lorsqu’ils sont désactivés, les jetons Marketo n’expirent pas.

Les jetons générés avant l’activation de l’expiration des jetons ne disposeront pas d’un délai d’expiration en fonction duquel effectuer une validation, ils n’expireront donc pas même si la fonctionnalité est actuellement activée.

Les jetons générés après l’activation de l’expiration des jetons auront un délai d’expiration de 10 minutes ; ils expireront donc toujours dans 10 minutes même après la désactivation de la fonctionnalité.

Le comportement du jeton dépendra de la date à laquelle il a été généré (lorsque la fonction d’expiration du jeton a été activée/désactivée, plutôt que de son statut actuel de fonction).
