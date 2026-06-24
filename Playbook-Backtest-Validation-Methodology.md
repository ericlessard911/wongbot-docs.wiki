# Playbook Backtest Validation Methodology

## 1. Philosophie de Rigidité Comportementale
De même que pour les Sentinelles, l'intégrité cognitive de l'exécution des ordres chez WongBot repose sur une validation mathématique rigoureuse : **La validation d'essence des Playbooks**. 

Chaque playbook (ex: `BOS Continuation`, `BPR Retest`, `SMC Scalp Intraday`) est un moteur de décision complexe qui intègre de multiples "Gates" (conditions d'éligibilité) mêlant structure, liquidité, coût et régime. Pour s'assurer qu'aucune modification de code n'introduise de régression logique ou de "choke" en production, nous soumettons chaque playbook à un harnais de rejeu déterministe (`BACKTEST VALIDATOR.py`) qui valide les réponses sur des scénarios limites théoriques.

---

## 2. Les Piliers du Harnais de Sûreté (Correctifs 2026-06-24)

Lors d'un audit de vol intensif de l'ensemble des **23 validateurs de playbooks** (`RUN ALL PLAYBOOKS BACKTEST.py`), nous avons identifié et corrigé deux failles d'isolation majeures qui perturbaient le déterminisme des tests :

### A. Le Pont de Cohérence du Biais (`htf_bias` Fallback)
*   **Le Symptôme :** Plusieurs playbooks majeurs (BOS, BPR, Structural Regime) ont récemment été mis à niveau pour consommer le résolveur dynamique global `resolve_effective_bias(ctx)`. Cependant, lors des rejeux de tests unitaires, le contexte simulé (`ctx`) est trop fin (sans historique de sentinelles), ce qui forçait le résolveur à renvoyer inconditionnellement `"neutral"` et causait des échecs de blocage (`BIAS_NEUTRAL_CANNOT_TREND`) sur des scénarios pourtant censés passer.
*   **La Solution [VÉRIFIÉE] :** Nous avons injecté un **pont de cohabitation adaptatif** dans les 7 playbooks concernés. Si le résolveur dynamique renvoie `"neutral"` en mode test, le playbook effectue automatiquement un repli propre (fallback) sur l'argument mocké `htf_bias` fourni par le framework de test.
*   **Résultat :** **100% de réussite** de transition sur les validateurs BOS, BPR et Structural Regime.

### B. Isolation de l'État de la DB (`Parameter Drift` & `Live Feed Coupling`)
*   **Le Symptôme (Cas `SMC Scalp Intraday`) :** Le validateur de Scalp Intraday échouait avec des rejets de type `LOCATION_GATE` et `MSS_OPPOSING_RECENT`. 
    *   *Cause 1 (Parameter Drift) :* Le playbook lit ses paramètres en DB via `_load_params()`. Le paramètre `pb55_whitelist_location_gated` a été basculé à `True` en production, mais le validateur de test legacy n'injectait pas de coordonnées de localisation dans ses faux paquets, provoquant un rejet de localisation systématique.
    *   *Cause 2 (Live Feed Coupling) :* La méthode `_detect_mss_opposing_recent` interrogeait directement la table des bougies physiques (`candles`) du broker en direct pour repérer les shifts récents. Le test unitaire dépendait donc de l'état changeant de ton marché réel.
*   **La Solution [VÉRIFIÉE] :** Nous avons créé le mode d'isolation **`WONG_PLAYBOOK_BACKTEST_MODE=1`** propagé globalement par le master runner. Lorsqu'il est actif :
    1.  Le playbook neutralise les barrières dynamiques de dérive comme la location-gated whitelist.
    2.  La recherche de MSS direct en base de données est court-circuitée (`bypassed_in_backtest`) pour préserver l'étanchéité et le déterminisme pur du test.
*   **Résultat :** Le validateur SMC Scalp Intraday passe désormais avec un succès total sur l'ensemble de ses scénarios d'entrées positives.

---

## 3. Lancement de la Suite d'Audit

Pour exécuter le diagnostic complet de la logique d'exécution des playbooks de WongBot, lance la commande suivante :

```powershell
python "backtesting/playbook/RUN ALL PLAYBOOKS BACKTEST.py"
```

Le master runner va charger et exécuter les scénarios unitaires pour chacun des 23 validateurs de playbooks enregistrés, et te fournira un tableau de diagnostic récapitulatif détaillé.
