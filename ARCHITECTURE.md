# ARCHITECTURE.md — Shell Factory

## Statuts documentaires

- **CURRENT** : présent ou exploitable dans le repository aujourd'hui ;
- **TARGET / PLANNED** : architecture validée à construire ;
- **NOT IMPLEMENTED** : aucun comportement runtime correspondant n'existe encore.

La décision structurante est enregistrée dans
[`docs/decisions/ADR-0004-isolated-backend-per-generated-product.md`](docs/decisions/ADR-0004-isolated-backend-per-generated-product.md).

## Principe directeur

> **Gestion centralisée, exécution isolée.**

> **Construire le moule une fois, le configurer pour chaque produit, isoler
> chaque produit en production.**

Shell suit une architecture **Control Plane commun + produits indépendants
isolés**. Le Control Plane connaît et supervise la flotte ; il n'est pas le
backend métier commun des produits.

```text
Convex commun
!=
backend métier commun
```

## Architecture cible — TARGET / NOT IMPLEMENTED

```text
                              SHELL FACTORY

                         +------------------+
                         |      Next.js     |
                         | Factory Control  |
                         +--------+---------+
                                  |
                                  v
                         +------------------+
                         |      Convex      |
                         |  CONTROL PLANE   |
                         +--------+---------+
                                  |
                   observe / orchestrate / register
                                  |
          +-----------------------+------------------------+
          |                       |                        |
          v                       v                        v

   GENERATED PRODUCT A     GENERATED PRODUCT B     GENERATED PRODUCT C

       Next.js A                Next.js B                Next.js C
           |                        |                        |
       Supabase A              Supabase B              Supabase C
           |                        |                        |
        Stripe A                Stripe B                Stripe C
           |                        |                        |
        Worker A                Worker B                Worker C
```

Le **Convex Control Plane** commun est la cible de la Factory. Convex n'est pas
présent dans `micro-saas-template-v2` et n'est pas imposé comme backend métier
des Generated Products.

## État actuel — CURRENT

- `micro-saas-template-v2` fournit un template Next.js 15 + Supabase + Stripe
  + worker externe.
- Le pattern métier est `generic Shell + product adapter + business Engine`.
- `factory-control-center` est un scaffold avec schéma, stubs et composants.
- `repo-factory-shell` expose des commandes de factory sous forme de stubs.
- Convex Control Plane, Product Provisioning automatisé et Fleet Management
  sont **NOT IMPLEMENTED**.

Cette documentation ne change aucun comportement actuel.

## Frontière du Control Plane

Le Control Plane peut enregistrer ou agréger des métadonnées de flotte :

```text
products              workflow steps       incidents
projects              workers              operational events
repositories          agents               cost metadata
runs                   deployments          health status
```

Il ne doit pas devenir propriétaire des données métier des produits :

```text
auth users             user files           internal secrets
business records       business tables      detailed subscriptions
sensitive results      product storage      product credentials
```

Les événements remontés sont minimisés : identifiants techniques, statuts,
timestamps, métriques et références opaques plutôt que payloads métier ou PII.
Une Growth Data Layer transverse éventuelle reste une intégration séparée,
opt-in et gouvernée ; elle n'est ni le Control Plane ni le backend source de
vérité d'un produit.

## Shared / Factory level

- Convex Control Plane — **TARGET / NOT IMPLEMENTED**
- Factory Control Center
- GitHub integrations et règles de qualité
- `agent-quality-system` et `context-engine`
- security policies et quality gates
- module registry
- templates
- backend-pack definitions
- monetization-pack definitions — **PLANNED**
- deployment orchestration — **PLANNED**
- worker contracts
- observability aggregation et factory analytics

## Isolated / Per product

Par défaut, chaque SaaS indépendant possède :

- son projet et son déploiement frontend ;
- son projet backend et sa base ;
- ses utilisateurs Auth, données métier, fichiers et résultats ;
- ses variables d'environnement et secrets ;
- son domaine ;
- ses ressources Stripe clairement identifiables ;
- son worker métier, son Engine et ses intégrations spécifiques.

Les comptes ou organisations fournisseur peuvent être communs. Une organisation
Supabase peut administrer plusieurs projets Supabase et une équipe Vercel
plusieurs projets Vercel. Cette mutualisation administrative ne crée pas un
backend partagé.

## Template et Product Instance

`micro-saas-template-v2` est un **Template** : un moule réutilisable. ResumeForge,
TTWO Scanner ou Product C sont des **Product Instances** configurées et isolées.

```text
1 template
    -> N product instances
    -> N environnements backend indépendants
```

Ce qui varie le plus souvent : identité, branding, domaine, pricing, run schema,
adapter, Engine, logique métier, configuration du rendu, feature flags et
intégrations spécifiques. Auth, fondation billing, sécurité, dashboard, contrats
de jobs, patterns de déploiement et observabilité restent standardisés.

## Relation avec les Engines et workers

```text
Generated Product
    -> generic SaaS Shell
    -> product adapter
    -> business Engine
```

Le backend isolé gère notamment utilisateurs, jobs, billing metadata, résultats,
storage et état produit. L'Engine reste autant que possible autonome et
réutilisable hors SaaS. Son worker appartient au produit et peut utiliser Python,
Docker, Tree-sitter, Repomix, Graphify, Semgrep, Trivy, OSV ou CodeQL sans
déplacer la logique métier dans le Control Plane.

## Product Provisioning — PLANNED / NOT IMPLEMENTED

```text
select template
    -> duplicate template
    -> create product identity and configuration
    -> prepare isolated backend and Auth
    -> connect billing and worker
    -> configure isolated deployment and secrets
    -> register product in Control Plane
    -> run quality gates
    -> create preview deployment
```

La cible peut être exposée un jour par `factory product:create` ou un équivalent.
La commande actuelle reste un stub et ne provisionne aucune ressource.

## Backend Packs

- SaaS standard / SQL / RLS : projet Supabase isolé par produit, par défaut ;
- calcul lourd : worker externe isolé du produit ;
- besoin temps réel spécifique : backend Convex possible plus tard via un pack
  et une décision explicite ;
- orchestration de la Factory : Convex Control Plane commun — **TARGET**.

Convex ne devient donc pas un backend métier universel.

## Monetization Packs

- Stripe reste la source de vérité billing et financière du produit ;
- Superwall reste une couche optionnelle de paywall, expérimentation ou
  conversion lorsqu'elle est adaptée ;
- Superwall n'est ni obligatoire ni une source de vérité billing de remplacement.

La fondation Stripe existe dans `micro-saas-template-v2`. Le registre automatisé
de monetization packs et l'intégration Superwall sont **PLANNED / NOT IMPLEMENTED**.
Un même compte Stripe peut être administré par la Factory, mais products, prices,
customers et subscriptions doivent rester attribuables sans ambiguïté au produit.
Les choix comptables, juridiques ou de structure de compte exigent un ADR séparé.

## Isolation progressive et coûts

L'isolation logique par produit est le défaut dès la création :

```text
development / test      -> ressources minimales, projet produit distinct
first customers         -> projet managed isolé
growing SaaS            -> compute ou ressources dédiées si nécessaire
```

Le partage d'un compte fournisseur, d'un hôte ou d'un template reste compatible
si projets, bases, secrets, identités et frontières d'accès sont séparés.

## Vision long terme

```text
                        SHELL

            reusable architecture catalog
                       +
               automated factory
                       +
               central control plane
                       +
               isolated SaaS fleet
```

La même architecture doit pouvoir encadrer 1, 10, 50 ou 100 SaaS sans les
obliger à vivre dans la même base. La standardisation porte sur le moule et
l'outillage ; scaling, incidents et transferts restent indépendants par instance.

## Vente ou transfert d'un produit

Un Generated Product doit pouvoir quitter la Factory sans réarchitecture de son
backend. Repo, projet Vercel, projet Supabase, ressources Stripe, worker, domaine
et secrets doivent être transférables sans affecter les autres produits. Le
Control Plane cesse alors sa supervision ou classe le produit comme
`transferred`, `archived` ou `external` — états **PLANNED / NOT IMPLEMENTED**.

## Anti-pattern par défaut

```text
ONE GIANT BUSINESS BACKEND
        |
  users / jobs / subscriptions / documents / results
        |
  product_id everywhere
        |
  SaaS A + SaaS B + SaaS C
```

Ce modèle est refusé par défaut pour des entreprises SaaS indépendantes. Il
peut être cohérent pour plusieurs modules d'un même SaaS, plusieurs frontends
d'une même plateforme ou un produit multi-tenant unique. Toute exception doit
être justifiée par un ADR explicite.
