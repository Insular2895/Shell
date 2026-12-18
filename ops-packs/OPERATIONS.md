# Exploiter les versions, incidents et retours arrière

[Guide](README.md) · [Dépenses](COSTS.md) · [Jobs et comptes](JOBS-AND-USERS.md) · [Protections](SECURITY.md)

Procédure cible du 18 décembre 2026. Aucune action de production automatique n’est activée par ce texte. Règles d’approbation du dépôt dans [la politique globale](../agent-quality-system/policies/approval-policy.yml) et [Ops Autopilot](../ops-autopilot/decision-engine/action-policy.yml). En cas d’ambiguïté sur une dépense ou une opération sensible, appliquer la validation préalable de la politique globale.

## Savoir ce qui tourne

Associer un déploiement à plusieurs marques si elles partagent le même runtime. Une organisation peut utiliser plusieurs versions pendant un déploiement progressif. Stocker le lien et sa période de validité. Pour un revendeur dédié, suivre chaque installation séparément. Pour une installation chez le client, obtenir un état autorisé et daté ou une attestation. Sans signal récent, afficher « version non vérifiée » et identifier le responsable contractuel du correctif.

| Source | Données minimales | Contrôle indépendant |
|---|---|---|
| CI du dépôt produit | produit, environnement, commit complet, identifiant du build, versions Shell/UI/moteur, contrat RUN, composants copiés, empreinte du lockfile et inventaire logiciel (SBOM) | Conserver les preuves liées au build. Un scan de Shell ne couvre pas automatiquement les produits générés |
| [Vercel](https://vercel.com/docs/webhooks/webhooks-api) | projet, déploiement promu, domaines desservis et date. Recevoir `deployment.promoted` si [offre compatible](https://vercel.com/docs/webhooks) | Interroger le domaine ou l'API après bascule, restauration et périodiquement. Identifier la version via une référence opaque vérifiable, sans exposer de détails internes |
| [Fly Machines](https://fly.io/docs/machines/api/machines-resource/) | application, machine, région, état, image_ref.digest et date de lecture. Parcourir toutes les pages et répliques | Comparer au manifeste validé, inclure les machines arrêtées susceptibles de redémarrer. Scanner cette image exacte avec [Trivy](https://trivy.dev/docs/latest/target/container_image/). Pour la v2, le worker contient une copie du moteur |
| Base et configuration | version de migration appliquée, compatibilité min/max, versions des drapeaux et références de secrets sans leur valeur | Tester lecture et écriture depuis la version courante et la candidate au retour, vérifier la configuration réellement chargée |
| Produit et partenaire | domaines, marque, périmètre d’impact, responsable, canal d’alerte, dernière observation | Vérifier les domaines personnalisés, la séparation entre organisations et la réception d’un avis de test |

Conserver pour chaque composant version souhaitée, version observée, version précédente vérifiée, horodatage, statut de l'observation et du scan. Une version différente peut être intentionnelle pendant un déploiement progressif. Hors fenêtre approuvée, ouvrir une alerte. Un scan obsolète, échoué ou absent reste visible même sans vulnérabilité connue.

### Intégration légère dans le cockpit

Réutiliser le [schéma existant](../factory-control-center/database/schema.sql) et protéger toutes les tables et vues de gestion avant leur exposition. Les extensions sont à concevoir et tester. Les objets cités comme cibles ne sont pas créés ici.

- **Produit** — stocker localement droits, réserves, tentatives et dépenses atomiques. Publier après commit un événement durable avec identifiant unique, origine, version du contrat, site, environnement, horodatage UTC, composant, révision, mesure, unité et corrélation opaque. Réexpédier avec délai borné. Aucun contenu client.
- **Entrée du cockpit** — utiliser une route machine séparée de la [route admin des incidents](../factory-control-center/app/api/incidents/route.ts). Vérifier source, environnement, signature ou identité de service, horodatage et schéma. Dédoublonner sur origine et identifiant. Refuser les régressions d’état par événement ancien. Reconstituer les écarts par interrogation périodique. Si aucun webhook n’est disponible, commencer par lecture API ou relevé manuel daté.
- **Stockage** — enrichir `sites`, `deployments` et leurs métadonnées. Prévoir des observations par réplique, une correspondance temporelle marque-déploiement, et les dates du dernier contrôle tenté et réussi. `site_status` est global au site. Garder les restrictions ciblées dans un registre séparé. Ne jamais envoyer de nouvelles propriétés dans le [contrat fermé existant](../ops-autopilot/status-service/site-status.schema.json) sans versionner.
- **Incidents** — empreinte stable par service, cause, environnement et version. Une panne fournisseur commune produit un incident parent et des impacts par client, avec premier et dernier signal et compteur. Les nouvelles observations enrichissent le dossier existant. Lier `decision_queue` à l'incident, au coût maximal, à la version visée, à la preuve de test et à l’expiration de la décision.
- **Interface** — vue globale puis filtres produit, marque, environnement, version, période et gravité. Afficher nombre d’installations vérifiées sur total, fraîcheur, coût réel et réservé, budget restant, file, erreurs, décisions et sauvegardes. Séparer « inconnu », « sans objet », « sain » et « incident ». Les métriques financières sont agrégées par période et devise. Le cockpit interne ne devient pas un portail revendeur.
- **Panne du cockpit** — conserver les bornes locales sûres et la file d'événements. Acheminer les alertes critiques vers le responsable indépendamment du dashboard. En l’absence de preuve locale de droit ou de budget, interrompre les nouveaux coûts concernés. Garder les lectures sûres disponibles.

## Détecter un incident avant un signal client

Valeurs de pilote à calibrer sur la première semaine, sans engagement contractuel. Les alertes à faible volume utilisent aussi des tests fonctionnels, car un pourcentage sur deux requêtes est peu informatif.

| Vérification | Déclencheur proposé | Premier geste |
|---|---|---|
| Domaine et [santé DB](../micro-saas-template-v2/app/api/health/route.ts) | Deux échecs consécutifs sur une sonde externe de 5 min, ou panne globale confirmée immédiatement | Tester DNS, TLS, HTTP et accès DB séparément. Contrôler que la sonde peut effectivement être exécutée sans session |
| Traitement métier | Après chaque release et quotidiennement, fixture synthétique petite, référence attendue et budget technique plafonné | Liquidated, résultat déterministe et unité correcte. Summariz, une entrée synthétique livrée et récupérable. ResumeForge, fichier de test ouvrable. Distinguer test simulé et test du fournisseur réel |
| File | Attente, absence de claim, baux expirés, taux de reprise et échecs terminaux selon [le guide](JOBS-AND-USERS.md) | Vérifier réveil et capacité. Un test HTTP réussi ne ferme pas cet incident |
| Versions et erreurs | Contrôle après release puis quotidien. 5 erreurs identiques en 10 min, ou plus de 5 % d’échecs sur 20 tentatives au minimum | Comparer par version et marque, contrôler les derniers changements. Un seul accès indu confirmé déclenche immédiatement une escalade |
| Paiement | Événement accepté sans droits mis à jour après 5 min, décalage d’état ou double effet | Relire le fournisseur, suspendre uniquement l’effet ambigu. Ne pas demander un second paiement |
| Budget et abus | Grille périmée, réserve insuffisante, écart ou pic décrit dans [les coûts](COSTS.md) | Refuser au point d’engagement et identifier le périmètre. Ne pas relever la limite pour faire disparaître l’alerte |
| Surveillance elle-même | Dernier succès OSV > 36 h, image > 8 j, balayage des jobs > 15 min, rapprochement horaire > 2 h, signal attendu absent | Vérification indépendante depuis un autre service ou contrôle humain consigné. Tester le canal d’alerte mensuellement |
| Sauvegarde | Dernier succès quotidien > 26 h, intégrité inconnue ou restauration échouée | Vérifier les copies indépendantes et suivre la politique de restauration |

Les [scans planifiés](../security-packs/CONTINUOUS-SECURITY-OPERATIONS.md) s’exécutent sur la branche par défaut après intégration et configuration. [GitHub](https://docs.github.com/fr/actions/reference/workflows-and-actions/events-that-trigger-workflows) peut différer des exécutions et suspendre les planifications publiques après 60 jours d’inactivité. Le contrôle hebdomadaire reconstruit les images. Il ne valide pas à lui seul une release. Vérifier les vulnérabilités sans correctif et les alertes HIGH/CRITICAL avant activation réelle selon [les exigences de livraison](../QUALITY_GATES.md).

## Gravité et conduite

Les [niveaux internes](incidents/severity-levels.md) servent d’objectifs. Ne vendre un délai garanti qu’avec organisation et moyens correspondants.

| Niveau | Exemple | Circuit |
|---|---|---|
| P0 | Indisponibilité totale, perte ou fuite active de données, dépenses incontrôlées graves | Isoler immédiatement, prévenir le responsable par canal direct, escalader sans accusé à 15 min. Coordonner la communication sans détails sensibles |
| P1 | Fonction payante bloquée, risque sécurité sans fuite active, série de facturations incertaines | Alerte directe et dossier, prise en charge cible < 30 min, correction visée < 4 h, escalade à 4 h |
| P2 | Dégradation limitée avec alternative sûre | Ticket, objectif < 24 h, escalade à 48 h |
| P3 / info | Anomalie esthétique mineure ou information | Regrouper dans la revue de maintenance |

1. Ouvrir un [dossier](incidents/incident-template.md) privé. Statuts `open → investigating → mitigated → resolved → closed`. Nommer pilote et suppléant, consigner chronologie, périmètre, coûts et impacts. Définir l'heure du prochain point pour P0/P1.
2. Automatiser seulement les protections locales déjà autorisées, par exemple refuser une dépense, marquer une fonction indisponible, créer une alerte et notifier en interne. Une action proposée par Ops Autopilot n’étend jamais les permissions. Ne pas couper un worker partagé avant d’identifier ses jobs et leurs effets.
3. Préparer un dossier Codex à la demande avec versions, reproduction synthétique, traces filtrées, comportement attendu, limites de coût, tests et critères de retour. L’agent propose un correctif en PR et rend ses preuves. Aucun accès de production implicite, aucun envoi externe automatique. En cas d’échec répété, arrêter l’agent et passer en revue humaine.
4. Approbation humaine avant production, rollback, migration, modification des droits ou du billing, secrets, changement de fournisseur sensible, suppression, hausse de plan ou dépense supplémentaire. L’approbation couvre une version, un périmètre et une fenêtre précis. Si la cible change, la décision expire.
5. Contrôler le résultat métier, les répliques, les scans, les coûts en attente et les droits. Informer les partenaires via le canal prévu après validation. Clore sur preuve, rouvrir en cas de rechute. Rédiger un [retour d’expérience](incidents/postmortem-template.md) avec responsable et test anti-régression.

## Choisir entre mode dégradé et retour arrière

| Situation | Mesure réversible | Condition impérative |
|---|---|---|
| API chère ou en panne | Suspendre l’étape optionnelle, utiliser un modèle moins coûteux ou un calcul local déjà qualifié | Même contrat fonctionnel, confidentialité, région et qualité minimale. Recalculer le coût restant. Si la promesse change, obtenir l'accord nécessaire ou bloquer |
| Donnée externe périmée | Afficher un dernier état daté si le produit et les droits le permettent | Pour un calcul sensible, bloquer la valeur si la fraîcheur exigée est dépassée. Ne jamais présenter une donnée périmée comme actuelle |
| Composant UI défectueux | Désactiver l’animation, proposer un tableau accessible, désactiver uniquement l’action touchée | Même vérité métier. Préserver la saisie sûre, les résultats et le job existant |
| Régression d’une release | Revenir à un build signé ou vérifié compatible | Autorisation humaine, aucune faille bloquante connue réintroduite, compatibilité vérifiée pour les données et travaux en vol |
| Changement d’abonnement | Appliquer les futurs droits à la date du contrat | Traiter séparément la facturation. Une panne technique ne change pas l’offre du client |

Priorité proposée, isolation de sécurité ou pause explicite, maintenance, droits, capacité et budget, puis choix du parcours normal ou alternatif autorisé. Les contrôles sont cumulatifs. Le statut du cockpit utilise `normal / degraded / maintenance / fallback / paused`. Le moteur v2 expose `mock / live / maintenance`. Ne pas transposer ces valeurs directement. Le mode mock reste réservé à une démonstration explicite. Une synchronisation Stripe ne doit jamais lever une suspension manuelle ou de sécurité.

Exemple de disjoncteur fournisseur, 5 échecs transitoires consécutifs sur une route en 2 min → suspendre les nouvelles tentatives pendant 5 min. Une seule sonde bornée ensuite. Après deux sondes réussies et contrôles économiques valides, réouvrir progressivement. En cas de rechute, prolonger l’attente jusqu’à 30 min puis intervention. Les restrictions de sécurité, droits et budget restent prioritaires. Toute dégradation conserve motif, périmètre, auteur, échéance de revue et condition de sortie.

### Procédure de retour de version

1. **Avant publication**, conserver un manifeste immuable du frontend, worker, moteur, modèle, prompts, schémas de jobs, migrations, drapeaux et références de configuration. Garder la version actuellement stable et vérifier qu’elle reste disponible. Tester la nouvelle version et le retour en préproduction sur données synthétiques.
2. **Base de données**, étendre le schéma par ajouts compatibles, migrer par lots vérifiables, faire coexister anciennes et nouvelles lectures/écritures, mesurer puis retirer les anciens champs après la fenêtre de retour et la fin des anciens jobs. Tester N−1 sur la base N. Si une transformation irréversible rend N−1 incompatible, isoler la fonction et corriger en avant.
3. **Déploiement pilote**, utiliser une marque de test ou un groupe limité. Vérifier connexion, calcul ou traitement, export, paiement simulé, latence, droits et coût. Pour un faible volume, compléter la période d’observation avec des tests synthétiques. Arrêter l’extension dès erreur d’isolation, double débit, dépassement ou échec métier confirmé.
4. **Lors d’une régression**, figer l’extension, identifier les versions réellement concernées, préserver les journaux et bloquer les nouvelles prises incompatibles. Laisser terminer les jobs compatibles ou les isoler avec leur version d'origine. Ne jamais confier un payload nouveau à un worker ancien sans convertisseur testé. Réconcilier d’abord les effets externes.
5. **Choisir la cible**, vérifier empreinte, avis de sécurité actuels, secrets encore valides, contrats API, cache et migrations. Si l’ancienne release réintroduit une faille grave ou un secret révoqué, maintenir le mode dégradé et publier un correctif compatible. Une ancienne dépendance vulnérable n’est jamais une solution de repli automatique.
6. **Après accord**, réaffecter le trafic au build vérifié et remettre les images exactes nécessaires, dans l’ordre prouvé compatible. [Vercel Instant Rollback](https://vercel.com/docs/instant-rollback) peut rétablir les anciennes variables du build et les anciens crons. Contrôler ceux-ci et éviter deux planificateurs simultanés. Il ne restaure ni Fly, ni Postgres, ni les paiements.
7. **Valider**, contrôler domaines et répliques, invalider seulement les caches incompatibles, lancer les fixtures, suivre erreurs, crédits et coûts. Observer 30 min proposées et refaire un contrôle à J+1. Réouvrir par étapes. Si le retour échoue, rester isolé et corriger en avant. Aucun va-et-vient automatique entre versions.

### Sauvegardes et sinistre

Objectif de pilote proposé, perte maximale visée 24 h (RPO) et rétablissement en 4 h (RTO), à confirmer par exercice et à resserrer pour droits, paiements et écritures financières. Une sauvegarde quotidienne seule peut dépasser cet objectif en cas d’échec. Vérifier séparément la capacité de rejouer les transactions depuis des preuves indépendantes.

- Inventorier DB, objets, configuration, autorisations, versions et procédures de récupération des clés. Les [sauvegardes Supabase](https://supabase.com/docs/guides/platform/backups) ne restaurent pas les objets Storage. Prévoir copie indépendante chiffrée, accès distincts, politique de rétention et coût de sortie.
- Suivre [Restic](maintenance/backups/restic-policy.md) et [tests de restauration](maintenance/backups/restore-test-policy.md) selon le déploiement. Test initial avant données critiques, intégrité mensuelle, échantillon trimestriel, restauration complète au minimum annuelle et après évolution majeure. Consigner durée et perte observées.
- Restaurer d’abord dans un environnement isolé sans envoi de mail, paiement, cron ni reprise automatique. Comparer intégrité, fichiers, droits, suppressions, réserves, transactions et jobs. Rejouer uniquement les événements manquants de manière idempotente. Valider la bascule avec le responsable et préserver l’état antérieur jusqu’à vérification. La restauration de données suit une décision distincte du retour applicatif.
