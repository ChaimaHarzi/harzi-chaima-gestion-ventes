# API OData : exposition des données

Dans Dynamics NAV, on publiait des pages en **services web OData** pour que d'autres applications lisent les données.
Dans Dataverse (Dynamics 365), chaque table est exposée **automatiquement** par l'**API Web OData v4**.

## Point de terminaison

`https://orgb54e6c45.crm4.dynamics.com/api/data/v9.2`

(Power Apps → ⚙️ → Ressources pour les développeurs → « Point de terminaison de l'API Web »)

| Morceau | Signification |
|---|---|
| `orgb54e6c45.crm4.dynamics.com` | Environnement « Shaima CRM » |
| `/api/data/v9.2` | API Web OData v4 de Dataverse |
| `/gv_demandederemises` | Table « Demande de remise » (nom au pluriel) |
| `?$select=...` | Options OData : `$select` (colonnes), `$filter` (filtre), `$orderby` (tri) |

L'accès est sécurisé : il faut être connecté avec un compte Microsoft 365 de l'environnement, et les rôles de sécurité s'appliquent (un Commercial ne voit que ce que son rôle autorise).

## Requêtes de démonstration

### 1. Toutes les demandes de remise (triées par numéro)
```
https://orgb54e6c45.crm4.dynamics.com/api/data/v9.2/gv_demandederemises?$select=gv_numerodedemande,gv_name,gv_pourcentagederemise,gv_statut&$orderby=gv_numerodedemande
```

### 2. Seulement les demandes approuvées
```
https://orgb54e6c45.crm4.dynamics.com/api/data/v9.2/gv_demandederemises?$select=gv_numerodedemande,gv_name,gv_pourcentagederemise&$filter=gv_statut eq 122870002
```

### 3. Journal des décisions
```
https://orgb54e6c45.crm4.dynamics.com/api/data/v9.2/gv_journaldecisions?$select=gv_name,gv_pourcentage,gv_commentaire,gv_datedecision
```

## Valeurs des statuts

| Valeur | Statut |
|---|---|
| 122870000 | Brouillon |
| 122870001 | En attente |
| 122870002 | Approuvée |
| 122870003 | Refusée |

## Captures

Les captures des réponses JSON sont dans `captures/` (odata-demandes.png, odata-approuvees.png, odata-journal.png, odata-endpoint.png).
