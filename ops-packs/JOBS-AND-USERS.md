# Utilisateurs, droits, file de traitement et messages

[Exploitation](README.md) · [Dépenses](COSTS.md) · [Sécurité](SECURITY.md) · [Incidents](OPERATIONS.md)

Spécification cible du 18 décembre 2026. Les valeurs de démarrage sont ajustables par produit. Pour le détail du code actuel, voir [création](../micro-saas-template-v2/app/api/jobs/create/route.ts), [migration 0003](../micro-saas-template-v2/supabase/migrations/0003_jobs_queue_and_stripe_v2.sql), [worker](../micro-saas-template-v2/worker/run_worker.py) et [fin de traitement](../micro-saas-template-v2/app/api/jobs/worker/complete/route.ts).

## 1. Décider qui peut agir

Toujours vérifier côté serveur l'identité, le produit et l’environnement, l’appartenance active à l’organisation, le rôle, la propriété de la ressource, la fonctionnalité, la licence et sa période. Le domaine sélectionne une marque vérifiée. Il ne prouve aucun droit. Appliquer le moindre privilège à l’API, au stockage, au cache et aux tâches différées.

| Acteur ou état | Autoriser | Bloquer ou encadrer |
|---|---|---|
| Visiteur Liquidated | Calcul déterministe local, données publiques autorisées | Secret fournisseur dans le navigateur, appels facturés anonymes sans budget et limitation |
| Invitation en attente | Accepter un lien court, unique, lié au destinataire, à l’organisation et au rôle prévu | Accès aux documents avant acceptation, promotion de rôle par paramètre |
| Essai ou gratuit | Fonctionnalités explicites et budget promotionnel séparé, expirant | Un essai ne constitue pas un encaissement. Aucun autre abonné ne finance implicitement cet utilisateur |
| Membre actif | Ses demandes et celles explicitement partagées. Suivre, annuler, télécharger selon droits | Lecture par simple connaissance d’un identifiant, modification du plan ou du prix |
| Administrateur d’organisation | Inviter, révoquer, attribuer des rôles autorisés et consulter les consommations du périmètre | Pas de changement du dernier propriétaire sans transfert confirmé. Lecture de contenu distincte de l’administration |
| Revendeur | Administrer ses contrats et ses clients selon mandat, métriques agrégées | Pas d’accès automatique aux documents, aux autres revendeurs, aux secrets et aux coûts internes |
| Support / exploitation | Métadonnées minimales, référence d’incident. Accès étendu justifié, temporaire et audité avec authentification renforcée | Aucune usurpation permanente. Séparer lecture, gestes commerciaux, production et gestion des clés |
| Worker / cron | Opérations explicitement liées à son produit et environnement, bail courant | Accès utilisateur général, sélection libre du tenant et clés transversales |

### Cycle de compte et de facturation

- Source des droits cible, entitlement interne versionné issu de Stripe, d’une marketplace ou d’une licence vérifiée. Enregistrer canal, identifiant externe unique, version du contrat et validité. Une page de succès de paiement ne suffit pas. Le mode global du moteur et les droits individuels se cumulent.
- Webhooks, vérifier la signature du corps brut avant traitement. Persister l'événement et la tâche associée de façon durable et unique par canal, compte, environnement et événement avant réponse 2xx. Dédupliquer aussi l’effet métier. Retenir la version la plus récente, relire la souscription chez le fournisseur en cas de doute. Rejouer les échecs techniques puis rapprocher périodiquement. Voir [Stripe](https://docs.stripe.com/webhooks).
- Paiement en attente, afficher « Confirmation du paiement en cours » et resynchroniser. Impayé, appliquer le délai contractuel uniquement s’il est financé. À expiration, suspendre les nouveaux coûts, conserver l'accès aux factures, au support et aux résultats encore autorisés.
- Annulation à échéance, maintenir les droits jusqu'à la fin payée. Rétrogradation, annoncer date, quotas et conséquences sur les données. Ne pas supprimer d’historique pour faire respecter un nouveau quota. Réactivation après confirmation, sans recréer les crédits déjà consommés.
- Suspension sécurité, retrait d’un membre ou changement de rôle, révoquer sessions et clés concernées, invalider caches, réévaluer les jobs en attente et empêcher toute remise de résultat non autorisée. Un appel déjà parti peut rester facturé. Revoir séparément les données détenues par l’organisation.
- Fermeture, réauthentification, confirmation, transfert de propriété si besoin, blocage des nouveaux jobs, traitement des réserves et suppression selon échéances et obligations applicables. Auditer acteur, périmètre, avant/après, motif et date. Lors d’une restauration, réappliquer les suppressions postérieures au snapshot.

## 2. Contrat de traitement

Réserver le chemin synchrone aux opérations courtes et bornées. Au-delà de 10 s ou pour un traitement externe long, utiliser la file Postgres puis un worker. Aucun besoin initial de Redis. Les statuts persistés de la v2 restent `pending`, `running`, `success`, `error`, `cancelled`, `timed_out`. Les motifs, dates de reprise et registres ci-dessous sont des extensions proposées. Leur ajout demande une migration revue.

| Étape | Transaction ou preuve | Réponse observable |
|---|---|---|
| Soumettre | Clé unique par tenant, acteur, opération et intention. Empreinte de l’entrée validée. Même clé et même entrée renvoient le job existant après revalidation des droits. Contenu différent, 409 | `202` avec `jobId` et état pour la file. Le mode démo synchrone actuel renvoie directement un résultat à étiqueter |
| Admettre | Verrouiller quota et [budget](COSTS.md). Réserver un crédit, l’argent et la capacité, insérer job et demande durable de réveil dans la même transaction | Refus avant création si hors limites. Aucune consommation applicative nouvelle. Si la réponse se perd, rechercher la même intention |
| Planifier | Réveiller Fly après commit. Regrouper les réveils concurrents. Un balayage indépendant retrouve les jobs sans prise en charge. Rotation entre organisations puis ancienneté, attente maximale même pour les petites offres | `pending` avec motif sûr et heure d’acceptation. Ne jamais inventer un rang ou une durée |
| Prendre | Sélectionner une ligne éligible via transaction [SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html), filtrer produit, capacités, version et date de reprise. Attribuer identifiant de tentative et jeton de bail uniques | `running`, numéro de tentative, étape vérifiée. Le worker sans travail reçoit 204 |
| Exécuter | Revalider les droits et la réserve avant chaque effet. Enregistrer une clé stable par étape logique chez le fournisseur si disponible. Persister accusés et coûts indépendamment du statut visible | Une reconnexion reprend le suivi existant. L’interface ne relance jamais une dépense automatiquement |
| Terminer | Transaction conditionnée sur job, état running, worker, jeton, tentative et bail non expiré. Vérifier le format et la propriété du résultat. Écrire résultat, tentative, quota et événement une seule fois | `success` après mise à disposition effective. Réponse identique rejouée sans effet. Ancien bail, 409 et aucune écriture de résultat |
| Échouer | Classer l’erreur, liquider coût réel ou maintenir réserve incertaine, libérer les crédits selon contrat | `pending` avec prochain essai si sûr, sinon `error` ou `timed_out` et dossier de reprise |
| Annuler | En attente, transition atomique vers cancelled et libération. En cours, demander l’arrêt, contrôler avant chaque étape et attendre confirmation. Gérer la course avec succès par transition atomique unique | « Annulation demandée » puis « Annulé » une fois confirmé. Si succès déjà acquis, le retourner. Fermer une page ne vaut jamais annulation |

### Paramètres de départ et reprise

- Cible pilote, 1 job actif et 3 en attente par utilisateur, 2 actifs par organisation, 1 worker avec 1 tâche simultanée au démarrage. Contrôler aussi les nombres d’octets en file. Définir la capacité globale à partir du débit observé et de l’attente acceptable, par exemple 2 jobs/min × 5 min = 10 jobs en attente. Appliquer la borne la plus restrictive. File saturée, répondre 503 avec délai plutôt que créer un travail impossible à assurer.
- Le worker Python utilise par défaut un bail de 900 s, une marge de 60 s et un sondage initial de 5 s. La migration fixe trois tentatives par défaut. Ajuster côté serveur selon durée et risques. Exemple court, bail 120 s et délai du processus 60 s. Une opération plus longue exige prolongation conditionnelle et durée totale bornée ou découpage. Le worker qui perd son bail cesse toute nouvelle dépense.
- Réessayer les indisponibilités transitoires sans effet ambigu, au maximum 3 tentatives au total et seulement dans l’enveloppe réservée. Proposer 5 puis 30 secondes avec dispersion aléatoire, respecter un `Retry-After` plus long et la date limite. Persister `next_attempt_at`. Désactiver les retries imbriqués du SDK ou les compter. Un 429 de budget épuisé exige une intervention, un 429 de débit permet une attente bornée.
- Aucune nouvelle tentative automatique pour entrée invalide, absence de droits, refus de sécurité, prix inconnu, budget bloqué ou résultat externe incertain. Pour un timeout après émission, marquer la réconciliation en attente, exclure de la sélection, consulter les preuves fournisseur. Sans preuve ni idempotence, revue humaine. Le balayeur de baux et la reprise après crash suivent la même règle.
- Seuils proposés, aucun claim après 2 min avec travail éligible → vérifier réveil, clés et compatibilité. Plus de 5 min sans progression attendue → incident. Au délai contractuel maximal, arrêter les nouvelles tentatives, notifier et isoler. Une machine volontairement arrêtée avec file vide est saine.
- Après épuisement, placer la référence dans une liste de revue filtrée par statut et motif, sans nouvelle infrastructure. L’opérateur vérifie les effets passés, le correctif et le coût restant avant reprise. Réutiliser la clé métier pour toute étape déjà effectuée. Interdire les relances massives sans estimation et validation.
- Contrat recommandé pour le pilote, débiter un crédit utilisateur par résultat livré. Libérer le crédit en cas d’échec technique confirmé. Conserver les dépenses fournisseur même pour les échecs et annulations. Séparer annulation après engagement, remboursement monétaire et recrédit. Une correction comptable est une écriture compensatrice unique, jamais l’effacement d’une tentative.

## 3. Messages et contrat HTTP proposé

Conserver la compatibilité avec `error` et `jobId` existants. Ajouter des champs optionnels versionnés. Ne jamais rendre le texte interne brut. La langue, les droits et les actions viennent du produit. Le serveur fixe la possibilité de reprise.

```json
{
  "error": "service_budget_paused",
  "retryable": false,
  "action": "view_history",
  "requestId": "req_demo_001",
  "creditStatus": "not_reserved"
}
```

| HTTP ou état | Code stable cible | Texte français et action |
|---|---|---|
| 400 / 413 | `invalid_input` / `payload_too_large` | « Vérifie le champ indiqué » ou « Ce fichier dépasse la limite de {max}. » Conserver la saisie sûre |
| 401 | `session_expired` | « Reconnecte-toi pour continuer. » Reprendre le suivi après connexion |
| 403 / 404 | `access_denied` / `not_found` | « Cette ressource est indisponible. » Masquer l’existence d’une ressource hors périmètre |
| 402 | `quota_exceeded` | « Ton quota est atteint. » Afficher la date connue ou les offres si l’utilisateur peut les gérer |
| 409 | `idempotency_conflict` | « Une autre demande utilise déjà cette référence. » Relire son état avant nouvelle intention |
| 429 | `rate_limited` | « Trop de demandes. Réessaie dans {délai}. » Respecter l’en-tête du serveur |
| 503 | `service_budget_paused` | « Ce traitement est temporairement indisponible. Tes résultats restent accessibles. » Montrer l’historique uniquement si disponible. Aucun achat proposé pour une limite interne |
| 503 | `queue_full` / `maintenance` | « Le service est occupé. Réessaie plus tard. » Afficher le délai seulement s’il est connu |
| 202 | `pending` | « Demande reçue. Tu peux suivre son avancement dans ton historique. » Offrir le suivi disponible sur ce produit |
| Suivi 200 | `running` / `retry_wait` | « Traitement en cours » ou « Nouvel essai prévu à {heure}. » Interdire un second lancement involontaire |
| Suivi 200 | `outcome_unknown` | « Nous vérifions le résultat. Évite de renvoyer ta demande. » Conserver la référence et proposer le support |
| Suivi 200 | `error` / `timed_out` | « Le traitement n’a pas abouti. » Indiquer l’état confirmé du crédit et la reprise autorisée |
| Réseau / 5xx ambigu | `status_unknown` | « Connexion interrompue. Vérifier ma demande. » Relire par clé, aucun nouveau POST avec une autre clé |

Les motifs `retry_wait` et `outcome_unknown` décrivent le suivi, sans élargir l’énumération SQL existante. Distinguer crédit réservé, débité, libéré, non réservé et en vérification. La phrase « Aucun crédit débité » exige une preuve. Les vues publiques excluent pile d’erreur, identifiant fournisseur, marge, seuils internes et données d’autres comptes.
