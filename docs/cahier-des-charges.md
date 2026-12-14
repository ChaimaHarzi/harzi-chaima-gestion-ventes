# Cahier des charges : circuit d'approbation des demandes de remise

Projet ERP (IGL5) — Auteure : Chaima Harzi — Date de remise : 15/12/2026

## 1. Contexte

Une entreprise commerciale utilise un ERP pour gérer ses clients et ses devis.
Les commerciaux accordent parfois des remises pour conclure une vente. Aujourd'hui, ces remises sont
validées par e-mail ou à l'oral : il n'y a ni règle claire, ni trace des décisions, ni document officiel.

L'objectif est de mettre en place, dans l'ERP, un **circuit d'approbation des demandes de remise**,
avec des règles automatiques selon le niveau du client et un historique complet des décisions.

## 2. Périmètre

**Inclus :**
- la saisie et le suivi des demandes de remise ;
- les politiques de remise par catégorie de client (Or, Argent, Bronze) ;
- l'approbation automatique ou par le manager / le directeur ;
- les notifications par e-mail et les relances ;
- le journal des décisions ;
- l'accord de remise imprimable (Word / PDF) ;
- l'accès aux données par une API (OData).

**Exclus :** la création des devis et des factures (fonctions standard de Dynamics 365 Sales),
la comptabilité, la gestion des stocks.

## 3. Acteurs

| Acteur | Description |
|---|---|
| Commercial | Crée et soumet les demandes de remise pour ses clients |
| Manager commercial | Valide les remises moyennes (au-dessus du plafond automatique) |
| Directeur commercial | Valide les remises importantes (au-dessus du plafond manager) et fixe les politiques |
| Système (Power Automate) | Applique les règles, notifie, trace et relance |

## 4. Besoins fonctionnels

| Réf. | Besoin | Priorité |
|---|---|---|
| BF1 | Le commercial crée une demande : client, montant du devis, pourcentage de remise, motif | Haute |
| BF2 | Chaque demande reçoit un numéro unique automatique (DR-0001, DR-0002…) | Haute |
| BF3 | Une demande commence en **Brouillon** et peut être modifiée tant qu'elle n'est pas soumise | Haute |
| BF4 | Le commercial **soumet** la demande, qui passe **En attente** | Haute |
| BF5 | Chaque client a une **politique de remise** (Or, Argent, Bronze) avec un plafond automatique et un plafond manager | Haute |
| BF6 | Si le pourcentage ≤ plafond automatique, la demande est **approuvée automatiquement** | Haute |
| BF7 | Si le pourcentage ≤ plafond manager, le **manager** reçoit une demande d'approbation | Haute |
| BF8 | Au-delà, le **directeur** reçoit la demande d'approbation | Haute |
| BF9 | L'approbateur approuve ou refuse, avec un **commentaire** | Haute |
| BF10 | Le statut, le niveau d'approbation et la date de décision sont mis à jour automatiquement | Haute |
| BF11 | Chaque décision est enregistrée dans un **journal** (décision, niveau, %, commentaire, date, décideur) | Haute |
| BF12 | Le commercial est **notifié par e-mail** de la décision | Moyenne |
| BF13 | Un **accord de remise** imprimable (PDF) est produit pour une demande approuvée | Moyenne |
| BF14 | Les clients des demandes approuvées depuis plus de 7 jours sont **relancés** chaque jour | Basse |
| BF15 | Les données sont accessibles par une **API OData** pour d'autres applications | Basse |
| BF16 | En cas d'erreur de traitement, la demande revient en **Brouillon** et une alerte est envoyée | Moyenne |

## 5. Règles de gestion

| Réf. | Règle |
|---|---|
| RG1 | Statuts possibles : Brouillon → En attente → Approuvée ou Refusée |
| RG2 | Une demande ne peut être soumise que si elle est en Brouillon et possède un client |
| RG3 | Plafonds : Or 10 % / 20 %, Argent 5 % / 15 %, Bronze 2 % / 10 % (automatique / manager) |
| RG4 | Seuls le Manager et le Directeur commercial peuvent traiter une approbation |
| RG5 | Seul le Directeur commercial peut modifier les politiques de remise |
| RG6 | L'accord de remise n'est disponible que pour une demande Approuvée |
| RG7 | Une décision enregistrée dans le journal n'est pas modifiable par le commercial |

## 6. Besoins non fonctionnels

| Réf. | Besoin |
|---|---|
| BNF1 | **Sécurité** : accès par compte Microsoft 365 ; droits par rôle de sécurité (Commercial, Manager, Directeur) |
| BNF2 | **Traçabilité** : chaque décision est historisée avec son auteur et sa date |
| BNF3 | **Ergonomie** : interface Dynamics 365 en français, boutons métier sur le formulaire |
| BNF4 | **Fiabilité** : gestion des erreurs dans le flux (bloc Try/Catch) |
| BNF5 | **Portabilité** : tout est regroupé dans une solution exportable et versionnée (1.0.0.x) |
| BNF6 | **Interopérabilité** : API Web OData v4 standard |

## 7. Solution technique retenue

| Composant | Technologie |
|---|---|
| ERP | Dynamics 365 Sales (Dataverse), successeur de Dynamics NAV |
| Application | Application pilotée par modèle « Gestion Ventes » |
| Automatisation | Power Automate (flux cloud, connecteur Approbations) |
| États | Modèle Word Dynamics 365 (export PDF) |
| API | API Web OData v4 de Dataverse |
| Gestion de projet | GitHub (Issues, Projects Kanban, branches, Pull Requests) |

## 8. Livrables

- Solution « Gestion Vente » exportée (`nav/GestionVente_solution.zip`)
- Diagrammes (cas d'utilisation, BPMN, cycle de vie, modèle de données)
- Guide utilisateur
- Rapport final, présentation et vidéo de démonstration

## 9. Planning

| Étape | Date |
|---|---|
| Analyse, cahier des charges, modélisation | 13/12/2026 |
| Tables, application, rôles, flux | 13–14/12/2026 |
| Fonctionnalités avancées (approbation 3 niveaux, journal, boutons, état, API) | 14/12/2026 |
| Documentation, rapport, présentation | 14–15/12/2026 |
| Remise du projet | 15/12/2026 |
