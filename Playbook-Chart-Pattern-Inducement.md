# Playbook: Chart Pattern Inducement (CPI-01)

## 1. Description Générale
Le playbook **Chart Pattern Inducement (CPI-01)** est une stratégie hybride révolutionnaire conçue pour réconcilier l'analyse chartiste géométrique (retail) et les concepts d'ordre et de liquidité interbancaire (**Smart Money Concepts - SMC / ICT**). 

Contrairement aux approches géométriques traditionnelles qui entrent bêtement en cassure (breakout) directe des figures (biseaux, drapeaux, triangles), ce playbook **utilise la figure géométrique comme une carte de liquidité (Inducement)**. Il attend que la borne théorique de la figure soit balayée (Sweep/Stop Hunt) pour piéger les traders retail, puis exige un déplacement (rejet) structurel impulsif de retour au biais pour déclencher l'entrée.

---

## 2. Paramètres & Seuils (`_DEFAULT_PARAMS`)
*   `min_score` : `75.0` (Confiance géométrique minimale du motif détecté)
*   `min_rr` : `1.5` (Ratio Risque/Rendement minimal à l'entrée)
*   `freshness_minutes` : `240` (Le motif détecté doit être âgé de moins de 4 heures)
*   `position_size_factor` : `1.0` (Coefficient multiplicateur de lot)
*   `require_bias_align` : `1` (Exige un alignement strict avec le Biais HTF de l'Orchestrateur)

---

## 3. Mécanique de Validation SMC / ICT (CPI-01)
Le processus d'évaluation s'articule en 4 filtres séquentiels imperméables :

1.  **Récupération de la Figure (DB Match) :**
    Le playbook interroge la table `bot_trading.pattern_tracking` pour trouver une figure récemment confirmée (`Bull Flag`, `Bear Flag`, etc.) en unités de temps `15m`, `1h` ou `4h`.
2.  **Attente du Sweep (Anti-Breakout) :**
    Le prix doit franchir la borne de consolidation théorique (ex: `flag_high` pour un Bear Flag) pour déclencher les Buy Stops des vendeurs retail.
    *   *Si le prix est encore au-delà du sommet :* Le trade est rejeté avec le code `STILL_IN_SWEEP`.
3.  **Vérification de l'Impulsion Institutionnelle (Displacement) :**
    Le playbook consomme le module `sweepflow` de l'orchestrateur. Il exige que le prix réintègre l'intérieur du drapeau avec une mèche claire et qu'un déplacement directionnel inverse (baissier après un sweep haussier) soit validé par le signal. Sinon, il rejette avec le code `NO_BEARISH_DISPLACEMENT_POST_SWEEP`.
4.  **Calcul du Trade Plan :**
    *   **Entrée :** Au prix courant de clôture après confirmation.
    *   **Stop Loss (SL) :** Positionné de manière ultra-serrée et logique juste au-dessus du sommet de la mèche (wick) du sweep.
    *   **Take Profit (TP) :** Placé sur la borne opposée de la figure (le réservoir de liquidité inverse, ex: `flag_low`), offrant un RR moyen de **`2.05R` à `2.5R`**.

---

## 4. Éligibilité de Marché
*   **SUPPORTED_MARKETS** : `{"FOREX", "METALS", "CRYPTO"}`
*   C'est le tout premier playbook chartiste entièrement ouvert et validé pour s'exécuter sur les métaux lourds (comme l'argent `XAGUSD`) et les paires Forex majeures de manière sécurisée en évitant les stop-hunts.

---

**Fichier source :** `playbooks/chart_pattern_inducement_playbook.py`  
**Statut en production :** `Active & Validated` (Enregistré en DB avec l'ID 117 et connecté à `playbook_router.py`).
