---
description: Découvrez les diagnostics et messages d’erreur Salesforce pour la journalisation des données ayant échoué. Accédez à la page Diagnostics et utilisez l’aide-mémoire d’erreur pour résoudre les problèmes.
title: Diagnostics Salesforce
exl-id: c449f938-9615-47cb-b232-613ec29068a3
feature: Sales Insight Actions
TQID: 'https://experienceleague.adobe.com/FMRaCIwUGnTuyrIEi%2D%2D%2D7I4Tir-uwrZnzYWZxrOkwWg'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: 412786a7-b8da-5b9d-8c3f-2539a3faad9f
    internal-label: Sales Insight Actions
subfeature_v2:
  - id: edcca97f-2314-445f-9a79-3ac30a2a9c27
    internal-label: Salesforce integration
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 8455d9f4c40906c879762c1ba94abe3945b6a8fb
workflow-type: tm+mt
source-wordcount: '1399'
ht-degree: 1%
---
# [!DNL Salesforce] Diagnostics {#salesforce-diagnostics}

Une partie de notre intégration [!DNL Salesforce] comprend une page de diagnostic [!DNL Salesforce] dans l’application web. Cette page capture les erreurs de la journalisation des données ayant échoué dans [!DNL Salesforce]. Les erreurs peuvent s’avérer utiles, mais ne sont pas toujours lisibles. C’est pourquoi nous avons élaboré un aide-mémoire qui permet d’expliquer les messages d’erreur.

## Accéder aux diagnostics {#access-diagnostics}

1. Cliquez sur l’icône d’engrenage et sélectionnez **[!UICONTROL Paramètres]**.

   ![](assets/salesforce-diagnostics-1.png)

1. Sous [!UICONTROL Intégrations], cliquez sur **[!UICONTROL Diagnostics]**.

   ![](assets/salesforce-diagnostics-2.png)

## Aide-mémoire d’erreur {#error-cheat-sheet}

**Erreur :** API_CURRENTLY_DISABLED
**Catégorie :** Accès/Validation
**Message :** API désactivée pour cet utilisateur
**Que se passe-t-il :** l’utilisateur n’a pas accès à l’API ?
**Étapes de dépannage :** [!DNL Salesforce] l’administrateur doit accorder l’accès à l’API utilisateur.

**Erreur :** ÉCHEC_AUTHENTIFICATION
**Catégorie :** Authentification
**Message :** invalid_grant : échec de l&#39;authentification
**Que se passe-t-il :** échec de l&#39;authentification
**Étapes de dépannage :** Déconnectez-vous de [!DNL Salesforce], puis reconnectez-vous.

**Erreur :** CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY
**Catégorie :** Accès/Validation
**Message:** {« errorCode »:« INVALID_SESSION_ID »,« message »:« Session expirée ou non valide »}
**Que se passe-t-il :**

1 - Le code de déclencheur entraîne l’échec de la mise à jour.
2 - L’utilisateur ne dispose pas d’autorisations d’écriture au niveau de l’objet sur l’objet donné.

**Étapes De Dépannage :**

1 - Déclencheur de révision ayant échoué
2 - Accordez à l’utilisateur l’accès en écriture pour l’objet OU désactivez la fonctionnalité qui tente d’écrire dans l’objet.

**Erreur :** CANNOT_UPDATE_CONVERTED_LEAD
**Catégorie :** Autre
**Message :** ne peut pas référencer le prospect converti
**Ce qui se passe :** Nous essayons de nous connecter à un prospect converti lors de la journalisation de l’activité la plus récente pour les contacts et les prospects. J&#39;en ai aussi vu quelques-unes pour les emplacements.
**Étapes de dépannage :** signalez toute instance de ce type à notre [équipe d&#39;assistance](https://experienceleague.adobe.com/support/v2/?lang=fr).

**Erreur :** ENTITY_IS_LOCKED
**Catégorie :** Accès/Validation
**Message :** l&#39;entité est verrouillée pour modification
**Que se passe-t-il ?** L&#39;enregistrement est en cours d&#39;approbation, il est verrouillé de toute modification supplémentaire jusqu&#39;à ce qu&#39;il soit approuvé ou refusé par une personne propriétaire de l&#39;approbation.
**Étapes de dépannage :** Voir ci-dessus.

**Erreur :** EXPIRED_ACCESS
**Catégorie :** Authentification
**Message :** invalid_grant : jeton d&#39;accès/actualisation expiré
**Événement :** Le jeton d’accès ou d’actualisation a expiré. Les jetons expirent en fonction des paramètres de session [&#x200B; dans  [!DNL Salesforce]](https://salesforce.stackexchange.com/questions/10759/invalid-grant-expired-access-refresh-token-error-when-authenticating-access-via).
**Étapes de dépannage :** Vous devrez vous authentifier à nouveau. Déconnectez la connexion [!DNL Salesforce] et reconnectez-vous.

**Erreur :** FAILED_WRITE
**Catégorie :** Intermittente
**Message :** fin du fichier atteinte
**Que se passe-t-il :** problème de performances avec [!DNL Salesforce], probablement dû à des déclencheurs sous-optimaux côté client.
**Étapes de dépannage :** La logique de reprise doit gérer cela. Si cela ne fonctionne toujours pas, contactez votre administrateur [!DNL Salesforce] pour résoudre un problème de déclencheur.

**Erreur :** FIELD_CUSTOM_VALIDATION_EXCEPTION
**Catégorie :** Accès/Validation
**Message :** varie d’un client à l’autre.
**Ce qui se passe :** Échec d&#39;une règle de validation personnalisée pour l&#39;objet.
**Étapes de dépannage :** vérifiez la règle de validation personnalisée à l’origine de cette erreur. Comme il s’agit d’une règle personnalisée, l’erreur doit être traitée de manière ponctuelle.

**Erreur :** FIELD_FILTER_VALIDATION_EXCEPTION
**Catégorie :** Accès/Validation
**Message :** La valeur n&#39;existe pas ou ne correspond pas aux critères de filtre
**Que se passe-t-il :** données incorrectes existantes dans [!DNL Salesforce] appliquées lors de la mise à jour ?
**Étapes de dépannage :** Voir ci-dessus.

**Erreur :** FIELD_INTEGRITY_EXCEPTION
**Catégorie :** Accès/Validation
**Message :** Le pays/territoire existant ne reconnaît pas la valeur d&#39;état pour le champ : Code d&#39;état/province
**Que se passe-t-il :** données incorrectes existantes dans [!DNL Salesforce] appliquées lors de la mise à jour ?
**Étapes de dépannage :** Voir ci-dessus.

**Erreur :** INACTIVE_ORGANIZATION
**Catégorie :** Authentification
**Message :** invalid_grant : organisation inactive
**Que se passe-t-il :** Votre organisation [!DNL Salesforce] n’est plus active.
**Étapes de dépannage :** Déconnectez-vous puis reconnectez-vous de [!DNL Salesforce].

**Erreur :** INACTIVE_USER
**Catégorie :** Authentification
**Message :** invalid_grant : inactive user
**Que se passe-t-il :** l’utilisateur [!DNL Salesforce] n’est plus actif ?
**Étapes de dépannage :** Déconnectez-vous puis reconnectez-vous de [!DNL Salesforce].

**Erreur :** INSERT_UPDATE_DELETE_NOT_ALLOWED_DURING_MAINTENANCE
**Catégorie :** Intermittente
**Message :** (aucun message supplémentaire)
**Que se passe-t-il : l’instance** [!DNL Salesforce] est en mode de maintenance ?
**Étapes de dépannage :** Attendez que la maintenance du système soit terminée, puis réessayez de vous connecter.

**Erreur :** INSUFFISANT_ACCESS_ON_CROSS_REFERENCE_ENTITY
**Catégorie :** Accès/Validation
**Message :** droits d&#39;accès insuffisants sur l&#39;ID d&#39;objet
**Que se passe-t-il :** aucun accès à l&#39;enregistrement parent pour une tâche ?
**Étapes de dépannage :** Voir ci-dessus.

**Erreur :** INSUFFISANT_ACCESS_OR_READONLY
**Catégorie :** Accès/Validation
**Message :** droits d&#39;accès insuffisants sur l&#39;ID d&#39;objet
**Ce qui se passe :** La journalisation de l&#39;activité la plus récente ne peut pas modifier l&#39;enregistrement spécifique car l&#39;utilisateur ne dispose pas d&#39;un accès en écriture.
**Étapes de dépannage :** Accorder à l’utilisateur l’accès dans [!DNL Salesforce] OU désactiver la journalisation de l’activité la plus récente pour cet objet pour cet utilisateur.

**Erreur :** INVALID_FIELD
**Catégorie :** Intermittente
**Message:** Net::ReadTimeout
**Ce qui se passe : la requête** expire. Cela est probablement dû à la lenteur excessive des transactions.
**Étapes de dépannage :** passez en revue les personnalisations existantes pour identifier les responsables potentiels des problèmes de latence et/ou désactivez la journalisation de l’activité la plus récente pour un ou tous les objets afin de réduire la charge.

**Erreur :** INVALID_FIELD_FOR_INSERT_UPDATE
**Catégorie :** Accès/Validation
**Message :** Impossible de créer/mettre à jour les champs : MSE_Replied__c. Vérifiez les paramètres de sécurité de ce champ.
**Que se passe-t-il :** les utilisateurs ne disposent pas d’un accès en écriture aux champs personnalisés Sales Insight Actions nécessaires pour effectuer la transaction de journalisation de l’activité la plus récente ? L’équipe a peut-être installé le package mais n’a pas activé les champs corrects pour les utilisateurs.
**Étapes de dépannage :** [!DNL Salesforce] l’administrateur doit accorder l’accès aux champs personnalisés OU désactiver la journalisation de l’activité la plus récente.

**Erreur :** INVALID_GRANT
**Catégorie :** Authentification
**Message :** invalid_grant : ip restreinte
**Que se passe-t-il :** Nous essayons d’accéder à votre [!DNL Salesforce], mais des restrictions d’adresse IP sont en place qui nous empêchent de le faire.
**Étapes de dépannage :** Votre administrateur [!DNL Salesforce] devra nos adresses IP. Les utilisateurs doivent contacter le support technique pour obtenir les adresses IP.

**Erreur :** INVALID_TYPE
**Catégorie :** Accès/Validation
**Message :** CreatedDate, (ID SELECT DES TÂCHES) DU lead où l’e-mail=&#39;emailid&#39;^ERROR au type `Row:1:Column:53sObject` &#39;Lead&#39; n’est pas pris en charge. Si vous essayez d’utiliser un objet personnalisé, assurez-vous d’ajouter « __c » après le nom de l’entité. Référencez votre WSDL ou l’appel descriptif pour les noms appropriés
**Que se passe-t-il ?** Nous tentons d&#39;interroger un type d&#39;objet de Salesforce auquel l&#39;utilisateur n&#39;a pas accès. Cela est probablement dû au fait que l’utilisateur ne dispose pas du droit d’accès à l’objet de lead.
**Étapes de dépannage :** accordez l’accès en lecture et mise à jour à l’objet de lead dans Salesforce ou désactivez la journalisation des e-mails et la journalisation de l’activité la plus récente dans les enregistrements de lead.

**Erreur :** QUERY_TIMEOUT
**Catégorie :** Intermittente
**Message :** Votre requête était en cours d&#39;exécution depuis trop longtemps
**Que se passe-t-il :** Voir ci-dessus.
**Étapes de dépannage :** La logique de reprise doit gérer cela. Si cela ne fonctionne toujours pas, contactez votre administrateur [!DNL Salesforce] pour résoudre un problème de déclencheur.

**Erreur :** REQUEST_LIMIT_EXCEEDED
**Catégorie :** Intermittente
**Message :**
1 - Limite de ConcurrentPerOrgLongTxn dépassée
2 - Nombre maximal de demandes dépassé
3 - DemandeConcurrente
**Que se passe-t-il :**
1 - Limite de demandes simultanées dépassée, probablement en raison d’un code de déclencheur inefficace.
2 - Trop d’intégrations placent l’organisation au-delà de la fenêtre dynamique de 24 heures.
**Étapes de dépannage :**
1 - Examinez les déclencheurs existants sur les objets concernés. Désactivez éventuellement la journalisation cumulée pour un ou plusieurs objets.
2 - Achetez d’autres appels API auprès de [!DNL Salesforce]. Désactivez éventuellement la journalisation cumulée pour un ou plusieurs objets.

**Erreur :** REQUIRED_FIELD_MISSING
**Catégorie :** Accès/Validation
**Message :** Les champs obligatoires sont manquants : `[Amount_Committed_Private_Capital__c]`
**Que se passe-t-il :** Cela se produit généralement pour la journalisation de l’activité la plus récente. Les champs personnalisés ont été configurés pour être obligatoires, mais contiennent des valeurs vides. Cela peut se produire si l’enregistrement a été créé avec une valeur vide du champ personnalisé, puis rendu obligatoire. Le caractère obligatoire est appliqué lorsque nous tentons de mettre à jour l’enregistrement, même si nous ne touchons pas au champ personnalisé.
**Étapes de dépannage :** mettez à jour manuellement les valeurs des champs manquants. Vous pouvez ensuite réessayer le message à partir des actions Sales Insight.

**Erreur :** SERVER_UNAVAILABLE
**Catégorie :** Intermittente
**Message :** serveur trop occupé
**Que se passe-t-il :** problème de performances avec [!DNL Salesforce], probablement dû à des déclencheurs sous-optimaux par le client
**Étapes de dépannage :** La logique de reprise doit gérer cela. Si cela ne fonctionne toujours pas, contactez votre administrateur [!DNL Salesforce] pour résoudre un problème de déclencheur.

**Erreur :** TXN_SECURITY_NO_ACCESS
**Catégorie :** Accès/Validation
**Message :** L’opération que vous avez demandée n’est pas autorisée en raison d’une politique de sécurité de votre organisation. Contactez l’administration.
**Que se passe-t-il :** une restriction de sécurité a été configurée ? (voir l’ID <https://developer.salesforce.com/forums/?id="record>)
**Étapes de dépannage :** Parlez à votre administrateur [!DNL Salesforce] et voyez quelle peut être la restriction spécifique.

**Erreur :** UNABLE_TO_LOCK_ROW
**Catégorie :** Intermittente
**Message :** impossible d&#39;obtenir l&#39;accès exclusif à cet enregistrement ou 1 enregistrement : « ID d&#39;enregistrement »
**Ce qui se passe :** il y a probablement un déclencheur qui entraîne plusieurs tentatives d’accès au même enregistrement, peut-être dans le cas d’un e-mail de groupe.
**Étapes de dépannage :** La logique de reprise doit gérer cela. Si cela ne fonctionne toujours pas, contactez votre administrateur [!DNL Salesforce] pour résoudre un problème de déclencheur.

**Erreur :** EXCEPTION_INCONNUE
**Catégorie :** Autre
**Message :** Exception Inconnue
**Que se passe-t-il :** exception non gérée dans [!DNL Salesforce].
**Étapes de dépannage :** Enregistrez un dossier avec [!DNL Salesforce] et copiez les valeurs numériques dans le message d’erreur. Ce code [!DNL Salesforce] ne gère pas correctement une erreur.
