# Packet Utils

## Fonctionnalite
Le module gère la normalisation et la récupération des champs de direction et de biais à partir d'un core_packet. Il détermine la direction effective du trade en priorisant d'abord le plan_final du playbook (source de vérité), puis le champ direction direct du packet, et enfin le biais_direction (contexte HTF). Ce module est invoqué par les modules orchestrators pour résoudre les conflits de direction entre différentes sources.

## Aspects techniques
- Type de module : orchestrator/helper
- Inputs : dictionnaires 'packet' contenant des données de trade, des plans de playbook, des biais
- Outputs : chaînes 'long'/'short' ou None selon la source de vérité résolue
- Logique principale :
  - Priorité 1 : plan_final.direction du playbook valide
  - Priorité 2 : champ 'direction' direct du packet
  - Priorité 3 : biais_direction (HTF context)
  - Fallback : None (requiert gestion explicite par appelant)
- Dependances internes : bias_engine, playbook, core_packet
- Paramètres de tuning : _DEFAULT_PARAMS (non spécifié dans le code)