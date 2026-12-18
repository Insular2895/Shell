# Coût de revient et autorisation d'une dépense

[Guide d’exploitation](README.md) · Référence du 18 décembre 2026 · Vente depuis la France, exemple UE. Spécification à implémenter. Les seuils de gestion et simulations sont des hypothèses internes. Les devis et factures du compte priment.

## Combien prévoir au lancement ?

Budget par mois, un propriétaire, une équipe Vercel, un seul projet de données partagé si l’isolation a été démontrée. USD hors taxes éventuelles, remises, change et dépassements. Les montants ne sont pas des plafonds de facture.

| Cas | Socle simulé | Restent à chiffrer |
|---|---:|---|
| Développement local, données synthétiques, faux fournisseurs, sans hébergement | 0 USD additionnel | Machine, temps humain et abonnements déjà possédés |
| Liquidated public commercial, calcul dans le navigateur, sans compte ni base | 20 USD | Domaine, trafic, licence et appels de données de marché éventuels. Ne jamais embarquer de clé privée |
| Pilote commercial avec Supabase Free | 20 USD | Sauvegarde autonome, stockage et risque de pause. Réserver aux essais non critiques |
| SaaS avec données persistantes, Vercel Pro + Supabase Pro, une instance Micro | 45 USD | Ajouter sauvegarde des fichiers, e-mails, paiements et consommation |
| Même SaaS avec un worker partagé 1 vCPU / 1 Go à Francfort, 30 jours en continu | 52,73 USD | Calcul indicatif. Mesurer RAM, disque, adresses, trafic, redémarrages et API |
| Même configuration avec deuxième projet Micro pour isoler le cockpit | environ 62,73 USD | Ajouter les autres projets, sièges et services selon devis |

Le calcul statique est une variante légère à construire. Le template complet appelle Supabase et déclare deux crons. Une application sans ces dépendances doit avoir son propre profil de déploiement testé. Plusieurs marques peuvent partager le même socle. Une installation dédiée a son propre devis et son propre seuil de rentabilité.

## Tarifs et choix vérifiables

| Poste et source primaire | Base de calcul | Décision proposée |
|---|---|---|
| [Vercel](https://vercel.com/pricing), [conditions Hobby](https://vercel.com/legal/terms), [crons](https://vercel.com/docs/cron-jobs/usage-and-pricing) | Pro 20 USD/mois pour le cas retenu, 20 USD de crédit d'usage inclus, puis dépassements. Hobby personnel ou non commercial, une exécution quotidienne au maximum par cron | Ne pas soustraire le crédit de l'abonnement. Nos crons 5 min et 1 h excluent Hobby. Régler budget et alerte, évaluer l’impact d’une pause sur tous les projets de l’équipe |
| [Supabase](https://supabase.com/pricing), [limites du plafond](https://supabase.com/docs/guides/platform/spend-cap) | Free 2 projets actifs, pause possible après 1 semaine inactive. Pro dès 25 USD/mois, 10 USD de calcul inclus couvrant une Micro, projets supplémentaires dès 10 USD/mois. Sauvegardes DB quotidiennes 7 jours sur Pro | Activer le plafond et suivre séparément le calcul, les options et les objets. Un projet par revendeur change fortement le prix |
| [Fly.io](https://fly.io/docs/about/pricing/) | Exemple officiel fra 1 Go 7,73 USD/30 j. Calcul à la seconde en marche. Machine arrêtée ou suspendue, disque racine 0,15 USD/Go/mois. Volume 0,15 USD/Go/mois même détaché | Zéro worker pour un calcul local. Sinon commencer par un worker, arrêt au repos, réveil contrôlé. À 10 % du temps actif, calcul ≈ 0,77 USD plus disque au repos et annexes |
| [Sentry](https://sentry.io/pricing/) | Developer gratuit, 1 utilisateur, 5 000 erreurs et 1 sonde de disponibilité incluses. Team affiché à 29 USD/mois en mensuel, simulateur dès 26 USD/mois selon engagement. Sondes additionnelles dès 1 USD/mois sur offre compatible | Une sonde prioritaire et courriel direct. Surveiller le solde d'événements. Vérifier plan avant webhook, second membre ou volume supplémentaire. Ne pas supposer une sonde gratuite par marque |
| [GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | Dépôt public et runners standard gratuits. Sur Free privé, référence 12 USD de calcul inclus/mois, 500 Mo d’artefacts. Linux standard 0,006 USD/min dans l’exemple GitHub | 100 exécutions de 6 min ≈ 3,60 USD de consommation avant crédit. Partager le budget entre dépôts, limiter durée, parallélisme et rétention. Annuler les builds obsolètes |
| Dependabot, OSV, Gitleaks, Semgrep CLI et Trivy | Aucune souscription supplémentaire prévue pour les usages locaux et CI retenus. Temps machine, stockage, registre, mises à jour des bases et services privés éventuels à compter | Réutiliser les contrôles existants. Éviter deux robots de mise à jour. Vérifier licences des règles et droits du compte avant extension |
| [Stripe France](https://stripe.com/fr/pricing) | Carte standard EEE 1,5 % du montant encaissé + 0,25 EUR. Billing à l’usage 0,7 % du volume d’abonnements si applicable | Vérifier type de carte, taxes, change, litiges, avoirs, Connect et commissions marketplace. Compter les frais au paiement, pas une fois par job |
| [OpenAI, exemple GPT-5 mini](https://developers.openai.com/api/docs/models/gpt-5-mini), [contrôles de projet](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform) | Exemple standard texte, 0,25 USD/M tokens d’entrée non cachée et 2 USD/M en sortie. 10 000 + 1 000 tokens = 0,0045 USD, soit 4,50 USD pour 1 000 appels identiques | Ajouter raisonnement facturé, outils, audio, recherche et autres étapes. Vérifier disponibilité, région, niveau de service et tarifs du modèle exact. Activer le blocage fournisseur si disponible et le tester après rotation des clés. Délai d’application possible |
| [Codex](https://developers.openai.com/codex/pricing/), cockpit Next.js, Design Intelligence | Hypothèse de 0 USD additionnel pour la documentation, l'UI existante et le traitement manuel dans le quota déjà souscrit. Exécution automatisée, crédits, API et CI à budgéter séparément | Aucun agent permanent au MVP. Ticket expurgé puis intervention à la demande. Interdire les boucles agent → PR → agent. Budget distinct par incident et par mois |
| [Hetzner](https://www.hetzner.com/cloud/), Coolify, Restic, Uptime Kuma | Option dédiée sur devis. Serveur + IPv4 + stockage externe + sauvegardes + bande passante + mises à jour + astreinte | Comparer coût complet et temps opérateur sur 3 mois. Pas de VPS, Redis, orchestration, agrégateur de logs ni outil de supervision supplémentaire par défaut |

Ajouter au devis le domaine amorti sur douze mois, DNS, envoi transactionnel et SMS, rétention, assistance, fraude, licences de données et temps de maintenance. Mesurer aussi le coût des tests, sondes et environnements oubliés. Un tarif inconnu est une donnée manquante. Pour tout poste facturable non borné, suspendre son activation jusqu’au chiffrage.

## Économie d’une offre

Raisonner dans une devise pivot par période de droits. Tenir deux comptes séparés, droits commerciaux du client et dépenses réelles de la plateforme. Conserver montants d’origine, taux daté, date de valeur, version de prix et arrondis. Calculer en décimal ou micro-unités entières, arrondir la réserve vers le haut. Un abonnement annuel se répartit sur les périodes couvertes. Un paiement unique à vie ne finance aucune consommation illimitée.

1. Revenu disponible R = revenu HT attribuable à la période après remises et avoirs − frais de paiement, distribution, commission revendeur et réserve litiges. Ne compter que notre part une fois. Pour un revendeur qui encaisse, partir de notre prix de gros.
2. Enveloppe variable B = max(0, R × (1 − marge cible) − quote-part fixe F − coûts déjà engagés hors jobs). F inclut l’infrastructure et le support affectés selon une clé explicite dont les parts totalisent 100 %. R ≤ 0 entraîne un refus, sauf budget promotionnel distinct.
3. Plafond unitaire garanti = B / nombre de traitements inclus pour une offre homogène. Pour plusieurs opérations, pondérer les crédits par coût maximal. Éviter de vendre un forfait qui perd de l’argent à pleine consommation. Le terme « illimité » dans le code ne supprime aucun plafond financier.
4. Rentabilité globale mensuelle = somme des R − dépenses variables réelles − frais fixes réels − autres coûts non déjà imputés. Ne pas redéduire les quotes-parts. Seuil de couverture des frais fixes = arrondi supérieur de fixes / (R moyen − variable moyen), seulement si la contribution est positive. Exemple distinct, 60 EUR de fixes et 12 EUR de contribution exigent 5 abonnés pour atteindre l’équilibre.
5. Contrôler le coût marginal et la couverture globale. Si le pilote manque de clients, seule une enveloppe de lancement explicitement financée peut couvrir le déficit. Définir montant, responsable et date de fin. En cas de déficit structurel, arrêter les nouvelles ventes incompatibles et traiter les droits déjà vendus avec le support.

### Exemple reproductible

Entrée fictive de facturation, 24 EUR encaissés, 20 EUR HT attribuables, carte EEE standard et Billing. Paiement 0,61 EUR, Billing 0,168 EUR arrondi ici à 0,17. R = 19,22 EUR. Cible 50 %, F = 1,61 EUR, 100 jobs. B = 9,61 − 1,61 = 8 EUR, soit **0,08 EUR maximum par job**.

| Cas à pleine utilisation | Coût par job | Coût de 100 jobs | Solde après F | Décision |
|---|---:|---:|---:|---|
| Parcours courant | 0,03 EUR | 3 EUR | 14,61 EUR | Autoriser si les autres contrôles passent |
| Limite | 0,08 EUR | 8 EUR | 9,61 EUR | Autoriser sans dépassement |
| Marge insuffisante | 0,12 EUR | 12 EUR | 5,61 EUR | Chercher une option conforme puis bloquer |
| Perte directe | 0,20 EUR | 20 EUR | −2,39 EUR | Bloquer et réviser l’offre |

Avec 30 000 tokens d'entrée et 3 000 de sortie maximum, le modèle illustratif coûte au plus 0,0135 USD par appel texte à ces tarifs. Deux appels facturables bornés, 0,025 EUR d'autres coûts totaux, change de stress hypothétique 1 USD = 1 EUR et coussin 10 % donnent (2 × 0,0135 + 0,025) × 1,10 = 0,0572 EUR. La marge de sécurité ne remplace jamais une limite d'entrée ou de sortie.

### Fiche de configuration pour un premier pilote

Exemple de politique à traduire dans la configuration serveur d’un seul produit et d’un seul fournisseur. Aucune valeur n'est activée par ce document. Les limites se cumulent. En présence de plusieurs clients, simuler leur consommation maximale avant de vendre un forfait garanti. Dimensionner le budget global pour honorer ces droits ou suspendre les nouvelles souscriptions.

| Paramètre | Valeur d'exemple | Règle de contrôle |
|---|---:|---|
| Offre commerciale | 100 traitements / période de droits | 8 EUR variables par compte et période, 0,08 EUR par intention, reprises comprises |
| Plafond fournisseur pour le pilote | 4 EUR/jour et 20 EUR/mois | Plafond interne en EUR après change prudent. Vérifier également la limite de la clé dans sa devise d'origine |
| Plafond produit, ensemble des coûts variables | 5 EUR/jour et 25 EUR/mois | Inclut fournisseur, démarrages, transferts et autres coûts variables. Budgets d'essai et de test inclus, jamais additionnés au plafond |
| Essais gratuits | 0 EUR par défaut | Pour ouvrir une campagne, préfinancer une enveloppe datée et attribuer des parts par identité vérifiée |
| Interventions Codex automatisées | 0 EUR par défaut | Traitement manuel. Toute future exécution payante a son propre maximum par dossier et son plafond mensuel |
| Limite de dépenses fixes | Montant validé au devis | Interdire ajout d'instance ou de plan sans approbation. Vérifier les renouvellements et le coût complet mensuel à part |

Cas de contrôle, le fournisseur a déjà 3,96 EUR engagés aujourd'hui. La part fournisseur supplémentaire prévue est de 0,05 EUR. Même si le client dispose encore de 60 crédits et si le job entier coûte moins de 0,08 EUR, 4,01 EUR franchit le plafond quotidien. Recalculer une alternative autorisée ou refuser avant envoi. Aucune vente supplémentaire au client ne résout ce plafond interne.

Utiliser UTC pour les compteurs techniques de l’exemple, les dates contractuelles pour le quota et la période propre à chaque fournisseur pour rapprocher les factures. Si les dates divergent, maintenir des compteurs distincts. Alerter en amont d'une insuffisance de capacité pour les droits vendus. La limite quotidienne illustrative ne convient pas à une promesse de 100 traitements immédiatement disponibles à coût maximal.

## Autorisation côté serveur, avant toute opération payante

Contrat cible commun aux jobs, appels directs, outils IA, déclenchements planifiés, SMS, e-mails en volume, exports, appels de données, stockage, trafic sortant, démarrages de machines et corrections automatisées.

1. Identifier site, environnement, organisation, offre, personne ou service, opération et clé d’idempotence. Valider les droits serveur, la taille et la charge avant OCR, upload coûteux ou démarrage. Limiter pages, durée, taille décompressée, tokens facturables, appels d’outils, concurrence, durée CPU, mémoire et taille de sortie. Interdire les boucles sans borne.
2. Charger la grille valide par fournisseur, modèle, région, unité, minimum, palier, devise et date d’effet. Prix absent, périmé, plafonds absents, change invalide ou registre indisponible → aucun nouvel engagement payant. Réviser chaque mois et à chaque annonce, versionner et tester le changement sur les usages passés. Ne présumer ni cache ni remise.
3. Calculer Cmax pour l'ensemble du chemin autorisé, tentatives payantes, frais fixes par appel et solution de repli cumulés. Compter le pire chemin réalisable. Un fallback après un appel déjà facturé s’ajoute à cet appel. Si le fournisseur ne garantit aucune borne, réduire l’entrée, fractionner avec contrôles par tranche ou désactiver ce chemin.
4. Dans une transaction Postgres du produit, retrouver toute demande identique, verrouiller les compteurs dans un ordre stable, contrôler quota et budgets, réserver puis créer le job et son événement de réveil durable. Aucun appel réseau dans la transaction. Un conflit rejoue la transaction bornée avec la même clé. Pour une base distante, déléguer des enveloppes préallouées dont la somme ne dépasse pas le budget global. Ne jamais autoriser d'après une copie asynchrone du cockpit.
5. À chaque niveau (job, utilisateur, organisation, revendeur, produit, fournisseur, global, jour et mois), exiger **réalisé + réserves ouvertes + nouvelle réserve ≤ limite** et Cmax ≤ plafond unitaire. Les dépenses inconnues restent réservées. Ne compter chaque engagement qu’une fois par niveau. Conserver la période initiale au changement de mois et reporter les engagements dans l'exposition globale.
6. Juste avant chaque appel, revalider droit, bail, arrêt d'urgence, prix et solde de la réserve. Convertir atomiquement une part réservée en opération en cours. Un surcoût nécessite une extension autorisée avant l’envoi. Verrouiller les accès fournisseurs derrière ce contrôle et empêcher un moteur de le contourner avec une clé partagée.
7. À la réponse, comptabiliser l’usage réel une seule fois par référence fournisseur et étape. Libérer le reliquat certain. Si la réponse est perdue, maintenir la réserve, rechercher l’état chez le fournisseur, puis rapprocher avec la facture. Aucun remboursement présumé ni nouvel appel aveugle. Voir [traitements](JOBS-AND-USERS.md).
8. Rapprocher quotidiennement mesures et fournisseurs puis clôturer à facture. Alerter sur anomalie, comptabiliser tout dépassement même si le solde devient négatif, suspendre l’opération et réviser le modèle. Agréger revenus et dépenses séparément avant jointure par site, mois et devise. Tester 2 ventes et 3 dépenses pour exclure la multiplication des lignes dans la vue du cockpit.

### Régulation proposée

| Signal | Réponse |
|---|---|
| 80 % du budget engagé ou fin de mois projetée au-dessus du plafond | Avertir le responsable, réduire les tâches optionnelles, vérifier le prix et les anomalies |
| 90 % | Suspendre les essais coûteux et préchargements, préserver les réservations valides et les fonctions essentielles |
| 100 %, montant prochainement dépassé ou marge unitaire insuffisante | Refuser l’opération concernée avant dépense. Autoriser seulement un parcours recalculé conforme. Ne jamais attendre la facture |
| Coût moyen doublé sur 20 résultats comparables ou écart fournisseur supérieur à 5 % et 1 EUR | Ouvrir un incident et contrôler les unités. Isoler la route si la borne n'est plus fiable |
| Coûts incontrôlés, clé soupçonnée compromise | Couper l'intégration touchée, alerter immédiatement et engager la procédure de sécurité |
| Données de nouveau fiables | Réconcilier les réserves, confirmer le financement, tester une demande bornée puis rouvrir progressivement. Aucun relèvement automatique du plafond |

Fixer séparément une réserve technique de sécurité pour sauvegardes, authentification, récupération, avis d’incident et remboursements. Les ressources déjà engagées, entrées malveillantes reçues avant le contrôle, délais fournisseurs et facturation hors application restent des risques. Compléter par limites côté hébergeur, débit à la périphérie, quotas de clés, alertes externes et contrôle des factures. Le plafond de Shell vise les **nouveaux engagements contrôlables**.
