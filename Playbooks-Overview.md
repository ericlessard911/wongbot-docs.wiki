# Playbooks — Vue d'ensemble

> **Dossier** : `playbooks/`\
> Voir aussi : [[Playbooks Catalog]] · [[PlaybookEngine T3]] · [[Strategies Catalog]] · [[Invariants 07 Playbooks]]

---

## Rôle

Un **playbook** est une logique décisionnelle pure qui transforme un contexte de marché en plan de trade structuré.

Un playbook reçoit :

- les sorties des sentinels,
- la market structure courante,
- la confluence calculée,
- le biais HTF,
- les paramètres `module_tuning`.

Un playbook produit :

- une `direction` (`bullish` / `bearish`),
- une `entry_price`,
- un `stop_loss`,
- un `take_profit`,
- un `confidence_modifier`,
- un `context` (métadonnées pour audit).

> Un playbook **ne décide pas** d'exécuter — il propose un plan. La décision finale appartient au Guardian (cf. [[Invariants 07 Playbooks]] §1).

---

## Contrat de sortie standard

```python
{
    "status": "confirmed" | "partial" | "rejected" | "inactive",
    "direction": "bullish" | "bearish",
    "entry_price": float,
    "stop_loss": float,
    "take_profit": float,
    "tp2_price": Optional[float],
    "confidence_modifier": float,  # ajustement de confiance proposé
    "playbook_id": str,
    "playbook_signature": str,
    "context": dict,
}
```

> Aucun champ ne peut être omis dans un playbook `confirmed` (cf. [[Invariants 07 Playbooks]] §2).

---

## Pas d'effets de bord

Un playbook est une fonction **pure** :

- ne lit jamais la base directement,
- n'écrit jamais en base,
- ne modifie pas les sentinels,
- ne modifie pas la structure,
- ne modifie pas la confluence.

Toutes les données nécessaires sont fournies dans le contexte d'appel. Les playbooks sont déterministes à inputs identiques.

---

## Sélection : T3++

Quand plusieurs playbooks proposent un plan candidat, l'arbitrage est confié au **PlaybookEngine T3++** :

```mermaid
graph TD
    P1[playbook A] --> PE[PlaybookEngine T3++]
    P2[playbook B] --> PE
    P3[playbook C] --> PE
    PE -->|select best| W[Winner]
    PE -->|losers| LOG[(audit trail)]
```

Détails du moteur d'arbitrage : [[PlaybookEngine T3]].

---

## Catalog

L'inventaire complet des playbooks disponibles est dans [[Playbooks Catalog]].

---

## Invariants respectés

- [[Invariants 07 Playbooks]] §1 — logique décisionnelle, pas de structure ni de signaux.
- [[Invariants 07 Playbooks]] §3 — pas d'effets de bord (fonction pure).
- [[Invariants 07 Playbooks]] §4 — pas de bypass Guardian.
- [[Invariants 07 Playbooks]] §6 — dépendances structurelles obligatoires.
