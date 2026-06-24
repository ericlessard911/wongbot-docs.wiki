# Sentinel Essence Testing Methodology (Tests d'Essence)

## 1. Philosophie & Principes Directeurs
L'audit statique (recherche de KeyErrors, validation de syntaxe) ou l'injection de données aléatoires ne permettent pas de valider la santé d'un module d'analyse technique SMC/ICT. 

La **Méthodologie de Test d'Essence (Deterministic Scenario Testing)** repose sur une approche de cause à effet stricte :
1.  **Génération de Modèles Idéaux (Le "X") :** Nous créons des courbes de prix synthétiques (OHLCV) modélisant des structures de marché pures et théoriques (ex: une impulsion verticale haussière, un range d'accumulation, ou un retournement de tendance complet).
2.  **Exécution sans Filtre de Bruit :** On bypass temporairement les verrous de production qui dépendent d'états externes dynamiques (comme le `MoodManager` ou les cooldowns temporels).
3.  **Comparaison avec la Vérité Théorique (Le "C" Attendu) :** La sentinelle doit obligatoirement identifier la structure et émettre un signal directionnel adéquat avec une confiance supérieure au seuil configuré. Si elle renvoie un statut vide ou d'erreur, sa logique d'interprétation mathématique est considérée comme défaillante.

---

## 2. Le Framework d'Exécution (`SENTINEL_BACKTEST_FRAMEWORK.py`)
Toutes les sentinelles sont évaluées via le script de coordination centralisé : **`backtesting/sentinelles/run_all_sentinels.py`**.

Le framework s'articule autour de 3 composants :
*   **`SyntheticFactory` :** Générateur de vagues de prix (bullish, bearish, range, spikes).
*   **`SentinelBacktestConfig` :** Dataclass unifiée qui associe la classe de la sentinelle, son nom, et les résultats directionnels attendus pour chaque régime.
*   **`_run_sentinel` (Le Harnais) :** Instancie dynamiquement la sentinelle et injecte les paramètres d'outrepassement (ex: `"mood_enabled": False`, `"use_guardian": False`) pour évaluer la sentinelle dans des conditions d'isolation parfaites.

---

## 3. Exemple Clinique : Le Test d'ADX (`adx_sentinel.py`)
Pendant la session du **23 Juin 2026**, le validateur d'ADX a révélé un crash de type `TypeError: 'str' object does not support item assignment` provoqué par un conflit de variable d'instance (`self.state` de la classe mère qui écrasait le dictionnaire de session d'ADX).

### Le Test d'Essence d'ADX :
*   **Le Dataset "X" :** Une hausse parabolique de 120 bougies (trend haussier ultra-fort).
*   **L'Exécution :** La sentinelle isole sa session sous `self.trend_state` et calcule l'ATR.
*   **Le Verdict "C" :** La sentinelle a retourné `status: "ok"`, `direction: "bullish"`, `phase: "EXPANSION"` et `confidence: 0.96` sur l'expansion de tendance, validant son essence mathématique de manière incontestable.

---

## 4. Maintenance & Exécution de la Suite
Pour relancer l'évaluation complète de l'essence de l'ensemble des sentinelles et s'assurer qu'aucune régression logique n'a été introduite lors d'un refactoring, exécuter la commande suivante :

```powershell
python backtesting/sentinelles/run_all_sentinels.py
```

Le script affichera un tableau de synthèse complet détaillant le ratio `PASS/FAIL` par sentinelle et l'exactitude des directions repérées.
