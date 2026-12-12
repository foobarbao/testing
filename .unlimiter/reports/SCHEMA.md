# Schéma des rapports : `unlimiter.report/v1`

Un rapport par session de travail, dans `.unlimiter/reports/AAAA-MM-JJ_HHMM_<slug>.json`, plus une ligne en tête de `INDEX.md`. Règle : ne jamais inventer un chiffre, mettre `null` si inconnu (le runner complète coûts et tokens).

| Champ | Type | Description |
| --- | --- | --- |
| `schema` | string | Toujours `"unlimiter.report/v1"`. |
| `repo` | string | Nom du dépôt (`"testing"`). |
| `agent` | string | Agent auteur du rapport (`"orchestrateur"`). |
| `date_debut` | string | Début de session, ISO 8601. |
| `date_fin` | string | Fin de session, ISO 8601. |
| `declencheur` | string | `superintendant`, `alexis` ou `autre`. |
| `consigne` | string | Texte de la demande reçue. |
| `statut` | string | `termine`, `partiel`, `bloque` ou `echec`. |
| `resume` | string | 2-3 phrases. |
| `actions` | array | Objets `{type, description, fichiers}` ; `type` ∈ `code`, `doc`, `agent`, `config`, `test`, `analyse` ; `fichiers` : liste de chemins. |
| `agents_utilises` | array | Objets `{agent, modele, role}` ; vide si aucune délégation. |
| `modeles` | array | Objets `{modele, tokens_entree, tokens_sortie, cout_usd}` ; nombres ou `null`. |
| `cout_total_usd` | number\|null | Coût total de la session. |
| `duree_minutes` | number\|null | Durée de la session. |
| `tests` | object | `{resultat, details}` ; `resultat` ∈ `ok`, `ko`, `non_lance`. |
| `branche` | string\|null | Branche de travail si connue. |
| `pr` | string\|null | URL ou numéro de la PR si connu. |
| `commits` | array | Hashes ou messages des commits si connus. |
| `pour_le_superintendant` | object | `{questions, blocages, decisions_alexis}`, chacun une liste de textes. |
| `prochaines_actions` | array | Actions proposées pour la suite (textes). |

## Gabarit

```json
{"schema": "unlimiter.report/v1", "repo": "testing", "agent": "orchestrateur", "date_debut": "", "date_fin": "", "declencheur": "superintendant", "consigne": "", "statut": "termine", "resume": "", "actions": [{"type": "analyse", "description": "", "fichiers": []}], "agents_utilises": [], "modeles": [{"modele": "", "tokens_entree": null, "tokens_sortie": null, "cout_usd": null}], "cout_total_usd": null, "duree_minutes": null, "tests": {"resultat": "non_lance", "details": ""}, "branche": null, "pr": null, "commits": [], "pour_le_superintendant": {"questions": [], "blocages": [], "decisions_alexis": []}, "prochaines_actions": []}
```
