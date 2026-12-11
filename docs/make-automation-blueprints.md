# Make — plan d'automatisation Free-first

Date: 2026-12-11

## État constaté
- Team: VISION-IA-PREMIUM (1392211)
- Zone: eu1.make.com
- Cinq scénarios existants listés, tous inactifs au dernier audit.
- Aucun scénario existant ne doit être activé sans inspection de ses modules, connexions, coûts et données.

## Workflows prioritaires
1. **Project Intake** — réception d'une demande de création de projet, contrôle des champs requis, classement et journalisation.
2. **Access & Quota Check** — lecture du plan et des quotas; refus fermé si l'identité ou les droits ne peuvent pas être vérifiés.
3. **Automation Approval** — toute action sensible attend une approbation humaine explicite avant exécution.
4. **Operations Digest** — résumé manuel ou planifié de l'état des projets, erreurs et exécutions, sans envoyer de message externe par défaut.

## Règles
- Utiliser uniquement le forfait et les crédits gratuits existants.
- Ne pas créer de connexions payantes, ni activer d'applications tierces non autorisées.
- Ne pas stocker de secrets dans les scénarios ou les journaux.
- Aucun email, paiement, publication ou modification externe sans autorisation.
- Commencer par des scénarios inactifs ou on-demand; tester avec des données fictives.
- Ne pas annoncer une automatisation comme opérationnelle avant un test réel réussi.

## Mise en œuvre
Chaque scénario doit être spécifié avec app_find et module_spec avant scenario_create. Les webhooks à payload inconnu restent inactifs jusqu'à apprentissage d'une requête réelle. Les scénarios ne sont activés qu'après inspection et accord.
