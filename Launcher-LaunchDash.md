# Lanceur — LaunchDash.ps1

> **Fichier** : `R:\Crypto\Script\bot-trading\LaunchDash.ps1`\
> Voir aussi : [[Web Interfaces]] · [[Nginx Ngrok]] · [[Stack Technique]]

---

## Usage

```powershell
.\LaunchDash.ps1            # Démarre tout (4 apps + nginx + ngrok)
.\LaunchDash.ps1 -Stop      # Stoppe tout proprement
.\LaunchDash.ps1 -NoNgrok   # Local uniquement (sans tunnel public)
.\LaunchDash.ps1 -ApiOnly   # Serveur API seulement
```

---

## Séquence de démarrage (4 étapes)

ÉtapeAction\**[1/4\] Apps**4 fenêtres PowerShell (API, Console, Dashboard, Cockpit)**\[2/4\] Ports**Attend que chaque port réponde (timeout 40s)**\[3/4\] nginx**Démarre / reload la config personnalisée + auto-sync index.html\**[4/4\] ngrok**Tunnel HTTP :8080 + dashboard <http://localhost:4040>

---

## Séquence d'arrêt (`-Stop`)

ÉtapeAction**PRE-CHECK**Statut de chaque port**STEP 1**`taskkill /T /F` sur les 4 fenêtres PS WongBot**STEP 2**Cleanup des processus Python orphelins**STEP 3**Kill nginx + ngrok**POST-CHECK**Vérifie que les ports sont libérés

---

## Titres des fenêtres PowerShell

```
WongBot | API Server    | :5051 | PID xxxxx
WongBot | Mgmt Console  | :8501 | PID xxxxx
WongBot | Dashboard     | :8502 | PID xxxxx
WongBot | Cockpit       | :8503 | PID xxxxx
```

---

## Démarrage du bot lui-même

Le bot trading (la boucle `realtime_loop`) est démarré séparément :

```powershell
.\start-bot.ps1
```

Ce script :

1. Nettoie les `__pycache__` (force un cold start propre).
2. Vérifie l'absence de processus bot existant (`wongbot.lock` + check PID).
3. Lance `python watcher.py` qui appelle `manager/realtime_loop.py`.

---

## Démarrage de Ollama Sentinel

Ollama Sentinel tourne en service Windows via `nssm` :

```powershell
nssm start OllamaSentinel
nssm restart OllamaSentinel
nssm stop OllamaSentinel
```

> Détails : [[Ollama Sentinel]].

---

## Logs

Les fenêtres PowerShell affichent les logs en direct. Les logs sont aussi écrits dans :

- `R:\Crypto\Script\logs\*.txt` pour chaque module du bot,
- `R:\Crypto\Script\bot-trading\logs\api\api_server.log` pour l'API.
