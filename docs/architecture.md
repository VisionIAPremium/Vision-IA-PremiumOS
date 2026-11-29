# Architecture

## Principe

Un dépôt **cerveau** (celui-ci) + un dépôt **par projet** qui contient du code.
Le cerveau ne dépend d'aucun projet ; les projets pointent vers le cerveau pour le contexte.

## Quand créer un dépôt séparé

Créer un dépôt dédié si au moins une réponse est oui :

- Le projet a son propre code, ses dépendances ou son déploiement.
- Il doit vivre indépendamment des autres.
- Il a besoin de son propre README public.
- Plusieurs personnes ou outils doivent y accéder séparément.

Sinon, une simple fiche dans `projets/` suffit.

## Nommage

- Dépôt cerveau : `Vision-IA-PremiumOS`.
- Nouveaux dépôts : `vision-ia-<sujet>` en minuscules avec des tirets (ex. `vision-ia-site`, `vision-ia-agent-support`).
- Les noms existants ne sont pas renommés sans raison.

## Cycle de vie d'un projet

1. **Idée** : une fiche dans `projets/`, pas encore de dépôt.
2. **En cours** : dépôt créé, README minimal, premières étapes.
3. **Actif** : le projet avance, la fiche est à jour.
4. **En pause / Terminé** : on note pourquoi et ce qu'il reste.

## Règle de dépendance

Un projet peut citer un outil du registre. Un outil ne dépend jamais d'un projet.
