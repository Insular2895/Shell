# Cycle de vie revendeurs, clients, licences et responsabilités

Statut : CIBLE, spécification commerciale et de contrôle, pas implémentation d'un portail complet.

## Onboarding et contrat partenaire

États proposés : applicant → qualified → contracting → approved → active → paused → terminated.

- L'application partenaire ne confère pas d'accès à la production.
- Un partenaire approuvé reçoit seulement les produits et territoires/secteurs contractuellement autorisés.
- Catalogue, prix de gros, remises, essais, droits de branding et conditions de support sont liés à un accord revendeur versionné.
- Révocation partenaire : déterminer les droits clients restant actifs, la facturation, la portabilité de la relation client et les obligations d'export.
- Réseaux à plusieurs niveaux (sous-revendeurs) : besoin à confirmer, hors MVP.

## Types de relations commerciales

| Relation | Qui choisit le prix final ? | Qui facture normalement ? | Droits commerciaux |
| --- | --- | --- | --- |
| Direct B2C | Éditeur | Éditeur/son prestataire de paiement | Utilisation individuelle |
| Direct B2B | Éditeur/contrat négocié | Éditeur | Usage dans l'entreprise |
| B2B2C | Éditeur/contrat avec entreprise | Entreprise payeuse | Offre aux bénéficiaires autorisés, pas nécessairement revente |
| Revendeur prix de gros | Revendeur dans les limites du contrat | Revendeur facture ses clients, éditeur facture le revendeur | Revente définie par accord |
| Marketplace | Selon plateforme et contrat | Canal externe peut être vendeur/facturant | Activation liée à achat externe |
| Affilié | Éditeur | Éditeur | Apport d'affaires, aucun accès tenant |
| OEM / self-hosted | Contrat spécifique | Selon contrat | Usage/intégration/distribution explicitement cédés ou licenciés |

Ne pas traiter cette grille comme un avis juridique ni un modèle imposé : une marketplace peut proposer plusieurs modalités.

## Attribution des responsabilités — matrice de principe

| Opération | Shell éditeur | Revendeur | Client entreprise | Utilisateur |
| --- | --- | --- | --- | --- |
| Code, moteurs, correctifs | Responsable | Aucun droit de modifier par défaut | Aucun droit par défaut | Aucun |
| Hébergement SaaS | Responsable | Non (sauf contrat dédié) | Non | Non |
| Marque et identité publique | Fournit mécanisme | Personnalise dans son périmètre | Peut avoir son brand B2B2C | Voit la marque |
| Offres et prix | Définit prix éditeur et limites partenaire | Définit prix de revente contractuellement permis | Sélectionne offre | Achète si direct |
| Provisioning | Infrastructure/API | Peut demander activation client | Invite ses collaborateurs | Utilise |
| Accès aux documents utilisateurs | Contrôle d'exploitation restreint | Pas de droit implicite | Seulement rôles/finalités explicites | Ses propres ressources autorisées |
| Support | Technique/L2 | Commercial/L1 si prévu | Support à ses utilisateurs | Signale incidents |
| Facturation | Dépend du canal | Dépend du contrat | Paye selon offre | Paye si B2C |

## Portail partenaire minimal

Catalogue de produits autorisés, prix de gros, marque et statut de domaine, clientèle, statuts de licences, sièges et quotas, factures/redevances, demandes d'activation, documentation commerciale, incidents de son périmètre.

Améliorations de phase ultérieure : landing pages partenaires, marketing kits, essai en self-service, campagne promotionnelle, upsell, suivi de conversions, packs et API revendeurs. Ne pas faire du portail un CRM généraliste.

## Contrats de licence et états

Entitlement distinct de souscription, de produit et d'accord revendeur.

- Les droits portent une portée (product, organization, features, tier, seats/credits, validity, source).
- Événements activés par autorité valide ; modifications et suspend/renew/expire atomiques et idempotents.
- Les quotas doivent être vérifiés avant traitement et comptés sans double débit après un retry.
- Les droits d'une organisation peuvent être financés par une autre (B2B2C) ; documenter qui peut créer/supprimer les comptes.
- Le passage d'une licence canal à une licence directe demande un processus de transfert explicite, pas la réutilisation aveugle d'un prix/Stripe price_id.
- Échec de paiement : politique de grâce, relance et suspension à définir ; ne pas détruire les fichiers instantanément.

## Événements de vie à tester

- Essai → payant, expiration essai, upgrade/downgrade, ajout de sièges, crédit épuisé.
- Événement webhook dupliqué, tardif, hors ordre ou perdu.
- Remboursement, rétrofacturation, annulation puis réactivation.
- Résiliation d'un client revendu alors que le revendeur reste actif.
- Résiliation d'un revendeur ayant encore des clients actifs.
- Transfert de client entre revendeur et vente directe.
- Domaine retiré ou transféré ; accès maintenu sous domaine de secours contrôlé.
- Suppression du compte, rétention, export et droits RGPD.
- Erreur de moteur, job partiellement réussi, facturation de l'usage contestée.

## Reporting financier

Unifier : sales_channel, contractual_seller, biller, payment_provider, pricebook, effective_price, partner_cost, usage_cost, fees, refunds, commissions. Agréger par produit/tenant/revendeur/canal/période. Ne pas appeler `revenue - partner_fee` un bénéfice net.

Exemple purement illustratif : 50 clients × 39 EUR = 1 950 EUR de CA revendeur ; Shell facture 99 EUR + 2 EUR × 50 = 199 EUR ; reste 1 751 EUR avant autres coûts, commissions et impôts. Ne pas inscrire ces tarifs dans le système comme prix validés.

## Contrats / conformité à examiner avec les parties compétentes

CGV et contrats B2B, revente, affiliation, OEM, licence d'installation, SLA, DPA/RGPD, facturation/TVA, remboursement et support. Le droit de revente n'est pas une vente du code. Pour l'usage RH/CV, qualifier le traitement et l'éventuel risque réglementaire si le produit évalue des personnes.

## Décisions ouvertes avant développement

Vendeur contractuel par canal ; prix de gros et marges minimales ; commissions ; prise en charge du support ; responsabilité remboursements ; seuil d'usage et alertes ; renouvellement automatique ou manuel ; sortie du programme partenaire et traitement des clients restants.
