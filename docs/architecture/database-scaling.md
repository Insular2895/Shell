# Database scaling

> Voir aussi : [cache-layer.md](cache-layer.md) — Redis / Upstash comme accélérateur
> (rate limit, quotas, résultats engine, job status). Supabase reste la source de vérité.

## Postgres (Supabase)

- Free tier : 500MB
- Pro : 8GB → 256GB selon plan
- Read replicas : Pro+ uniquement

Les valeurs de plans évoluent ; les vérifier auprès du fournisseur avant une
décision de capacité. La topologie reste : un projet Supabase isolé par
Generated Product indépendant, par défaut.

## Quand séparer les charges d'un produit

- Données métier, users, jobs et storage : DB du produit concerné
- Logs lourds : OpenObserve / Loki (pas la DB principale)
- Analytics : DuckDB ou Clickhouse séparé si volume

## Control Plane séparé

- Le cockpit actuel doit utiliser une DB dédiée, jamais la DB métier d'un
  Generated Product comme backend partagé.
- La cible est un Convex Control Plane commun — **TARGET / NOT IMPLEMENTED**.
- Le Control Plane conserve seulement métadonnées de flotte et agrégats ;
  données métier, utilisateurs, fichiers et secrets restent dans les produits.

## Isolation et progression des coûts

Le développement peut utiliser des ressources minimales et les comptes
fournisseurs peuvent être communs, mais projets et credentials restent
distincts. Un produit qui grandit peut passer à des ressources dédiées sans
migrer les autres SaaS.

Une base avec `product_id` partout peut convenir à une plateforme multi-tenant
unique. Elle n'est pas le défaut de plusieurs SaaS indépendants générés par
Shell ; toute exception exige un ADR.
