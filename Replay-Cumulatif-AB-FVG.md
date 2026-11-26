# Replay cumulatif et A/B FVG


**Statut : expérimental, non certifiable.** Les éléments ci-dessous décrivent le
checkout de travail du chantier GBPUSD/FVG ; ils ne démontrent pas qu'ils sont
intégrés au checkout exécuté par le bot. Le pilot s'est arrêté avant le
finalizer sur une requête utilisant `percentile_cont`, encore refusée par le
garde SQL. Il n'a produit ni décompte de nouveaux trades ni performance après
frais. Le libellé `analysis_only_write` peut également désigner une lecture
refusée : consulter l'exception précise avant de conclure à une écriture.

### Question posée et composants

Le replay cumulatif utilise **le code courant sur des bougies historiques**.
Il ne reconstitue pas l'ancien exécutable. Pour étudier le contrat FVG, les deux
branches du scénario gardent la géométrie factuelle de la zone : `geometric`
utilise cette direction, tandis que `htf_effective` applique, aux lecteurs
instrumentés, une interprétation contrefactuelle fondée sur le biais HTF. Ce
second bras est une intervention expérimentale, pas une preuve du comportement
historique de l'ancien bot. Les compteurs de lecteurs observés ne prouvent pas
que tous les lecteurs SQL, threads et chemins indirects sont couverts.

| Outil | Rôle et limite |
|---|---|
| `backtesting/cumulative_timemachine.py` — `CumulativeWhatIfRunner` | Avance les curseurs et conserve les observations synthétiques de sentinelles ; le mode A/B exige un ledger et des fournisseurs explicites de bougies, d'exécution et d'état. |
| Même fichier — `CounterfactualTradeLedger` | Registre isolé par branche des décisions, ordres limites, fills, positions et sorties simulés. Il part d'un état plat déclaré, pas d'un état broker historique. |
| `utils/as_of_clock.py` — `fvg_replay_scenario` | Encadre l'interprétation FVG en `analysis_only`, avec horloge AS-OF et processus dédié ; la direction géométrique enregistrée reste distincte du biais HTF. |
| `playbooks/playbook_router.py` — `capture_current_router_snapshot` et `router_replay_snapshot_scope` | Capturent et réutilisent les activations et poids du routeur courants pour les branches. Ce snapshot ne couvre pas à lui seul tout le tuning. |
| `utils/replay_sandbox.py` — `counterfactual_state_scope` et `frozen_module_tuning_scope` | Isolent les états de branche fournis et gèlent les lignes de tuning transmises pour les requêtes SQLAlchemy interceptées ; la complétude du snapshot est déclarée par l'appelant. |
| `utils/replay_trades_asof.py` | Expose les trades synthétiques à certains lecteurs pendant le replay, y compris un état vide explicite, sans prendre les trades live comme état de branche. |

### Conditions et interprétation

- Lancer les branches dans des processus dédiés et distincts. Le marqueur
  `WONG_DEDICATED_COUNTERFACTUAL_REPLAY=1` et
  `attest_dedicated_counterfactual_process(acknowledge_other_threads_blocked=True)`
  sont requis avant la création d'autres threads ; ils ne prouvent pas que les
  accès directs au driver, les processus externes ou les clients broker sont
  isolés. Ne pas activer ces scopes dans le processus du bot live.
- Utiliser les mêmes révision, environnement, curseurs, données et snapshots
  routeur/tuning pour les deux branches ; conserver les sources et empreintes
  des snapshots. Le gel ne certifie pas les variables d'environnement, caches,
  configurations lues avant activation ou accès hors SQLAlchemy.
- Déclarer l'état initial, le préchauffage, la couverture des bougies et les
  hypothèses d'exécution. Une branche vide signifie une hypothèse de départ
  plate, pas la preuve qu'aucune position historique n'existait. Le fournisseur
  doit attester la couverture des bougies ; une lacune ou une bougie partielle
  ambiguë interrompt le calcul.
- Le ledger demande des coûts explicites en distances de prix aller-retour
  (spread, glissement et commission), une cotation bid/ask suffisamment
  récente, le volume et le notionnel USD. Les coûts sont imputés une fois à la
  clôture. Les touches OHLC ne prouvent pas une exécution au bid/ask ni une
  acceptation broker ; les résultats seraient des estimations dépendantes des
  hypothèses, non des fills réels. Quand SL et TP sont touchés sur la même
  bougie, le modèle est conservateur et privilégie le SL.
- Les états `decisions`, `position_plans` et leurs transitions ne sont pas
  encore reconstruits avec tous les champs consommés par les gates. Les
  protections `trades_orders` exigent un modèle explicite et ne peuvent pas
  être déduites d'un SL/TP théorique ; une file `execution_commands` vide est
  une hypothèse d'absence de commandes externes. Le garde refuse les états non
  reconstructibles plutôt que d'en fabriquer.
- Conserver `NON_CERTIFIABLE` tant que la couverture des lecteurs, l'état
  cumulatif, la configuration effectivement consommée et l'exécution ne sont
  pas démontrés. Distinguer candidats, ordres non remplis, positions ouvertes,
  sorties et coûts ; ne pas convertir une interruption ou une absence de fill
  en trade gagnant ou perdant.

Les tests ciblés de ces mécanismes se trouvent notamment dans
`tests/test_cumulative_timemachine.py`, `tests/test_replay_sandbox_39528.py`,
`tests/test_router_enabled_map_fail_closed.py` et
`tests/test_sweep_displacement_fvg_fvg_semantics.py`. Ils vérifient des
contrats locaux et ne certifient pas un replay A/B complet.

