# nginx + ngrok

> Voir aussi : [[Web Interfaces]] · [[Launcher LaunchDash]]

---

## Architecture

```mermaid
graph LR
    EXT[Internet] --> NG[ngrok :8080 → public]
    NG --> NX[nginx :8080]
    NX --> CC[Control Center HTML]
    NX --> API[FastAPI :5051]
    NX --> ST1[Streamlit Console :8501]
    NX --> ST2[Streamlit Dashboard :8502]
    NX --> ST3[Streamlit Cockpit :8503]
```

---

## nginx

### Rôle

Reverse proxy local qui expose toutes les interfaces sur un port unique (`8080`) avec un Control Center HTML en page d'accueil.

### Configuration

- Fichier : `webapp/publish/nginx/nginx.conf`.
- Logs : `logs/nginx/access.log` et `logs/nginx/error.log`.
- Auto-sync de `index.html` (Control Center) au démarrage de `LaunchDash`.

### Routes principales

RouteCible`/webapp/publish/nginx/index.html` (Control Center)`/api/`API FastAPI (port 5051)`/console/`Management Console (port 8501)`/dashboard/`Dashboard (port 8502)`/cockpit/`Cockpit (port 8503)

### Démarrage / arrêt

Géré par `LaunchDash.ps1` :

- `LaunchDash.ps1` → démarre nginx,
- `LaunchDash.ps1 -Stop` → arrête nginx proprement.

---

## ngrok

### Rôle

Tunnel HTTP qui expose nginx (port 8080 local) sur une URL publique pour accès distant.

### Configuration

- Fichier de config : `C:\Users\denie\AppData\Local\ngrok\ngrok.yml`.
- Dashboard ngrok local : <http://localhost:4040>.
- L'URL publique est rotative (free tier) — vérifiable via le dashboard ngrok ou les logs.

### Démarrage / arrêt

```powershell
.\LaunchDash.ps1            # démarre nginx + ngrok
.\LaunchDash.ps1 -NoNgrok   # local uniquement (pas de tunnel public)
.\LaunchDash.ps1 -Stop      # arrête nginx + ngrok
```

### Sécurité

- L'URL ngrok publique permet l'accès aux interfaces — partager **uniquement** avec des personnes de confiance.
- Authentification additionnelle peut être configurée dans `ngrok.yml` (basic auth, IP allowlist).
- Le bridge Gemini reste protégé par son propre secret indépendamment de ngrok.

---

## Vérification de l'état

VérificationCommentnginx tourne`Get-Process nginx -ErrorAction SilentlyContinue`ngrok tourne`Get-Process ngrok -ErrorAction SilentlyContinue`URL publique courante<http://localhost:4040> (dashboard ngrok)nginx config valide`nginx -t`

---

## Invariants respectés

- [[Invariants 03 Securite]] §1 — l'expose web n'altère pas la chaîne décisionnelle (les interfaces sont en lecture, sauf la console qui peut éditer `module_tuning`).
- [[Invariants 11 Collaboration IA]] §8 — pas d'accès aux brokers via les interfaces web.
