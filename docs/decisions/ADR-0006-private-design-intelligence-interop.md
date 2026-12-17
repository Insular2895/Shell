# ADR-0006 — Interopérabilité avec le dépôt privé Design Intelligence

Date : 2026-12-15
Statut : PROPOSÉ, frontière de confidentialité obligatoire

## Contexte

Shell possède déjà des règles frontend et des composants. Design Intelligence a une bibliothèque, des skills spécialisés, un registre React et une méthode Figma/capture → code. Fusionner les repos dupliquerait les responsabilités et risquerait de publier des ressources privées.

## Décision de cadrage

Garder les dépôts séparés. Shell détient API/permissions/états métier, sécurité et déploiement ; Design Intelligence détient l'UX, le visuel, les composants/motions et leurs évaluations. Relier par un handoff versionné de composants et contrats, consommé dans le code des produits ; pas de service de design nécessaire en production.

## Conséquences

- Vérifier licence/provenance, dépendances et version de chaque composant importé.
- Préserver route, état, data, auth, interactions, animations et tests.
- Favoriser le réemploi local, puis le registre DI ; MCP Figma non obligatoire.
- Ne pas copier le catalogue privé, les captures ni les assets vers Shell public.
- Prévoir tests responsive et accessibilité ; pas de validation visuelle fictive.

## Alternatives

Fusion monorepo, duplication de DS, hébergement Framer/Webflow obligatoire : non retenus comme options par défaut.

## Validation attendue

Un premier écran réel de produit Shell doit consommer une UI DI versionnée sans runtime externe et passer les tests fonctionnels et visuels.
