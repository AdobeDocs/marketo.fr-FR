---
description: Découvrez comment configurer des actions Sales Insight en tant qu’administrateur. Configurez la connexion Marketo, la synchronisation des données et invitez les utilisateurs.
title: Guide de configuration de l’administration pour Actions des informations sur les ventes
exl-id: 339d518d-445b-4634-ab81-92c9d5541927
feature: Sales Insight Actions
TQID: 'https://experienceleague.adobe.com/OSNakPU4zEu-ORacv80glsvfhIeC-XfwtAcvuE3Iacw'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: 412786a7-b8da-5b9d-8c3f-2539a3faad9f
    internal-label: Sales Insight Actions
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '666'
ht-degree: 3%
---
# Guide de configuration administrateur pour Sales Insight Actions {#sales-insight-actions-admin-setup-guide}

>[!NOTE]
>
>Marketo Sales Insight Actions est une application web qui s’intègre exclusivement au CRM Salesforce via le [package Marketo Sales Insight](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}. Il est parfois appelé « Ventes Marketo » ou simplement « Actions ».

>[!PREREQUISITES]
>
>* Vérifiez auprès de l’équipe du compte Adobe (votre gestionnaire de compte) que les actions MSI ont été activées pour votre compte Marketo Engage (si vous ne disposez pas d’un gestionnaire de compte, contactez [l’assistance Marketo](https://experienceleague.adobe.com/support/v2/?lang=fr){target="_blank"}).
>* La synchronisation Marketo/Salesforce doit être configurée.

<table>
 <tr>
  <th>Persona</th>
  <th>Étape</th>
 </tr>
 <tr>
  <td>Administrateur Marketo</td>
  <td>Configurer un compte commercial Marketo</td>
 </tr>
 <tr>
  <td>Administrateur Marketo ou <br/>[!DNL Salesforce] administrateur</td>
  <td>Connecter le compte commercial Marketo à [!DNL Salesforce]</td>
 </tr>
 <tr>
  <td>Administrateur Marketo</td>
  <td>Connecter le compte commercial Marketo à Marketo</td>
 </tr>
 <tr>
  <td>Administrateur Marketo</td>
  <td>Lancer la synchronisation des données de Marketo vers le compte client Marketo</td>
 </tr>
 <tr>
  <td>Administrateur Marketo</td>
  <td>Inviter des utilisateurs à MSI-Actions</td>
 </tr>
 <tr>
  <td>[!DNL Salesforce] Administration</td>
  <td>Installer/Mettre à niveau le package MSI dans [!DNL Salesforce]</td>
 </tr>
 <tr>
  <td>[!DNL Salesforce] Administration</td>
  <td>Configuration de MSI-Actions dans [!DNL Salesforce]</td>
 </tr>
</table>

## Configurer un compte client Marketo {#set-up-marketo-sales-account}

1. Dans Marketo, cliquez sur **[!UICONTROL Admin]**.

   ![](assets/msi-actions-admin-guide-1.png)

   >[!NOTE]
   >
   >Si vous ne voyez pas d’ID client et de secret client sur la carte Informations d’intégration , activez votre instance Actions en invitant le premier utilisateur ; l’ID client et le secret client s’affichent alors.

1. Cliquez sur **Insight des ventes**, puis sur **Configuration des actions**. Select dans une liste d’administrateurs Marketo à inviter, puis cliquez sur **Envoyer l’invitation**.

   ![](assets/msi-actions-admin-guide-2.png)

L’utilisateur recevra un e-mail contenant les étapes à suivre pour accéder au compte.

>[!NOTE]
>
>Les utilisateurs supplémentaires ne seront pas ajoutés via Marketo, mais via la page Gestion des utilisateurs de compte de vente. [Cliquez ici](/help/marketo/product-docs/marketo-sales-connect/admin/invite-users.md){target="_blank"} pour en savoir plus sur l&#39;ajout d&#39;utilisateurs supplémentaires.

## Connecter le compte commercial Marketo à [!DNL Salesforce] {#connect-marketo-sales-account-to-salesforce}

1. Dans votre compte commercial Marketo, cliquez sur l’icône d’engrenage et sélectionnez **[!UICONTROL Paramètres]**.

   ![](assets/msi-actions-admin-guide-3.png)

1. Sous [!UICONTROL Paramètres d’administration], cliquez sur **[!UICONTROL Salesforce]**.

   ![](assets/msi-actions-admin-guide-4.png)

1. Dans l’onglet [!UICONTROL Connexions et personnalisations], cliquez sur **[!UICONTROL Connexion]**.

   ![](assets/msi-actions-admin-guide-5.png)

1. Cliquez sur **[!UICONTROL OK]**.

   ![](assets/msi-actions-admin-guide-6.png)

Si vous êtes déjà connecté à Salesforce, vous serez connecté. Si ce n&#39;est pas le cas, on vous demandera de vous connecter.

## Connexion de Marketo à votre compte d’applications commerciales {#connect-marketo-to-your-sales-apps-account}

1. Dans votre compte commercial Marketo, cliquez sur l’icône d’engrenage et sélectionnez **[!UICONTROL Paramètres]**.

   ![](assets/msi-actions-admin-guide-7.png)

1. Sous [!UICONTROL Paramètres d’administration], cliquez sur **Marketo**.

   ![](assets/msi-actions-admin-guide-8.png)

1. Cliquez sur **[!UICONTROL se connecter]**. Votre compte sera alors connecté.

   ![](assets/msi-actions-admin-guide-9.png)

>[!NOTE]
>
>S’il ne se connecte pas, copiez les informations d’identification de l’onglet « Configuration des actions » de Marketo Sales Insight et collez-les dans l’onglet Configuration .

## Lancer la synchronisation des données {#initiate-data-sync}

La synchronisation des champs d&#39;unification des données pour les actions de Sales Insight permet au système d&#39;extraire des informations sur la personne de votre base de données Marketo Engage vers votre base de données de Sales Insight Actions, en maintenant vos données de personnes à jour et en s&#39;assurant que les activités sont consignées dans les bons enregistrements sur Marketo et [!DNL Salesforce].

>[!CAUTION]
>
>Une fois que vous avez lancé la synchronisation des données, vous ne devez **pas** supprimer l’utilisateur d’origine sur votre instance Sales Insight Actions. Il s’agit de l’utilisateur auquel la première invitation a été envoyée.

1. Dans Marketo, cliquez sur **[!UICONTROL Admin]**.

   ![](assets/msi-actions-admin-guide-10.png)

1. Cliquez sur **[!UICONTROL Insight des ventes]**.

   ![](assets/msi-actions-admin-guide-11.png)

1. Cliquez sur l&#39;onglet **[!UICONTROL Configuration des actions]**. Dans la carte Synchronisation du champ d’action , cliquez sur **[!UICONTROL Synchroniser]**.

   ![](assets/msi-actions-admin-guide-12.png)

1. Un aperçu des champs qui seront synchronisés s’affiche. Cliquez sur **[!UICONTROL Démarrer la synchronisation]**.

   ![](assets/msi-actions-admin-guide-13.png)

   Les enregistrements de personne qui existent dans Marketo et [!DNL Salesforce] seront synchronisés avec votre compte Marketo Sales Apps.

   >[!NOTE]
   >
   >Pour en savoir plus sur la manière dont les données de personnes et d&#39;activités sont synchronisées entre les actions de Sales Insight, Marketo et Salesforce, [cliquez ici](/help/marketo/product-docs/marketo-sales-insight/actions/admin/sync-sales-action-data-with-marketo-and-salesforce.md){target="_blank"}.

## Inviter des utilisateurs individuels à participer à des actions MSI {#invite-individual-users-to-msi-actions}

1. Dans votre compte commercial Marketo, cliquez sur l’icône d’engrenage et sélectionnez **[!UICONTROL Paramètres]**.

   ![](assets/msi-actions-admin-guide-14.png)

1. Sous [!UICONTROL Paramètres d’administration], sélectionnez **[!UICONTROL Gestion des utilisateurs]**.

   ![](assets/msi-actions-admin-guide-15.png)

1. Cliquez sur **[!UICONTROL Actions]** et sélectionnez **[!UICONTROL Inviter des utilisateurs]**.

   ![](assets/msi-actions-admin-guide-16.png)

1. Saisissez les adresses e-mail et cliquez sur **[!UICONTROL Inviter]**.

   ![](assets/msi-actions-admin-guide-17.png)

>[!NOTE]
>
>Par défaut, tous les nouveaux membres sont ajoutés à l’équipe Tout le monde.

Vous recevrez un message de confirmation.

## Inviter des utilisateurs via CSV à des actions MSI {#invite-users-via-csv-to-msi-actions}

1. Dans votre compte commercial Marketo, cliquez sur l’icône d’engrenage et sélectionnez **[!UICONTROL Paramètres]**.

   ![](assets/msi-actions-admin-guide-18.png)

1. Sous [!UICONTROL Paramètres d’administration], sélectionnez **[!UICONTROL Gestion des utilisateurs]**.

   ![](assets/msi-actions-admin-guide-19.png)

1. Cliquez sur **[!UICONTROL Actions]** et sélectionnez **[!UICONTROL Inviter des utilisateurs via CSV]**.

   ![](assets/msi-actions-admin-guide-20.png)

1. Recherchez le fichier CSV sur votre ordinateur, sélectionnez-le, puis cliquez sur **[!UICONTROL Suivant]**.

   ![](assets/msi-actions-admin-guide-21.png)

1. Vérifiez que les champs sont correctement mappés et cliquez sur **[!UICONTROL Inviter]**.

   ![](assets/msi-actions-admin-guide-22.png)

Vous recevrez un message de confirmation une fois les invitations envoyées.

>[!NOTE]
>
>Une fois cette opération effectuée, vous pouvez mettre à niveau votre package MSI existant ou en installer un nouveau et passer à la [configuration des actions MSI dans Salesforce](/help/marketo/product-docs/marketo-sales-insight/actions/crm/salesforce-package-configuration/sales-insight-actions-configuration-in-salesforce.md){target="_blank"}.
