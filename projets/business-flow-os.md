# Business Flow OS — VISION IA PREMIUM

- **Statut** : Prototype v0.1 déployé; validation fonctionnelle par utilisateurs à réaliser.
- **Problème** : Les petites structures perdent le suivi des demandes, des tâches, des responsables et des échéances.
- **Application** : https://vision-ia-business-os.vercel.app
- **Code** : https://github.com/VisionIAPremium/VISION-INFINIE./tree/main/business-os
- **Hébergement** : Vercel Hobby; déploiement créé et état READY.
- **Données** : localStorage du navigateur uniquement; aucun serveur de données ni synchronisation.
- **IA** : aucune IA générative connectée. Le pré-tri repose sur des règles locales explicites.

## Fonctionnalités v0.1

- Enregistrer une demande et sa description.
- Indiquer le canal, la priorité, le responsable et l'échéance.
- Proposer un pré-tri déterministe à partir de mots-clés.
- Suivre les statuts Reçue, En cours, En attente et Terminée.
- Filtrer et rechercher les demandes.
- Afficher quatre indicateurs opérationnels.
- Exporter les données de démonstration en CSV.
- Charger trois exemples fictifs.

## Limites et sécurité

- Prototype éducatif, pas un logiciel de production.
- Utiliser uniquement des données fictives.
- Les données restent dans le navigateur et peuvent être perdues si le stockage local est effacé.
- Pas de comptes, rôles, sauvegardes centralisées, journal serveur ou synchronisation multi-appareils.
- Pas d'envoi d'e-mail, de messages, de factures ou de paiements.
- Ne pas utiliser pour des données client réelles ou confidentielles.

## Prochaines étapes

1. Vérifier l'accès à l'application et tester les actions principales.
2. Corriger les défauts remontés.
3. Définir les règles de priorité, d'échéance et de responsabilité avec des cas fictifs.
4. Ajouter une authentification et un backend sécurisé seulement après validation du besoin.
5. Évaluer un assistant IA réel uniquement avec un fournisseur autorisé et un budget clairement maîtrisé.
