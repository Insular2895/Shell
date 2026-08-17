# INTEGRATION_NOTES.md — Place de v2 dans la factory

> Ce fichier vit dans `micro-saas-template-v2/`. Il explique comment ce
> template s'intègre dans le repo `Insular2895/templates` et comment il
> respecte les règles de la factory.

## Hiérarchie des règles

```
/AGENT_RULES.md               (root, doctrine globale)
        ↓ étend
/agent-quality-system/AGENT_RULES.md  (skills, policies)
        ↓ spécialise
/micro-saas-template-v2/CLAUDE.md     (règles strictes de portage)
```

En cas de conflit apparent : v2/CLAUDE.md prime **dans le scope de v2**, mais
ne peut pas contredire les principes 1-7 de root AGENT_RULES.

## Mapping v2 ↔ briques factory

| v2 a... | Référence factory | Statut |
|---------|-------------------|--------|
| `CLAUDE.md` | Étend `/AGENT_RULES.md` + `/agent-quality-system/AGENT_RULES.md` | Lien explicite ajouté en tête |
| `SECURITY.md` | Spécialise `/security-packs/policies/security-doctrine.md` | OK |
| `.claude/commands/*.md` | Inspirés de `/agent-quality-system/internal-skills/` | Runtime config |
| `.claude/hooks/*.sh` | Implémentation locale des hooks décrits dans `/agent-quality-system/hooks/` | OK |
| `config/run.schema.json` | Instance du contrat décrit dans `/RUN_SCHEMA.md` | OK |
| `supabase/migrations/0001-0003.sql` | Implémentation référence du pack `/backend-packs/supabase-trigger/` | OK |
| `worker/run_worker.py` | Implémentation référence du worker pattern | OK |
| `lib/runner.ts` (auto-degrade) | Implémentation du `engine_mode` doctrine `/ops-autopilot/status-service/` | OK |
| `app/api/cron/auto-degrade` | Implémentation factory `auto-degrade quand pas d'utilisateurs` | OK |
| `app/api/stripe/webhook` (idempotency) | Pattern `verify→enqueue→ACK` doctrine `/security-packs/policies/` | OK |

## Frontière avec le Control Plane cible

v2 est un **Product Template**. Chaque clone représentant un SaaS indépendant
devient une Product Instance avec son propre projet Supabase, ses secrets, ses
utilisateurs, ses données, son worker et son déploiement.

Le Convex Control Plane commun de Shell est **TARGET / NOT IMPLEMENTED**. v2
n'utilise pas Convex aujourd'hui et ne doit pas lui transférer ses tables métier,
fichiers, secrets, résultats sensibles ou utilisateurs Auth. Une future
intégration remontera seulement identifiants techniques, statuts, incidents,
métriques de santé et coûts agrégés nécessaires à la supervision.

## Ce que v2 N'a PAS et qui doit être ajouté pour respecter la factory complète

Ces points sont à ajouter SI tu déploies v2 dans un contexte production où la
factory complète est attendue (= si tu vends des leads, génères du contenu IA,
ou pilotes plusieurs sites). Pour un MVP solo, ils sont optionnels.

### 1. AI Privacy Gateway
**Manque** : Si l'engine v2 fait des appels LLM, ils ne passent pas encore par Presidio.
**Action** : Phase 2 — installer `/ai-privacy-gateway/` + brancher dans `engine/adapter.py` un wrapper `redact()` avant tout appel OpenAI/Anthropic.

### 2. Growth Data Layer
**Manque** : Si v2 collecte des leads (formulaires, signups), ils vont dans `auth.users` Supabase mais pas dans `master_contacts` / `master_leads`.
**Action future** : Si tu vends des leads, une Growth Data Layer séparée peut
être activée explicitement avec consentement, minimisation et gouvernance (cf
phase 6). Elle reste distincte du Control Plane et du backend métier source de
vérité ; piloter plusieurs sites ne suffit pas, à lui seul, à autoriser la copie
de données utilisateurs.

### 3. Factory Control Center
**Manque** : Le cockpit multi-sites n'existe pas dans v2 seul.
**État** : `/factory-control-center/` est aujourd'hui un scaffold. La cible est
un Control Plane Convex commun, **NOT IMPLEMENTED**. v2 expose `/api/health` +
`/api/jobs/*` qui pourront alimenter le cockpit avec des métadonnées minimisées,
sans en faire un backend métier commun.

### 4. Ops Autopilot
**Manque** : Pas de détection auto d'incidents ni de blocage automatique des exports.
**Action** : Phase 4 — déployer `/ops-autopilot/`. v2 a déjà `site_config.engine_mode` qui est compatible avec le `status-service` du factory autopilot.

### 5. Finance Ledger
**Manque** : Coûts IA / hébergement / Stripe ne sont pas trackés par site_id.
**Action future** : publier vers le ledger ou le Control Plane des métadonnées
de coût attribuables au produit, sans y déplacer abonnements détaillés, payloads
métier ou PII. Le mécanisme reste à concevoir et implémenter.

## Ordre recommandé

Si tu pars de v2 pour un nouveau produit aujourd'hui :

1. **Setup v2 standalone** (5 min, niveau 0 mock — cf `DEPLOYMENT.md`)
2. **Enregistre le produit** dans `ops/services/<site>.yml`; l'enregistrement
   automatisé dans le Control Plane reste planifié
3. **Branche AI Privacy Gateway** uniquement si l'engine fait du LLM externe
4. **Setup Growth Data Layer** uniquement si lead-capture / vente data
5. **Cockpit visible** uniquement si > 1 site

Tu peux opérer plusieurs mois en niveau 1 (v2 + auto-degrade) avant d'avoir
besoin du cockpit complet. La factory n'est pas une obligation immédiate,
c'est un plan d'extension.

## Ce que v2 RESPECTE déjà

- ✅ Pipeline `verify → enqueue → ACK` pour les webhooks Stripe (idempotency)
- ✅ Queue Postgres `SKIP LOCKED` (pattern doctrine)
- ✅ Worker externe + lease + retry + timeout
- ✅ Rate limit serveur (10/min/user)
- ✅ Validation defense-in-depth (Ajv côté Shell + Pydantic côté engine)
- ✅ Auto-degrade pour économiser quand pas d'utilisateurs
- ✅ Hooks Claude Code (block-destructive, scan-secrets)
- ✅ Slash commands `/security-review` `/cso` `/review` `/ship` `/qa`
- ✅ Tests unitaires des composants critiques (validator, circuit breaker, rate limit)
- ✅ Multi-stage Dockerfile non-root pour engine et worker
- ✅ Security headers (HSTS, CSP, etc.)
- ✅ Threat model documenté dans SECURITY.md (STRIDE par composant)

## En cas d'évolution du contrat factory

Si `/RUN_SCHEMA.md` change (ex: nouveau type de block) :
1. Bump v2 (semver minor)
2. Update `app/components/blocks/` pour rendre le nouveau type
3. Update `engine/run_engine.py` `VALID_BLOCK_TYPES`
4. Update les tests
5. Update CHANGELOG.md de v2 + ce fichier
