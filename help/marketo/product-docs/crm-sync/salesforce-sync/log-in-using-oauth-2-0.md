---
description: Découvrez comment connecter Marketo et Salesforce à l’aide d’OAuth 2.0. Configurez une application cliente externe dans Salesforce et autorisez Marketo à se synchroniser en toute sécurité sans partager les informations d’identification.
title: Se connecter à l’aide d’OAuth 2.0
exl-id: 0a70505d-d2b8-4dc9-ad11-decc86588f7f
feature: Salesforce Integration
TQID: 'https://experienceleague.adobe.com/DG57bnPnHcwgMX16fmboe5t0W3anVkVt4BNba3ltgqI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 1%
---
# Se connecter à l’aide d’OAuth 2.0 {#log-in-using-oauth-2-0}

Salesforce utilise le protocole OAuth pour permettre aux utilisateurs des applications d’accéder en toute sécurité aux données (d’authentifier l’application à l’aide d’OAuth 2.0) sans avoir à révéler leurs informations de connexion. Vous trouverez ci-dessous les étapes à effectuer pour connecter et synchroniser Marketo Engage avec Salesforce en toute sécurité.

>[!IMPORTANT]
>
>Pour connecter Marketo et [!DNL Salesforce] à l’aide d’OAuth, connectez-vous à Marketo via un navigateur privé (incognito) comme afin d’éviter de vous connecter à [!DNL Salesforce] avec un nom d’utilisateur incorrect.

## Configurer l’application cliente externe {#set-up-external-client-app}

>[!NOTE]
>
>En septembre 2025, Salesforce a commencé à restreindre l’utilisation de [Applications connectées](https://help.salesforce.com/s/articleView?id=005132365&type=1){target="_blank"}. Pour les utilisateurs existants qui ont configuré une application connectée en fonction de notre documentation, vous pouvez ajouter l’autorisation « Approuver les applications connectées désinstallées » au profil de l’utilisateur de la synchronisation Marketo ou créer une application cliente externe à l’aide des instructions ci-dessous.

1. Dans Salesforce, cliquez sur l’icône d’engrenage et sélectionnez **Configurer**.

   ![](assets/log-in-using-oauth-1.png)

1. Dans la zone Recherche rapide, saisissez `App Manager`, puis sélectionnez **App Manager**.

   ![](assets/log-in-using-oauth-2.png)

1. Cliquez Sur **Nouvelle Application Cliente Externe**.

   ![](assets/log-in-using-oauth-3.png)

1. Renseignez les détails sous _Informations de base_. Définissez _État de distribution_ sur **Local**.

   ![](assets/log-in-using-oauth-4.png)

1. Développez la section **API (Activer les paramètres OAuth)** et cochez la case **[!UICONTROL Activer OAuth]**. Pour _l&#39;URL de rappel_, saisissez `https://app.marketo.com/salesforce/getSfdcOAuthTokensRedirect`. Select de toutes les portées OAuth disponibles et cliquez sur la flèche de droite pour les ajouter.

   ![](assets/log-in-using-oauth-5.png)

1. Sous _Activation du flux_, assurez-vous qu’aucune case n’est sélectionnée.

   ![](assets/log-in-using-oauth-6.png)

1. Sous _Sécurité_, assurez-vous que seules les options **Exiger un secret pour le flux du serveur web**, **Exiger un secret pour le flux du jeton d’actualisation** et **Exiger une clé d’épreuve pour l’échange de code (PKCE)...** sont sélectionnées.

   ![](assets/log-in-using-oauth-7.png)

1. Ignorez les quatre dernières sections et cliquez sur **Créer**.

   ![](assets/log-in-using-oauth-8.png)

1. Une fois la nouvelle application client externe créée, sélectionnez l’onglet **Paramètres** et développez la section **Paramètres OAuth**.

   ![](assets/log-in-using-oauth-9.png)

1. Cliquez sur le bouton **Clé et secret du client** pour ouvrir un nouvel onglet. Copiez et enregistrez les deux nombres (vous en aurez besoin ultérieurement pour les utiliser dans Marketo Engage).

   ![](assets/log-in-using-oauth-10.png)

## Configuration de Marketo {#set-up-marketo}

>[!PREREQUISITES]
>
>* L’accès à l’API doit être activé pour l’utilisateur de la synchronisation Salesforce (si vous êtes un utilisateur de Salesforce Professional Edition, cet accès n’est pas disponible par défaut ; contactez votre chargé de compte Salesforce).
>* L’utilisateur de la synchronisation Marketo doit être créé dans Salesforce.
>* Les bloqueurs de fenêtres contextuelles sont désactivés.
>* L’application connectée est créée et les [!UICONTROL Clé du client] et [!UICONTROL Secret du client] peuvent être utilisés.
>* Contactez l’assistance technique de [Marketo](https://experienceleague.adobe.com/fr/support) pour activer les fonctionnalités suivantes : activer OAuth pour la synchronisation SFDC, exiger un secret pour le flux de jeton d’actualisation et une clé de BAT pour l’échange de code (PKCE).

>[!CAUTION]
>
>Masquez tous les champs dont vous n’avez pas besoin dans Marketo auprès de l’utilisateur de synchronisation avant de cliquer sur **[!UICONTROL Synchroniser les champs]**. Une fois que vous avez cliqué sur Synchroniser les champs , tous les champs que l’utilisateur peut voir dans SFDC sont créés de manière permanente dans Marketo et ne peuvent pas être supprimés.

1. Dans la section Marketo Admin , cliquez sur **[!UICONTROL CRM]**, puis sur **[!UICONTROL Synchroniser avec Salesforce]**.

   ![](assets/log-in-using-oauth-11.png)

1. Ajoutez les informations Clé du client et Secret du client que vous avez précédemment enregistrées et cliquez sur et **[!UICONTROL Enregistrer]**.

   ![](assets/log-in-using-oauth-12.png)

1. Sur la page de synchronisation de Marketo Salesforce, cliquez sur le bouton **[!UICONTROL Se connecter avec Salesforce]**.

   ![](assets/log-in-using-oauth-13.png)

   >[!CAUTION]
   >
   >Si les champs Nom d’utilisateur/Mot de passe/Jeton s’affichent et non un bouton « Se connecter avec Salesforce », votre abonnement Marketo est activé pour l’authentification de base. Reportez-vous à la section [Configuration de Marketo avec une authentification de base](/help/marketo/product-docs/crm-sync/salesforce-sync/setup/enterprise-unlimited-edition/step-3-of-3-connect-marketo-and-salesforce-enterprise-unlimited.md){target="_blank"}. Une fois que la synchronisation commence à utiliser un ensemble d’informations d’identification, il n’est plus possible de basculer sur les informations d’identification ou l’abonnement Salesforce. Pour qu’Oauth 2.0 soit configuré pour votre authentification Salesforce, contactez [l’assistance Marketo](https://experienceleague.adobe.com/support/v2/?lang=fr){target="_blank"}.

1. Un pop-up s’affiche avec la page de connexion à Salesforce. Saisissez vos informations d’identification « Utilisateur de synchronisation Marketo » et connectez-vous.

   ![](assets/log-in-using-oauth-14.png)

1. Saisissez le code de vérification que vous avez reçu par e-mail (envoyé par Salesforce) et cliquez sur **[!UICONTROL Vérifier]**.

   ![](assets/log-in-using-oauth-15.png)

1. Une fois la vérification effectuée, la page d’accès s’affiche pour demander l’accès. Cliquez Sur **[!UICONTROL Autoriser]**.

   ![](assets/log-in-using-oauth-16.png)

1. Dans quelques minutes, un pop-up apparaîtra dans Marketo. Cliquez Sur **[!UICONTROL Confirmer Les Informations D&#39;Identification]**.

   ![](assets/log-in-using-oauth-17.png)

1. Une fois la synchronisation des champs terminée, cliquez sur **[!UICONTROL Démarrer la synchronisation Salesforce]**.

   ![](assets/log-in-using-oauth-18.png)

1. Cliquez sur **[!UICONTROL Démarrer la synchronisation]**.

   ![](assets/log-in-using-oauth-19.png)

Votre synchronisation entre Marketo et [!DNL Salesforce] est maintenant en cours.

![](assets/log-in-using-oauth-20.png)

>[!MORELIKETHIS]
>
>* [Étape 1 sur 3 : ajouter des champs Marketo à Salesforce (Entreprise/Illimité)](/help/marketo/product-docs/crm-sync/salesforce-sync/setup/enterprise-unlimited-edition/step-1-of-3-add-marketo-fields-to-salesforce-enterprise-unlimited.md){target="_blank"}
>* [Étape 2 sur 3 : création d’un utilisateur Salesforce pour Marketo (Entreprise/Illimité)](/help/marketo/product-docs/crm-sync/salesforce-sync/setup/enterprise-unlimited-edition/step-2-of-3-create-a-salesforce-user-for-marketo-enterprise-unlimited.md){target="_blank"}
>* [Installer le package Marketo Sales Insight dans Salesforce AppExchange](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/installation/install-marketo-sales-insight-package-in-salesforce-appexchange.md){target="_blank"}
>* [Configurer Marketo Sales Insight dans Salesforce Enterprise/Unlimited](/help/marketo/product-docs/marketo-sales-insight/msi-for-salesforce/configuration/configure-marketo-sales-insight-in-salesforce-enterprise-unlimited.md){target="_blank"}
