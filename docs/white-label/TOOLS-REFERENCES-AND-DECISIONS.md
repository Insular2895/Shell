# Registre des outils, références et arbitrages

Statut : inventaire de recherche et règles de sélection. Aucun outil tiers n'est une obligation de production.
Date de référence : 2026-12-15. Versions, prix et licences doivent être revalidés au moment de l'emploi.

## Stack existante et priorité de continuité

| Besoin | Base observée dans Shell | Décision |
| --- | --- | --- |
| Interface applicative | Next.js, TypeScript, Tailwind | Conserver en premier lieu ; ne pas migrer pour un prototype visuel |
| Auth/data/storage | Supabase/PostgreSQL/RLS | Réutiliser et auditer isolation organisations ; pas de second auth |
| Direct billing | Stripe primitives | Étendre droits par canal, pas réécrire un paiement |
| Workers | queue PostgreSQL, worker externe Fly envisagé | Tester fonctionnement réel, charge, reprise ; alternative seulement si besoin |
| Moteurs | Python runner, Dockerfile, manifest, mode HTTP | Versionner contrat et sécuriser choix d'image avant registry multi-produit |
| Dashboard | factory-control-center | Évaluer composants réutilisables et métriques sans copier un second admin |
| UI/UX | docs/design, modules-registry | Consommer le dépôt privé Design Intelligence par composants ciblés et contrats |

## Dépôts de référence (inspecter la version et licence avant intégration)

| Référence | Utilité potentielle | Frontière |
| --- | --- | --- |
| https://github.com/vercel/platforms | Multi-tenancy, domaines et routage | Référence architecturale ; vérifier licence avant copie |
| https://github.com/nextjs/saas-starter | SaaS Next.js, équipes et paiements | Comparer au Shell déjà présent ; éviter duplications |
| https://github.com/boxyhq/saas-starter-kit | B2B, organisation, invitations, enterprise SSO | Réutiliser les principes, intégrer seulement sous besoin réel |
| https://github.com/wasp-lang/open-saas | Workflow SaaS complet | Framework distinct : ne pas introduire Wasp pour copier un exemple |
| https://github.com/triggerdotdev/trigger.dev | Exécution jobs durables | Option si limites observées de queue Postgres |
| https://github.com/binhnguyennus/awesome-scalability | Patterns de conception/scaling | Documentation/référence, pas runtime |
| https://github.com/morluto/rea | Analyse autorisée d'interfaces, logiciels, artefacts et comportement | Outil de recherche externe, pas Core ni droit de copier du code tiers |

Les licences indiquées dans les échanges historiques ne constituent PAS une vérification d'une version précise : contrôler dépôt, tags et transitive licenses au moment de réutiliser. REA analyse ce qui est observable et autorisé, sans pouvoir déduire toute l'infrastructure serveur d'un site externe.

## Outils UI et chaîne de création

- Design Intelligence (dépôt privé Insular2895/design-intelligence) : sept skills, bibliothèques, registre React et qualité.
- Figma : espace graphique facultatif, MCP si quota et droits réellement disponibles.
- Relume : référence de composants ou structure si usage et droits compatibles.
- shadcn/ui : primitives et registre, en cohérence avec la stack cible.
- GSAP, Motion, Rive, Lottie : choisir au besoin et mesurer budget/performance, contrôle d'animation et alternatives reduced motion.
- Framer ou Webflow : prototypage marketing ou hébergement ponctuel, PAS dépendance obligatoire pour SaaS, export ou white label.
- Codex, Claude Code : agents de développement ; ce ne sont ni services runtime ni sources d'autorisation.

Ordre de choix : composant produit existant → composant DI compatible → ressource tierce autorisée → Figma/conversion → capture annotée → développement minimal. Ne pas ajouter un framework concurrent uniquement pour consommer un export.

## CMS, analytics et marketing

Ne pas figer aujourd'hui un CMS ou une plateforme analytics/CRM. Commencer par pages produit simples, events limités et un flux de demande de démonstration. Évaluer fréquence des mises à jour, SEO, portabilité des données, coûts, conditions de sous-licence, auto-hébergement et besoins RGPD. Le CMS d'une landing page n'a pas à devenir le propriétaire des entitlements.

## Cloud et distribution

Vercel / Supabase / Fly sont des bases déjà documentées ; étudier ensuite hébergement conteneurisé/VPS quand mesure économique ou contrainte client le nécessite. Éviter la dépendance aux fonctionnalités non exportables. Kubernetes n'est pas un prérequis MVP.

Marketplaces et sources primaires à vérifier par intégration :
- AppSumo : https://help.appsumo.com/article/92-how-do-i-submit-my-product
- AWS SaaS : https://docs.aws.amazon.com/marketplace/latest/userguide/saas-guidelines.html
- AWS Container : https://docs.aws.amazon.com/marketplace/latest/userguide/container-based-products.html
- Microsoft SaaS Fulfillment : https://learn.microsoft.com/en-us/partner-center/marketplace-offers/pc-saas-fulfillment-apis
- Google integrated SaaS : https://docs.cloud.google.com/marketplace/docs/partners/integrated-saas
- Vendasta Vendor Center : https://docs.vendasta.com/vendor-center/
- AppDirect : https://developer.appdirect.com/
- HighLevel Marketplace OAuth : https://marketplace.gohighlevel.com/docs/oauth/CreateMarketplaceApp/
- Pax8 : https://www.pax8.com/en-us/marketplace/vendors/
- CloudBlue : https://connect.cloudblue.com/community/getting-started/vendor/request-listing/cloudblue-marketplace/

Ces liens sont des points d'entrée documentaires, pas des promesses d'acceptation ni de tarification.

## Décision record à produire avant chaque ajout majeur

1. Besoin du produit, utilisateur, contraintes juridiques et coût maximal.
2. Fonction équivalente déjà présente dans Shell/Design Intelligence.
3. Alternatives gratuites/autohébergées/éditeurs et licences exactes.
4. Coût variable vs forfaitaire, limitation/captive vendor lock-in.
5. Intégration, migration, test réversible et rollback.
6. Décision documentée : utiliser, tester, référencer seulement ou écarter.

## Priorités pratiques

Tester un moteur réel, organisations, droits et UI sans dépendance nouvelle. La première marketplace ne sera sélectionnée qu'après validation de l'offre et de son marché ; ne pas construire tous les connecteurs par avance.
