# Acteurs, multi-tenancy, licences, droits et facturation

Statut : modèle logique CIBLE, aucune migration SQL appliquée par ce document.

## Acteurs à distinguer

- Éditeur : propriétaire/exploitant des produits (Shell).
- Distributeur : marketplace ou réseau apportant des souscriptions/commandes.
- Revendeur : entreprise autorisée contractuellement à commercialiser un ou plusieurs produits.
- Client B2B : organisation achetant ou utilisant un produit ; ne revend pas nécessairement.
- Organisation B2B2C : entreprise payant pour des utilisateurs tiers (ex. candidats d'intérim).
- Client direct B2C : individu achetant son propre droit.
- Utilisateur final : personne utilisant le service ; peut ne pas être le payeur.
- Affilié : apporteur d'affaires payé à la conversion selon accord, sans administration de données client.

Un acteur peut avoir plusieurs rôles, sans autorisation implicite entre eux. “B2B2C” désigne un parcours de service, pas nécessairement une revente.

## Entités logiques minimales

product / engine_version / plan ; organization (tenant) ; organization_membership/role ; reseller_relationship (facultatif) ; brand/domain ; customer/account ; subscription ; entitlement ; usage_ledger ; channel/external_mapping ; audit_event ; job/artifact.

Ces noms ne prescrivent PAS une table par concept. Auditer les schémas Supabase existants avant toute migration. Réutiliser subscriptions, jobs et les schémas financiers existants lorsque leur sémantique convient.

Clés conceptuelles : product_id, engine_version_id, tenant_id, user_id, reseller_id (nullable), channel_id, subscription_id, entitlement_id. Ne pas injecter reseller_id dans tous les parcours si aucun revendeur n'existe.

## Contrôle d'accès

- Le tenant est établi côté serveur depuis la session et une appartenance vérifiée, jamais depuis une propriété JSON libre.
- RLS, services internes et Storage imposent tous le même cloisonnement.
- Le revendeur peut gérer les sièges et droits convenus pour ses clients, PAS lire automatiquement CV, documents ou historiques privés.
- L'administrateur client gère l'équipe de son organisation, pas les autres organisations.
- Les accès d'assistance éditeur sont limités, justifiés, journalisés et révocables.
- Invitations, délégations, comptes candidats, API keys et changements de tenant doivent être testés contre les IDOR et fuites inter-tenants.

## Entitlement ≠ abonnement ≠ licence commerciale

- Subscription : état commercial et cycle de paiement.
- Entitlement : capacité applicative effective (produit/fonctions/quantité/période).
- License : termes contractuels, par utilisateur, entreprise, volume, crédits, API, installations dédiées ou achat non récurrent.
- Usage : mesure du service consommé et des ressources imputables.

Le moteur vérifie l'entitlement AVANT exécution. Le débit de crédits/usage doit résister aux retries et à la concurrence. La désactivation d'un abonnement ne supprime pas automatiquement les données du client.

États à concevoir : pending, trialing, active, past_due, suspended, cancelled, expired ; transitions idempotentes, horodatées et auditables. Le statut de paiement seul n'est pas une permission générique sur toutes les ressources.

## Autorité commerciale par canal

- Direct : Stripe peut être source de référence du paiement ; Shell calcule les droits applicatifs.
- B2B hors ligne : contrat/facture et activation administrée avec justification.
- Marketplace : le partenaire peut être autorité sur commande, abonnement et remboursements ; un adaptateur traduit ses événements dans Shell.
- Revendeur : modèle à choisir contrat par contrat : prix de gros avec encaissement par revendeur OU encaissement par plateforme avec répartition adaptée. Ne pas supposer que Stripe Connect est toujours nécessaire.
- Affilié : commission séparée, sans licence ni contrôle de tenants par défaut.

Ne jamais déclencher un second checkout pour une souscription déjà payée sur un canal externe. Un même événement redélivré ne doit pas produire deux licences ou deux prélèvements.

## Tarifs et marges

Modèles compatibles à concevoir : forfait, siège, organisation, usage, crédits, tranche volume, licence annuelle, frais de paramétrage, prix de gros, commission, self-hosted ; n'activer que les modèles utiles au pilote.

Le rapprochement doit identifier le vendeur contractuel, l'autorité de paiement, la devise, la TVA/facturation, les remboursements, la marge et la responsabilité du support.

Traçabilité des coûts : moteur/version, tenant, produit, job, API IA, calcul, stockage, paiement, éventuelle commission, plus coûts partagés explicitement ventilés. Un chiffre de revenus sans coûts n'est pas une marge.

## Exemple B2B2C : agence d'intérim

- Une agence finance l'accès à un outil de préparation de CV sur son domaine.
- L'agence peut gérer recruteurs, invitations et enveloppe d'usage.
- Les candidats sont utilisateurs finaux ; ils ne sont pas automatiquement clients payants.
- Le service ne remet aucun code source ni image Docker à l'agence en mode hébergé.
- Définir les finalités, contrôles d'accès, durées de conservation et responsabilités RGPD ; un outil de présélection de candidats peut relever d'exigences IA distinctes d'un éditeur de CV.

## Décisions encore ouvertes

Core central ou par produit ; modèle de facturation des revendeurs ; identités fédérées et SSO multi-domaines ; séparation clients vs organisations ; politiques de conservation ; dépendance de droits marketplace ; modèle d'API key et provisionnement. ADR et pilote requis.
