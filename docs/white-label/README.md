# Shell Factory — SaaS, distribution et white label

Statut : cadrage cible et contrats à valider, PAS une déclaration de mise en production.
Référence de contexte : discussions consolidées au 15 décembre 2026.
Marché initial : France et Union européenne ; expansion internationale à évaluer par canal.

## Mission

Construire une usine pragmatique permettant de créer ou adapter un logiciel métier, l'exécuter, lui associer une interface et le commercialiser directement ou par des partenaires, sans dupliquer l'authentification, les comptes, la facturation, les licences, la sécurité et le support à chaque produit.

Le dépôt Shell est propriétaire de l'architecture produit, des contrats backend, des politiques de sécurité, de l'exploitation et de la distribution. Le dépôt privé Design Intelligence est propriétaire du système créatif, des composants/motions réutilisables et de leur évaluation. Les deux dépôts restent séparés.

## Sources de vérité et ordre de lecture

1. docs/white-label/AI-HANDOFF.md — reprise rapide par un agent.
2. docs/white-label/CURRENT-AUDIT.md — constats tirés du code et zones non vérifiées.
3. docs/white-label/ARCHITECTURE-AND-FACTORY.md — architecture et portage des moteurs.
4. docs/white-label/TENANCY-ENTITLEMENTS-BILLING.md — acteurs, accès, droits et paiements.
5. docs/white-label/DISTRIBUTION-AND-DELIVERY.md — livrables et canaux commerciaux.
6. docs/white-label/OPERATIONS-AND-ROADMAP.md — qualité, opérations, pilote et priorités.
7. docs/white-label/DESIGN-INTELLIGENCE-INTEGRATION.md — interface de collaboration entre dépôts.
8. docs/decisions/ — ADR de propositions structurantes.

Les contrats exécutés aujourd'hui demeurent définis par RUN_SCHEMA.md et micro-saas-template-v2 ; cette documentation cible ne les modifie pas. Pour la disponibilité des fonctions, croiser CURRENT_STATUS.md et CURRENT-AUDIT.md avec les tests réels. Un fichier documenté n'est pas une fonction livrée.

## Décisions stratégiques retenues pour le cadrage

- Mutualiser un cœur SaaS (identité, organisations, quotas, droits, facturation, supervision), des moteurs métier et des interfaces configurables ; ne pas créer un SaaS complet par marque.
- Favoriser le SaaS hébergé : une URL, des comptes et des droits. Docker empaquette des moteurs et certaines offres dédiées, pas la livraison normale à une agence.
- Prévoir dès la conception la vente directe B2C/B2B, l'entreprise B2B2C, la revente white label, les affiliés, la marketplace et, plus tard, l'installation dédiée.
- Garder le site commercial propriétaire comme canal indépendant. Les marketplaces restent des intégrations facultatives.
- Les acteurs “distributeur”, “revendeur”, “entreprise cliente”, “utilisateur final” et “affilié” sont différents ; une même organisation peut combiner certains rôles.
- Un contrat métier commun pour les jobs et une interface de service pour les applications persistantes. Une image Docker n'est ni un frontend ni un contrat API.
- Conserver les parties réutilisables de Shell et intégrer les dépôts tiers seulement après audit de licence et de compatibilité.
- Pas de MCP Figma, Webflow, Framer, Kubernetes, nouvel abonnement ou CRM géant comme prérequis.

## Statuts utilisables dans tout le dossier

- OBSERVÉ : présent dans le code ou les fichiers consultés ; pas nécessairement testé.
- TESTÉ : commande et résultat consignés sur une révision précise.
- CIBLE : capacité souhaitée et non revendiquée comme implémentée.
- PROPOSÉ : décision technique ouverte, arbitrage requis.
- BLOQUÉ : dépendance explicite non satisfaite.

## Protection de l'information

Ce dépôt est public au contrôle du 15 décembre 2026. Ne pas y copier la bibliothèque, les exports privés, les captures, les fichiers Figma, les secrets, les tarifs négociés, les contrats ou les ressources propriétaires de Design Intelligence. Le présent dossier ne contient que des exigences techniques et commerciales génériques partageables.

## Critère directeur

Un pilote avec un moteur réel, deux marques partenaires distinctes, un client B2B2C, un acheteur direct et des droits vérifiés de bout en bout doit précéder les intégrations marketplace multiples.

## Compléments pour transmission commerciale et choix des outils

- [Sites de vente et parcours clients](SALES-SITES-AND-CUSTOMER-JOURNEYS.md) : site éditeur, sites produits, programme partenaire, parcours B2C/B2B/B2B2C, marketplaces et métriques d'acquisition.
- [Cycle revendeur et responsabilités](PARTNER-LIFECYCLE-AND-COMMERCIAL-CONTROLS.md) : onboarding, droits, clients, licences, encaissement, support, résiliation, coûts et clauses à arbitrer.
- [Outils et références](TOOLS-REFERENCES-AND-DECISIONS.md) : stack existante, dépôts techniques, REA, Figma/Relume/Framer/Webflow, CMS, sélection raisonnée, références marketplaces.

Ces documents complètent les guides techniques sans transformer des propositions en implémentations livrées.

## Liberté créative et maintenance Figma

Le design peut démarrer d'une page blanche, de calques désordonnés ou d'un screenshot, sans préparation ni abonnement obligatoire. Les contrats et les vérifications Shell s'appliquent lors de l'intégration demandée, pas aux essais graphiques. Dev Mode/Code Connect offrent un contexte optionnel pour retrouver le bon composant React ; ils ne changent pas le code automatiquement. Lire [Contrat Design Intelligence](DESIGN-INTELLIGENCE-INTEGRATION.md) et la référence privée `design-intelligence/docs/FIGMA-DEV-MODE-AND-CREATIVE-FREEDOM.md`.
