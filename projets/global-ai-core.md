# GLOBAL AI CORE — Plateforme centrale VISION IA PREMIUM

- **Statut** : En cours — fondations Supabase configurées, interface Bolt à construire
- **But** : Fournir l'identité, les permissions, les abonnements, les quotas, le registre des modules, l'audit et l'orchestration commune.
- **Dépôt cerveau** : https://github.com/VisionIAPremium/Vision-IA-PremiumOS
- **Application** : à créer dans Bolt à partir de docs/bolt-build-spec.md
- **Backend** : Supabase existant wpveoqnyypncmgupitpz
- **Prochaine étape** : importer le dépôt dans Bolt et connecter le projet Supabase existant.

## Architecture
- Auth : Supabase Auth.
- Données : PostgreSQL avec RLS.
- Source code : GitHub.
- Automatisations : Make, free-first, désactivées par défaut.
- Paiements : Stripe test only; aucun paiement réel.
- Gouvernance : validation humaine des actions sensibles.

## Plans
- FREE : 0 €, accès initial limité.
- PREMIUM : tarif à définir, aperçu seulement, achat désactivé.

## Modules
Global AI Core, OMNIX, CareerOS, Business OS, Automation OS, Growth Intelligence, Global Connect.

## Étapes
- [x] Configurer les tables de plans, abonnements, compteurs d'usage et registre des modules dans Supabase.
- [x] Activer RLS sur les nouvelles tables.
- [x] Créer la fonction serveur de lecture des droits et la fonction de quota démo.
- [ ] Construire l'interface et l'authentification dans Bolt.
- [ ] Connecter GitHub à Bolt pour synchroniser le code.
- [ ] Construire les scénarios Make et les tester sans activation automatique.
- [ ] Ajouter les tests et vérifier la sécurité.
- [ ] Publier uniquement après validation explicite.
