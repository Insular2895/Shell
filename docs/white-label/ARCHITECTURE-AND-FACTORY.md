# Architecture cible et usine de produits

Statut : CIBLE/PROPOSÉ, sans remplacement immédiat du code existant.
Propriétaire : Shell. Système UI/UX : Design Intelligence, via contrat d'intégration séparé.

## Découpage logique

- Factory : audit autorisé d'un code ou d'une idée, choix du type de produit, adaptation du moteur, vérification des contrats, génération du manifeste, tests et déploiement.
- Product Registry : référence des produits, versions, moteurs, schémas de formulaires et résultats, compatibilités et ressources.
- Shell Core : authentification, organisations, rôles, offres, abonnements, entitlements, marques, domaines, utilisation, journal d'audit et administration.
- Runner : contrôle des droits et quotas, dispatch de jobs, exécution isolée ou délégation à un service HTTP, retour des résultats et mesure de coûts.
- Product UI : interfaces métier React/Next.js ou équivalent de stack cohérente, réutilisant les composants pertinents. UI ≠ Engine.
- Distribution : site propre, paiements directs, partenaires, marketplaces et adaptation aux événements de chaque fournisseur.

Ces frontières sont LOGIQUES : elles n'imposent ni six processus, ni six bases de données, ni microservices, ni monorepo. Préférer un monolithe modulaire tant que le besoin réel ne justifie pas une séparation d'exécution.

## Contrats moteurs

Observer le contrat actuel RUN_SCHEMA.md et les fichiers :
- micro-saas-template-v2/config/run.schema.json
- micro-saas-template-v2/engine/manifest.yaml
- micro-saas-template-v2/engine/run_engine.py
- micro-saas-template-v2/engine/adapter.py
- micro-saas-template-v2/lib/runner.ts
- micro-saas-template-v2/worker/run_worker.py

Le contrat JOB existant utilise des identifiants user_id, job_id, product_id et un objet input validé ; le moteur retourne status, blocks, metadata. C'est l'invariant de compatibilité actuel, pas un format à casser silencieusement.

CIBLE : enrichir le contexte de sécurité via une enveloppe vérifiée côté Shell/worker (tenant, droits, version, idempotency), sans jamais faire confiance aux identifiants tenant reçus du navigateur. Les extensions nécessitent versionnement de contrat et tests de rétrocompatibilité. Les payloads doivent minimiser les données personnelles et ne pas contenir de secrets persistés.

Pour SERVICE, définir un contrat distinct : HTTP authentifié, santé, timeouts, idempotence, validation, version, quotas et suivi de consommation. Le contrat JOB n'est pas adapté à un CRM interactif persistant.

## Images Docker et distribution

- Images versionnées et immuables, idéalement adressées par digest ; provenance et analyse des dépendances avant promotion.
- Registre privé ou autorisé pour la production ; archive .tar uniquement pour transport ou offre dédiée documentée.
- Exécution par infrastructure contrôlée, sans socket Docker exposé au frontend ni permissions du daemon aux clients.
- Limites CPU/RAM/disque/réseau/temps et secrets à portée minimale.
- Isolation par job/tenant ; signature, sorties validées, stockage à accès borné.
- Les moteurs Python, Node et HTTP ne doivent pas imposer une réécriture complète du métier lorsque l'adaptateur suffit.

IMPORTANT : le manifeste est un exemple de description, pas la preuve que le worker choisit aujourd'hui une image quelconque. Voir CURRENT-AUDIT.md.

## Création d'un nouveau produit — parcours cible

1. Vérifier provenance, licence et compatibilité du dépôt métier ; ne pas confondre code public et droits d'exploitation.
2. Analyser la stack, les services externes, la gestion d'état, les données personnelles et les ressources.
3. Classer le produit : JOB, SERVICE ou application métier à interface spécialisée.
4. Sélectionner les composants existants avant de générer de nouveaux éléments.
5. Écrire un adaptateur et un manifeste de moteur validés.
6. Créer une interface adaptée, avec UX, états, permissions et responsive testés.
7. Déclarer product_id, plans, limites, versions, politique de stockage et canaux autorisés.
8. Tester localement puis en staging les jobs, erreurs, retries, quotas, accès et coûts.
9. Provisionner dépôt et déploiement si nécessaire ; intégrer la supervision et la procédure de rollback.
10. Commercialiser uniquement les modes de livraison effectivement validés.

Un futur CLI product:create peut orchestrer ce pipeline, mais doit annoncer ce qui est généré automatiquement et ce qui nécessite une adaptation humaine. Pas de promesse de “n'importe quel GitHub → SaaS instantané”.

## Réutilisation, dépôts et déploiement

- Garder un dépôt métier par produit si cela améliore isolation des droits, versionnement et maintenance.
- Éviter la duplication du Core dans chaque branding/revendeur : plusieurs marques peuvent partager une instance multi-tenant d'un même produit.
- Des instances séparées restent possibles pour un besoin entreprise, résidence des données, performance ou conformité explicitement contracté.
- Choix encore ouvert : Core partagé déployé centralement vs package Core versionné installé par produit ; comparer migrations, coût, isolation, monétisation et rollback avant adoption.
- Choix encore ouvert : frontend multi-produits vs frontends indépendants ; ne pas imposer de routeur global avant un pilote.

## Critères minimum d'acceptation

- Le même moteur versionné sert deux marques sans recompilation par client.
- Auth, quota, rights-check et facturation utilisent les identifiants d'organisation pertinents.
- Un job ne peut pas lire des fichiers ou résultats d'un autre tenant.
- Un échec ou retraitement n'occasionne pas double débit/consommation.
- Mises à jour et rollback conservent les contrats de jobs et d'UI.
- Le coût unitaire d'exécution est mesurable.
