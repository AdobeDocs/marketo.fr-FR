---
unique-page-id: 15695874
description: Connectez votre canal [!DNL BrightTALK] à Marketo via LaunchPoint à l’aide d’informations d’identification d’utilisateur API uniquement.
title: Connecter [!DNL BrightTALK] à Marketo
exl-id: 5c6a12ec-301b-4dec-975c-24ec759ebb37
feature: Administration, Integrations
TQID: https://experienceleague.adobe.com/aTG1YcMaRTQSijLFHYKAjEQGo6ZrQTQ9-QVe7-ZZy6w
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 2%
---
# Connecter [!DNL BrightTALK] à Marketo {#connect-brighttalk-to-marketo}

Découvrez comment connecter votre canal [!DNL BrightTALK] à votre instance Marketo. Pour ce faire, vous devez être un administrateur pour les deux.

>[!NOTE]
>
>**Autorisations d’administration requises**

## Étapes dans [!DNL BrightTALK] {#steps-in-brighttalk}

1. Connectez-vous à [business.brighttalk.com/demandcentral](https://business.brighttalk.com/demandcentral/login){target="_blank"} et cliquez sur **[!UICONTROL Se connecter maintenant]**.

1. Sous [!UICONTROL Connecteur Marketo avancé], cliquez sur **[!UICONTROL Connecter]**.

1. L’écran des informations d’identification s’affiche et vous demande : ID client, secret client, URL du service d’identités et URL du service REST. Pour obtenir ces informations, connectez-vous à Marketo.

## Étapes dans Marketo {#steps-in-marketo}

>[!NOTE]
>
>À ce stade, vous devez configurer [!DNL API Only User Role] et [!DNL API User] afin de limiter les autorisations dont [!DNL BrightTALK] disposera dans votre instance Marketo. Des articles sont disponibles pour ces étapes.

1. Créez un [rôle d&#39;utilisateur API uniquement](/help/marketo/product-docs/administration/users-and-roles/create-an-api-only-user-role.md){target="_blank"}.

1. [Créez un utilisateur API](/help/marketo/product-docs/administration/users-and-roles/create-api-only-user.md){target="_blank"} en utilisant le rôle d’API [!DNL BrightTALK] que vous avez créé à l’étape 4.

1. Revenez à la zone **[!UICONTROL Admin]**.

1. Sous **[!UICONTROL Intégration]**, cliquez sur **[!UICONTROL LaunchPoint]**.

   ![](assets/connect-brighttalk-to-marketo-1.png)

1. Cliquez sur la liste déroulante **[!UICONTROL Nouveau]** et sélectionnez **[!UICONTROL Nouveau service]**.

   ![](assets/connect-brighttalk-to-marketo-2.png)

1. Saisissez un **[!UICONTROL nom d&#39;affichage]** de votre choix. Cliquez sur la liste déroulante **[!UICONTROL Service]** et sélectionnez **[!UICONTROL Personnalisé]**.

   ![](assets/connect-brighttalk-to-marketo-3.png)

1. Saisissez une [!UICONTROL Description] de votre choix. Cliquez sur la liste déroulante **[!UICONTROL Utilisateur de l’API uniquement]** et sélectionnez le [!DNL BrightTALK API User] que vous avez créé à l’étape 5. Cliquez sur **[!UICONTROL Créer]**.

   ![](assets/connect-brighttalk-to-marketo-4.png)

1. Cliquez sur **[!UICONTROL Afficher les détails]** pour le service personnalisé que vous venez de créer.

   ![](assets/connect-brighttalk-to-marketo-5.png)

1. Copiez et enregistrez l’**[!UICONTROL ID client]** et le **[!UICONTROL Secret client]**. Cliquez sur **[!UICONTROL Fermer]**.

   ![](assets/connect-brighttalk-to-marketo-6.png)

1. Sous **[!UICONTROL Intégration]**, sélectionnez **[!UICONTROL Services Web]**.

   ![](assets/connect-brighttalk-to-marketo-7.png)

1. Sous **[!UICONTROL API Rest]**, copiez et enregistrez le **[!UICONTROL point d’entrée]** et l’**[!UICONTROL identité]**.

   ![](assets/connect-brighttalk-to-marketo-8.png)

## Étapes supplémentaires dans [!DNL BrightTALK] {#additional-steps-in-brighttalk}

1. Revenez à l’écran de configuration du connecteur [!DNL BrightTALK] à partir de l’étape 3 et saisissez toutes les informations d’identification que vous avez copiées et enregistrées.

Une fois les informations d’identification authentifiées, vous avez officiellement connecté [!DNL BrightTALK] à Marketo. L’étape suivante consiste à déterminer les champs de données à synchroniser. Si vous avez besoin d&#39;aide, contactez [l&#39;assistance BrightTALK](https://www.brighttalk.com/){target="_blank"}.
