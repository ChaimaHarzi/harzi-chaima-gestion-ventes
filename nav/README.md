# ERP : solution « Gestion Vente »

L'ERP du projet est Dynamics 365 Sales sur Dataverse. Les objets personnalisés sont dans la solution
**« Gestion Vente »** (préfixe `gv_`).

Fichiers à placer ici :

- `GestionVente_solution.zip` : export de la solution (make.powerapps.com → Solutions → Gestion Vente → Exporter)
- captures du paramétrage (table, colonnes, rôles de sécurité)

## Objets

- **Table** `gv_demandederemise` : Client (Compte), Montant du devis, Pourcentage de remise, Motif, Statut, Date de décision
- **Formulaire** principal de la demande de remise
- **Application** pilotée par modèle « Gestion Ventes »
- **Rôles de sécurité** : Commercial, Manager commercial
