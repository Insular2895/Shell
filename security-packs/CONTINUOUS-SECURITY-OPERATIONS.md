# Maintenance sécurité continue — Shell et produits déployés

Référence de création : 2026-12-17. Statut : automatisation préparée en PR, **inactive tant que non fusionnée sur main** ; les alertes et environnements de production doivent être configurés/vérifiés par un mainteneur.

## Objectif et limites

Être prévenu des nouvelles failles **après le lancement des produits**, les qualifier par produit/version/environnement, ouvrir un correctif en PR et diffuser une version corrigée avec tests et rollback.

Ce mécanisme couvre :
1. Failles connues dans les dépendances (OSV, GitHub Dependabot).
2. Failles connues dans les images construites à partir du dépôt (Trivy hebdomadaire).
3. Scans de code et secrets existants sur les PR (Semgrep, Gitleaks).
4. Le protocole humain de triage, correction, information, publication et suivi.

Il ne prouve **pas** qu'une application est invulnérable, ni ne détecte toutes les attaques live, problèmes de business logic, 0-day, config cloud, dépendances non inventoriées, fuite entre tenants ou vulnérabilités des déploiements qui ne correspondent plus aux manifests du dépôt.

## Ce qui est installé dans cette PR

| Composant | Fonction | Activation |
| --- | --- | --- |
| `.github/dependabot.yml` | PR d'update npm (workspace), pip (moteur et worker), Docker (images de base) et GitHub Actions | Une fois fusionné dans main ; alertes de sécurité et PR sécurité nécessitent l'activation dans les Settings GitHub |
| `.github/workflows/dependency-watch.yml` | OSV récursif **quotidien** sur main + on demand, issue GitHub persistante et échec du job | Après fusion ; Actions et token `issues: write` autorisés |
| `.github/workflows/container-watch.yml` | Reconstruit et scanne chaque **lundi** engine et worker Python avec Trivy HIGH/CRITICAL, issue par image | Après fusion ; GitHub Actions doit pouvoir bâtir Docker, accéder aux registres/DB CVE |
| `.github/workflows/security-scan.yml` | Checks secrets, SAST et OSV sur PR/push main | Déjà présent ; doit redevenir vert après correction du lock |
| `QUALITY_GATES.md` | Règles des merge checks et mitigations | En vigueur selon protection du dépôt réellement activée |

Le watcher ouvre une issue intitulée `[security-watch] ...` au premier échec, évite de publier un commentaire chaque jour, et la ferme après un scan ultérieur réussi. Un scanner inaccessible peut aussi provoquer un échec : la preuve est dans les logs liés. Un scan vert ne justifie jamais la fermeture automatique d'un rapport de compromission actif.

## Application aux futurs SaaS créés avec Shell

Le template `micro-saas-template-v2/` contient désormais sa **propre** configuration
`.github/dependabot.yml` et les workflows `product-ci.yml`, `dependency-watch.yml`
et `container-watch.yml`. Le script `scripts/new-product.sh` copie aussi les
fichiers cachés `.github`.

Après publication du nouveau dépôt de produit, committer son lockfile npm,
activer Security/Actions/notifications et vérifier une première exécution
manuelle des scanners. Les notifications GitHub sont **par dépôt** :
surveiller chaque produit vendu, ou prévoir une agrégation ultérieure des
issues/incidents au Factory Control Center. Ne pas considérer le seul scan de
Shell comme couvrant tous les dépôts et déploiements externes.

Les composants DI copiés doivent être rescanés dans le produit consommateur ;
un scan vert dans Design Intelligence ne remplace jamais celui d'un SaaS publié.

## Fiabilité des schedules GitHub

Les GitHub Actions planifiées ne sont **pas** un service d'astreinte garanti : les exécutions peuvent être décalées voire abandonnées en cas de charge, et **dans un dépôt public, GitHub peut désactiver les schedules après 60 jours sans activité**. Voir https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows et https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows.

Pour chaque SaaS réellement commercialisé, suivre aussi l'état du dernier scan réussi et alerter lorsqu'il devient trop ancien (heartbeat indépendant ou cockpit d'exploitation, à implémenter avec le premier vrai déploiement). Dependabot security alerts et surveillance des versions **effectivement déployées** complètent ces cron ; ne pas assimiler l'absence de nouvelles issues à l'absence de vulnérabilité.

## Activer les notifications (action humaine indispensable)

1. Dans GitHub, ouvrir **Settings → Security and analysis / Advanced Security** du dépôt : activer **Dependency graph**, **Dependabot alerts** et **Dependabot security updates** si disponibles. Le fichier YAML de Dependabot ne les active pas à lui seul.
2. Sur le dépôt Shell, choisir **Watch → Custom → Security alerts** ; ouvrir les préférences GitHub des notifications et activer les e-mails pour les alertes/PR/Actions selon la réception souhaitée.
3. Vérifier les permissions Actions : lecture du code et écriture des issues pour les jobs planifiés ; ne pas fournir de PAT personnel à des scripts non fiables.
4. Dans **Actions**, exécuter manuellement `Dependency Watch` puis `Container Image Watch` après fusion ; vérifier la réception de notification et la création/fermeture d'une issue réelle.
5. Mettre les scans `Security Scan`, `Factory CI`, les tests d'isolation et les tests produit nécessaires dans les **required status checks** avant fusion sur main si le plan/protection de branche le permet.
6. Ajouter un responsable de sécurité opérationnelle et une adresse/canal d'escalade privé. GitHub Issues/notifications ne remplace pas un service d'astreinte ni des SMS garantis.

**Important :** les workflows `schedule` ne fonctionnent que sur la branche par défaut, ne garantissent pas une heure exacte, et les fonctions Dependabot peuvent dépendre des réglages du dépôt. Aucun e-mail, Slack, PagerDuty ni serveur n'a été connecté par cette PR.

## Mode opératoire de correction

1. **Détecter** : Dependabot advisory, OSV/Trivy failed, rapport sécurité ou signal de production ; enregistrer GHSA/CVE, package, version corrigée, score, vecteur, service/version déployée.
2. **Qualifier** : dépendance runtime ou dev ? code réellement exposé ? auth requise ? externe/interne ? données personnelles concernées ? compensations et versions déjà corrigées ?
3. **Protéger** : si critique et exploitable, appliquer limites WAF/routage, réduction de fonctionnalités, retrait temporaire, rotation de secrets ou isolation de tenant selon besoin. Ne jamais ignorer une faille sur la seule base du score.
4. **Corriger** : branche ciblée, update minimal compatible, lockfile généré par npm/pip, images versionnées, SBOM/digest, test d'intégration et sécurité. Ne pas utiliser `npm audit fix --force` aveuglément ni bypass des tests.
5. **Valider** : tests, build, scan OSV/Trivy, auth, RLS multi-tenant, Stripe/entitlement, traitements moteurs, compatibilité UI white label.
6. **Déployer** : sauvegarde/migrations compatibles, version annoncée, canary ou staging, smoke test, surveillance d'erreurs, rollback documenté. **Fusion GitHub ≠ production corrigée** tant que l'image déployée n'est pas mise à jour.
7. **Clore** : vérifier alertes, issues, mise à jour des contrats, journal des actions, inventaire des versions réellement déployées, notification des partenaires si requise.

Cibles de réponse proposées (pas des SLA contractuels sans équipe d'astreinte) : **P0 activement exploitable : examen immédiat**, **P1 critique/élevé applicable : dès que possible, objectif 24 h**, **P2 moyen/faible : regroupement lors des mises à jour régulières**. Les failles connues exploitées, fuites inter-tenants et secrets exposés priment sur la gravité purement nominale.

## Inventaire de production à maintenir (CIBLE, non implémenté ici)

Pour chaque produit/marque/tenant/déploiement :
- `product_id`, `engine_version`, commit, digest image OCI, lockfile/SBOM, domaine/région, exposition réseau.
- Adresses de contact, responsable technique, responsable métier et distributeur impacté.
- Origine des données, politiques de conservation, versions de base de données/migrations.
- Dernier scan d'image **effectivement déployée** ; vérification que le redéploiement a pris effet.
- Coûts et incidents du traitement de vulnérabilité.

**Les scans présents vérifient le code de main et des images reconstruite à partir de main ; ils ne vérifient PAS automatiquement les images déjà déployées chez AWS, Fly, Vercel, partenaires ou clients self-hosted.** Étendre à une boucle `release/deployed digest → scanner registre → inventaire → correctif → déploiement` à la validation du premier produit live. Ajouter des contrôles runtime d'accès, uptime, erreurs/auth anormales et alarmes d'abus lors des premiers déploiements.

## Situation de départ constatée

Le workflow OSV de Shell a détecté **72 avis affectant 19 packages** sur `package-lock.json` le 17/12/2026, dont 9 Critical et 28 High, parmi lesquels Next.js 16.2.6. Référence : https://github.com/Insular2895/Shell/actions/runs/50155753349/job/154665072564

Correctifs effectués sur la PR de sécurité : Next.js 16.5.3 et React 19.2.9, override PostCSS 8.5.23, renouvellement complet du lockfile npm 11, retrait de Zod 3 non importé par la CLI, minimum `certifi>=2026.10.19` pour les moteurs Python. La CI a vérifié npm install, tests et typecheck avant de valider le lockfile.

**Résultat observé sur le commit de la PR le 17/12/2026 :** scan OSV réussi, **0 vulnérabilité connue signalée** dans les dépendances analysées (https://github.com/Insular2895/Shell/actions/runs/50169632879). Les workflows Factory CI et Template CI du même passage ont également réussi. Ce résultat porte uniquement sur les fichiers analysés au moment du scan ; il ne certifie pas les images Docker réellement construites ni tous les déploiements, secrets, accès et tenants en production.

Les images Python doivent encore être construites et auditées par le workflow Trivy hebdomadaire après fusion ; tout écart CVE exige une nouvelle PR.

## Résultat des images Docker lors du préflight de décembre 2026

- Premier scan des images engin/worker : **11 vulnérabilités Debian HIGH** (et une vulnérabilité setuptools HIGH sur engine). Correctifs apportés aux Dockerfiles runtime : `apt-get upgrade` sur Debian et `setuptools>=78.1.1` afin d'utiliser les versions corrigées.
- Second scan Trivy : le **worker passe sans HIGH/CRITICAL** ; sur engine, l'inventaire runtime `importlib.metadata` voit uniquement `setuptools 84.2.1`, mais Trivy déclare toujours une découverte sur `setuptools 70.3.0` sous la cible agrégée `Python`. Voir https://github.com/Insular2895/Shell/actions/runs/50170677488.
- Vérification avec Trivy 0.77.0 : worker passe, engine conserve cette découverte HIGH sur l'ancienne version, malgré la présence de 84.2.1. Voir https://github.com/Insular2895/Shell/actions/runs/50170953081.

**État : incohérence de scanner non expliquée — NE PAS SUPPRIMER L'ALERTE SANS PREUVE.** Le contrôle image engine doit rester bloquant tant qu'une analyse de provenance du package n'a pas établi la cause (inventaire JSON Trivy, couche/base et chemins, dépendance réellement importable, reproduction avec scanner de seconde opinion). Si un faux positif est démontré, tracer une exception VEX précise et datée, approuvée ; si une ancienne distribution existe réellement, la retirer puis reconstruire et rescanner. L'objectif de production est zéro HIGH/CRITICAL applicable dans l'image déployée.

Cette vérification initiale ne valide pas les digests d'images de produits déjà hébergés. Le watcher hebdomadaire est préparé en PR et n'est pas encore actif.

## Liens officiels

- Dependabot configuration : https://docs.github.com/en/code-security/concepts/supply-chain-security/about-the-dependabot-yml-file
- GitHub notifications : https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/manage-your-dependency-security/configure-dependabot-notifications
- GitHub scheduled workflows : https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- Trivy image action : https://github.com/aquasecurity/trivy-action
- OSV scanner : https://github.com/google/osv-scanner
