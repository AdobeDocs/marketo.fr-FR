---
unique-page-id: 2360287
description: Procédure de création d’un champ personnalisé dans Marketo Engage pour stocker et capturer des données pour des personnes ou des entreprises.
title: Créer un champ personnalisé dans Marketo
exl-id: 6face1d7-6a4e-412b-9708-6aa7e43e8c11
feature: Field Management
TQID: 'https://experienceleague.adobe.com/xdG07VzIcNYcqCsR3wfXHTGE07nsLYAvbM8QZZJf0oo'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
subfeature_v2:
  - id: f5e85a9b-a883-40d0-8759-f3651efb32e9
    internal-label: Field management
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '201'
ht-degree: 5%
---
# Créer un champ personnalisé dans Marketo {#create-a-custom-field-in-marketo}

Découvrez comment créer un champ personnalisé dans Marketo Engage pour stocker et capturer des données.

1. Dans Mon Marketo, cliquez sur **[!UICONTROL Admin]**.

   ![](assets/create-a-custom-field-in-marketo-1.png)

1. Cliquez Sur **[!UICONTROL Gestion Des Champs]**.

   ![](assets/create-a-custom-field-in-marketo-2.png)

   >[!TIP]
   >
   >Si vous souhaitez que les champs soient synchronisés avec votre CRM, créez-les dans le CRM et elles seront automatiquement créées dans Marketo.

1. Cliquez Sur **[!UICONTROL Nouveau Champ Personnalisé]**.

   ![](assets/create-a-custom-field-in-marketo-3.png)

1. Choisissez l&#39;objet _[!UICONTROL Object]_.

   ![](assets/create-a-custom-field-in-marketo-4.png)

   >[!NOTE]
   >
   >Bien que vous ne puissiez pas sélectionner vous-même l&#39;objet _Société_, vous pouvez en faire la demande en contactant le [support Marketo](https://experienceleague.adobe.com/support/v2/?lang=fr){target="_blank"}.

1. Choisissez le champ _[!UICONTROL Type]_. Cela modifiera son rendu dans les listes dynamiques et les formulaires dans Marketo.

   >[!TIP]
   >
   >Consultez le [Glossaire des types de champs personnalisés](/help/marketo/product-docs/administration/field-management/custom-field-type-glossary.md){target="_blank"}.

   ![](assets/create-a-custom-field-in-marketo-5.png)

1. Saisissez le _[!UICONTROL Nom]_ tel que vous souhaitez qu’il apparaisse dans Marketo (le _[!UICONTROL Nom de l’API]_ est généré automatiquement). Choisissez avec soin, car il ne peut pas être renommé après avoir été enregistré. Cliquez sur **[!UICONTROL Créer]** lorsque vous avez terminé.

>[!CAUTION]
>
>Les noms de champ ne peuvent pas commencer par les caractères suivants : **. &amp; +[]**

![](assets/create-a-custom-field-in-marketo-6.png)

>[!NOTE]
>
>Le nom de l’API est utilisé par l’API SOAP et d’autres processus principaux.

Vous pouvez désormais utiliser ce champ personnalisé dans les formulaires, les étapes de flux et les listes dynamiques.
