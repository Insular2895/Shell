# Scalability principles

> Référencé : donnemartin/system-design-primer, ByteByteGoHq/system-design-101.

## Principes

1. **Scale to 0 d'abord** : pas de worker sans abonnement actif payant (cf v2)
2. **Stateless avant stateful** : Shell stateless, state en DB
3. **Async par défaut** pour tout > 5s : queue + worker
4. **Idempotency** sur toute opération qui peut être répliquée (webhooks, retries)
5. **Circuit breaker** sur les dépendances externes (cf v2 lib/circuitBreaker.ts)
6. **Cache** uniquement après mesure (pas de cache prématuré)
7. **CDN** pour assets statiques (Vercel/Cloudflare auto)
8. **Indexes avant replicas** : optimiser les requetes et index critiques avant
   d'ajouter de la replication Postgres.

## Patterns appliqués

| Pattern | Où c'est appliqué |
|---------|-------------------|
| Queue + worker | v2 jobs system + supabase-trigger pack |
| Circuit breaker | v2 lib/circuitBreaker.ts (engine HTTP calls) |
| Idempotency | v2 stripe webhook (status processing/processed/failed) |
| Rate limiting | v2 lib/rateLimit.ts (sliding window) |
| Retry + jitter | v2 lib/circuitBreaker.ts retryWithBackoff |
| Billing gate / auto-degrade | v2 Stripe webhook + site_config + cron auto-degrade |
| Append-only logs | growth-data-layer consent_ledger + lead_delivery_log |

## Ordre d'adoption Shell

| Niveau | Briques |
|--------|---------|
| MVP prod | HTTPS, cookies secure, indexes SQL, queue + worker, rate limit, logs, uptime, CORS explicite, smoke tests, rollback manuel |
| MVP multi-sites | factory-control-center, `ops/services/*.yml`, staging obligatoire, couts/incidents/deployments visibles |
| Ops avance | API Gateway, blue-green/canary, Prometheus + Grafana + Alertmanager, load balancer, Redis + BullMQ |
| Scale | Redis cache mesure, analytics hors DB principale, read replicas, WebSockets si temps reel reel |

## Anti-patterns

❌ Optimiser avant de mesurer
❌ Cache invalidation distribuée prématurée
❌ Microservices avant que monolithe pose problème
❌ k8s pour 5 utilisateurs
❌ Read replicas avant indexation et analyse `EXPLAIN`
