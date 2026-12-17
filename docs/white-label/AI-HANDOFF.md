# AI HANDOFF — Shell SaaS Factory et White Label

Lecture de démarrage (cadrage 2026-12-15). Ne pas traiter ce fichier comme une autorisation de migration ou de déploiement.

## Intention

Shell doit devenir une infrastructure modulaire pour créer/adapter des SaaS, brancher des moteurs métier Docker/job ou HTTP/service, leur construire une UI, gérer leurs licences et les distribuer en direct B2C/B2B, B2B2C, via revendeurs white label, marketplaces et, sur contrat, self-hosted.

Le client SaaS reçoit normalement URL + accès + droits. Le revendeur reçoit en plus un portail et sa marque. Le self-hosted est le cas spécifique où Docker peut être livré au client. Les marketplaces provisionnent ou facturent selon des conventions distinctes.

## État vérifié / limites

- OBSERVÉ : micro-saas-template-v2 (Next.js/Supabase/Stripe, job queue, worker, Dockerfile/manifeste, run schema), repo-factory-shell CLI partielle, cockpit et module registry.
- NON ÉTABLI : registry Docker dynamique, multi-tenancy organisationnel white label et facturation revendeur, connecteurs AWS/AppSumo/AppDirect/Vendasta en production.
- ATTENTION : CURRENT_STATUS.md et ARCHITECTURE.md contiennent des passages anciens, comparables à des implémentations plus récentes. Lire docs/white-label/CURRENT-AUDIT.md ; vérifier la révision/tests plutôt que déclarer “terminé”.
- Shell est public ; design-intelligence est privé. Ne jamais recopier les catalogues/assets privés entre dépôts.

## Interfaces de responsabilité

Shell : identité, contrats et moteur, billing/entitlements, modèles tenant, distribution, sécurité, exécution et qualité backend.
Design Intelligence : sept skills spécialisés, recherche de bibliothèque, composants visuels/motion, Figma facultatif, implémentation frontend et vérification visuelle.
Contrat : docs/white-label/DESIGN-INTELLIGENCE-INTEGRATION.md.

## Dossiers à lire dans cet ordre

1. docs/white-label/README.md
2. docs/white-label/CURRENT-AUDIT.md
3. docs/white-label/ARCHITECTURE-AND-FACTORY.md
4. docs/white-label/TENANCY-ENTITLEMENTS-BILLING.md
5. docs/white-label/DISTRIBUTION-AND-DELIVERY.md
6. docs/white-label/DESIGN-INTELLIGENCE-INTEGRATION.md
7. docs/white-label/OPERATIONS-AND-ROADMAP.md
8. docs/decisions/ADR-0004-*.md à ADR-0006-*.md
9. RUN_SCHEMA.md, AGENTS.md, code d'implémentation et tests correspondants.

## Première mission concrète pour un nouvel agent

Établir la matrice OBSERVÉ/TESTÉ/CIBLE/BLOQUÉ ; auditer le vrai worker et ses conventions, identifier la migration tenant minimaliste et établir le plan du premier moteur réel. Proposer seulement ensuite les arbitrages Core/UI/distribution. Pas de duplication des dépôts, pas de changement irréversible, pas de prétention production et pas d'intégration automatique de six repos tiers.

## Livrable attendu de la suite

Un pilote reproductible (moteur + UI + org + entitlement + deux marques) puis une décision sur les outils et le premier canal de distribution. L'architecture ne sera “finale” qu'après validation des contrats, tests d'isolation et mesure des coûts.

## Dossiers complémentaires pour une reprise exhaustive

- docs/white-label/SALES-SITES-AND-CUSTOMER-JOURNEYS.md — sites de vente, funnels et parcours.
- docs/white-label/PARTNER-LIFECYCLE-AND-COMMERCIAL-CONTROLS.md — revendeurs, licences, contrats et responsabilités.
- docs/white-label/TOOLS-REFERENCES-AND-DECISIONS.md — logiciels, repos de référence et arbitrages.

Lire ces documents si la mission porte sur le business model, les surfaces commerciales, le prix ou le choix final des technologies ; inutile de charger toutes les références pour une correction locale.

## Figma Dev Mode et liberté de création (ajout 2026-12-17)

**Lire la référence privée** `Insular2895/design-intelligence/docs/FIGMA-DEV-MODE-AND-CREATIVE-FREEDOM.md` pour la recherche sur Dev Mode, Code Connect (UI/CLI), MCP, Motion, variables et comparaison des designs. Son intégration demeure optionnelle, à arbitrer selon compte/forfait/résultats. **L'utilisateur peut partir de zéro, dessiner librement et faire des brouillons incohérents dans Figma sans casser Shell ou le workflow UI/UX.** Ne pas imposer de nettoyage, bibliothèque ou mapping avant demande d'intégration. Quand un design devient du code, déterminer sa portée (instance, variante, composant, token, marque white label, bibliothèque) et préserver les comportements/permissions ; aucune synchronisation Figma ↔ code automatique. Voir `docs/white-label/DESIGN-INTELLIGENCE-INTEGRATION.md`.
