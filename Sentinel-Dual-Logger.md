# Dual Logger

## Fonctionnalité

Le sentinel Dual Logger est un système de journalisation dédié aux sentinels, garantissant la traçabilité des événements critiques tout en maintenant une cohérence avec le logger central. Il s'intègre dans la phase **Structure** de l'ICT, en assurant la capture des logs pour chaque sentinel (ex: AccumulationSentinel.log) tout en utilisant le logger principal (logger.log). Les directions bullish/bearish/neutral ne sont pas directement émises par ce sentinel, car il s'agit d'un outil de logging plutôt que d'un détecteur de signal. Les conditions de déclenchement sont basées sur la configuration des modules et des fichiers de log.

## Aspects techniques

- **Type de sentinel** : Contextuel (gestion des logs)
- **Inputs** : Nom du module, nom de fichier dédié (optionnel)
- **Outputs** : Deux loggers (principal + dédié au module)
- **Logique principale** : Création de sinks loguru avec filtre DB-driven, enregistrement des messages avec préfixe [SENTINEL_EVENT]
- **Dépendances internes** : utils.logger (gestion des logs), get_log_dir(), _make_filter()
- **Paramètres de tuning** : non spécifiés dans le code
- **Timeframes supportés** : non spécifiés dans le code