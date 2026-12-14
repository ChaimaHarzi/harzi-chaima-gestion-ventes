Gestion des ventes : circuit de validation des demandes de remise
Projet individuel du module ERP (IGL5). Auteure : Chaima Harzi.

1. Présentation du projet
Dans une équipe commerciale, un commercial veut parfois accorder une remise à un client sur un devis. Au-delà d'un certain niveau, cette remise doit être validée par le manager commercial.

La solution permet :

au Commercial de créer une demande de remise (client, montant du devis, pourcentage, motif) et de suivre son statut ;
au Manager commercial d'approuver ou de refuser la demande ;
d'automatiser les notifications, l'approbation et les relances avec Power Automate.
Cycle de vie d'une demande : Brouillon → En attente → Approuvée ou Refusée.

2. Architecture de la solution
événement : demande enattente
décision du manager
Commercial
Application Power Apps« Gestion Ventes »
Manager commercial
ERP : Dynamics 365 SalesDataversesolution « Gestion Vente »
Flux « Alerte demande enattente »
Email / Teams au manager
Flux « Reponse demande deremise »
Email au commercial
Planification
Flux « Relance clients »
Choix technique : l'ERP utilisé est Dynamics 365 Sales (environnement d'essai sur Dataverse), successeur de Dynamics NAV dans l'écosystème Microsoft. Les objets personnalisés (table, formulaire, rôles, vues) sont regroupés dans la solution « Gestion Vente » (préfixe éditeur gv_).

Objets personnalisés
Objet	Type	Rôle
gv_demandederemise	Table	Demande de remise : Client (lien vers Compte), Montant du devis, Pourcentage de remise, Motif, Statut, Date de décision
Formulaire principal « Demande de remise »	Formulaire (page)	Saisie et consultation d'une demande
Gestion Ventes	Application pilotée par modèle	Application métier des commerciaux et managers
Commercial / Manager commercial	Rôles de sécurité	Droits différents selon le profil
Valeurs du choix Statut : Brouillon (122870000), En attente (122870001), Approuvée (122870002), Refusée (122870003).

3. Contenu du dépôt
Dossier	Contenu
docs	Cahier des charges, diagrammes (cas d'utilisation, BPMN), guide utilisateur
nav	Export de la solution ERP « Gestion Vente » (.zip) et description des objets
powerapps	Application exportée et captures d'écran
powerautomate	Flux exportés (.zip) et description de chaque flux
rapport	Rapport final (PDF)
presentation	Support de soutenance et lien vers la vidéo de démonstration
4. Installation et import
Disposer d'un environnement Power Platform avec Dataverse et Dynamics 365 Sales (par exemple un environnement d'essai Dynamics 365 Sales). La solution dépend de solutions gérées de Dynamics 365 Sales (msdynce_Sales, msdynce_AppCommon, msdynce_ProductManagement…), car la demande de remise est liée à la table Compte.
Ouvrir https://make.powerapps.com → choisir l'environnement → Solutions → Importer une solution.
Sélectionner le fichier nav/GestionVente_solution.zip puis suivre l'assistant.
Après l'import : Publier toutes les personnalisations.
Activer les flux de la solution (Power Automate → Mes flux / Solutions) et reconnecter les connexions (Dataverse, Outlook).
Affecter les rôles de sécurité Commercial et Manager commercial aux utilisateurs de démonstration.
5. Comptes et rôles de démonstration
Toutes les données sont fictives.

Rôle	Ce qu'il peut faire
Commercial	Créer, modifier, consulter et supprimer ses demandes de remise ; voir le statut
Manager commercial	Consulter toutes les demandes, approuver ou refuser
Les comptes de démonstration (adresses du tenant d'essai) seront ajoutés ici.

6. Captures d'écran
Application « Gestion Ventes » : liste des demandes

Application Gestion Ventes

Formulaire d'une demande de remise

Formulaire de demande de remise

Vue du rôle Manager commercial

Rôle Manager commercial

7. Ressources externes utilisées
Documentation Microsoft Learn : Power Apps (applications pilotées par modèle), Dataverse, Power Automate
Ajouter ici tout tutoriel ou modèle utilisé.
8. Suivi du projet
Le suivi se fait dans GitHub Projects : « Suivi du projet - Gestion des ventes » (colonnes 📌 Backlog, 📝 À faire, 🔄 En cours, 👀 En revue, ✅ Terminé), avec une Issue par tâche. Chaque fonctionnalité est développée dans sa propre branche et fusionnée par Pull Request.

