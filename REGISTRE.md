# Registre

Le tableau de bord du projet. **Une ligne par élément.** Mise à jour : 2026-12-17.

## Projets

| Projet | But | Dépôt | Statut | Fiche |
|---|---|---|---|---|
| GLOBAL AI CORE | Identité, permissions, quotas, modules et orchestration | Vision-IA-PremiumOS + VISION-INFINIE. | En cours — socle local Python documenté; interface et tests locaux à valider | [Fiche](projets/global-ai-core.md) |
| VISION INFINIE | Cœur IA local : connaissances, mémoire, agents, gouvernance et API locale | [VISION-INFINIE.](https://github.com/VisionIAPremium/VISION-INFINIE.) | Code présent; audit et tests locaux non encore exécutés dans cette session | [README](https://github.com/VisionIAPremium/VISION-INFINIE./blob/main/README.md) |
| Business Flow OS | Suivi des demandes, responsables, échéances et opérations des petites structures | [Prototype](https://github.com/VisionIAPremium/VISION-INFINIE./tree/main/business-os) | Prototype v0.1 déployé; validation utilisateur à faire | [Application](https://vision-ia-business-os.vercel.app) · [Fiche](projets/business-flow-os.md) |
| OMNIX | Premier produit à valider par un prototype éducatif | Projet existant à auditer | En attente — ne pas lancer de paiements ni de publication commerciale | À documenter |
| CareerOS | Parcours compétences, formation et carrière | À définir | Prototype | À documenter |
| Business OS | Pilotage des opérations et finances | À définir | Planifié | À documenter |
| Automation OS | Catalogue et pilotage des automatisations | Python local au départ; Make/n8n à réévaluer | Planifié — aucune automatisation externe activée | [Blueprints](docs/make-automation-blueprints.md) |
| Growth Intelligence | Acquisition, activation, rétention et analytique | À définir | Planifié | À documenter |
| Global Connect | Communautés et collaboration | Projet Lovable existant | Prototype non publié | À documenter |

## Outils

| Outil | Rôle | Compte / coût | Statut vérifié |
|---|---|---|---|
| GitHub | Code source, historique, documentation et CI | VisionIAPremium; Free | Connecté; 3 dépôts accessibles |
| Vercel | Hébergement de prototypes web | Équipe Hobby; forfait gratuit avec limites | Projet vision-ia-business-os créé; déploiement READY |
| Python + SQLite + JSON | Cœur applicatif et stockage local | Gratuit, sans abonnement | Code présent dans VISION-INFINIE.; exécution locale à valider |
| Supabase | Backend hébergé optionnel | Projet existant wpveoqnyypncmgupitpz; Free-first | Gestion du projet accessible; accès SQL via connecteur en erreur d'authentification |
| Bubble | Interface no-code existante | Version de développement gratuite | Application test uniquement; pas de déploiement live |
| Make | Automatisations hébergées | Offre Free avec quotas | Accès au connecteur ChatGPT à réautoriser; ne pas relancer sans nouvelle autorisation |
| n8n Community | Automatisation auto-hébergée | Gratuit sur sa propre infrastructure; licence Sustainable Use, pas OSI open source | Option future; pas installé/configuré |
| Appwrite | Auth, base, stockage et fonctions open source | BSD-3-Clause; auto-hébergement et infrastructure à prévoir | Option future; pas installé/configuré |
| Stripe | Paiements | Mode test uniquement | Pas d'opération financière réelle |
| Google | Services Google | Non requis pour le socle initial | Aucun accès Google nécessaire |

## Dépôts

| Dépôt | Visibilité | Rôle | Statut |
|---|---|---|---|
| [Vision-IA-PremiumOS](https://github.com/VisionIAPremium/Vision-IA-PremiumOS) | Public | Cerveau, décisions, architecture et registre | Actif |
| [VISION-INFINIE.](https://github.com/VisionIAPremium/VISION-INFINIE.) | Public | Cœur applicatif local Python | Actif |
| [skills](https://github.com/VisionIAPremium/skills) | Public | Ancien catalogue de compétences | Déprécié selon son README |

## Décisions récentes

| N° | Décision | Date |
|---|---|---|
| 0001 | Structure du cerveau | 2026-11-29 |
| 0002 | Stack free-first initiale | 2026-12-11 |
| 0003 | FREE par défaut; PREMIUM affiché mais non achetable tant que prix et paiements ne sont pas validés | 2026-12-11 |
| 0004 | Stripe test only; aucun paiement réel ni activation automatique | 2026-12-11 |
| 0005 | Socle sans Google : GitHub + Python + SQLite + JSON, interface locale avant backend hébergé | 2026-12-17 |
