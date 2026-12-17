# Canaux de vente, formats de livraison et provisioning

Statut : exigences commerciales CIBLE ; aucun connecteur marketplace déclaré opérationnel.

## Qui reçoit quoi ?

| Offre | Livrable client/partenaire | Hébergement | Paiement/contrat |
| --- | --- | --- | --- |
| B2C direct | URL + compte + entitlement | Shell | Éditeur |
| B2B direct | URL + organisation, administrateurs, licences | Shell | Éditeur ou contrat B2B |
| B2B2C | Domaine/portail/accès bénéficiaires, éventuellement widget | Shell | Entreprise cliente |
| White label revendeur | Domaine ou sous-domaine, marque, portail clients et droits de revente | Shell | Selon contrat partenaire |
| Affilié | Liens de suivi et tableau de commissions, sans accès aux données clients | Shell | Commission |
| Widget | Script/iframe sous CSP et protocole d'auth sécurisé | Shell pour moteur | Éditeur ou partenaire |
| API/SDK | Identifiants, documentation, quotas et politique de version | Shell pour moteur | Contrat ou usage |
| Marketplace SaaS | Offre listée, onboarding/provisioning synchronisé, accès URL | Shell | Marketplace selon contrat |
| Installation dédiée | Images versionnées, licence, manifeste, sauvegarde/upgrade, support | Client ou environnement dédié | Contrat séparé |

Une image Docker est un artefact exécutable, pas un site HTML ni un droit automatique de redistribuer le code. Une livraison self-hosted doit prévoir mises à jour, surveillance, support, activation et limites contractuelles. Une URL white label ne requiert pas une nouvelle image ni un déploiement par revendeur.

## Canaux et sens commercial

- Site éditeur : catalogue, prix publics autorisés, démonstrations, support et candidature au partenariat ; canal autonome à posséder.
- Sites de produits : marque/landing, présentation, inscription, checkout, espace client et documentation.
- Revendeurs : acteurs contractuels avec droit de revente, prix de gros ou accords négociés, provisioning de tenants et support niveau 1.
- Entreprise B2B2C : achète pour servir ses bénéficiaires, sans que chaque bénéficiaire paie.
- Affiliés : apportent du trafic ou des achats, sans administration client.
- Marketplaces : source externe de commandes/droits/transactions nécessitant un adaptateur distinct.

## Plateformes à évaluer

| Plateforme | Mode pertinent | Ce que Shell doit fournir | Limite |
| --- | --- | --- | --- |
| AppSumo | Activation d'offre SaaS / campagne promotionnelle | Inscription et redemption/licence, quotas, support | Des offres non récurrentes peuvent porter un coût de service continu |
| AWS Marketplace SaaS | Abonnement SaaS externe | Onboarding + intégration aux API AWS, entitlements/metering selon offre | Compliance et modes de souscription AWS |
| AWS Marketplace Container | Distribution d'image | Package conteneur conforme et licence | Livraison self-hosted différente du SaaS |
| Microsoft commercial marketplace | Offre SaaS transactable | Fulfillment et synchronisation des abonnements | Exigences propres au Partner Center |
| Google Cloud Marketplace | Offre SaaS partenaire | Intégration marketplace, comptes/facturation | Hébergement et conditions du programme à vérifier |
| Vendasta | Distribution via revendeurs | Catalogue fournisseur, tarifs, provisioning/SSO selon intégration | Admission/contrats non garantis |
| AppDirect | Distribution et souscription SaaS | Catalogue, provisioning, SSO et cycle de vie selon mode | Intégration et contrat propres à la plateforme |
| HighLevel | App d'écosystème CRM/agences | Intégration OAuth et fonctionnalités compatibles | Pas une marketplace SaaS universelle |
| Pax8 | Distribution MSP/B2B | Dossier fournisseur, produit supportable et intégration | Sélection des fournisseurs |
| CloudBlue | Écosystème fournisseurs/revendeurs | Catalogue, provisioning et gestion des abonnements | Onboarding et contrats complexes |
| Ingram Micro / intégrateurs / OEM | Vente indirecte / accord commercial | Contrat, catalogue, provisioning, support | Partenariat négocié ; non libre-service |

Les tarifs, critères d'admission, commissions et API sont changeants : aucune intégration ne doit être conçue sur la seule base de ce tableau. Revalider les sources primaires à la date d'exécution.

Références : docs AWS Marketplace SaaS / Container, Microsoft Partner Center SaaS Fulfillment, Google Cloud Marketplace integrated SaaS, Vendasta Vendor Center, AppDirect Developer, HighLevel Marketplace, AppSumo Sell, Pax8 vendors, CloudBlue Connect. Conserver les URL officielles dans l'ADR de chaque connecteur lorsque ce connecteur entre réellement au backlog.

## Interface interne commune de distribution (proposition)

Opérations : create_or_link_customer, provision_tenant, activate_entitlement, change_plan, adjust_seats, suspend_entitlement, cancel_entitlement, record_usage, reconcile_billing.

Événements : subscription.created/changed/cancelled, license.activated/expired, usage.recorded ; noms INTERNES proposés, PAS contrats d'API externes.

Chaque adaptateur conserve son external_id, event_id, account_id, origine et statut de réconciliation.

Exigences minimales : vérification signature/auth, idempotence et sécurité de rejeu, retries bornés, reprise sur erreur, horodatage, journal d'audit, protection des secrets et des données, mapping vers tenant et produit, séparation des responsabilités de facturation. La réconciliation périodique vérifie l'écart entre autorité externe et droits Shell.

## Exemple d'onboarding partenaire

1. Validation de l'organisation partenaire et signature du contrat.
2. Création d'une relation reseller et définition du catalogue/pricebook autorisé.
3. Paramétrage de sa marque et de son domaine avec vérification DNS/TLS.
4. Activation d'un client test et émission du droit depuis le bon canal.
5. Test du parcours de vente, facture, consommation, assistance et résiliation.
6. Lancement commercial avec limites mesurées.

## Priorisation

Phase initiale : vente directe + un vrai client B2B/B2B2C + un revendeur simulé. Après validation : un premier partenaire réel. Les connecteurs Vendasta/AppDirect/AWS/AppSumo/HighLevel ne sont PAS des dépendances du MVP et ne doivent pas tous être implémentés en avance.
