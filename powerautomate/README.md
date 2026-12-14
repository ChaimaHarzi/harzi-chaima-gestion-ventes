# Power Automate : flux

Les 3 flux cloud font partie de la solution « Gestion Vente » (export dans `/nav/GestionVente_solution.zip`).
Ils envoient leurs emails avec l'action **« Envoyer une notification par e-mail (V3) »**.

| Flux | Déclencheur | Rôle | État |
|---|---|---|---|
| Alerte demande en attente | Dataverse : ligne ajoutée ou modifiée, filtre `gv_statut eq 122870001` (En attente) | Envoie un email au manager commercial pour qu'il traite la demande | Testé ✅ |
| Reponse demande de remise | Dataverse : ligne modifiée, filtre `gv_statut eq 122870002 or gv_statut eq 122870003` (Approuvée ou Refusée) | Recherche le propriétaire de la demande dans **Utilisateurs** et envoie la décision par email au commercial | Testé ✅ |
| Relance clients | Planifié : tous les jours à 09:00 | Liste les demandes **Approuvées** dont la date de décision date de plus de 7 jours, puis, pour chacune (boucle), envoie une relance par email à son propriétaire | Testé ✅ |

## Détail des flux

### 1. Alerte demande en attente (flux de notification)
1. Déclencheur Dataverse sur la table `gv_demandederemise`, filtré sur le statut « En attente ».
2. Envoi d'un email au manager commercial avec le client, le montant du devis, le pourcentage et le motif.

### 2. Reponse demande de remise (flux du circuit de validation)
1. Déclencheur Dataverse filtré sur les statuts « Approuvée » et « Refusée ».
2. Recherche du commercial (propriétaire de la demande) dans la table **Utilisateurs**.
3. Envoi d'un email au commercial avec la décision.

### 3. Relance clients (flux planifié)
1. Récurrence quotidienne à 09:00.
2. Liste des demandes au statut « Approuvée » dont la date de décision est antérieure à 7 jours.
3. Boucle « Appliquer à chacun » : envoi d'un email de relance au propriétaire de chaque demande.

## Captures

Placer les captures de chaque flux dans `captures/` : vue d'ensemble du flux et historique d'une exécution réussie.
