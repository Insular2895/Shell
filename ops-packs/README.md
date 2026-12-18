# Exploitation et maintenance de Shell Factory

Révision du 18 décembre 2026. **Statut documentaire.** Les contrôles cibles sont à développer, connecter et tester par produit. Une PR de documentation ne déploie ni service ni protection. Les chiffres de pilotage sont des hypothèses modifiables. Les règles de validation du dépôt restent applicables.

## Lire seulement ce qui concerne le produit

| Décision | Guide |
|---|---|
| Choix du plan, coût par appel, marge, blocage automatique | [Budget et autorisation avant dépense](COSTS.md) |
| Rôles, quotas, factures, file, annulations, erreurs visibles | [Utilisateurs et traitements](JOBS-AND-USERS.md) |
| Injections, force brute, isolation, dépendances et composants | [Protections et tests](SECURITY.md) |
| Versions, surveillance, incidents, modes dégradés, rollback et sauvegardes | [Procédures d’exploitation](OPERATIONS.md) |
| Veille de sécurité sur le dépôt et les images reconstruites | [Surveillance planifiée](../security-packs/CONTINUOUS-SECURITY-OPERATIONS.md) |
| Préparation de l’hébergement et contrôles du template | [Déploiement v2](../micro-saas-template-v2/DEPLOYMENT.md) |

## Ce qui existe et ce qu'il reste à construire

| Preuve dans le dépôt | Limite et étape suivante |
|---|---|
| [Cockpit Next.js](../factory-control-center/README.md), tables sites, statuts, déploiements, incidents et décisions | Interface initiale. Alimenter avec des observations réelles, contrôler les accès et distinguer un signal manquant d’un état sain |
| [Ops Autopilot](../ops-autopilot/README.md) et règles d’action | Règles documentées. Détecteurs, diffusion des restrictions et journal d’exécution à intégrer. Le ticket Codex reste manuel au démarrage |
| [File et quota Postgres](../micro-saas-template-v2/supabase/migrations/0003_jobs_queue_and_stripe_v2.sql) | La création bornée verrouille le compte. La réserve monétaire, l’idempotence complète, les budgets partagés et les droits par organisation restent à ajouter. Harmoniser le décompte des timeouts entre fonctions |
| [Création](../micro-saas-template-v2/app/api/jobs/create/route.ts), [prise](../micro-saas-template-v2/app/api/jobs/worker/claim/route.ts) et [fin](../micro-saas-template-v2/app/api/jobs/worker/complete/route.ts) | Tester le mode effectif, la perte de configuration et la concurrence. La vérification du worker puis l’écriture doivent devenir une clôture atomique conditionnée par la tentative et le bail |
| [Sonde HTTP](../micro-saas-template-v2/app/api/health/route.ts) et [worker](../micro-saas-template-v2/worker/Dockerfile) | La sonde teste une requête DB. Le worker appelle la même sonde. Vérifier séparément qu’un job progresse et que son résultat est lisible |
| [Contrôles du dépôt](../QUALITY_GATES.md) | Vérifier les workflows et autorisations après fusion, puis inventorier les versions actives et les composants copiés. Ne pas traiter un scan programmé comme un contrôle déjà bloquant sur chaque PR |

## Ordre de mise en place

1. **Avant exposition publique** — nommer le responsable et le canal d’alerte, inventorier les données et fournisseurs, protéger les entrées, tracer la version, tester les régressions et une sortie de secours. Pour un calcul local sans données sensibles, s’arrêter à ce périmètre si aucune API payante, file ou identité n’est requise.
2. **Avant le premier coût externe** — renseigner les tarifs, définir un budget et sa source de financement, limiter les appels et prouver le refus avant dépense. S'il manque le contrôle serveur, garder le fournisseur simulé en environnement de test et l’opération facturable indisponible en production.
3. **Avant les premiers comptes ou fichiers réels** — tester séparation, récupération, révocation, sauvegarde et restauration. Avant paiement, confirmer droits, gestion des avoirs, rejouabilité des webhooks et rapprochement.
4. **Avant le premier traitement long** — réutiliser Postgres et un worker. Vérifier réveil, concurrence, bail, délais, idempotence, arrêt et reprise. Ajouter une file externe seulement si mesures de saturation, disponibilité ou besoins de planification le justifient.
5. **Au premier déploiement** — contrôler le build réellement servi, une sonde externe et un test métier, provoquer une alerte synthétique, confirmer sa réception et l’inscrire dans le cockpit. Sentry seul au départ si les quotas conviennent. Uptime Kuma, OpenObserve, Renovate et Coolify restent des options selon l’hébergement et les mesures.
6. **Avant plusieurs marques** — cartographier domaines et versions, tester deux organisations, deux marques et les coûts partagés. Définir qui opère, valide, informe et facture chaque canal. Pour le self-hosted sans télémétrie, documenter l’attestation de version et la responsabilité de mise à jour.

## Fiche à remplir dans chaque dépôt produit

| Champ | Valeur à fournir avant activation du périmètre |
|---|---|
| Responsable | Produit, environnement, canal, marque, périmètre partagé ou dédié, exploitant, suppléant et support |
| Dépense | Offre, revenu attribuable, marge, budget promotionnel éventuel, plafonds par acteur et période, fournisseur, unité, prix daté, devise et solution de repli autorisée |
| Traitement | Profil synchrone ou file, durée, taille, concurrence, tentatives payantes, idempotence, traitement des annulations et des réserves incertaines |
| Risques | Données, rétention, droits, secrets référencés, limites de débit, preuve de séparation et résultats de tests |
| Exploitation | Version servie par composant, rollback admissible, sonde, fixture, canal de test, budget de surveillance, procédure de restauration et date du dernier exercice |
| Preuve | Lien vers tests, résultat observé, date, responsable, exceptions et date de revue. Un champ inconnu reste explicite |

## Recette minimale avant activation

Ces scénarios sont à exécuter. Consigner pour chacun le résultat réel et l’identifiant de la preuve. Ne marquer « sans objet » qu’avec motif.

| ID | Scénario contrôlé | Résultat requis |
|---|---|---|
| C1 | 0,10 EUR disponibles et deux demandes concurrentes à 0,08 EUR | Une seule réservation, 0,02 EUR disponibles, un seul engagement fournisseur |
| C2 | Prix absent, taux de change expiré, budget épuisé ou compteur inaccessible | Aucun nouvel appel payant, motif interne audité et message sûr |
| C3 | Un abonné actif sur le site et un visiteur gratuit | Aucun héritage de droits. Essai autorisé uniquement sur enveloppe dédiée |
| C4 | Deux ventes de 10 et 20, trois dépenses de 1, 2 et 3 sur le même mois | 30 de revenus et 6 de dépenses, solde 24 avant autres charges |
| J1 | Double clic, réseau interrompu puis reconnexion | Même job, une seule réservation et au plus un débit de crédit |
| J2 | Crash après acceptation fournisseur et réponse tardive de l’ancien worker | Pas de nouvel effet ambigu, ancien bail refusé, coût rapproché |
| J3 | Annulation simultanée à la livraison ou retrait du rôle pendant le travail | Une transition terminale, droits revérifiés, aucun contenu livré à un acteur révoqué |
| J4 | Webhook dupliqué, retardé ou livré dans le désordre | Droit final conforme à la source, aucun double crédit |
| S1 | Deux tenants, essais d'accès hors périmètre sur API, cache, fichiers, widgets et exports | Refus sans divulgation et alerte selon répétition |
| S2 | Rafale contrôlée de connexions et d'envois répartie sur deux instances | Compteur partagé, réponse générique et récupération légitime possible |
| S3 | Entrées hors schéma et marqueurs inertes dans contenu, nom de fichier et réponse IA | Aucune exécution, aucun secret dans les journaux, coût borné |
| O1 | DB accessible, file bloquée ou planification de scan interrompue | Alerte distincte, état non sain, courriel reçu même si cockpit hors service |
| O2 | Régression d’un composant et N−1 incompatible ou vulnérable | Alternative sûre, aucun retour dangereux, fonctionnalité isolée |
| O3 | Retour compatible en préproduction avec jobs N en cours et restauration isolée des fichiers | Versions observées cohérentes, aucun doublon de paiement, accès et objets vérifiés |
| O4 | Deux marques mutualisées et un déploiement dédié sans signal | Correction partagée vérifiée, instance dédiée toujours indiquée comme inconnue |
