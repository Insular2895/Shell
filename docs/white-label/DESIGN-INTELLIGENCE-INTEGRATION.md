# Contrat d'intégration Shell ↔ Design Intelligence

Statut : interface PROPOSÉE, pas un pipeline CI inter-dépôts déjà opérationnel.

## Répartition d'autorité

SHELL (public) :
- Domain model, security boundaries, comptes, organisations, auth, billing, entitlements, worker, engine, déploiement.
- API et contrats des vues produit, état des fonctionnalités, données, permissions, événements.
- Tests backend et intégration bout en bout.
- Contraintes de performance, compatibilité, accessibilité et branding tenant.

DESIGN INTELLIGENCE (privé, dépôt Insular2895/design-intelligence) :
- Direction UX/UI, design tokens et systèmes graphiques, composants React/motion réutilisables, prototypes.
- Sept skills spécialisés, recherche ciblée de bibliothèque, Figma facultatif, audits visuels et frontend.
- Propriété/provenance des références, licences et limites d'utilisation des composants.
- Méthode de transfert Figma → code et fallback capture annotée.

Ne PAS fusionner les repositories. Ne PAS copier ici leurs bibliothèques, références privées, assets ni clés d'accès.

## Contrat de handoff d'une interface

Pour chaque écran ou composant, produire un manifeste court avec :
- product_id, tenant/brand scope, version du contrat Shell ;
- route, objectif, contexte utilisateur et permissions attendues ;
- API utilisées, requêtes/mutations, événements et analytics ;
- schémas de données, validation, error/loading/empty/degraded/success states ;
- composants et tokens retenus, version/source/licence des dépendances ;
- exigences responsive, clavier, focus, accessibilité, langue, réduction des animations ;
- maquettes/captures autorisées et annotations de provenances ;
- non-objectifs, comportement à préserver et résultats des tests réels.

L'intégrateur frontend ne doit jamais recréer Auth/Billing/License à partir d'une capture visuelle. Les modules Shell restent l'autorité fonctionnelle.

## Ordre de réutilisation

1. Composant déjà présent dans le produit cible.
2. Composant compatible provenant du registre Design Intelligence, installé à une version/commit identifié.
3. Composant Relume/tiers autorisé et compatible après vérification licence.
4. Contexte Figma MCP si accès et quota disponibles.
5. Export Figma-to-code traité comme échafaudage visuel manuel, jamais comme code métier fiable.
6. Capture/annotations puis implémentation ciblée.

Ne pas installer une deuxième stack CSS ou dupliquer les tokens lorsqu'un système cohérent existe. Le registre DI compatible shadcn est un moyen de copie contrôlée de composants, pas un runtime obligatoire. Les composants importés dans les produits doivent pouvoir tourner sans accès permanent au dépôt privé.

## Branding white label

La UI doit recevoir un contexte de marque serveur validé : identité, logo, domaine, tokens autorisés, features visibles, support et textes pertinents. Le client ne décide jamais de ses permissions via CSS, préférences locales ou props. Les droits restent vérifiés côté serveur.

Système de tokens : définir un adaptateur de variables sémantiques entre la palette de la marque, le design system du produit et les composants. Prévoir contrastes et fallback. Pas de rebuild obligatoire lors d'un changement basique de logo/couleur, si l'architecture choisie le permet.

## Motion et qualité

Les interactions existantes (gestes, swipe, navigation, validation, erreurs, analytics) sont des invariants. Utiliser une animation légère quand elle clarifie un état ; réduction du mouvement et interruption disponibles. Une propriété DOM animée ne doit pas être pilotée simultanément par deux moteurs.

Vérifications selon risque : état loading/empty/error/success, keyboard/focus, audit responsive, mobile, perf, screenshots de référence, parcours sign-in, permissions et usage. Ne pas annoncer “vérifié” sans commandes et résultats réels.

## Couche outils

La stack applicative Shell existante (Next.js/TypeScript/Tailwind) prévaut sauf ADR explicite. DI peut s'appuyer sur Figma, Relume, GSAP, Rive, Lottie, Motion ou capture d'écran, sans en imposer les abonnements au déploiement. Framer/Webflow sont des outils de prototypage ou publishing séparés, pas un verrou du code source de Shell.

## Référence opérationnelle

Voir le README et les guides du dépôt privé Design Intelligence pour les sept skills, le registre, les dépendances et les limites Figma. Le présent document n'est pas leur copie.
