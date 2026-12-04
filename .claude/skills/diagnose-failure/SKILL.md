---
name: diagnose-failure
description: Trouver pourquoi quelque chose ne fonctionne pas dans Africa Atlas (run d'ingestion en échec ou partiel, rejets en hausse, erreur API, lenteur) à partir d'un code ATLAS-XXX-NNN, d'un run_id ou d'un trace_id, puis proposer et tester le correctif.
---

# Diagnostiquer une panne

Objectif : répondre à 4 questions, dans cet ordre — **Quoi ? Où ? Pourquoi ? Que faire ?** — avec des preuves (lignes de log, requêtes, traces), jamais des suppositions.

## 1. Partir de l'indice disponible
| Indice | Première action |
|---|---|
| Code `ATLAS-XXX-NNN` | Lire sa fiche dans `docs/08_OBSERVABILITY.md` §3 (cause probable + action) |
| `run_id` | `SELECT * FROM ingest.run_sources WHERE run_id = :id;` puis top des rejets ci-dessous |
| `trace_id` | Chercher dans les logs JSON (`grep trace_id`) ou Jaeger local / Grafana Tempo |
| Symptôme vague (« ça marche plus ») | `GET /ready` → quel check est KO ? puis derniers runs |

## 2. Requêtes utiles
```sql
-- Derniers runs et leur raison
SELECT id, status, error_code, error_message, started_at, finished_at - started_at AS duree
FROM ingest.runs ORDER BY id DESC LIMIT 10;

-- Raisons de rejet d'un run
SELECT source, reason_code, count(*), min(reason_detail) AS exemple
FROM ingest.rejects WHERE run_id = :id GROUP BY 1,2 ORDER BY 3 DESC;

-- Comparaison avec le run précédent (régression ?)
SELECT source, fetched, created, updated, unchanged, rejected
FROM ingest.run_sources WHERE run_id IN (:id, :id_precedent) ORDER BY source, run_id;

-- Fraîcheur par source
SELECT source, max(fetched_at) FROM core.place_sources GROUP BY 1;
```

## 3. Hypothèses typiques par famille
- **ING-203 (format changé)** : comparer une réponse réelle actuelle à la fixture (`diff`), identifier le champ modifié.
- **ING-204 (bloqué)** : vérifier User-Agent, débit, en-têtes `Retry-After`.
- **DQ-1xx en hausse** : regarder 10 `raw_payload` rejetés ; souvent une nouvelle valeur de tag/classe non mappée.
- **DQ-201 (chute)** : une source a-t-elle renvoyé 0 ou peu d'éléments ? Ne jamais forcer la publication avant d'avoir compris.
- **DB-002 (timeout)** : `EXPLAIN (ANALYZE, BUFFERS)` de la requête issue de la trace ; index manquant ?
- **SYS-999** : stack trace Sentry → créer un code dédié dans le catalogue.

## 4. Reproduire localement
- Rejouer sur une fixture : `uv run atlas ingest --country SN --source <s> --dry-run --fixture <fichier>`.
- Écrire d'abord un **test qui échoue** reproduisant le problème.

## 5. Corriger et prouver
- Correctif minimal → le test passe → suite complète verte.
- Si le cas n'avait pas de code clair : ajouter un code au catalogue (Enum + doc) avec cause + action.
- Si l'alerte n'a pas prévenu assez tôt : proposer une règle d'alerte.

## 6. Rapport final (format)
```
QUOI     : …
OÙ       : source/module/route + run_id/trace_id
POURQUOI : cause racine (preuve : …)
CORRECTIF: fichiers modifiés + test ajouté
À FAIRE  : relancer `gh workflow run ingest.yml -f source=…` / post-mortem si > 1 h d'impact
```
