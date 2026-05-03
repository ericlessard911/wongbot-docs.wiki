# Po3 Legacy Strategy

## Fonctionnalité
Module obsolète faisant office de stub pour prévenir l'utilisation accidentelle du stratégie PO3. Joueur un rôle historique dans la chaîne de confluence en tant que pont entre signaux et playbooks, désormais remplacé par playbooks/po3_playbook.py et confluence/po3_context.py. Invoqué par confluence_engine comme fallback, playbook_engine pour compatibilité descendante, et en mode standalone pour migration.

## Aspects techniques
- Type de module : Stub/placeholder
- Inputs : non spécifié
- Outputs : {'status': 'deprecated', ...} avec raison de substitution
- Logique principale : Retourne un dictionnaire de statut déprécié avec suggestion de migration
- Dependances internes : aucun (remplacé par playbooks/po3_playbook.py et confluence/po3_context.py)
- Paramètres de tuning : non spécifié