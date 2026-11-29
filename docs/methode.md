# Méthode de travail

## Avant de commencer une session

1. Lire `REGISTRE.md`.
2. Lire la fiche du projet concerné.
3. Vérifier les décisions liées dans `decisions/`.

## Pendant

- Toute décision structurante → une fiche dans `decisions/`.
- Tout nouvel outil → une fiche dans `outils/`.
- Tout nouveau projet → une fiche dans `projets/`.
- On documente le **pourquoi**, pas seulement le **quoi**.

## Après

1. Mettre à jour `REGISTRE.md`.
2. Committer avec un message clair (`docs: ajoute la fiche de l'outil X`).
3. Pousser sur GitHub.

## Création d'un dépôt

L'assistant (OpenChamber) peut créer un dépôt sur le compte `VisionIAPremium` quand une étape le justifie.
Avant : nom + objectif en une phrase. Après : fiche + ligne dans le registre + README minimal.

## Format des commits

`type: action courte`

Types : `docs`, `feat`, `fix`, `chore`, `decision`.

Exemples :

- `docs: ajoute la fiche du projet site`
- `decision: choisit n8n pour les automatisations`
