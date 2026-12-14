# Gestion des ventes : circuit de validation des demandes de remise

Projet individuel du module ERP (IGL5). Auteure : **Chaima Harzi**.

## 1. Présentation du projet

Dans une équipe commerciale, un commercial veut parfois accorder une remise à un client sur un devis.
Au-delà d'un certain niveau, cette remise doit être validée par le manager commercial.

La solution permet :

- au **Commercial** de créer une demande de remise (client, montant du devis, pourcentage, motif) et de suivre son statut ;
- au **Manager commercial** d'approuver ou de refuser la demande ;
- d'**automatiser** les notifications, l'approbation et les relances avec Power Automate.

Cycle de vie d'une demande : `Brouillon` → `En attente` → `Approuvée` ou `Refusée`.

## 2. Architecture de la solution

```mermaid
flowchart LR
    U1[Commercial] --> APP
    U2[Manager commercial] --> APP
    APP["Application Power Apps<br/>« Gestion Ventes »"] <--> DV[("ERP : Dynamics 365 Sales<br/>Dataverse<br/>solution « Gestion Vente »")]
    DV -- "événement : demande en attente" --> F1["Flux « Alerte demande en attente »"]
    F1 --> MAIL[Email / Teams au manager]
    DV -- "décision du manager" --> F2["Flux « Reponse demande de remise »"]
    F2 --> MAIL2[Email au commercial]
    SCHED[Planification] --> F3["Flux « Relance clients »"]
    F3 --> DV
```

> **Choix technique :** l'ERP utilisé est Dynamics 365 Sales (environnement d'essai sur Dataverse),
> successeur de Dynamics NAV dans l'écosystème Microsoft. Les objets personnalisés (table, formulaire,
> rôles, vues) sont regroupés dans la solution **« Gestion Vente »** (préfixe éditeur `gv_`).

### Objets personnalisés

| Objet | Type | Rôle |
|---|---|---|
| `gv_demandederemise` | Table | Demande de remise : Client (lien vers Compte), Montant du devis, Pourcentage de remise, Motif, Statut, Date de décision |
| Formulaire principal « Demande de remise » | Formulaire (page) | Saisie et consultation d'une demande |
| Gestion Ventes | Application pilotée par modèle | Application métier des commerciaux et managers |
| Commercial / Manager commercial | Rôles de sécurité | Droits différents selon le profil |

Valeurs du choix **Statut** : Brouillon (122870000), En attente (122870001), Approuvée (122870002), Refusée (122870003).

## 3. Contenu du dépôt

| Dossier | Contenu |
|---|---|
| [`/docs`](docs) | Cahier des charges, diagrammes (cas d'utilisation, BPMN), guide utilisateur |
| [`/nav`](nav) | Export de la solution ERP « Gestion Vente » (.zip) et description des objets |
| [`/powerapps`](powerapps) | Application exportée et captures d'écran |
| [`/powerautomate`](powerautomate) | Flux exportés (.zip) et description de chaque flux |
| [`/rapport`](rapport) | Rapport final (PDF) |
| [`/presentation`](presentation) | Support de soutenance et lien vers la vidéo de démonstration |

## 4. Installation et import

1. Disposer d'un environnement Power Platform avec Dataverse **et Dynamics 365 Sales** (par exemple un environnement d'essai Dynamics 365 Sales).
   La solution dépend de solutions gérées de Dynamics 365 Sales (`msdynce_Sales`, `msdynce_AppCommon`, `msdynce_ProductManagement`…), car la demande de remise est liée à la table **Compte**.
2. Ouvrir https://make.powerapps.com → choisir l'environnement → **Solutions** → **Importer une solution**.
3. Sélectionner le fichier `nav/GestionVente_solution.zip` puis suivre l'assistant.
4. Après l'import : **Publier toutes les personnalisations**.
5. Activer les flux de la solution (Power Automate → **Mes flux** / **Solutions**) et reconnecter les connexions (Dataverse, Outlook).
6. Affecter les rôles de sécurité **Commercial** et **Manager commercial** aux utilisateurs de démonstration.

## 5. Comptes et rôles de démonstration

Toutes les données sont **fictives**.

| Rôle | Ce qu'il peut faire |
|---|---|
| Commercial | Créer, modifier, consulter et supprimer ses demandes de remise ; voir le statut |
| Manager commercial | Consulter toutes les demandes, approuver ou refuser |

_Les comptes de démonstration (adresses du tenant d'essai) seront ajoutés ici._

## 6. Captures d'écran

**Application « Gestion Ventes » : liste des demandes**

![Application Gestion Ventes](powerapps/captures/app-gestion-ventes-demande-test.jpg)

**Formulaire d'une demande de remise**

![Formulaire de demande de remise](powerapps/captures/formulaire-demande-de-remise.jpg)

**Vue du rôle Manager commercial**

![Rôle Manager commercial](powerapps/captures/role-manager-commercial-demande-de-remise.jpg)

## 7. Ressources externes utilisées

- Documentation Microsoft Learn : Power Apps (applications pilotées par modèle), Dataverse, Power Automate
- _Ajouter ici tout tutoriel ou modèle utilisé._

## 8. Suivi du projet

Le suivi se fait dans GitHub Projects : **« Suivi du projet - Gestion des ventes »**
(colonnes 📌 Backlog, 📝 À faire, 🔄 En cours, 👀 En revue, ✅ Terminé), avec une Issue par tâche.
Chaque fonctionnalité est développée dans sa propre branche et fusionnée par Pull Request.
