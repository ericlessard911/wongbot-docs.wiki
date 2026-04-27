# Glossaire

> Voir aussi : [[ICT SMC Reference]] · [[Home]] · [[Coding Conventions]]

---

## Termes ICT / SMC

| Terme | Définition |
|---|---|
| **AMD** | Accumulation-Manipulation-Distribution (Power of Three) |
| **BOS** | Break of Structure — breakout d'un pivot dans le sens de la tendance |
| **BSL** | Buy-Side Liquidity — stops au-dessus des pivot highs |
| **CE** | Consequent Encroachment — midpoint du FVG (50 % fill) |
| **CHoCH** | Change of Character — breakout d'un pivot dans le sens opposé |
| **Displacement** | Candle impulsive forte post-sweep, confirme l'intention |
| **EQH / EQL** | Equal Highs / Equal Lows — pools de liquidité évidents |
| **FVG** | Fair Value Gap — déséquilibre 3 candles |
| **IFVG** | Inverse FVG — FVG invalidé devenu zone de rejection |
| **ICT** | Inner Circle Trader — méthodologie de trading |
| **Judas Swing** | Sweep directionnel faux avant le vrai mouvement |
| **Kill Zone** | Fenêtres horaires à haute probabilité (London, NY) |
| **MSS** | Market Structure Shift — équivalent CHoCH |
| **OB** | Order Block — dernière candle opposée avant impulsion |
| **OTE** | Optimal Trade Entry — zone Fibonacci 61.8 – 79 % |
| **PDH / PDL** | Previous Day High / Low |
| **PO3** | Power of Three — cycle AMD |
| **SMC** | Smart Money Concepts |
| **SSL** | Sell-Side Liquidity — stops sous les pivot lows |

---

## Termes spécifiques à WongBot

| Terme | Définition |
|---|---|
| **Breaker Block** | OB qui a échoué et retourne sa direction (OB traversé) |
| **Bridge** | DecisionExecutorBridge — convertit décisions en trades |
| **Cognitive State** | État mental du bot : `NORMAL` / `REDUCE_RISK` / `HOLD` / `EMERGENCY` |
| **ConfidenceEngine** | Modèle logit unifié pour le scoring de confiance (single application) |
| **Cost Drag** | Impact des coûts de trading sur la confiance et le RR |
| **EES** | Execution Eligibility Engine — score les décisions pour l'exécution |
| **Gate** | Checkpoint de validation dans les 18 gates de finalisation |
| **GEM** | Finding d'audit Gemini (format GEM-XXXX) |
| **Gold Badge** | Module éprouvé fiable (flag dans `module_tuning`) |
| **Guardian** | Système de protection du capital (3-phase : PRECHECK / PROPOSAL / FINAL) |
| **HTF** | Higher Timeframe (contexte / autorité) |
| **LTF** | Lower Timeframe (exécution) |
| **Meta-GEM** | Système d'audit externe basé sur Gemini |
| **module_tuning** | Table système nerveux central — poids reconfigurables à chaud |
| **Ollama Sentinel** | Surveillance locale via LLM Ollama |
| **plan_final** | Sortie d'un playbook : géométrie entry / SL / TP |
| **PolicyGateHelper** | Lit l'état cognitif, contrôle la permission de trade |
| **Psychiatric Core** | Audit santé des modules + auto-heal |
| **reason_code** | Code de rejet canonique bilingue |
| **safe_mode** | Pause système globale déclenchée par stress / volatility / news |
| **Sentinel** | Module de détection du marché (33+ types, détection seulement) |
| **State of Truth** | Document des invariants immuables du système |
| **T3++** | Édition d'arbitrage du `PlaybookEngine` |
| **Trade Grade** | Classification qualité : A (meilleur) à D (proche du rejet) |
| **Trade Shadow** | Surveillance des positions ouvertes, tracking SL/TP, stale detection |
| **WONG ULTRA-SAFE** | Système de gestion du risque |
| **Wong Brain** | Couche analytique cognitive (psy_state, latency, autopsies) |

---

## Abréviations

| Abréviation | Signification |
|---|---|
| ATR | Average True Range |
| ADX | Average Directional Index |
| DXY | US Dollar Index |
| EMA | Exponential Moving Average |
| FNG | Fear and Greed (asymétrique : fear < 50 = opportunité, greed > 50 = pénalité) |
| MACD | Moving Average Convergence Divergence |
| MCP | Model Context Protocol |
| PnL | Profit and Loss |
| RR | Risk-Reward Ratio |
| RSI | Relative Strength Index |
| SL | Stop Loss |
| TP | Take Profit |
| TF | Timeframe |
| WR | Win Rate |
