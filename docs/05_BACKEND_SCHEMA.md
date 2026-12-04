# 05 — Backend Schema · Africa Atlas

> PostgreSQL 16 + PostGIS 3. Toutes les tables sont créées via **Alembic** (jamais à la main). Ce document est la référence ; le code doit le refléter.

---

## 1. Schémas et rôles (moindre privilège)

| Schéma | Contenu | `atlas_api` | `atlas_ingest` | `atlas_admin` |
|---|---|---|---|---|
| `core` | pays, villes, lieux, médias, tags, provenance | SELECT (vues publiées) | SELECT/INSERT/UPDATE | ALL |
| `ingest` | runs, rejets, checkpoints | — | ALL | SELECT/UPDATE |
| `contrib` | contributions | INSERT seulement | — | ALL |
| `auth` | clés API | SELECT (hash) | — | ALL |
| `audit` | journal d'audit | — | INSERT | INSERT/SELECT (jamais UPDATE/DELETE) |

```sql
CREATE ROLE atlas_api    LOGIN PASSWORD :'pw_api'    NOSUPERUSER NOCREATEDB NOCREATEROLE;
CREATE ROLE atlas_ingest LOGIN PASSWORD :'pw_ingest' NOSUPERUSER NOCREATEDB NOCREATEROLE;
CREATE ROLE atlas_admin  LOGIN PASSWORD :'pw_admin'  NOSUPERUSER NOCREATEDB NOCREATEROLE;
REVOKE ALL ON SCHEMA public FROM PUBLIC;
ALTER ROLE atlas_api SET statement_timeout = '2s';
ALTER ROLE atlas_ingest SET statement_timeout = '60s';
-- le rôle propriétaire des migrations (atlas_owner) n'est JAMAIS utilisé par l'application
```

## 2. Extensions

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS unaccent;
CREATE EXTENSION IF NOT EXISTS citext;
```

## 3. Types énumérés

```sql
CREATE TYPE core.place_status   AS ENUM ('draft','published','unpublished','merged');
CREATE TYPE core.source_name    AS ENUM ('wikidata','osm','wikivoyage_fr','wikivoyage_en','commons','contribution','manual');
CREATE TYPE core.lang           AS ENUM ('fr','en');
CREATE TYPE core.generated_by   AS ENUM ('source','llm','human');
CREATE TYPE ingest.run_status   AS ENUM ('running','succeeded','partial','failed','skipped');
CREATE TYPE contrib.status      AS ENUM ('pending_email','pending','approved','rejected','merged');
CREATE TYPE contrib.kind        AS ENUM ('place','tip','media_link');
```

## 4. Référentiel géographique

```sql
CREATE TABLE core.countries (
  iso2          char(2) PRIMARY KEY,                 -- 'SN'
  wikidata_qid  text UNIQUE NOT NULL,                -- 'Q1041'
  slug          text UNIQUE NOT NULL,                -- 'senegal'
  name_fr       text NOT NULL,
  name_en       text NOT NULL,
  geom          geography(MultiPolygon, 4326),
  bbox          box2d,
  is_covered    boolean NOT NULL DEFAULT false,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE core.regions (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  country_iso2  char(2) NOT NULL REFERENCES core.countries(iso2),
  wikidata_qid  text UNIQUE,
  slug          text NOT NULL,
  name_fr       text NOT NULL,
  name_en       text NOT NULL,
  geom          geography(MultiPolygon, 4326),
  UNIQUE (country_iso2, slug)
);

CREATE TABLE core.cities (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  country_iso2  char(2) NOT NULL REFERENCES core.countries(iso2),
  region_id     uuid REFERENCES core.regions(id),
  wikidata_qid  text UNIQUE,
  geonames_id   bigint UNIQUE,
  slug          text NOT NULL,
  name_fr       text NOT NULL,
  name_en       text NOT NULL,
  population    integer CHECK (population >= 0),
  location      geography(Point, 4326) NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now(),
  UNIQUE (country_iso2, slug)
);
CREATE INDEX cities_location_gix ON core.cities USING gist (location);
```

## 5. Lieux

```sql
CREATE TABLE core.categories (
  code      text PRIMARY KEY,            -- 'monument','museum','beach','nature','market','religious','viewpoint','activity'...
  name_fr   text NOT NULL,
  name_en   text NOT NULL,
  parent    text REFERENCES core.categories(code)
);

CREATE TABLE core.places (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  wikidata_qid    text UNIQUE,                       -- pivot de dédoublonnage (peut être NULL)
  country_iso2    char(2) NOT NULL REFERENCES core.countries(iso2),
  city_id         uuid REFERENCES core.cities(id),
  category_code   text NOT NULL REFERENCES core.categories(code),
  slug            text NOT NULL,
  location        geography(Point, 4326) NOT NULL,
  website         text CHECK (website IS NULL OR website ~ '^https?://'),
  opening_hours   text,                              -- format OSM opening_hours
  is_free         boolean,
  quality_score   smallint NOT NULL DEFAULT 0 CHECK (quality_score BETWEEN 0 AND 100),
  status          core.place_status NOT NULL DEFAULT 'draft',
  merged_into     uuid REFERENCES core.places(id),
  search_vector   tsvector,                          -- maintenu par trigger (noms+résumés FR/EN, unaccent)
  first_seen_at   timestamptz NOT NULL DEFAULT now(),
  last_seen_at    timestamptz NOT NULL DEFAULT now(),  -- dernière fois vu dans une source
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (country_iso2, slug),
  CHECK (status <> 'merged' OR merged_into IS NOT NULL)
);
CREATE INDEX places_location_gix ON core.places USING gist (location);
CREATE INDEX places_search_gin   ON core.places USING gin (search_vector);
CREATE INDEX places_city_cat_idx ON core.places (city_id, category_code) WHERE status = 'published';

-- Textes traduits (1 ligne par langue)
CREATE TABLE core.place_texts (
  place_id      uuid NOT NULL REFERENCES core.places(id) ON DELETE CASCADE,
  lang          core.lang NOT NULL,
  name          text NOT NULL CHECK (length(name) BETWEEN 1 AND 200),
  summary       text CHECK (length(summary) <= 1200),
  did_you_know  text CHECK (length(did_you_know) <= 300),   -- utilisé par Afrika Odyssey
  tips          text CHECK (length(tips) <= 1500),
  getting_there text CHECK (length(getting_there) <= 1000),
  generated_by  core.generated_by NOT NULL,
  llm_model     text,                                       -- si generated_by='llm'
  prompt_version text,
  license       text NOT NULL,                              -- licence du texte résultant
  reviewed_by_human boolean NOT NULL DEFAULT false,
  updated_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (place_id, lang),
  CHECK (generated_by <> 'llm' OR (llm_model IS NOT NULL AND prompt_version IS NOT NULL))
);

CREATE TABLE core.tags (
  code     text PRIMARY KEY,           -- 'sunset','family','free','unesco','photo_spot'...
  name_fr  text NOT NULL,
  name_en  text NOT NULL
);
CREATE TABLE core.place_tags (
  place_id     uuid REFERENCES core.places(id) ON DELETE CASCADE,
  tag_code     text REFERENCES core.tags(code),
  generated_by core.generated_by NOT NULL,
  PRIMARY KEY (place_id, tag_code)
);
```

## 6. Provenance (gouvernance — le cœur de la confiance)

```sql
-- Chaque enregistrement source rattaché à un lieu
CREATE TABLE core.place_sources (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  place_id      uuid NOT NULL REFERENCES core.places(id) ON DELETE CASCADE,
  source        core.source_name NOT NULL,
  source_id     text NOT NULL,               -- 'Q12345', 'node/123456', 'Saint-Louis_(Sénégal)#listing-3'
  url           text NOT NULL,
  license       text NOT NULL,               -- SPDX : 'CC0-1.0','ODbL-1.0','CC-BY-SA-4.0'
  payload_hash  char(64) NOT NULL,
  raw_payload   jsonb NOT NULL,              -- conservé pour audit / re-traitement
  fetched_at    timestamptz NOT NULL,
  last_run_id   bigint,
  UNIQUE (source, source_id)
);

-- Provenance champ par champ : « d'où vient cette valeur ? »
CREATE TABLE core.field_provenance (
  place_id     uuid NOT NULL REFERENCES core.places(id) ON DELETE CASCADE,
  field        text NOT NULL,                -- 'location','website','texts.fr.summary'...
  source_ref   bigint REFERENCES core.place_sources(id),
  generated_by core.generated_by NOT NULL,
  license      text NOT NULL,
  updated_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (place_id, field)
);
```

## 7. Médias (images Commons — jamais recopiées)

```sql
CREATE TABLE core.media (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  place_id       uuid REFERENCES core.places(id) ON DELETE CASCADE,
  city_id        uuid REFERENCES core.cities(id) ON DELETE CASCADE,
  kind           text NOT NULL CHECK (kind IN ('image','embed')),
  commons_file   text,                         -- 'File:Pont Faidherbe.jpg'
  embed_url      text,                         -- lien YouTube/Instagram/TikTok (oEmbed)
  thumb_url      text,
  width          integer, height integer,
  author         text NOT NULL,
  license        text NOT NULL,
  license_url    text NOT NULL,
  attribution_html text NOT NULL,              -- assaini (nh3)
  is_primary     boolean NOT NULL DEFAULT false,
  created_at     timestamptz NOT NULL DEFAULT now(),
  CHECK (place_id IS NOT NULL OR city_id IS NOT NULL),
  CHECK ((kind='image' AND commons_file IS NOT NULL) OR (kind='embed' AND embed_url IS NOT NULL))
);
CREATE UNIQUE INDEX media_one_primary ON core.media (place_id) WHERE is_primary;
```

## 8. Ingestion & observabilité des données

```sql
CREATE TABLE ingest.runs (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  trigger       text NOT NULL,                 -- 'cron','manual','retry'
  scope         jsonb NOT NULL,                -- {"countries":["SN"],"sources":["osm"]}
  status        ingest.run_status NOT NULL DEFAULT 'running',
  trace_id      char(32),
  git_sha       text NOT NULL,                 -- version du code qui a tourné
  started_at    timestamptz NOT NULL DEFAULT now(),
  finished_at   timestamptz,
  error_code    text,                          -- code principal si failed
  error_message text
);

CREATE TABLE ingest.run_sources (
  run_id        bigint REFERENCES ingest.runs(id) ON DELETE CASCADE,
  source        core.source_name,
  status        ingest.run_status NOT NULL,
  schema_version text,
  fetched       integer NOT NULL DEFAULT 0,
  created       integer NOT NULL DEFAULT 0,
  updated       integer NOT NULL DEFAULT 0,
  unchanged     integer NOT NULL DEFAULT 0,
  rejected      integer NOT NULL DEFAULT 0,
  error_code    text,
  error_message text,
  duration_ms   integer,
  PRIMARY KEY (run_id, source)
);

-- « Quarantaine » : tout ce qui est rejeté est conservé avec la raison
CREATE TABLE ingest.rejects (
  id            bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  run_id        bigint NOT NULL REFERENCES ingest.runs(id) ON DELETE CASCADE,
  source        core.source_name NOT NULL,
  source_id     text,
  reason_code   text NOT NULL,                 -- 'ATLAS-DQ-104'
  reason_detail text NOT NULL,                 -- 'Coordonnées hors du Sénégal (lat=48.85, lon=2.35)'
  field         text,
  raw_payload   jsonb NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX rejects_run_reason_idx ON ingest.rejects (run_id, reason_code);

CREATE TABLE ingest.checkpoints (
  source     core.source_name,
  scope_key  text,                             -- 'SN'
  cursor     text NOT NULL,
  updated_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (source, scope_key)
);

-- Catalogue des codes d'erreur (synchronisé depuis le code au démarrage)
CREATE TABLE ingest.error_catalog (
  code        text PRIMARY KEY,
  severity    text NOT NULL CHECK (severity IN ('info','warning','error','critical')),
  title_fr    text NOT NULL,
  probable_cause text NOT NULL,
  action      text NOT NULL
);
```

## 9. Contributions, clés API, audit

```sql
CREATE TABLE contrib.contributions (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  kind             contrib.kind NOT NULL,
  status           contrib.status NOT NULL DEFAULT 'pending_email',
  payload          jsonb NOT NULL,             -- validé par Pydantic avant insertion
  location         geography(Point, 4326),
  contributor_name text CHECK (length(contributor_name) <= 100),
  email_hash       char(64) NOT NULL,          -- HMAC-SHA256(email, pepper) : dédoublonnage sans stocker en clair
  email_encrypted  bytea,                      -- chiffré, supprimé après 90 j (RGPD)
  license_accepted text NOT NULL DEFAULT 'CC-BY-SA-4.0',
  consent_at       timestamptz NOT NULL,
  ip_hash          char(64),                   -- anti-abus, purgé à 30 j
  spam_score       real,
  moderation_code  text,                       -- ATLAS-MOD-xxx si rejet
  moderated_by     text,
  moderated_at     timestamptz,
  created_at       timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE auth.api_keys (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  prefix        char(16) UNIQUE NOT NULL,      -- 'aa_live_' + 8 car. affichés pour identifier la clé
  key_hash      char(64) NOT NULL,             -- HMAC-SHA256(clé, API_KEY_PEPPER) — la clé n'est JAMAIS stockée
  owner_email_hash char(64) NOT NULL,
  label         text NOT NULL,
  scopes        text[] NOT NULL DEFAULT '{read}',
  quota_per_min integer NOT NULL DEFAULT 60,
  quota_per_day integer NOT NULL DEFAULT 5000,
  created_at    timestamptz NOT NULL DEFAULT now(),
  last_used_at  timestamptz,
  expires_at    timestamptz,
  revoked_at    timestamptz
);

CREATE TABLE audit.log (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  at         timestamptz NOT NULL DEFAULT now(),
  actor      text NOT NULL,                    -- email admin ou 'system:ingest'
  action     text NOT NULL,                    -- 'place.unpublish','contribution.approve','apikey.revoke'
  target     text NOT NULL,
  details    jsonb NOT NULL DEFAULT '{}',
  trace_id   char(32)
);
-- immuabilité : REVOKE UPDATE, DELETE ON audit.log FROM atlas_admin, atlas_ingest;
```

## 10. Vues publiques (ce que l'API voit)

```sql
CREATE VIEW core.v_published_places AS
SELECT p.*, t_fr.name AS name_fr, t_en.name AS name_en
FROM core.places p
LEFT JOIN core.place_texts t_fr ON t_fr.place_id = p.id AND t_fr.lang = 'fr'
LEFT JOIN core.place_texts t_en ON t_en.place_id = p.id AND t_en.lang = 'en'
WHERE p.status = 'published';

GRANT SELECT ON core.v_published_places, core.countries, core.regions, core.cities,
               core.categories, core.tags, core.place_tags, core.media, core.place_texts TO atlas_api;
-- atlas_api n'a PAS accès à core.places directement (évite d'exposer les brouillons)
```

## 11. Règles de qualité (appliquées avant publication)

| Code | Règle | Bloquant ? |
|---|---|---|
| ATLAS-DQ-101 | Nom vide ou > 200 caractères | Oui (rejet) |
| ATLAS-DQ-102 | Pas de catégorie mappable | Oui |
| ATLAS-DQ-103 | Licence inconnue ou incompatible | Oui |
| ATLAS-DQ-104 | Coordonnées hors du polygone du pays (tampon 2 km) | Oui |
| ATLAS-DQ-105 | Coordonnées (0,0) ou invalides | Oui |
| ATLAS-DQ-106 | URL de site non http(s) | Champ ignoré |
| ATLAS-DQ-107 | Pas de texte FR ni EN | Reste `draft` |
| ATLAS-DQ-108 | Doublon probable non résolu (2 QID différents à < 30 m, même nom) | Reste `draft` + revue |
| ATLAS-DQ-109 | Texte contenant du HTML/script après assainissement | Oui |

**Score qualité** (0–100) : coordonnées 20 · catégorie 10 · texte FR 15 · texte EN 15 · image 15 · QID 10 · conseils 10 · ≥ 2 sources concordantes 5. Publication si ≥ 60.

## 12. Données de référence (seed)

- `countries` : les 54 pays (QID, ISO, noms FR/EN) ; seul `SN` a `is_covered=true` au MVP.
- `regions` Sénégal : 14 régions (Dakar, Thiès, Saint-Louis, Ziguinchor, Kaolack, Fatick, Kaffrine, Kolda, Sédhiou, Tambacounda, Kédougou, Matam, Louga, Diourbel).
- `categories` et `tags` : fichier `seeds/taxonomy.yaml` versionné + table de correspondance OSM (`tourism=museum` → `museum`) et Wikidata (classes → catégorie).
