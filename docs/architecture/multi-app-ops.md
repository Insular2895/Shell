# Multi-app ops

## Comment opérer N sites avec une équipe small

1. **Un cockpit central** (`factory-control-center/`) et, à terme, un Convex
   Control Plane commun — **TARGET / NOT IMPLEMENTED**
2. **Un fichier par site** (`ops/services/<site>.yml`)
3. **Auto-degrade** sur chaque site (économie coût)
4. **Workflows n8n centraux** (incident, P&L, quotas, backups)
5. **Patterns CI partagés**, appliqués aux repos/déploiements isolés
6. **Approval policy** unique (`agent-quality-system/policies/approval-policy.yml`)

Cockpit et Control Plane agrègent statuts, incidents, déploiements, coûts et
santé. Ils ne stockent pas utilisateurs, fichiers, secrets ou données métier.

## Frontières opérationnelles

```text
shared administration       isolated execution
---------------------       ------------------
provider organizations      product projects
Control Center              DB / Auth / Storage
templates and policies      worker / Engine
fleet observability         secrets / deployment
```

Un incident, une migration ou un pic de charge sur un produit ne doit pas
devenir automatiquement un incident pour toute la flotte. Cette indépendance
permet aussi de transférer un produit sans extraire ses données d'une base
globale.

## Limites pratiques

- 1-3 sites : un dev gère
- 4-10 sites : besoin de cockpit + autopilot
- 10+ sites : besoin d'équipe ops dédiée

## Pas de magie

Plus de sites = plus de surface d'attaque = plus de cost monitoring.
Auto-degrade aide MAIS la complexité humaine reste.
