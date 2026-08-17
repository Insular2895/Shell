# ADR-0004 — Backend isolé par Generated Product

## Status

Accepted — 2026-08-16

Les capacités d'automatisation restent **TARGET / PLANNED / NOT IMPLEMENTED**
tant que le code et l'infrastructure correspondants n'existent pas.

## Context

Shell doit produire et superviser plusieurs SaaS indépendants sans maintenir
manuellement une architecture différente pour chacun. Le moule, les politiques
et l'administration de la Factory doivent être mutualisés sans qu'une panne,
une migration ou une compromission d'un produit expose automatiquement tous les
autres.

Un compte fournisseur ou une organisation commune ne signifie pas que les
produits doivent partager leur backend métier.

## Decision

Shell adopte :

> **Centralized management, isolated execution.**

> **Build once, configure many, isolate every product.**

1. Le Control Plane transversal de la Factory cible Convex. Il supervise les
   métadonnées de produits, projets, repos, runs, workflows, workers, agents,
   déploiements, incidents, coûts et santé.
2. Le Control Plane n'est pas propriétaire des utilisateurs Auth, données
   métier, fichiers, secrets, tables métier, résultats sensibles ou détails
   d'abonnement d'un produit.
3. Chaque Generated Product indépendant reçoit par défaut son propre projet
   backend, sa base, ses secrets, ses utilisateurs, son worker métier et son
   déploiement.
4. `micro-saas-template-v2` demeure le moule actuel Next.js + Supabase + Stripe
   + worker externe. Il n'utilise pas Convex aujourd'hui.
5. Supabase reste le backend pack standard des produits SQL/RLS. Convex peut
   devenir le backend métier d'un produit temps réel spécifique via un futur
   pack et une décision adaptée ; il n'est pas universel.
6. Stripe reste la source de vérité billing. Superwall reste optionnel comme
   couche de paywall ou d'expérimentation.
7. Le provisioning automatisé doit créer/configurer des ressources isolées puis
   enregistrer leur métadonnée dans le Control Plane. Il n'est pas implémenté.
8. Une mutualisation du backend métier entre produits indépendants est une
   exception qui exige un ADR explicite.

## Boundary

| Factory / shared | Product / isolated |
|---|---|
| Control Plane et Control Center | DB et Auth users |
| templates et pack definitions | données métier et fichiers |
| policies, quality gates, module registry | secrets et variables d'environnement |
| orchestration et observabilité agrégée | worker, Engine et intégrations métier |
| métadonnées de coûts et de santé | déploiement, domaine et ressources billing |

Les mêmes organisations Vercel, Supabase ou GitHub peuvent administrer les
projets. Les ressources et droits restent séparés par produit.

## Consequences

- **Positives** : blast radius réduit, migrations et performances isolées,
  scaling indépendant, maintenance plus claire, transfert/spin-off facilité.
- **Negatives** : davantage de projets, secrets, quotas et connexions à
  inventorier ; provisioning et observabilité de flotte deviennent nécessaires.
- **Risks** : dérive de configuration, coûts minimums cumulés, métadonnées trop
  riches envoyées au Control Plane, ou fausse isolation si des credentials sont
  partagés.
- **Guardrails** : template versionné, packs approuvés, secrets scoped, quality
  gates, inventaire Control Plane et export de métadonnées minimisé.

## Alternatives considered

- **Une base métier globale avec `product_id` partout** — rejetée comme défaut
  pour plusieurs SaaS indépendants ; elle agrandit le blast radius et complique
  migrations, vente et extraction.
- **Une architecture manuelle différente par produit** — rejetée ; elle détruit
  le bénéfice de la Factory et crée de la dérive.
- **Convex comme backend universel de tous les produits** — rejetée ; le besoin
  d'orchestration ne détermine pas le backend métier de chaque produit.

Un backend commun reste possible si les « produits » sont des modules ou des
frontends d'une même plateforme partageant volontairement utilisateurs et
données. Un ADR spécifique doit alors définir tenancy, migrations, sécurité et
conditions de sortie.

## Transferability requirement

Une Product Instance doit pouvoir être transférée avec son repo, son projet de
déploiement, son backend, ses ressources Stripe, son worker, son domaine et ses
secrets, sans migration hors d'une base métier globale et sans impact sur les
autres produits.

## Review date

2027-02-16, ou avant l'implémentation du premier provisioner ou du Convex
Control Plane.
