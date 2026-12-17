# GLOBAL AI CORE — Plateforme centrale VISION IA PREMIUM

- **Statut** : En cours — socle local VISION-INFINIE. identifié; audit et tests locaux à exécuter.
- **But** : Fournir le registre des projets, la logique d'orchestration, les permissions, les décisions et la traçabilité.
- **Dépôt cerveau** : https://github.com/VisionIAPremium/Vision-IA-PremiumOS
- **Cœur applicatif** : https://github.com/VisionIAPremium/VISION-INFINIE.
- **Stack de départ** : Python 3.10+, SQLite, JSON, JSONL, GitHub Free. Aucun compte Google ni clé API n'est requis pour le mode local.
- **Backend hébergé** : Supabase existant, mais l'accès SQL via le connecteur a échoué avec une erreur d'authentification; ne pas considérer la base comme vérifiée avant réparation.
- **Interface** : application Bubble existante en version test uniquement; l'interface locale du cœur reste à construire.

## Architecture actuelle

- Code : GitHub.
- Logique : Python local.
- Mémoire : SQLite.
- Connaissances : JSON local et recherche déterministe.
- Audit : journal JSONL.
- API : HTTP locale sur 127.0.0.1:8765; pas d'authentification, donc interdiction de l'exposer publiquement.
- IA générative distante : facultative, désactivée par défaut; nécessite une clé fournisseur et peut entraîner des coûts.
- Automatisations : Python local au départ; aucune action externe automatique.
- Gouvernance : toute action sensible reste soumise à une approbation humaine.

## État vérifié

- [x] Accès au compte GitHub VisionIAPremium confirmé.
- [x] Trois dépôts visibles; dépôt VISION-INFINIE. identifié comme cœur applicatif.
- [x] README, CLI, API locale et limites de sécurité consultés.
- [x] Documentation de la stack gratuite sans Google ajoutée.
- [ ] Exécuter `python cli.py audit` sur le Chromebook.
- [ ] Exécuter `python -m unittest discover -s tests -v`.
- [ ] Construire l'interface navigateur locale et la relier au cœur.
- [ ] Valider le parcours idée → analyse → plan → validation humaine → journal d'audit.
- [ ] Réparer ou remplacer le backend hébergé seulement si un usage multi-utilisateur le justifie.
- [ ] Revoir l'authentification, les sauvegardes, la protection réseau et la confidentialité avant toute publication.

## Plans

- FREE : mode local et prototype éducatif, sans paiement.
- PREMIUM : mention conceptuelle uniquement; aucune vente, facturation ou activation de paiement.

## Limites

Le cœur par défaut n'est pas un grand modèle génératif : il retrouve des passages de la base documentaire. Le module distant compatible API n'est pas configuré. L'API locale n'authentifie pas les utilisateurs. Les tests ne sont pas considérés comme exécutés tant qu'ils n'ont pas été lancés sur l'environnement local.
