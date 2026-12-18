# Sentry pour le template Next.js

Profil MVP proposé le 18 décembre 2026. Le SDK et les alertes restent à connecter et à tester. [Budget](../../COSTS.md) · [Surveillance](../../OPERATIONS.md) · [Sécurité](../../SECURITY.md).

- Choisir une version du SDK compatible avec le framework et le runtime, approuvée puis verrouillée. Séparer production et préproduction par environnement et révision. Conserver les jetons de publication des sources côté CI uniquement.
- Commencer par les erreurs et une sonde de disponibilité. Courriel direct pour les incidents majeurs et tableau de suivi interne. Vérifier quotas et intégrations de l’offre avant de compter sur un webhook.
- Aucune capture de session au départ, y compris sur erreur. Désactiver les pièces jointes et la collecte de données personnelles par défaut. Filtrer événements, URL, paramètres, traces et breadcrumbs avant émission et côté service. Vérifier les données réellement reçues sur une fixture synthétique.
- Démarrer avec les traces désactivées. Activer ensuite un échantillon limité si une question de performance le justifie, mesurer le volume et conserver une limite de coût. Ne jamais échantillonner le registre transactionnel de facturation.
- Contrôler les nouvelles erreurs par version et leur impact métier. Vérifier que la perte du SDK ou l’épuisement du quota ne bloque pas l'application et ne masque pas les alertes critiques. Effectuer un test d'alerte jusqu'à réception.

Sources — [disponibilité](https://docs.sentry.io/product/uptime-monitoring/), [filtrage](https://docs.sentry.io/security-legal-pii/scrubbing/), [tarifs](https://sentry.io/pricing/).
