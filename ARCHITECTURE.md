# ARCHITECTURE.md — Flux techniques

## Note de compatibilité — cadrage white label, 2026-12-15

Cette synthèse expose principalement l'architecture historique d'un produit cloné. Pour l'évolution multi-produits/multi-tenant, lire [Architecture and Factory](docs/white-label/ARCHITECTURE-AND-FACTORY.md). Pour l'état réel du code, voir [Current Audit](docs/white-label/CURRENT-AUDIT.md). En particulier, le chemin de production actuel de app/api/jobs/create/route.ts place les jobs en queue et laisse un worker externe les traiter ; le schéma historique ci-dessous peut être obsolète et ne doit pas servir de référence d'exécution sans revue du code.


> Vue synthétique. Détails dans `docs/architecture/`.

---

## 1. Séparation Shell / Engine

```
repo-metier/          (Python, logique pure, pip-installable)
  └── run(input) → dict

mon-produit/          (clone de micro-saas-template-v2)
  ├── Shell           Next.js · Auth · Billing · Jobs · Dashboard
  └── engine/
        ├── adapter.py        ← le seul fichier qui importe repo-metier
        ├── run_engine.py     ← point d'entrée Docker
        └── manifest.yaml     ← runtime, limites, secrets requis
```

**Règle :** deux repos par produit. Le Shell ne change pas. Seul l'Engine change.

---

## 2. Pipeline RUN (utilisateur → résultat)

```
/run (formulaire généré par run.schema.json)
  │
  ▼ POST /api/jobs/create
  ├── requireUser()       auth Supabase
  ├── checkQuota()        quota mensuel (cache Redis si actif, sinon Supabase)
  ├── createJob()         INSERT jobs (pending)
  └── runEngine() async ──┐
                           │
       ENGINE_MODE=mock    │ → retourne output.example.json (~1.5s)
       ENGINE_MODE=docker  │ → docker run → adapter.py → core_run()
       ENGINE_MODE=http    │ → POST worker externe (Fly / Railway / Modal)
                           │
                    updateJobStatus(success | error)
                           │
/results/[jobId] ←─────────┘
  └── AutoResultRenderer lit les blocks → rendu sans code UI
```

**Contrat output fixe :**
```json
{ "status": "success", "blocks": [...], "metadata": { "durationMs": 0 } }
```

---

## 3. Niveaux de déploiement

| Niveau | Stack | Coût | Quand |
|--------|-------|------|-------|
| **0 — Démo** | Vercel + Supabase free · ENGINE_MODE=mock | ~0 €/mois | Waitlist, test produit |
| **1 — Live** | Niveau 0 + worker Fly auto-stop + Stripe live | 0-20 €/mois | Premier client payant |
| **2 — Pro** | VPS Hetzner + Coolify + Postgres dédié + Redis | 4-20 €/mois fixe | Client B2B, données sensibles |

Démarrer au niveau 0. Monter uniquement si le business le justifie.

---

## 4. Cache (mémoire → Redis)

Par défaut : `CACHE_PROVIDER=memory` (in-memory, zéro dépendance).

Passer à Redis (`CACHE_PROVIDER=redis`) dès que :
- Déploiement multi-instance Vercel (rate limit non partagé sinon)
- > 100 jobs/jour (quota Supabase coûteux)
- Engine LLM coûteux (cache sur hash de l'input)

Voir `docs/architecture/cache-layer.md` pour les clés, TTL et fournisseurs (Upstash serverless ou Redis standard).

---

## 5. Sécurité (invariants)

- Auth → Supabase RLS (Row Level Security activé sur toutes les tables)
- Secrets → variables d'env injectées au runtime, jamais dans le code
- Webhooks → pattern `verify → enqueue → ACK 200` (Stripe idempotency)
- PII → passe par `ai-privacy-gateway/` avant tout appel LLM
- Exports data → bloqués si `sellable_status != eligible` (voir `growth-data-layer/`)

---

## 6. Flux agent (anti-token-burn)

Un agent qui démarre une session suit ce chemin, dans l'ordre :

```
1. AGENTS.md                          (~500 tokens, règles opérationnelles)
     │
     ▼
2. graphify-out/GRAPH_REPORT.md       (~1-2k tokens, carte du code)  ← À ACTIVER
     │  (si absent : explorera les fichiers à la main, coûteux)
     ▼
3. Fichier(s) concernés par la tâche  (périmètre minimal)
     │
     ▼
4. Exécution → commit
```

Sans l'étape 2, l'agent ouvre 10-20 fichiers pour comprendre la structure avant de commencer.
Avec `graphify-out/GRAPH_REPORT.md` pré-généré, cette exploration coûte 0 token.

Spec d'implémentation complète → `context-engine/GRAPHIFY_SPEC.md`

---

## 7. Fichiers de référence

| Question | Fichier |
|----------|---------|
| Règles agents (opérationnel) | `AGENTS.md` |
| Carte du repo (quand générée) | `graphify-out/GRAPH_REPORT.md` |
| Doctrine agents (complète) | `AGENT_RULES.md` |
| Spec intégration Graphify | `context-engine/GRAPHIFY_SPEC.md` |
| Contrat input/output engine | `RUN_SCHEMA.md` |
| Pipeline RUN détaillé | `micro-saas-template-v2/RUN_FLOW.md` |
| Déploiement pas à pas | `micro-saas-template-v2/DEPLOYMENT.md` |
| Cache Redis / Upstash | `docs/architecture/cache-layer.md` |
| Scalabilité | `docs/architecture/scalability-principles.md` |
| Patterns simples | `docs/architecture/simple-system-patterns.md` |
