# backend-packs/

> Backend patterns prévalidés, **jamais d'improvisation**.

## Règle

Pour chaque feature qui a besoin de backend :
1. Identifier le pattern (CRUD, upload, long job, admin, scheduled, real-time)
2. Choisir un pack dans la table ci-dessous
3. **Ne pas inventer**. Si aucun pack ne correspond, proposer un nouveau pack via PR.

Le pack est réutilisé ; son runtime ne l'est pas par défaut. Chaque Generated
Product indépendant instancie son propre projet backend, sa DB, ses secrets et
ses frontières d'accès. Plusieurs projets peuvent rester dans la même
organisation fournisseur.

## Packs disponibles

| Pack | Pattern | Stack |
|------|---------|-------|
| `supabase-basic/` | CRUD simple, RLS | Supabase Postgres + Storage |
| `supabase-trigger/` | Long jobs avec queue + worker | Supabase + Trigger.dev |
| `nextjs-prisma/` | Backend Next.js avec Prisma ORM | Next.js + Prisma + Postgres |
| `drizzle-postgres/` | Backend léger avec Drizzle | Drizzle + Postgres |
| `bullmq-redis/` | Queue self-hosted | BullMQ + Redis + Worker Node |
| `inngest/` | Event-driven workflows | Inngest |
| `triggerdev/` | Long jobs managed | Trigger.dev |
| `directus-admin/` | Admin rapide | Directus headless |
| `fastapi-worker/` | Backend Python séparé | FastAPI + Postgres |
| `nestjs-prisma/` | Enterprise TypeScript backend | NestJS + Prisma |

## Pack MVP recommandé pour la factory

```
Supabase + Trigger.dev + Zod + OpenAPI
```

C'est ce que `supabase-trigger/` propose. C'est aussi ce que
`micro-saas-template-v2/` utilise (variante : worker Python externe).

Pour un SaaS standard, `supabase-basic` ou `supabase-trigger` s'applique à un
**projet Supabase isolé pour ce produit**. Le Convex Control Plane commun de la
Factory est une cible d'orchestration, pas un backend pack métier universel. Un
futur pack Convex peut répondre à un besoin produit temps réel spécifique ; il
n'existe pas dans le registre actuel.

## Mutualisation autorisée et exception

- partagé : définitions de packs, templates, politiques et organisation
  administrative du fournisseur ;
- isolé : projet, schéma métier, Auth users, Storage, credentials, migrations
  et worker du produit.

Un backend partagé exige un ADR si les « produits » sont en réalité les modules
ou frontends d'une seule plateforme partageant volontairement utilisateurs et
données. Ce n'est jamais le défaut pour plusieurs SaaS indépendants.

## Ce qu'un pack contient

```
<pack>/
  pack.yaml              # déclaration, version, requirements
  README.md              # quand l'utiliser
  database/              # schemas SQL ou ORM
  api/                   # routes API patterns
  workers/               # jobs / consumers
  contracts/             # input.schema.ts, output.schema.ts
  security-rules.md      # règles spécifiques au pack
```

## Règle non négociable

**Aucun traitement lourd dans une requête HTTP.**
Toute tâche > 10s passe par : job DB → queue → worker → retry → timeout → status → fallback.
Cf `supabase-trigger/` pour le pattern complet.
