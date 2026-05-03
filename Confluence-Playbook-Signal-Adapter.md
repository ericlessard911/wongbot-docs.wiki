# Playbook Signal Adapter

## Fonctionnalité

Ce module sert de pont entre les sorties des playbooks et le format playbook_signal attendu par ConfluenceEngine. Il structure les données brutes des playbooks en un dictionnaire cohérent avec les exigences de confluence (type de signal, direction, confiance, codes raisons). Appelé par confluence_engine pour injecter des signaux, par playbook_engine pour enrichir les décisions, et potentiellement en mode standalone pour des analyses externes. Son rôle est de normaliser les données avant traitement par les couches supérieures.

## Aspects techniques

- Type de module : bridge
- Inputs : dict playbook_out avec keys minimales (signal_type, direction, confidence)
- Outputs : dict structuré avec signal_type (str), direction (str), confidence (float), mode, reason_codes (list), impacts (list)
- Logique principale : extraction hiérarchique des métadonnées, tolérance aux clés imbriquées, validation des clés critiques et confiance positive
- Dependances internes : modules confluence/ (analyse, gates, executor)
- Paramètres de tuning : non spécifiés (aucun paramètre dans _DEFAULT_PARAMS ou variables globales en majuscules)
