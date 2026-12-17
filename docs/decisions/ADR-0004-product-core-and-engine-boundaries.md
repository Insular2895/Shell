# ADR-0004 — Frontières entre Core partagé, produit et moteur

Date : 2026-12-15
Statut : PROPOSÉ (direction métier acceptée, modalités de déploiement à valider)

## Contexte

Le template v2 clone une application Shell + Engine par produit. Le projet doit proposer plusieurs produits et plusieurs marques, sans répliquer par revendeur les mêmes fonctions de comptes, facturation, autorisation et exploitation.

## Décision de cadrage

Préférer des frontières logiques : Factory / Product Registry / Shell Core / Runner / Product UI / Distribution. Réutiliser les contrats JOB existants, ajouter un contrat SERVICE si besoin. Images Docker versionnées pour les moteurs compatibles ; SaaS hébergé par défaut, pas image Docker envoyée aux revendeurs.

## Non-décisions

Cette décision ne choisit PAS aujourd'hui entre un Core SaaS déployé centralement et un package Core partagé entre produits, ni entre frontend global et frontends produit, ni un orchestrateur cloud définitif.

## Conséquences

- Préserver les fonctionnements éprouvés de micro-saas-template-v2.
- Étudier la migration organisations/RLS, les versions et limites ressources avant lancement commercial.
- Aucun déploiement séparé par revendeur sans besoin explicite.
- Test de bout en bout avec deux marques sur un même moteur.

## Alternatives

Clone complet par produit (simple initialement, coûts de maintenance ensuite) ; microservices séparés (coût organisationnel non justifié au MVP) ; UI/hosting no-code comme cœur (lock-in incompatible avec l'objectif).

## Validation attendue

ADR à réexaminer après pilote moteur live, profils de coûts et tests de migration.
