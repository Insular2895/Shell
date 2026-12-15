# ADR-0005 — Droits d'utilisation indépendants des canaux de vente

Date : 2026-12-15
Statut : PROPOSÉ

## Contexte

Le produit peut être vendu via Stripe direct, contrat B2B, partenaire revendeur ou marketplace. Le statut de souscription chez chaque fournisseur n'est pas un format d'autorisation unique.

## Décision de cadrage

Distinguer subscription, entitlement, license et usage. Utiliser une couche interne de provisioning à événements idempotents, reliée aux identifiants externes et à une autorité de paiement explicite. Appliquer les droits côté serveur avant exécution du moteur.

## Conséquences

- Pas de double facturation d'un abonnement géré par une marketplace.
- RLS, Storage et worker respectent les mêmes identifiants de tenant/organisation.
- Journaux d'événements et réconciliation pour les erreurs/réessais.
- Les partenaires n'obtiennent pas par défaut l'accès aux données utilisateurs.
- Tests sur concurrence, suspension, remboursement, expiry et droit d'usage.

## Alternatives

Une intégration de licence par marketplace dans le moteur (duplique la logique, devient fragile) ; pilotage par UI (contrôle contournable) ; abonnement Stripe seul pour tout client (ne couvre pas contrats/offline/marketplaces).

## Questions ouvertes

Vendeur contractuel et méthode d'encaissement par catégorie de revendeur ; stockage des soldes de crédits ; clés API et SSO multi-domaines ; ventilation des coûts.
