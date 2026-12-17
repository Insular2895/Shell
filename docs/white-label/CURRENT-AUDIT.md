# Audit des fondations Shell — révision documentaire

Date du cadrage : 2026-12-15. Statut : revue du contenu des dépôts via GitHub ; aucune CI locale ni déploiement exécuté pendant cette revue. Ne pas traiter les tests annoncés par un README comme une preuve indépendante de réussite.

## Éléments observés dans le code

| Élément | Evidence (chemins existants) | Ce que cela prouve / ne prouve pas |
| --- | --- | --- |
| Template SaaS | micro-saas-template-v2/app, lib, config | Structure Next.js/TS, pas disponibilité en production |
| Config produit | micro-saas-template-v2/config/product.config.ts | Marque, pricing et domaine statiques par produit ; PAS brand tenant en base |
| Contrat JOB | RUN_SCHEMA.md, config/run.schema.json, engine/run_engine.py | Input/output standard et neuf types blocks ; pas contrat SERVICE complet |
| Packaging | engine/Dockerfile, engine/manifest.yaml | Déclaration d'image et environnement ; pas registry dynamique en fonctionnement |
| Exécution locale Docker | lib/runner.ts | Fonction runDocker utilisant ENGINE_IMAGE ; pas preuve que le worker Fly démarre différentes images |
| Worker queue externe | worker/run_worker.py, app/api/jobs/worker | Le worker Python claim/complete des jobs et invoque un script local ; pas moteur arbitraire par digest |
| Quotas et jobs | app/api/jobs/create/route.ts, Supabase migrations | Parcours user_id/product_id, quota et queue ; multi-tenant organisationnel non démontré |
| Stripe | lib/billing.ts, app/api Stripe routes, migrations | Primitives directes ; pas facturation revendeurs/multicanaux complète |
| Product factory | scripts/new-product.sh, repo-factory-shell/src/commands/product-create.ts | Copie de template et adaptation de champs simples ; portage métier manuel |
| Audit/portage | repo-factory-shell/src/commands/repo-audit.ts et product-port.ts | Rapport élémentaire et plan écrit ; pas conversion IA autonome |
| Cockpit | factory-control-center/app et database/schema.sql | Pages/routes/schema présents ; pas tableau multi-revendeurs opérationnel vérifié |
| Bibliothèques internes | modules-registry/, backend-packs/, docs/design/ | Contrats/docs et certains composants ; ne pas assimiler toute entrée à un module prêt à installer |

## Contradictions documentaires constatées

1. CURRENT_STATUS.md qualifie plusieurs modules de “non codés” ou “scaffolds” alors que des fichiers d'implémentation sont présents, notamment repo-factory-shell et factory-control-center. Il faut relire les tests exacts et réviser chaque ligne par preuve, pas retourner arbitrairement tout en “terminé”.
2. ARCHITECTURE.md représente l'ancien parcours où une route HTTP déclenche runEngine async ; app/api/jobs/create/route.ts décrit maintenant une mise en queue + worker externe. Ne pas faire de mise à jour rétrograde.
3. engine/manifest.yaml se présente comme pilotant le runner ; lib/runner.ts lit principalement les variables d'environnement ENGINE_MODE et ENGINE_IMAGE. Le sélecteur dynamique par produit/version doit être implémenté et testé avant de le déclarer existant.
4. AGENTS.md restreint les fichiers modifiables PAR PRODUIT et interdit d'éditer app/, lib/ ou migrations dans une adaptation produit. Une évolution de plateforme multi-tenant aura nécessairement un processus distinct, contrôlé et testé, sans supprimer cette protection.
5. Le modèle jobs initial stocke user_id et product_id, pas une hiérarchie complète product/reseller/tenant : les protections d'organisation ne doivent pas être présumées présentes.

## Risques à traiter avant toute production white label

- Migration sécurisée des accès users vers tenants sans fuite inter-organisations (RLS, Storage, API service role, tâches asynchrones).
- Gestion transactionnelle des entitlements et quotas lors des retries et webhooks en concurrence.
- Harmonisation des modèles global productConfig avec paramètres revendeurs stockés en base.
- Registre d'images validées et runner hermétique ; sources d'images approuvées, digest, sandbox et secrets.
- Identité/domaine/SSO et confidentialité des candidats ou autres données personnelles.
- Détermination de l'autorité de paiement, factures et remboursements par canal.
- Mesure du coût unitaire et politiques de limitation anti-abus.
- Protection des informations privées : Shell est public ; Design Intelligence est privé.

## Ce qui n'a PAS été vérifié ici

CI récente, npm install/build/tests, tests d'intégration, base Supabase réellement migrée, Stripe live, DNS/TLS de marque blanche, workers en production, frais, fournisseurs, validations juridiques, accès et conditions marketplaces.

## Reprise vérifiable

D'abord établir pour chaque dossier un statut OBSERVÉ / TESTÉ / CIBLE / BLOQUÉ, puis exécuter les tests réellement disponibles, un pilote moteur live et un parcours de tenant isolé. Ne jamais annoncer “prêt à vendre” sans résultat d'intégration documenté.
