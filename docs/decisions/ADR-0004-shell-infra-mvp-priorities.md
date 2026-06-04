# ADR-0004 - Shell infra MVP priorities

## Status
Accepted - 2026-06-04

## Context
Shell doit rester capable de lancer plusieurs SaaS sans dette de securite ni
backend freestyle. La discussion du 2026-06-04 a compare plusieurs briques
infra : HTTPS, API gateway, Prometheus, replication Postgres, blue-green deploy,
WebSockets, CORS, SQL indexes, load balancer, Redis cache et message queue.

Le risque principal est de confondre une stack PaaS serieuse avec une stack
distribuee trop lourde pour le MVP. Shell doit donc formaliser les priorites
sans transformer chaque brique en obligation immediate.

## Decision
Shell adopte une progression en quatre niveaux.

### MVP prod
- HTTPS obligatoire.
- Cookies securises, OAuth et Stripe uniquement derriere HTTPS.
- Index SQL sur les colonnes de lookup, ownership, status et chronologie.
- Queue + worker pour toute tache longue, avec le pattern Postgres `SKIP LOCKED`
  par defaut.
- Rate limiting, logs structures, uptime checks, Sentry ou equivalent.
- CORS configure explicitement, sans le traiter comme une brique produit.
- Rollback manuel documente et smoke tests post-deploy.

### MVP multi-sites
- `factory-control-center` devient la vue centrale des sites, incidents, couts,
  decisions et deploiements.
- `ops/services/*.yml` sert de registre d'exploitation.
- Staging/preview obligatoire avant production.
- Monitoring minimum par site : health, uptime, erreurs, couts et incidents.

### Ops avance
- API Gateway quand plusieurs APIs/services doivent partager auth, rate limits,
  logs, versioning et API keys.
- Blue-green ou canary deploy quand le rollback manuel devient insuffisant.
- Prometheus + Grafana + Alertmanager si Shell opere une infra self-host ou
  plusieurs services persistants.
- Load balancer quand plusieurs instances applicatives sont gerees directement
  par Shell.
- Redis + BullMQ quand la queue Postgres approche ses limites ou que le volume
  depasse environ 10k jobs/jour.

### Scale
- Redis cache uniquement apres mesure.
- Analytics lourdes hors DB principale.
- Read replicas Postgres seulement apres charge lecture reelle et tuning SQL.
- WebSockets seulement pour un besoin temps reel concret : logs live,
  monitoring live, chat ou notifications.

## Consequences
- **Positives** : Shell garde un MVP fiable sans surinvestir en infra.
- **Negatives** : certaines briques avancees restent des contrats ou options
  jusqu'a ce que le volume les justifie.
- **Risks** : si Shell self-host plusieurs sites tot, Prometheus, gateway et
  load balancing peuvent devenir prioritaires plus vite.

## Alternatives considered
- Tout integrer des le MVP - rejete, car cela augmente le cout et la surface
  operationnelle avant validation de charge.
- Rester uniquement sur Vercel/Supabase sans doctrine gateway/monitoring -
  rejete, car Shell vise une factory multi-sites et doit anticiper l'exploitation.

## Review date
2026-09-04, ou plus tot si Shell opere plus de 3 sites actifs ou depasse
10k jobs/jour sur un produit.
