# Stack gratuite sans Google — VISION IA PREMIUM

Mise à jour : 2026-12-17

## Décision

Le système doit pouvoir être développé et testé sans compte Google, sans clé API payante et sans abonnement obligatoire. La première cible est un environnement local sur le Chromebook, puis une publication web uniquement après validation de la sécurité et du coût d'hébergement.

## Architecture retenue pour le premier prototype

| Couche | Outil | Coût logiciel | Usage maintenant |
|---|---|---:|---|
| Code et sauvegarde | GitHub Free | 0 € dans les limites du forfait | Dépôts, historique, documentation, revue des changements |
| Cœur applicatif | Python 3.10+ | 0 € | Orchestration locale, logique métier et commandes |
| Mémoire | SQLite | 0 € | Mémoire locale persistante |
| Connaissances | JSON local | 0 € | Documents et recherche déterministe |
| Audit | JSONL local | 0 € | Journal append-only des événements |
| Tests | unittest + GitHub Actions | 0 € dans les quotas Free | Tests automatiques et contrôle des régressions |
| Interface initiale | HTML/CSS/JavaScript statique à construire | 0 € en local | Interface navigateur locale, sans dépendance Google |
| Automatisation | Python local au départ | 0 € | Déclenchements contrôlés; aucun service externe activé |

Le dépôt applicatif de départ est [VISION-INFINIE.](https://github.com/VisionIAPremium/VISION-INFINIE.). Le dépôt cerveau reste [Vision-IA-PremiumOS](https://github.com/VisionIAPremium/Vision-IA-PremiumOS).

## Ce qui existe déjà dans VISION-INFINIE.

- Cœur IA local avec récupération documentaire déterministe.
- Mémoire SQLite et base de connaissances JSON.
- Registre d'agents et directeur de coordination local.
- Moteur de décisions explicable.
- Barrière d'approbation humaine : les propositions ne déclenchent pas d'actions externes.
- Journal d'audit JSONL.
- API HTTP locale limitée à 127.0.0.1:8765.
- CLI et tests automatisés.

**Limite actuelle :** le fournisseur par défaut est hors ligne et ne génère pas de texte comme un grand modèle. Le connecteur OpenAI-compatible est facultatif et nécessite une clé fournisseur; il reste désactivé. L'API locale n'a pas d'authentification et ne doit pas être exposée sur Internet.

## Logiciels open source à considérer plus tard

- [Appwrite](https://github.com/appwrite/appwrite) — licence BSD-3-Clause; fournit Auth, base de données, stockage et fonctions. Auto-hébergement possible, mais il faut une machine/serveur, des sauvegardes et de la maintenance. À évaluer seulement si le prototype local a besoin d'un backend multi-utilisateur.
- [SQLite](https://sqlite.org/) — base embarquée, adaptée au prototype local.
- [Python](https://github.com/python/cpython) — runtime du cœur.

## Outils gratuits mais avec limites de licence ou de service

- [n8n Community](https://github.com/n8n-io/n8n) — édition auto-hébergée gratuite, mais sa Sustainable Use License n'est pas une licence open source OSI. Certaines offres de service où des utilisateurs externes configurent leurs workflows nécessitent une licence commerciale. Pour ce prototype, rester sur les automatisations Python locales.
- [GitHub Free](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) — dépôts publics/privés et quotas Actions selon les conditions du forfait.
- [Supabase Free](https://supabase.com/pricing) — option hébergée avec quotas; le projet existant a un accès de gestion mais l'accès SQL via le connecteur a échoué avec une erreur d'authentification. Ne pas dépendre de lui avant réparation et test.
- [Make Free](https://www.make.com/en/pricing) — service hébergé avec quotas, pas un logiciel open source. L'accès du connecteur ChatGPT a précédemment nécessité une autorisation qui n'a pas été accordée; ne pas relancer ce chemin sans nouvelle autorisation.
- Bubble Free — version de développement, pas une publication de production gratuite.

## Ce qui n'est pas gratuit par défaut

- Un serveur public disponible 24 h/24, un domaine personnalisé, le stockage et le trafic à grande échelle.
- Les appels à des modèles IA hébergés via API, selon le fournisseur et le volume.
- Les fonctions de production telles que l'authentification multi-utilisateur, la supervision, les sauvegardes et la protection anti-abus peuvent nécessiter de l'infrastructure.

## Plan d'exécution

1. [x] Confirmer l'accès au compte GitHub et identifier les dépôts existants.
2. [x] Lire le README et le code d'entrée de VISION-INFINIE.
3. [ ] Exécuter l'audit local `python cli.py audit` sur le Chromebook.
4. [ ] Exécuter les tests `python -m unittest discover -s tests -v`.
5. [ ] Construire une interface locale simple reliée au cœur, sans authentification publique.
6. [ ] Tester le parcours idée → analyse documentaire → plan de projet → approbation humaine → journal d'audit.
7. [ ] Étudier Appwrite ou Supabase uniquement si un backend multi-utilisateur devient nécessaire.
8. [ ] Étudier l'hébergement après revue sécurité, licence, coûts et autorisations.

## Règles de sécurité

- Ne jamais committer de clés API, mots de passe, jetons ou données personnelles.
- N'utiliser que des données fictives pendant les tests.
- Garder l'API locale sur 127.0.0.1 tant qu'une authentification et une protection réseau sérieuses ne sont pas en place.
- Aucune publication, paiement, suppression ou action externe sans validation humaine explicite.
- Distinguer systématiquement « code présent », « test exécuté » et « intégration réellement connectée ».
