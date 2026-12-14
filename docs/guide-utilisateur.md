# Guide utilisateur : application « Gestion Ventes »

Ce guide explique comment utiliser le circuit d'approbation des demandes de remise.

## 1. Se connecter

1. Ouvrir https://make.powerapps.com (ou le lien de l'application fourni par l'administrateur).
2. Se connecter avec son compte Microsoft 365.
3. Ouvrir l'application **Gestion Ventes**.

Le menu de gauche contient :
- **Ventes** : Comptes, Contacts, **Demandes de remise**, Devis, Factures ;
- **Paramétrage et suivi** : **Politiques de remise**, **Journal des décisions**.

Ce que vous voyez dépend de votre rôle (Commercial, Manager commercial ou Directeur commercial).

## 2. Commercial

### 2.1 Créer une demande de remise
1. Menu **Demandes de remise** → **+ Nouveau**.
2. Remplir : **Name** (objet de la demande), **Client**, **Montant du devis**, **Pourcentage de remise**, **Motif**.
3. Cliquer sur **Enregistrer**.
   - Le **numéro de demande** (DR-0001, DR-0002…) est attribué automatiquement.
   - Le statut est **Brouillon** : la demande peut encore être modifiée.

### 2.2 Soumettre la demande
1. Ouvrir la demande en Brouillon.
2. Cliquer sur le bouton **Soumettre** en haut du formulaire.
3. Le statut passe à **En attente** et le circuit d'approbation démarre.

> Le bouton refuse la soumission si la demande n'est pas en Brouillon ou si aucun client n'est choisi.

### 2.3 Suivre la demande
Après quelques secondes, actualiser la demande (**Actualiser**) :
- **Approuvée** avec le niveau **Automatique** : la remise respecte le plafond automatique du client ;
- **En attente** : la demande attend la décision du manager ou du directeur (champ **Niveau d'approbation**) ;
- **Approuvée** ou **Refusée** : la décision est prise, et un e-mail vous a été envoyé.

Si une erreur survient (par exemple, client sans politique de remise), la demande revient en **Brouillon** et un e-mail d'erreur est envoyé.

### 2.4 Imprimer l'accord de remise
Sur une demande **Approuvée** :
- bouton **Accord de remise (PDF)** : le PDF est téléchargé ;
- ou **⋮ → Modèles Word → Accord de remise** : la version Word est téléchargée.

## 3. Manager commercial

### 3.1 Recevoir une demande
Quand une demande dépasse le plafond automatique du client, vous recevez un **e-mail** « Approbation requise » avec le client, le montant, le pourcentage et le motif.

### 3.2 Approuver ou refuser
1. Ouvrir la demande, puis cliquer sur **Traiter l'approbation**, ou cliquer sur le lien de l'e-mail.
2. Dans **Approbations → Reçues**, ouvrir la demande.
3. Choisir **Approuver** ou **Refuser**, écrire un **commentaire**, puis **Confirmer**.
4. La demande est mise à jour (statut, date de décision) et le commercial est prévenu.

### 3.3 Consulter le journal des décisions
Menu **Journal des décisions** : chaque ligne indique la demande, la décision, le niveau, le pourcentage, le commentaire, la date et le décideur.

## 4. Directeur commercial

Le directeur peut faire tout ce que fait le manager, et en plus :

### 4.1 Traiter les remises importantes
Les demandes qui dépassent le **plafond manager** lui sont envoyées (niveau **Directeur**). Le traitement est le même qu'au point 3.2.

### 4.2 Gérer les politiques de remise
1. Menu **Politiques de remise**.
2. Ouvrir Or, Argent ou Bronze et modifier le **plafond automatique** et le **plafond manager** (en %).
3. Pour changer la catégorie d'un client : ouvrir le **Compte** → champ **Politique de remise**.

| Politique | Plafond automatique | Plafond manager |
|---|---|---|
| Or | 10 % | 20 % |
| Argent | 5 % | 15 % |
| Bronze | 2 % | 10 % |

## 5. Questions fréquentes

| Question | Réponse |
|---|---|
| Je ne vois pas le bouton Soumettre | Appuyer sur Ctrl+F5 pour recharger l'application |
| Ma demande reste En attente | Elle attend la décision du manager ou du directeur (voir Niveau d'approbation) |
| Le bouton « Traiter l'approbation » affiche un message | Il est réservé au Manager et au Directeur commercial |
| L'accord de remise est refusé | Il n'est disponible que pour une demande Approuvée |
| Ma demande est revenue en Brouillon | Une erreur a eu lieu (client ou politique manquant) : corriger puis soumettre à nouveau |

## 6. Accès aux données par l'API (utilisateurs avancés)

Les données sont lisibles en JSON par l'API Web OData, par exemple :
`https://orgb54e6c45.crm4.dynamics.com/api/data/v9.2/gv_demandederemises?$select=gv_numerodedemande,gv_name,gv_statut`
Voir `docs/api-odata.md`.
