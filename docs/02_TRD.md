# 02 — TRD · Africa Atlas

> **Technical Requirements Document** — architecture, stack, contraintes, choix justifiés.

---

## 1. Principes d'architecture

1. **Monolithe modulaire** d'abord (un repo, un package Python, des modules bien séparés). Pas de microservices tant qu'il n'y en a pas besoin.
2. **12-Factor App** : configuration par variables d'environnement, processus sans état, logs sur stdout.
3. **Tout est conteneurisé** (Docker) → déployable sur n'importe quel cloud (Cloud Run, Render, Scaleway, AWS ECS, un VPS).
4. **Standards ouverts uniquement** : PostgreSQL + PostGIS, stockage S3-compatible, OpenTelemetry, OpenAPI 3.1. Aucun verrou fournisseur.
5. **Secure by default** : deny-by-default, moindre privilège, validation stricte en entrée et en sortie.
6. **Observable by default** : chaque requête et chaque run d'ingestion est traçable, chaque erreur a un code.
7. **Provenance d'abord** : aucune donnée sans source, licence et date de collecte.

## 2. Vue d'ensemble

```
                     ┌──────────────────────── Cloudflare (DNS, TLS, WAF, rate limit, cache) ─────────────────────┐
                     │                                                                                             │
 Devs / Afrika ──────►  api.africa-atlas.xxx  ──►  [API FastAPI]  ──read-only──►  ┌──────────────────────────┐   │
 Odyssey             │                                │                          │ PostgreSQL 16 + PostGIS  │   │
                     │  admin.africa-atlas.xxx ──►  [Admin (FastAPI+HTMX)] ──rw─► │  schémas : core, ingest, │   │
 Admin ──(Cloudflare Access / SSO)──────────────────►    │                       │  contrib, auth, audit    │   │
                     │  www.africa-atlas.xxx ──►  [Site statique SEO] (build depuis l'API)   └──────────────────────────┘   │
                     └─────────────────────────────────────────────────────────────────────────────────────────────┘
                                                                                    ▲
 GitHub Actions (cron hebdo) ──► [Workers d'ingestion] ──── écrit (rôle atlas_ingest) ┘
                                     │  Wikidata SPARQL · Geofabrik OSM · Wikivoyage API · Commons API
                                     └─► [Enrichissement LLM optionnel] (Ollama local ou Claude Haiku)

 Télémétrie : OpenTelemetry ─► Grafana Cloud (free) · erreurs ─► Sentry (free) · uptime ─► Better Stack / UptimeRobot (free)
```

## 3. Stack technique

| Couche | Choix | Pourquoi | Alternative de migration |
|---|---|---|---|
| Langage | Python 3.12 | Écosystème data, ton expertise | — |
| Gestion deps | `uv` + `pyproject.toml` + lockfile | Rapide, reproductible | Poetry |
| API | FastAPI + Pydantic v2 | Validation stricte, OpenAPI auto | Litestar |
| ORM / SQL | SQLAlchemy 2 (async) + Alembic | Migrations versionnées | — |
| Base | PostgreSQL 16 + PostGIS 3 | Géo natif, standard | Toute offre Postgres managée |
| Recherche texte | Postgres `tsvector` + `pg_trgm` + `unaccent` | Pas de service en plus | Meilisearch (V2) |
| Cache / rate limit | Redis (Upstash free) | Compteurs partagés multi-instances | Valkey, Redis managé |
| Ingestion OSM | Extrait Geofabrik `senegal-and-gambia-latest.osm.pbf` + `pyosmium` | Évite de surcharger Overpass | Overpass pour petits deltas |
| Client HTTP | `httpx` + `tenacity` (retries exponentiels) | Async, timeouts | — |
| Nettoyage HTML | `nh3` | Sanitizer sûr (Rust) | bleach |
| Orchestration | GitHub Actions cron (MVP) | Gratuit | Prefect / Dagster (V2) |
| LLM | Ollama local (gratuit) ou Claude Haiku (quelques €) | Interchangeable via interface | Tout LLM |
| Admin UI | Jinja2 + HTMX + Pico.css | Pas de SPA = surface d'attaque réduite | — |
| Site public | Astro (SSG) | SEO, 0 JS par défaut | Next.js SSG |
| Docs API | Scalar (OpenAPI 3.1) | Belle doc interactive | Redoc |
| Conteneur | Docker multi-stage, image distroless/slim, user non-root | Sécurité + portabilité | — |
| Hébergement API | Google Cloud Run (free tier) ou Render | Scale-to-zero | Scaleway, Fly, VPS |
| Base managée | Neon ou Supabase (free, PostGIS dispo) | Gratuit | RDS, Scaleway DB |
| Stockage objets | Cloudflare R2 (free 10 Go) — seulement pour exports/dumps | S3-compatible | S3, MinIO |
| Observabilité | OpenTelemetry + structlog JSON + Sentry + Grafana Cloud | Standards | Tout backend OTLP |
| CDN / WAF | Cloudflare free | TLS, WAF, cache, Turnstile, Access | — |

## 4. Modules du code

```
africa-atlas/
├── CLAUDE.md
├── pyproject.toml / uv.lock
├── docker/              Dockerfile.api, Dockerfile.worker, compose.yaml
├── migrations/          Alembic
├── src/atlas/
│   ├── core/            config (pydantic-settings), logging, telemetry, errors (codes), security
│   ├── domain/          modèles métier purs (Place, City, Media…), règles de qualité
│   ├── db/              modèles SQLAlchemy, repositories, sessions (rôles distincts)
│   ├── ingest/
│   │   ├── sources/     wikidata.py, osm.py, wikivoyage.py, commons.py  (1 adaptateur = 1 interface)
│   │   ├── normalize/   mapping vers le domaine, nettoyage, validation
│   │   ├── match/       dédoublonnage (QID, distance, similarité de nom)
│   │   ├── enrich/      interface LLM + prompts versionnés + validation de sortie
│   │   └── runner.py    orchestration d'un run, enregistrement des stats/rejets
│   ├── api/
│   │   ├── v1/          routers : countries, cities, places, search, media, meta
│   │   ├── deps.py      auth clé API, pagination, langue
│   │   └── middleware/  request-id, security headers, rate limit, timing
│   ├── admin/           routes + templates HTMX (runs, rejets, modération, clés)
│   └── contrib/         formulaire public + modération
├── site/                Astro (pages SEO générées depuis l'API)
├── tests/               unit/, integration/, contract/, data_quality/, security/, e2e/, load/
├── docs/                ce dossier
└── .github/workflows/   ci.yml, security.yml, ingest.yml, deploy.yml
```

**Règle d'or** : `domain/` ne dépend de rien. `ingest/sources/*` n'écrit jamais en base directement : il retourne des objets `RawRecord`, le `runner` valide et persiste.

## 5. Contrat d'un adaptateur de source

```python
class SourceAdapter(Protocol):
    name: SourceName                      # "wikidata" | "osm" | "wikivoyage_fr" | ...
    license: str                          # "CC0-1.0", "ODbL-1.0", "CC-BY-SA-4.0"...
    async def fetch(self, scope: Scope, since: datetime | None) -> AsyncIterator[RawRecord]: ...
    def schema_version(self) -> str: ...  # détecte les changements de format
```

Chaque `RawRecord` contient : `source`, `source_id`, `payload` (dict), `fetched_at`, `url`, `license`, `payload_hash` (SHA-256 pour détecter les changements).

## 6. API — conventions

- Base : `https://api.<domaine>/v1`. Versionnement dans l'URL ; une version n'est jamais cassée, elle est dépréciée (en-tête `Deprecation` + `Sunset`).
- Auth : en-tête `X-API-Key`. Endpoints `/v1/meta/*` et `/health` publics.
- Langue : `?lang=fr|en` (défaut `fr`), repli sur l'autre langue avec `lang_fallback: true` dans la réponse.
- Pagination : par curseur (`?cursor=…&limit=…`, max 100).
- Erreurs : **RFC 9457 Problem Details** + champ `code` (catalogue `08_OBSERVABILITY.md`) + `trace_id`.
- Cache : `ETag` + `Cache-Control: public, max-age=3600` sur les lectures ; Cloudflare met en cache.
- Toutes les réponses incluent `attribution` (sources et licences agrégées).

### Endpoints V1

| Méthode | Chemin | Description |
|---|---|---|
| GET | `/v1/countries` | Liste des pays couverts |
| GET | `/v1/countries/{iso2}` | Détail d'un pays (+ stats de couverture) |
| GET | `/v1/countries/{iso2}/regions` | Régions |
| GET | `/v1/cities?country=SN&region=…` | Villes |
| GET | `/v1/cities/{slug}` | Détail ville |
| GET | `/v1/places?city=…&category=…&tag=…` | Lieux filtrés |
| GET | `/v1/places/{id}` | Détail lieu (+ médias, sources, conseils) |
| GET | `/v1/places/nearby?lat=&lon=&radius_km=` | Proximité (max 50 km) |
| GET | `/v1/search?q=` | Recherche plein texte tolérante aux accents/fautes |
| GET | `/v1/categories`, `/v1/tags` | Référentiels |
| GET | `/v1/meta/sources` | Sources, licences, date de dernière ingestion |
| POST | `/v1/contributions` | Contribution publique (Turnstile requis) |
| GET | `/health` (vivant), `/ready` (DB + Redis OK) | Sondes |

## 7. Exigences non fonctionnelles chiffrées

| Exigence | Cible |
|---|---|
| Latence p95 lecture | < 300 ms (hors cache), < 50 ms (cache Cloudflare) |
| Disponibilité API | 99,5 % mensuelle (MVP) |
| Durée d'un run d'ingestion Sénégal | < 15 min |
| RPO / RTO base | 24 h / 4 h (sauvegarde quotidienne + dump hebdo sur R2) |
| Taille image Docker | < 200 Mo |
| Démarrage à froid | < 3 s |
| Couverture de tests | ≥ 85 % lignes, 100 % sur `core/security` et `api/deps` |

## 8. Configuration (variables d'environnement)

| Variable | Exemple | Secret ? |
|---|---|---|
| `ATLAS_ENV` | `dev` / `staging` / `prod` | non |
| `DATABASE_URL_API` | rôle `atlas_api` (lecture seule) | **oui** |
| `DATABASE_URL_INGEST` | rôle `atlas_ingest` | **oui** |
| `DATABASE_URL_ADMIN` | rôle `atlas_admin` | **oui** |
| `REDIS_URL` | `rediss://…` | **oui** |
| `API_KEY_PEPPER` | 32 octets aléatoires | **oui** |
| `TURNSTILE_SECRET` | — | **oui** |
| `SENTRY_DSN` | — | **oui** |
| `OTEL_EXPORTER_OTLP_ENDPOINT` / `_HEADERS` | Grafana Cloud | **oui** |
| `LLM_PROVIDER` | `none` / `ollama` / `anthropic` | non |
| `ANTHROPIC_API_KEY` | — | **oui** |
| `HTTP_USER_AGENT` | `AfricaAtlasBot/1.0 (+https://…; contact@…)` | non |
| `CORS_ALLOWED_ORIGINS` | liste explicite | non |

Validation au démarrage par `pydantic-settings` : **l'application refuse de démarrer** si un secret manque ou si `ATLAS_ENV=prod` avec `DEBUG=true` (code `ATLAS-CFG-001`).

## 9. Portabilité / migration cloud

- `docker compose up` reproduit l'intégralité de la prod en local (Postgres+PostGIS, Redis, API, admin, worker, Jaeger pour les traces).
- Changer d'hébergeur = changer les variables d'environnement + pointer le DNS. Procédure dans `10_IMPLEMENTATION_PLAN.md` § Migration.
- Aucune fonction propriétaire de la base (pas de fonctions Supabase spécifiques) : uniquement SQL standard + PostGIS.
- Export complet hebdomadaire : dump SQL + export GeoJSON/Parquet public (bonus open data).

## 10. Contraintes des sources (politesse réseau)

- **User-Agent descriptif obligatoire** avec contact (exigé par la politique Wikimedia).
- Wikidata SPARQL : requêtes paginées, timeout 60 s, 1 requête à la fois.
- Wikimedia APIs : ≤ 10 req/s, respect des en-têtes `Retry-After`, `maxlag`.
- OSM : utiliser l'extrait Geofabrik (quotidien) plutôt qu'Overpass pour le bulk.
- Liste blanche de domaines sortants (`ingest/http.py`) → protection SSRF.
