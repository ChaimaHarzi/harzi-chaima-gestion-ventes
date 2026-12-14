# Gestion des ventes : circuit d'approbation des demandes de remise

Projet individuel du module ERP (IGL5). Auteure : **Chaima Harzi**.

## 1. Présentation du projet

Dans une équipe commerciale, un commercial veut parfois accorder une remise à un client sur un devis.
Selon le **niveau du client** (politique Or, Argent ou Bronze) et le **pourcentage demandé**, la remise est :

- **approuvée automatiquement** si elle reste sous le plafond automatique ;
- envoyée au **Manager commercial** si elle dépasse ce plafond ;
- envoyée au **Directeur commercial** si elle dépasse aussi le plafond du manager.

Chaque décision est tracée dans un **journal des décisions**, et un **accord de remise** imprimable est produit pour les demandes approuvées.

Cycle de vie d'une demande : `Brouillon` → `En attente` → `Approuvée` ou `Refusée`.

### Fonctionnalités réalisées

| # | Fonctionnalité | Outil |
|---|---|---|
| 1 | Politiques de remise (Or, Argent, Bronze) liées aux clients + numérotation automatique `DR-0001` | Dataverse |
| 2 | Journal des décisions (qui, quand, quel niveau, quel commentaire) | Dataverse |
| 3 | Rôles de sécurité : Commercial, Manager commercial, Directeur commercial | Dataverse |
| 4 | Flux d'approbation à 3 niveaux (Approvals, variables, gestion d'erreur Try/Catch) | Power Automate |
| 5 | Boutons métier sur le formulaire : Soumettre, Traiter l'approbation | Power Apps (commandes) |
| 6 | État « Accord de remise » (modèle Word, export PDF) | Dynamics 365 |
| 7 | Exposition des données par l'API Web OData v4 | Dataverse |
| 8 | Modélisation : cas d'utilisation, BPMN, cycle de vie, modèle de données | Mermaid / PDF |

## 2. Architecture de la solution

```mermaid
flowchart LR
    U1[Commercial] --> APP
    U2[Manager commercial] --> APP
    U3[Directeur commercial] --> APP
    APP["Application pilotée par modèle<br/>« Gestion Ventes »"] <--> DV[("ERP : Dynamics 365 Sales<br/>Dataverse<br/>solution « Gestion Vente »")]
    DV -- "demande soumise (En attente)" --> F1["Flux « Approbation demande de remise »"]
    F1 -- "approbation Manager / Directeur" --> APR[Centre d'approbations<br/>+ e-mail]
    F1 -- "décision + journal" --> DV
    DV -- "décision prise" --> F2["Flux « Reponse demande de remise »"]
    F2 --> MAIL[E-mail au commercial]
    SCHED[Planification 09:00] --> F3["Flux « Relance clients »"]
    F3 --> DV
    DV -- "modèle Word" --> PDF[Accord de remise PDF]
    DV -- "API Web OData v4" --> EXT[Applications externes]
```

> **Choix technique :** l'ERP utilisé est **Dynamics 365 Sales** (environnement d'essai sur Dataverse),
> successeur de Dynamics NAV dans l'écosystème Microsoft. Tous les objets personnalisés sont regroupés
> dans la solution **« Gestion Vente »** (éditeur, préfixe `gv_`).

### Correspondance avec Dynamics NAV

| Dynamics NAV | Dans ce projet |
|---|---|
| Tables | Tables Dataverse (`gv_demandederemise`, `gv_politiquederemise`, `gv_journaldecision`) |
| Pages | Formulaires et vues de l'application « Gestion Ventes » |
| Codeunits / workflows | Flux Power Automate |
| Reports | Modèle Word « Accord de remise » (Word / PDF) |
| Services web OData | API Web OData v4 de Dataverse |
| Permission sets | Rôles de sécurité |
| Séries de numéros | Colonne à numérotation automatique `DR-{0000}` |

### Objets personnalisés

| Objet | Type | Rôle |
|---|---|---|
| Demande de remise (`gv_demandederemise`) | Table | Numéro DR-xxxx, client, montant du devis, pourcentage, motif, statut, niveau d'approbation, date de décision |
| Politique de remise (`gv_politiquederemise`) | Table | Or 10 % / 20 %, Argent 5 % / 15 %, Bronze 2 % / 10 % (plafond automatique / plafond manager) |
| Journal des décisions (`gv_journaldecision`) | Table | Décision, niveau, pourcentage, commentaire, date, décideur, lien vers la demande |
| Compte (table standard) | Colonne ajoutée | Politique de remise du client |
| Gestion Ventes | Application pilotée par modèle | Application métier (Ventes + Paramétrage et suivi) |
| Commercial / Manager commercial / Directeur commercial | Rôles de sécurité | Droits différents selon le profil |
| `gv_/js/demandeCommandes.js` | Ressource web | Code des boutons Soumettre, Traiter l'approbation, Accord de remise (PDF) |
| Approbation demande de remise / Reponse demande de remise / Relance clients | Flux cloud | Automatisation du circuit |

Valeurs du choix **Statut** : Brouillon (122870000), En attente (122870001), Approuvée (122870002), Refusée (122870003).

## 3. Contenu du dépôt

| Dossier | Contenu |
|---|---|
| [`/docs`](docs) | Cahier des charges, diagrammes (PDF + Mermaid), guide utilisateur, documentation de l'API OData |
| [`/nav`](nav) | Export de la solution « Gestion Vente » (`GestionVente_solution.zip`) |
| [`/powerapps`](powerapps) | Code des boutons (`demandeCommandes.js`) et captures de l'application |
| [`/powerautomate`](powerautomate) | Description de chaque flux et captures |
| [`/etats`](etats) | Exemple d'« Accord de remise » généré |
| [`/captures`](captures) | Captures d'écran du projet |
| [`/rapport`](rapport) | Rapport final (PDF) |
| [`/presentation`](presentation) | Support de soutenance et lien vers la vidéo de démonstration |

## 4. Installation et import

1. Disposer d'un environnement Power Platform avec Dataverse **et Dynamics 365 Sales** (par exemple un environnement d'essai Dynamics 365 Sales).
   La solution dépend de Dynamics 365 Sales, car la demande de remise est liée à la table **Compte**.
2. Ouvrir https://make.powerapps.com → choisir l'environnement → **Solutions** → **Importer une solution**.
3. Sélectionner `nav/GestionVente_solution.zip` et suivre l'assistant (créer ou choisir les connexions Dataverse, Outlook et Approbations).
4. Après l'import : **Publier toutes les personnalisations**.
5. Activer les flux **Approbation demande de remise**, **Reponse demande de remise** et **Relance clients**.
6. Affecter les rôles **Commercial**, **Manager commercial** et **Directeur commercial** aux utilisateurs.
7. Renseigner la **politique de remise** de chaque client (fiche Compte).
8. Modèle Word : le modèle « Accord de remise » n'est pas inclus dans la solution (limite Microsoft). Le charger depuis une demande : **⋮ → Modèles Word → Charger le modèle**.

## 5. Rôles et règles d'approbation

Toutes les données sont **fictives**.

| Rôle | Ce qu'il peut faire |
|---|---|
| Commercial | Créer, modifier et soumettre ses demandes ; consulter leur statut ; imprimer l'accord de remise |
| Manager commercial | Tout ce que fait le commercial + approuver / refuser les demandes de niveau Manager ; consulter le journal |
| Directeur commercial | Tout ce que fait le manager + approuver / refuser les demandes de niveau Directeur ; gérer les politiques de remise |

| Politique du client | Approbation automatique | Manager | Directeur |
|---|---|---|---|
| Or | ≤ 10 % | ≤ 20 % | > 20 % |
| Argent | ≤ 5 % | ≤ 15 % | > 15 % |
| Bronze | ≤ 2 % | ≤ 10 % | > 10 % |

### Scénarios testés

| Demande | Client / % | Résultat |
|---|---|---|
| DR-0002 | Alpine Ski House (Argent) 4 % | Approuvée automatiquement |
| DR-0003 | Alpine Ski House (Argent) 10 % | Niveau Manager → approuvée avec commentaire |
| DR-0004 | Alpine Ski House (Argent) 18 % | Niveau Directeur → refusée avec commentaire |
| DR-0005 | Sans client | Erreur gérée : retour en Brouillon + e-mail d'erreur |

## 6. Captures d'écran

**Liste des demandes de remise**

![Liste des demandes](captures/01-liste-demandes.png)

**Formulaire d'une demande (numéro DR-0001 et boutons)**

![Formulaire de demande](captures/02-formulaire-boutons.png)

**Politiques de remise**

![Politiques de remise](captures/03-politiques-remise.png)

**Approbation reçue par le manager**

![Approbation](captures/04-approbation.png)

**Flux « Approbation demande de remise »**

![Flux d'approbation](captures/05-flux-approbation.png)

**Journal des décisions**

![Journal des décisions](captures/06-journal-decisions.png)

**Accord de remise (PDF)**

![Accord de remise](captures/07-accord-remise.png)

**API OData (JSON)**

![API OData](captures/08-api-odata.png)

## 7. Suivi du projet

Le suivi se fait dans GitHub Projects : **« Suivi du projet - Gestion des ventes »**
(colonnes 📌 Backlog, 📝 À faire, 🔄 En cours, 👀 En revue, ✅ Terminé), avec une Issue par fonctionnalité.
Chaque fonctionnalité est développée dans sa propre branche (`feature/...`) et fusionnée par Pull Request (`Closes #N`).
Chaque export de la solution augmente la version (1.0.0.x).
