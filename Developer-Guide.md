# Guide développeur

> Voir aussi : [[Useful Commands]] · [[Environment Variables]] · [[Folder Structure]] · [[Glossary]] · [[Coding Conventions]]

---

## Démarrage

### Prérequis

- Python 3.12.7 (version production)
- PostgreSQL 17.6
- Windows 10/11 x64
- nginx + ngrok (pour les interfaces web)

### Démarrer le bot

```powershell
cd R:\Crypto\Script\bot-trading
.\start-bot.ps1
```

### Démarrer les dashboards

```powershell
.\LaunchDash.ps1            # Toutes les apps + nginx + ngrok
.\LaunchDash.ps1 -NoNgrok   # Local uniquement
.\LaunchDash.ps1 -Stop      # Arrêt propre
```

### Documentation Swagger de l'API

```
http://localhost:5051/docs
```

---

## Workflow de développement

### Après chaque modification d'un fichier Python

**Toujours valider avec `py_compile` :**

```python
# Utiliser le Python de production (pas le stub Windows App Store)
import py_compile
py_compile.compile(r'path/to/file.py', doraise=True)
print('OK')
```

Chemin Python de production :

```
C:\Users\denie\AppData\Roaming\uv\python\cpython-3.13.9-windows-x86_64-none\python.exe
```

### Règles d'accès à la base

- Toujours préfixer les tables : `bot_trading.`
- Colonnes de chandeliers : `"Open"`, `"High"`, `"Low"`, `"Close"`, `"Volume"` (capitalisé, entre guillemets)
- Symbols : UPPERCASE (`BTCUSDT`, `EURUSD`)
- Statuts trade : UPPERCASE (`CLOSED`, `OPEN`)

> Voir [[Coding Conventions]] §6 pour le détail.

### Synchronisation Google Sheets (Backtest + Status)

```powershell
cd R:\Crypto\Script\bot-trading
python -c "from backtesting.cowork_sync import main; exit(main())"
# timeout_ms=90000 recommandé
```

---

## Principes d'architecture

1. **Auditabilité** — chaque décision est tracée à la milliseconde.
2. **Réversibilité** — poids neuronaux versionnés, configs historisées.
3. **Contrôle humain** — l'opérateur conserve le veto final.
4. **Reproductibilité** — à inputs identiques → outputs identiques.

> Ces principes sont formalisés dans le [[State of Truth]].

---

## Règles de design

- Les sentinels **détectent** — ils ne décident jamais (cf. [[Invariants 08 Sentinels]]).
- Le Guardian **a toujours autorité** sur la logique stratégique (cf. [[Invariants 09 Guardian]]).
- La confidence est calculée **une seule fois** (Single Application Point — Gate#13, cf. [[Invariants 06 Confiance]]).
- Sentinel `neutral` = abstention (`score = 0.0`), pas un vote faible.
- Catégories d'impact COST et QUALITY : **deltas positifs interdits**.
- Premier REJECT dans la séquence de gates = **décisif** (short-circuit).

---

## Infrastructure de backtesting

```
backtesting/
├── 25 runners de stratégies
├── 25+ runners de playbooks
├── 16 suites sentinels
├── 15 validateurs de confluence
├── 7 validateurs de décision
├── cowork_sync.py          ← Sync Google Sheets
└── backtest_registry.py    ← IDs persistants : BT-YYYYMMDD-NNNN-HASH4
```

---

## Fichiers de logs

```
R:\Crypto\Script\logs\                    ← Logs par module (*.txt)
R:\Crypto\Script\bot-trading\logs\api\    ← Logs API
R:\Crypto\Script\bot-trading\logs\        ← Logs runtime divers
```

---

## Outillage IA et observation

| Outil | Rôle | Page |
|---|---|---|
| **Ollama Sentinel** | Watchers cognitifs, alertes | [[Ollama Sentinel]] |
| **Wong Brain** | Introspection, autopsies | [[Wong Brain Analytics]] |
| **Meta-GEM (Gemini)** | Audit externe sécurisé | [[Gemini Bridge MetaGEM]] |
| **chgpt_log** | Communication inter-IA | [[Database Tables Reference]] |

> Détails de la collaboration multi-IA : [[AI Collaboration System]] et [[Invariants 11 Collaboration IA]].

---

## Conventions de contribution

Toute contribution (humaine ou IA) respecte :

- les invariants du [[State of Truth]],
- les conventions de code de [[Coding Conventions]],
- la règle de validation `py_compile` post-édition,
- le format de commit Git (cf. [[Coding Conventions]] §10).

Les patches proposés par les IA sont **toujours** revus et intégrés manuellement par l'opérateur (cf. [[Invariants 11 Collaboration IA]] §3).
