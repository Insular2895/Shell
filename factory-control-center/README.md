# factory-control-center/

> Cockpit Next.js multi-sites pour piloter la factory.

> **Gestion centralisée, exécution isolée.** Le cockpit administre la flotte ;
> il n'est pas le backend métier commun des sites.

## Statut

- ✅ Schéma DB complet (`database/schema.sql`)
- ✅ API stubs typés (`api/*.route.ts`) avec shape de réponse documentée
- ✅ Composants React de base (`components/*.tsx`)
- 🟡 Pages : root + sites (placeholders)
- ⏳ Phase 4 : wire vraie auth admin + Supabase + dashboards complets
- 🎯 Convex Control Plane commun : **TARGET / NOT IMPLEMENTED**

## Structure

```
factory-control-center/
├── app/
│   ├── page.tsx              ← cockpit overview
│   └── sites/page.tsx        ← liste des sites
├── components/
│   ├── SiteStatusCard.tsx    ← carte statut par site
│   ├── PnlCard.tsx           ← P&L card
│   ├── IncidentTable.tsx     ← table d'incidents
│   ├── QuotaWidget.tsx       ← jauges de quotas
│   ├── SecurityAlerts.tsx    ← alertes sécurité
│   ├── DecisionQueue.tsx     ← queue de décisions à valider
│   └── DataProductCard.tsx   ← carte data product
├── api/
│   └── *.route.ts            ← API routes (stubs typés)
└── database/
    └── schema.sql            ← tables sites/revenues/expenses/incidents/etc.
```

## Setup phase 4

```bash
# Le cockpit est un Next.js standard
cd factory-control-center
# Connecter une Supabase dédiée au cockpit pour l'implémentation actuelle
# Ne pas utiliser la DB métier d'un Generated Product comme DB du cockpit
# Ajout des migrations database/schema.sql via npx supabase db push
```

## Auth

Admin uniquement. À implémenter via custom claim Supabase JWT :
```sql
-- Migration : add admin role
update auth.users set raw_app_meta_data = raw_app_meta_data || '{"role":"admin"}'
where id = '<your-user-id>';
```

Puis dans middleware Next.js : vérifier `user.app_metadata.role === 'admin'`.

## Données

Les API routes lisent les tables de `database/schema.sql`. Implémentation phase 4.

Ce schéma Supabase décrit le scaffold actuel. La cible d'architecture est un
Control Plane Convex transversal. Aucune connexion Convex ou modification
runtime correspondante n'est implémentée par cette documentation.

## Frontière cible du Control Plane

Le Control Center peut afficher products, projects, repositories, runs,
workflow steps, workers, agents, deployments, incidents, événements
opérationnels, cost metadata et health status.

Il ne doit ni stocker ni devenir source de vérité pour :

- les utilisateurs Auth de chaque produit ;
- les tables et données métier ;
- les fichiers et résultats sensibles ;
- les secrets ou variables internes ;
- le détail transactionnel des abonnements du produit.

Les cartes de santé, de coût ou de MRR utilisent des agrégats et identifiants
techniques minimisés. Payloads métier et PII restent dans le backend du produit.

## Expérience de flotte — TARGET / NOT IMPLEMENTED

```text
SHELL CONTROL CENTER

Products 18 | Production 11 | Preview 4 | Failed 1 | Workers online 6

ResumeForge  production  Supabase healthy  Worker healthy
TTWO         production  Worker healthy
Product C    preview     Build failed
```

Lors d'un transfert, le Control Plane doit pouvoir perdre la supervision ou
marquer le produit `transferred`, `archived` ou `external`. Ces états sont
**PLANNED / NOT IMPLEMENTED**.
