# Exploitation, conformité, critères d'acceptation et roadmap

Statut : feuille de route PROPOSÉE, aucun déploiement effectué.

## Portails sans duplication de systèmes

- Platform Admin : produits, partenaires, incidents, quotas, revenus et coûts ; accès exploitant strict.
- Partner Portal : catalogue autorisé, marque/domaine, clients, licences, usages agrégés, factures, support L1 et documentation commerciale.
- Organization Admin : collaborateurs, permissions, quotas, paramètres, invitations et factures si ce client est le payeur.
- Product App : exécution métier et résultats autorisés.
- Affilié (facultatif plus tard) : liens et commissions sans données utilisateurs.

Ne pas construire cinq frameworks ou frontends séparés par défaut. Un système de routes/permissions cohérent suffit pour un MVP.

## Mesure et support

Mesurer au minimum : product/engine_version, tenant, channel, reseller optionnel, job, usage, durée, coût calcul/IA/stockage, source de paiement et état de licence. Agréger revenus, dépenses, utilisation, résiliations et marge par produit/tenant/canal sans exposer de secrets ni contenus personnels.

Support revendeur : vente, formation et support de premier niveau selon contrat. Support éditeur : disponibilité, moteur, incidents et mises à jour. Tracer incidents, SLA si contractuel, remédiation, sauvegardes et tests de restauration.

## Sécurité et conformité

- Policies RLS / tenants, Storage, API et worker testées avec deux organisations distinctes.
- Permissions distinctes de plateforme, partenaire, entreprise, membre, candidat et développeur.
- Compte service minimal, secrets hors logs/payloads, jobs idempotents, backups et migration/rollback.
- Politique de rétention, suppression et export des données ; contrats DPA/sous-traitance selon rôle RGPD.
- Usage RH : qualifier les finalités et, si évaluation/classement de candidatures, analyser en particulier les obligations du règlement européen sur l'IA et du droit du travail.
- Droits de propriété intellectuelle : contrats de revente non assimilés à transfert du code ; audit de licence avant reprise tiers.
- Chaque marketplace a ses propres termes : vérifier conditions et frais à l'entrée sur le canal, ne pas supposer conformité universelle.

## Roadmap — dépendances réelles

| Lot | Livrable vérifiable | Condition de sortie |
| --- | --- | --- |
| 0 Documentation et audit | Cadrage, état réel, ADR proposés, tests à lancer | Aucun statut production inventé |
| 1 Moteur pilote | Engine job Python ou service HTTP réellement branché | Exécution, résultat, erreurs et mesure de coûts démontrés |
| 2 Organisations | Multi-tenant/RLS et rôles minimalistes | Deux tenants isolés, tests IDOR et Storage |
| 3 Commercial direct | Plans, entitlement, Stripe test, quota atomique | Achat/activation/renouvellement/annulation sans doublon |
| 4 White label B2B2C | Marque tenant, domaine et administrateur organisation | Agence pilote avec candidats autorisés |
| 5 Revendeur | Un partenaire test, clientèle et catalogue | Deux revendeurs, marques et données cloisonnées |
| 6 Distribution | API de provisioning + un connecteur adapté | Cycle de vie réel ou sandbox et réconciliation vérifiée |
| 7 Factory accélérée | Audit repo, scaffold, création moteur/CI/déploiement | Deuxième produit porté sans duplication abusive |

Ne pas verrouiller un choix cloud, CRM, Figma ou agent payant avant d'avoir démontré son besoin. Les lots peuvent être regroupés lorsque cela simplifie la livraison sans dégrader la sécurité.

## Parcours d'acceptation de référence

Produire : un moteur actif, un produit, un client direct, un client entreprise B2B2C, deux revendeurs Alpha/Beta distincts. Vérifier :

1. Auth serveur, sessions, invitations et appartenance tenant.
2. Isolation API/RLS/Storage/jobs/résultats, y compris actions du revendeur.
3. Domaines/branding différents pour Alpha et Beta, Core et image métier inchangés.
4. Contrôle licences et quotas avant exécution, consommation atomique après succès selon règle produit.
5. Stripe test puis simulation de retry/webhook en double ; absence de double droit ou prélèvement.
6. Offre B2B2C : entreprise peut autoriser bénéficiaires sans faire payer ces derniers.
7. Annulation, suspension, récupération, export et politique de conservation correctement gérés.
8. Mesure des coûts et calcul d'une marge contributive cohérente.
9. Déploiement/retrait d'une version moteur et rollback avec compatibilité de l'UI.
10. Un événement de canal externe simulé ; puis seulement un vrai connecteur.

## Indicateurs du cockpit

Actifs par produit, organisations, revendeurs, souscriptions, entitlements, jobs succès/erreur, coûts par job, incident, MRR/ARR si pertinent, remboursements et marge. Ne pas appeler “bénéfice” une différence sans tous les coûts imputables.

## Questions à arbitrer par ADR

Core central vs Core versionné par produit ; frontend unique vs séparé ; tarification revendeurs ; vendeur contractuel et méthode d'encaissement ; mode d'accès API et widget ; politiques RGPD sectorielles ; droit de distribution et licence self-hosted ; choix de premier produit pilote.

## Définition de terminé

Démonstration reproductible, chemins et version de code, commandes de tests exécutées, preuves d'isolation, résultats finance/usage, limitations, procédures d'échec/rollback et validation fonctionnelle. Une maquette ou une spec seule n'est pas “livrée”.
