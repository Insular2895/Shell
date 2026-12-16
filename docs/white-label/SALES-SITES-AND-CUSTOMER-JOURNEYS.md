# Sites commerciaux, parcours d'achat et onboarding

Référence de cadrage : 2026-12-15. Statut : CIBLE, aucune application/site commercial déployé par ce document.
Objectif : posséder une distribution directe indépendante des marketplaces, tout en réutilisant Shell pour l'authentification, les comptes, les licences et la mesure des ventes.

## Topologie commerciale, sans domaines inventés

Ne pas confondre les propriétés suivantes :

1. **Site éditeur / groupe** : présente l'entreprise, son catalogue de SaaS, les offres professionnelles, les intégrations, la fiabilité, le support, le partenariat et les demandes de démo.
2. **Site commercial de chaque produit** : marque, proposition de valeur, cas d'usage, démo, tarifs, FAQ, mentions et CGV/CGU appropriées, inscription et checkout ; domaine propre facultatif selon stratégie.
3. **Application SaaS** : produit opérationnel après authentification, invitations, états de traitement et consultation des droits ; ne pas fusionner nécessairement marketing et runtime.
4. **Programme partenaire** : point d'entrée de demande de revente, qualification, contractualisation, onboarding, ressources marketing, portail revendeur.
5. **Tenant en marque blanche** : domaine ou sous-domaine personnalisé rattaché à une marque et un client contractuel ; mêmes services métier sans clonage de moteur.
6. **Intégration widget ou API** : parcours inséré dans un site client, avec authentification, quota et provenance validés côté serveur.

Les DNS, marques commerciales, prix, parcours fiscaux et outils marketing exacts restent à choisir. Ne pas considérer les URL ci-dessous comme réservées : `app.produit.fr`, `cv.agence.fr`.

## Carte des pages initiale du site éditeur

- Accueil : bénéfice concret et produits, sans promesse de fonctionnalité non livrée.
- Produits / cas d'usage par secteur : fonctionnalités, contraintes, démonstrations et lien vers l'application.
- Entreprises : contrat SaaS B2B, sécurité, gestion d'équipes, quotas, éventuel SSO.
- Partenaires : white label, licence de revente, responsabilités, formulaire de candidature et démonstration.
- Intégrations : API, widget, disponibilités et documentation, uniquement si réellement offerts.
- Contact / démo / devis : lead B2B, consentements et notification d'un responsable.
- Support, statut, documentation, confidentialité, cookies, mentions légales et conditions applicables.

Ne pas bâtir un CMS complet si quelques pages versionnées suffisent. Si contenus fréquemment modifiés, évaluer un CMS exportable/self-hostable ou une solution intégrée au dépôt ; enregistrer la décision. Les pages peuvent être en Next.js pour préserver la portabilité, sans obligation Webflow/Framer.

## Parcours 1 — vente directe B2C

Découverte produit → landing → choix du plan → inscription/connexion → paiement direct (si offre payante) → webhook vérifié → entitlement actif → utilisation/quotas → portail de gestion → renouvellement, upgrade ou résiliation.

Exigences : affichage de prix clair et cohérent, ne pas déverrouiller sur la seule page success du checkout, réessais idempotents, politique d'essai, confirmation email, erreur de paiement, récupération d'accès, support et conservation des données.

## Parcours 2 — B2B direct

Demande de démo/devis OU achat libre-service → qualification et vendeur contractuel → offre et abonnement/bon de commande → création organisation → invitations/RBAC → rôles entreprise → accès et consommation → facturation → renouvellement/extension de volume.

Prévoir des contrats hors Stripe Checkout, factures et virements ; toute activation manuelle doit être justifiée et auditée.

## Parcours 3 — B2B2C agence d'intérim

Entreprise cliente paie → marque et domaine configurés → administrateurs RH invités → quotas définis → candidats bénéficiaires accèdent au parcours CV → résultats et fichiers cloisonnés → consommations imputées à l'agence → gestion des droits/conservation.

L'agence n'est pas forcément revendeur et le candidat n'est pas automatiquement payeur. Ne pas laisser un employeur voir des données privées sans fondement contractuel et autorisation fonctionnelle. Distinguer une aide à la rédaction de CV d'un système d'évaluation de candidats.

## Parcours 4 — revendeur white label

Candidature partenaire → vérification commerciale/juridique → contrat/grille de gros → compte partenaire → catalogue autorisé → brand/domain validés → prix de revente autorisés → premier tenant client → licence/entitlement → support L1/renouvellements → facturation grossiste et réconciliation.

Le revendeur n'accède pas automatiquement aux documents et historiques de ses clients. Une relation contractuelle doit déterminer vendeur de référence, remboursements, TVA, assistance et propriété de la relation client.

## Parcours 5 — acquisition depuis marketplace

Catalogue externe → achat/souscription → référence externe/identité commerciale reçue via API conforme → création ou association du tenant → droits depuis l'adaptateur fournisseur → invitation ou SSO → utilisation de l'application → modifications, remboursement ou annulation synchronisés.

La marketplace garde éventuellement l'autorité de paiement. Ne pas relancer un Checkout Stripe direct sur un achat externe. Un événement externe ne prouve pas qu'un utilisateur est légitime sans vérification de signature, de mapping et d'accès.

## Funnel et mesures (sans CRM maison obligatoire)

Événements candidats : page_visited, trial_started, demo_requested, quote_accepted, checkout_started, payment_confirmed, onboarding_completed, first_successful_job, subscription_cancelled ; vérifier fondement juridique et consentements pour la mesure.

KPI : acquisition par canal, essais activés, taux première valeur, conversion payante, activation B2B, délai d'onboarding partenaire, revenu récurrent, consommation, annulation et coûts. Séparer nombre de clients payants, organisations, utilisateurs et bénéficiaires B2B2C.

Conserver le choix de l'outillage analytics/CRM/CMS ouvert jusqu'à une analyse de besoin. Ne jamais collecter par défaut des CV ou données personnelles comme données marketing.

## Contrat UI avec Design Intelligence

La direction UX, les composants/motions et leurs tests viennent du dépôt privé selon DESIGN-INTELLIGENCE-INTEGRATION.md. Shell possède la vérité des prix, des comptes, du checkout, des entitlements et des données. Les versions et licences des composants importés doivent être tracées.

## Critères d'acceptation du pilote

- Un particulier achète ou active un essai et atteint son premier résultat.
- Une entreprise crée une organisation et invite un administrateur.
- Une agence B2B2C offre un parcours sans exiger de paiement de chaque bénéficiaire.
- Un revendeur dispose d'une marque différente sur le même moteur versionné.
- Les paiements, licences, quotas et accès sont cohérents même après retry/annulation.
- Les pages marketing ne déclarent pas disponibles des fonctions non implémentées.
