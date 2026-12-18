# DEPLOYMENT.md — Déploiement v2

Ce document explique comment passer du repo au site en ligne avec billing et
moteur fonctionnels. Trois niveaux de déploiement selon ton stade.

## Choisir un profil de déploiement

Mise à jour du 18 décembre 2026. Consulter [la recette d'exploitation Shell](../ops-packs/README.md) et [le budget détaillé](../ops-packs/COSTS.md). Lors de la génération d’un dépôt autonome, conserver les références au guide de la Factory et sa révision dans le dossier d’exploitation du produit.

| Profil | Socle | Estimation mensuelle indicative |
|---|---|---|
| Démo locale | Fournisseurs simulés, moteur mock, aucun worker | 0 USD additionnel hors poste et abonnements existants |
| Hébergement commercial Vercel | Pro + Supabase Free pour essai non critique ou Pro avec une Micro | 20 ou 45 USD hors dépassements, domaine, e-mails, fichiers, paiements et API |
| Traitements longs | Ajouter Fly à la demande | Prix régional, temps actif et coûts résiduels au repos. Exemple avec la base à 45 USD et 1 Go continu à Francfort, 52,73 USD sur 30 jours avant annexes |
| Installation dédiée | Devis serveur, données, supervision, sauvegarde et exploitation | À chiffrer avant vente |

Le [plan Hobby](https://vercel.com/legal/terms) est réservé à un usage personnel ou non commercial. Sa [limite de fréquence](https://vercel.com/docs/cron-jobs/usage-and-pricing) est incompatible avec les deux crons de ce template. Pour une démonstration gratuite, privilégier le local. Les commandes Vercel ci-dessous supposent une offre compatible et une validation avant publication.

Le mode global synchronisé avec les abonnements pilote la disponibilité du moteur v2. Le contrôle individuel des droits et la réserve de coût décrits dans [le guide](../ops-packs/JOBS-AND-USERS.md) sont des compléments à implémenter et tester avant dépense. Un abonnement d'essai ne garantit aucune recette. Interdire toute confusion entre données d’exemple et résultat réel.

## Niveau 0 — Démo hébergée avec moteur simulé

### 1. Crée le projet Supabase

1. https://supabase.com → New Project (free tier)
2. Note l'URL + les clés (`Settings → API`)
3. SQL Editor → exécute en ordre :
   - `supabase/migrations/0001_initial.sql`
   - `supabase/migrations/0002_storage.sql`
   - `supabase/migrations/0003_jobs_queue_and_stripe_v2.sql`

### 2. Crée le projet Vercel

```bash
vercel link
vercel env add NEXT_PUBLIC_SUPABASE_URL
vercel env add NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY
vercel env add SUPABASE_SERVICE_ROLE_KEY
vercel env add NEXT_PUBLIC_APP_URL
vercel env add ENGINE_MODE          # "mock" pour démo
vercel env add CRON_SECRET           # openssl rand -hex 32
vercel env add WORKER_API_TOKEN      # openssl rand -hex 32 (pas utilisé en mock mais requis)
vercel deploy --prod
```

### 3. Stripe en test (optionnel pour démo)

Skip si tu veux juste une waitlist. Sinon :

```bash
vercel env add STRIPE_SECRET_KEY        # sk_test_…
vercel env add NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
vercel env add STRIPE_WEBHOOK_SECRET    # whsec_… après création du webhook
```

Crée le webhook : `Stripe Dashboard → Developers → Webhooks → Add endpoint`
URL: `https://ton-app.vercel.app/api/stripe/webhook`
Events: `checkout.session.completed`, `customer.subscription.*`,
`invoice.payment_failed`.

### 4. Verification

- Visite `https://ton-app.vercel.app/api/health` → doit répondre 200
- Crée un compte → doit pouvoir login
- Soumets un job → reçoit `output.example.json` après ~1.5s (mock)

Les données d'exemple doivent être identifiées dans l'interface et exclues de la facturation. Une démonstration hébergée a les coûts du profil choisi.

---

## Niveau 1 — Traitements réels avec worker Fly

Passer les tests d’admission, de dépense et de reprise en préproduction avant activation. Vérifier la fermeture des alertes bloquantes sur les images cibles.

### 1. Identifier le véritable artefact

Le [Dockerfile du worker](worker/Dockerfile) embarque le code du moteur. Enregistrer et scanner l'empreinte de cette image déployée. Une image moteur distincte ne sert que si un autre chemin d'exécution l'utilise. Dans ce cas, la versionner et la contrôler séparément. Éviter les références mutables pour toute restauration.

### 2. Déploie le worker sur Fly

```bash
# Setup Fly CLI : https://fly.io/docs/hands-on/install-flyctl/
fly auth login

# Depuis la racine micro-saas-template-v2/
# Le contexte Docker doit inclure worker/ ET engine/.
cp worker/fly.toml.example fly.toml
# Édite : remplace 'app = "worker-CHANGE_ME"' par ton nom

fly launch --no-deploy --copy-config --name worker-<product>
fly secrets set SHELL_URL=https://ton-app.vercel.app
fly secrets set WORKER_API_TOKEN=<même que côté Vercel>
fly secrets set OPENAI_API_KEY=sk-…       # si l'engine en a besoin
fly secrets set SHELL_SERVICE_TOKEN=<openssl rand -hex 32>
fly deploy
```

Le worker poll `/api/jobs/worker/claim`, traite les jobs, puis quitte
proprement après `EXIT_WHEN_IDLE_SECONDS` sans job. Le `fly.toml.example`
utilise `restart=on-failure` : une sortie propre laisse la Machine stoppée,
un crash est redémarré.

### 3. Autorise Vercel à piloter Fly

```bash
vercel env add WORKER_PROVIDER          # "fly"
vercel env add FLY_APP_NAME             # worker-<product>
vercel env add FLY_API_TOKEN            # token Fly limité au worker
vercel env add FLY_MACHINE_ID           # optionnel, si tu veux cibler 1 machine
vercel env add SHELL_SERVICE_TOKEN      # même valeur que côté Fly, si uploads engine
vercel deploy --prod
```

Attention au [choix du moteur dans la route](app/api/jobs/create/route.ts). Si la variable d’environnement ENGINE_MODE est égale à mock, la route sert la démo même avec site_config en live. Pour une exécution réelle validée, vérifier la configuration d’environnement du build et le mode en base. Tester en préproduction sur une demande synthétique autorisée et bornée. Vérifier le retour 202, la prise en charge par le worker et le résultat final. Refuser toute promotion en cas de configuration ambiguë. Ne jamais forcer un mode en production pour contourner les droits.

### 4. Active les crons Vercel

`vercel.json` les déclare déjà :
- `/api/cron/sweep-jobs` toutes les 5 min (récupère leases morts)
- `/api/cron/auto-degrade` toutes les heures (resynchronise billing → runtime)

Vérifie sur Vercel Dashboard → ton projet → Crons que les 2 sont actifs.

### 5. Surveillance et maîtrise des dépenses

- Vérifier le contrôle HTTP et DB via `/api/health`, puis contrôler séparément la progression des jobs. Tester Sentry ou la sonde choisie, les destinations de notification et la fraîcheur des scans. Voir [procédures et rollback](../ops-packs/OPERATIONS.md).
- Examiner les journaux Vercel, Fly et Supabase avec filtrage des données sensibles. Ne pas compter sur une conservation illimitée. Vérifier les quotas du plan.
- En v2, la synchronisation de facturation et le cron horaire déterminent le mode global selon les souscriptions. Tester la configuration de la synchronisation, les événements manquants et la persistance d’une pause manuelle. L'arrêt d'une machine ne supprime pas nécessairement les coûts de disque ou de volume.
- Avant un appel facturable, appliquer les [règles économiques](../ops-packs/COSTS.md). Une panne d'un contrôle obligatoire doit bloquer les nouveaux engagements concernés. Toute modification de configuration de production nécessite validation.

## Niveau 2 — Installation B2B dédiée

Évaluer [le profil Coolify](../ops-packs/deployment/coolify/deployment-policy.md) si l'isolation ou l’économie mesurée le justifie. Vérifier le devis actuel, la région, les moyens de restauration, les mises à jour et l'astreinte. Un Postgres seul ne remplace pas automatiquement Auth, les politiques et Storage de Supabase. Vérifier chaque dépendance avant migration. Tester la capacité avec la charge du client avant de promettre une densité d'hébergement.

---

## Migrations DB

Les fichiers `supabase/migrations/000X_*.sql` sont à exécuter dans l'ordre
numérique. Pour la v2, exécute `0003_jobs_queue_and_stripe_v2.sql` après
`0001` et `0002`.

Pour les déploiements futurs, utilise la CLI Supabase :

```bash
npx supabase login
npx supabase link --project-ref <ref>
npx supabase db push
```

---

## Rotation des secrets

| Secret | Quand rotater | Comment |
|--------|---------------|---------|
| `SUPABASE_SERVICE_ROLE_KEY` | Tous les 6 mois OU fuite | Supabase Dashboard → Settings → API → Reset |
| `STRIPE_WEBHOOK_SECRET` | Tous les 12 mois OU fuite | Stripe Dashboard → recreate webhook |
| `WORKER_API_TOKEN` | Tous les 6 mois | `openssl rand -hex 32` + update Vercel + Fly secrets |
| `FLY_API_TOKEN` | Tous les 6 mois OU départ d'un admin | Fly Dashboard/CLI → nouveau token scoped + update Vercel |
| `CRON_SECRET` | Tous les 6 mois | `openssl rand -hex 32` + update Vercel |
| `SHELL_SERVICE_TOKEN` | Tous les 6 mois | `openssl rand -hex 32` + update Vercel + Fly |

Exemple de rotation progressive du jeton worker, à développer et tester avant utilisation. Le second jeton doit être pris en charge par toutes les routes concernées avant la bascule. En cas de fuite, révoquer sans délai avec le responsable autorisé et réévaluer les accès.

1. Génère un nouveau token, ajoute-le côté Vercel comme `WORKER_API_TOKEN_NEXT`
2. Modifie le code pour accepter les deux pendant la transition
3. Update Fly avec le nouveau token
4. Vérifie que le nouveau jeton fonctionne partout puis révoque l’ancien dans la fenêtre validée.
