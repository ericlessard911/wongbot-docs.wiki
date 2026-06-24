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

---

## 5. Le Portail Automatisé de Synchronisation (Test de Registre)
Pour éradiquer définitivement les erreurs de désynchronisation de registres (ex: une sentinelle présente sur disque mais oubliée dans un des orchestrateurs), un test de synchronisation automatisé a été mis en place : **`tests/test_sentinel_registry_sync.py`**.

### Fonctionnement du Test de Garde :
1.  **Scan Physique du Disque :** Le test liste dynamiquement tous les fichiers `*_sentinel.py` présents dans le répertoire `sentinels/` (en excluant automatiquement les utilitaires de base ou les shims).
2.  **Analyse des Registres :**
    *   Il lit la liste locale `sentinel_modules` de l'orchestrateur de test (`sentinels/sentinel_orchestrator.py`) via une analyse AST (Abstract Syntax Tree).
    *   Il importe la configuration de production `TIER3_MODULE_PATHS` et `FLOW_ORDER` de l'orchestrateur temps réel (`manager/sentinels_orchestrator.py`).
3.  **Vérification de Cohérence :** Le test échoue bruyamment à la moindre asymétrie. Par exemple, si une sentinelle existe physiquement mais est absente d'un des orchestrateurs (comme c'était le cas pour `adx_sentinel` et `momentum_flow_engine` qui restaient dormants en production), le test bloque le pipeline avec une alerte rouge explicite.

### Commande d'Exécution du Test de Synchronisation :
```powershell
python tests/test_sentinel_registry_sync.py
```
