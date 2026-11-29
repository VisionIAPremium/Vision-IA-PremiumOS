# 0001 — Structure du cerveau

- **Date** : 2026-11-29
- **Statut** : Acceptée

## Contexte

Le projet a besoin d'un endroit unique pour documenter et orienter ses projets et ses outils, sans mélanger documentation et code applicatif.

## Décision

Créer un dépôt dédié, `Vision-IA-PremiumOS`, avec :

- `docs/` pour la vision, l'architecture, la méthode et les conventions ;
- `projets/` et `outils/` pour les fiches ;
- `decisions/` pour les choix ;
- `REGISTRE.md` comme tableau de bord.

Les projets qui contiennent du code vivent dans leur propre dépôt.

## Conséquences

- Chaque nouvel élément doit être ajouté au registre.
- Le cerveau reste léger : pas de code, pas de dépendances.
- Une décision se documente, elle ne se devine pas.
