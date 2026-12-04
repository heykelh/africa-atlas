# 08 — Observabilité & diagnostic · Africa Atlas

> Objectif : pour **chaque** problème, savoir en moins de 5 minutes **quoi**, **où**, **pourquoi** et **quoi faire**.
> Principe : toute erreur porte un **code de raison stable** (`ATLAS-XXX-NNN`) + un **message clair** + un **`trace_id`**.

---

## 1. Les 4 piliers

| Pilier | Outil (gratuit) | Ce qu'on y trouve |
|---|---|---|
| **Logs** structurés | `structlog` → JSON stdout → Grafana Loki | Chaque événement avec `trace_id`, `code`, contexte |
| **Métriques** | OpenTelemetry → Grafana Mimir (Prometheus) | Latences, taux d'erreur, compteurs d'ingestion, quotas |
| **Traces** | OpenTelemetry → Grafana Tempo (Jaeger en local) | Parcours complet d'une requête ou d'un run (HTTP → DB → source) |
| **Erreurs** | Sentry (free) | Stack traces groupées, release, fréquence |
| + **Uptime** | Better Stack ou UptimeRobot (free) | Sonde externe `/health` toutes les 3 min + page de statut publique |
| + **Données** | Tables `ingest.*` + admin | Pourquoi un enregistrement a été rejeté |

## 2. Format d'erreur unique

### 2.1 Côté API (RFC 9457 Problem Details)

```json
{
  "type": "https://africa-atlas.xxx/errors/ATLAS-RATE-001",
  "title": "Quota de requêtes dépassé",
  "status": 429,
  "code": "ATLAS-RATE-001",
  "detail": "Votre clé aa_live_7Hk2… a atteint 60 requêtes/minute.",
  "hint": "Réessayez dans 23 secondes ou demandez un quota plus élevé.",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "docs": "https://africa-atlas.xxx/docs/errors#ATLAS-RATE-001"
}
```

- `trace_id` aussi renvoyé dans l'en-tête `X-Trace-Id` → l'utilisateur te le donne, tu retrouves tout.
- **Jamais** de stack trace, de requête SQL ou de chemin interne dans la réponse.

### 2.2 Côté code

```python
class AtlasError(Exception):
    code: ErrorCode            # Enum → impossible d'inventer un code non catalogué
    http_status: int
    detail: str                # message humain
    context: dict              # données de diagnostic (loguées, pas renvoyées)

# Handler global : AtlasError → Problem JSON + log structuré + span en erreur + Sentry si severity ≥ error
# Exception inconnue → ATLAS-SYS-999, 500, alerte Sentry immédiate
```

### 2.3 Ligne de log type

```json
{"ts":"2026-12-07T03:21:44Z","level":"error","event":"source_fetch_failed","code":"ATLAS-ING-202",
 "source":"wikivoyage_fr","run_id":142,"url":"https://fr.wikivoyage.org/w/api.php","http_status":503,
 "attempt":5,"trace_id":"4bf9…","git_sha":"a1b2c3d","env":"prod"}
```

Règles : jamais de secrets/clé API/email (filtre `structlog` qui masque `*key*`, `*token*`, `*password*`, `email`) ; niveaux `debug` désactivés en prod.

## 3. Catalogue des codes de raison

> Source de vérité : `src/atlas/core/errors.py` (Enum). Synchronisé vers `ingest.error_catalog` et vers la page `/docs/errors`. Un test échoue si un code n'a pas de cause probable + action.

### CFG — Configuration
| Code | Sévérité | Signification | Cause probable | Action |
|---|---|---|---|---|
| ATLAS-CFG-001 | critical | Config invalide au démarrage | Variable manquante, `DEBUG` en prod | Lire le message (liste des variables), corriger le secret |
| ATLAS-CFG-002 | critical | Migration DB en retard | Déploiement sans `alembic upgrade` | Lancer le job de migration |

### AUTH / RATE — Accès
| Code | HTTP | Signification | Action |
|---|---|---|---|
| ATLAS-AUTH-001 | 401 | Clé absente ou invalide | Vérifier l'en-tête `X-API-Key` |
| ATLAS-AUTH-002 | 401 | Clé révoquée ou expirée | Générer une nouvelle clé |
| ATLAS-AUTH-003 | 403 | Accès admin refusé (JWT Access invalide) | Se reconnecter via Cloudflare Access |
| ATLAS-RATE-001 | 429 | Quota/minute dépassé | Attendre `Retry-After` |
| ATLAS-RATE-002 | 429 | Trop de contributions depuis cette IP | Attendre 1 h |
| ATLAS-RATE-003 | 429 | Quota/jour dépassé | Attendre minuit UTC / demander hausse |

### VAL — Validation
| Code | HTTP | Signification | Action |
|---|---|---|---|
| ATLAS-VAL-001 | 422 | Paramètre invalide (détail par champ dans `errors[]`) | Corriger la requête |
| ATLAS-VAL-002 | 413 | Corps trop volumineux | Réduire |
| ATLAS-VAL-003 | 404 | Ressource inexistante ou non publiée | Vérifier l'id/slug |

### DB / CACHE — Infrastructure
| Code | Signification | Cause probable | Action |
|---|---|---|---|
| ATLAS-DB-001 | Connexion DB impossible | Base en pause (free tier), identifiants tournés, réseau | Vérifier statut fournisseur, secret, `/ready` |
| ATLAS-DB-002 | Requête > timeout | Index manquant, requête trop large | Trace → `EXPLAIN ANALYZE`, ajouter index |
| ATLAS-DB-003 | Pool de connexions saturé | Pic de trafic, fuite de session | Métrique `db_pool_in_use`, augmenter pool / corriger |
| ATLAS-CACHE-001 | Redis indisponible | Upstash KO / quota | Mode dégradé : rate limit en mémoire locale + alerte |

### ING — Ingestion
| Code | Signification | Cause probable | Action |
|---|---|---|---|
| ATLAS-ING-001 | Run ignoré, un autre tourne déjà | Double déclenchement | Rien, ou vérifier un run bloqué > 1 h |
| ATLAS-ING-002 | Run bloqué (> 60 min) | Source lente, boucle | Tuer, regarder la trace, reprendre au checkpoint |
| ATLAS-ING-201 | Timeout source | Source lente / surchargée | Retries auto ; si persistant, réduire la taille des pages |
| ATLAS-ING-202 | Source en erreur HTTP 5xx après 5 essais | Panne de la source | Attendre, relancer la source seule |
| ATLAS-ING-203 | **Format de la source a changé** | Modèle Wikivoyage / requête SPARQL / tags OSM modifiés | Mettre à jour l'adaptateur + la fixture de contrat |
| ATLAS-ING-204 | Bloqué par la source (403/429) | User-Agent absent, trop de requêtes | Vérifier `HTTP_USER_AGENT`, réduire le débit |
| ATLAS-ING-205 | Checksum du fichier OSM invalide | Téléchargement corrompu | Relancer ; si persistant, autre miroir |
| ATLAS-ING-206 | Réponse trop volumineuse | Requête trop large | Paginer |
| ATLAS-ING-301 | Échec d'écriture en base | Contrainte violée, migration manquante | Lire `error_message`, corriger mapping |

### DQ — Qualité des données (voir aussi `05_BACKEND_SCHEMA.md` §11)
| Code | Signification | Action |
|---|---|---|
| ATLAS-DQ-101 | Nom vide ou > 200 caractères | Vérifier le champ libellé de la source |
| ATLAS-DQ-102 | Catégorie non mappable | Compléter la correspondance dans `seeds/taxonomy.yaml` |
| ATLAS-DQ-103 | Licence inconnue ou incompatible (NC/ND…) | Normal si contenu non libre ; sinon ajouter la licence à la liste autorisée après vérification |
| ATLAS-DQ-104 | Coordonnées hors du pays | Souvent une erreur dans la source ; corriger en amont (OSM/Wikidata) si possible |
| ATLAS-DQ-105 | Coordonnées (0,0) ou invalides | Idem |
| ATLAS-DQ-106 | URL de site non http(s) (champ ignoré) | Rien |
| ATLAS-DQ-107 | Aucun texte FR ni EN → reste brouillon | Enrichissement LLM ou contribution |
| ATLAS-DQ-108 | Doublon probable non résolu → revue | Fusionner dans l'admin |
| ATLAS-DQ-109 | HTML/script résiduel après assainissement | Vérifier l'adaptateur ; possible tentative d'injection |
| ATLAS-DQ-201 | Chute anormale du nb de lieux (> 10 %) — **publication suspendue** | Vérifier la source responsable avant de forcer |
| ATLAS-DQ-202 | Taux de rejet d'une source > 10 % | Analyser le top des raisons |
| ATLAS-DQ-203 | Donnée périmée (> 14 j sans run réussi) | Vérifier le cron / les sources |

### LLM — Enrichissement
| Code | Signification | Action |
|---|---|---|
| ATLAS-LLM-001 | Fournisseur LLM indisponible / quota | Le run continue sans enrichissement ; relancer plus tard |
| ATLAS-LLM-002 | Sortie invalide (schéma, longueur, langue, URL inventée) | Texte source conservé ; si fréquent, revoir le prompt |
| ATLAS-LLM-003 | Suspicion d'injection de prompt détectée | Mise en revue humaine du lieu |

### CONTRIB / MOD — Contributions
| Code | Signification | Action |
|---|---|---|
| ATLAS-CONTRIB-001 | Captcha invalide | Recharger la page |
| ATLAS-CONTRIB-002 | Email non confirmé sous 48 h | Contribution expirée |
| ATLAS-CONTRIB-003 | Lien média non autorisé | Utiliser YouTube/Instagram/TikTok |
| ATLAS-MOD-001…005 | Rejet modération : spam / hors sujet / doublon / licence / contenu inapproprié | — |

### SEC / SYS
| Code | Signification | Action |
|---|---|---|
| ATLAS-SEC-301 | URL sortante bloquée (SSRF guard) | Normal si attaque ; sinon ajouter l'hôte à la liste blanche **après revue** |
| ATLAS-SEC-302 | Usage anormal d'une clé API | Vérifier, révoquer si besoin |
| ATLAS-SYS-999 | Erreur inattendue | Sentry → stack trace → corriger + créer un code dédié |

## 4. Métriques clés (noms OpenTelemetry)

| Métrique | Type | Labels |
|---|---|---|
| `http.server.request.duration` | histogramme | route, method, status |
| `atlas.api.errors` | compteur | code |
| `atlas.api.key.requests` | compteur | key_prefix |
| `atlas.ingest.run.duration` | histogramme | status |
| `atlas.ingest.records` | compteur | source, outcome (created/updated/unchanged/rejected) |
| `atlas.ingest.rejects` | compteur | source, reason_code |
| `atlas.ingest.last_success_timestamp` | jauge | source |
| `atlas.places.published` | jauge | country |
| `atlas.quality.score_avg` | jauge | country |
| `atlas.llm.calls` / `atlas.llm.failures` | compteurs | model, code |
| `db.client.connections.usage` | jauge | state |

## 5. Alertes (Grafana Alerting → Discord/email)

| Alerte | Condition | Sévérité |
|---|---|---|
| API down | Sonde externe KO 2 fois de suite | P1 |
| Taux de 5xx | > 2 % sur 5 min | P1 |
| Latence | p95 > 800 ms sur 10 min | P2 |
| Run d'ingestion échoué / partial | statut ≠ succeeded | P2 |
| Données périmées | `now - last_success_timestamp` > 14 j | P2 |
| Rejets | > 10 % pour une source | P3 |
| Chute des lieux publiés | ATLAS-DQ-201 | P2 |
| Pic de 401/429 | × 10 vs moyenne horaire | P3 (possible attaque) |
| Usage anormal clé | ATLAS-SEC-302 | P2 |
| Sauvegarde | Dump hebdo absent / test de restauration KO | P2 |

**Chaque alerte contient** : code, phrase en clair, valeur observée vs seuil, lien direct (run admin, dashboard, trace), lien vers le runbook.

## 6. Tableaux de bord Grafana

1. **API** : RPS, p50/p95/p99, erreurs par code, top clés, cache hit Cloudflare.
2. **Ingestion** : statut des 10 derniers runs par source, enregistrements par issue, top 10 raisons de rejet, fraîcheur par source.
3. **Qualité** : lieux publiés, score moyen, % FR/EN/image, évolution hebdo.
4. **Infra** : pool DB, Redis, mémoire/CPU conteneur, démarrages à froid.

## 7. Health checks

- `GET /health` → 200 si le processus vit (aucune dépendance) — pour l'orchestrateur.
- `GET /ready` → vérifie DB (`SELECT 1` < 500 ms), Redis, version de migration ; renvoie le détail :
```json
{"status":"degraded","checks":{"db":{"ok":true,"ms":12},"redis":{"ok":false,"code":"ATLAS-CACHE-001"},"migrations":{"ok":true,"head":"0007"}}}
```

## 8. Modèle de post-mortem (`docs/postmortems/AAAA-MM-JJ-titre.md`)

```
## Résumé (2 lignes)
## Impact (durée, utilisateurs, données)
## Chronologie (UTC)
## Cause racine (5 pourquoi)
## Codes d'erreur observés + trace_id représentatifs
## Ce qui a bien marché / mal marché
## Actions (propriétaire, échéance) — dont : test de non-régression, alerte manquante, code d'erreur à créer
```
