# 10 — Plan d'implémentation · Africa Atlas (MVP Sénégal)

> Comment l'utiliser avec Claude Code : **une phase = une ou plusieurs sessions**. Au début de chaque session, colle le prompt de la phase. Claude Code lit `CLAUDE.md` automatiquement, et les docs `docs/` quand le prompt les cite.
> Règle : on ne passe à la phase suivante que si la **Définition de « terminé »** est cochée et la CI est verte.

---

## Phase 0 — Préparation (toi, ~1 h, hors Claude Code)

- [ ] Créer le repo GitHub privé `africa-atlas`, branche `main` protégée (revue + CI requises).
- [ ] Activer : Dependabot, secret scanning + push protection, CodeQL.
- [ ] Copier ce dossier (`CLAUDE.md`, `docs/`, `.claude/`) à la racine.
- [ ] Comptes gratuits : Neon ou Supabase (région UE), Upstash Redis (UE), Cloudflare, Sentry, Grafana Cloud, Better Stack/UptimeRobot, Google Cloud (Cloud Run, région `europe-west1`).
- [ ] Acheter un nom de domaine (~10 €/an) et le mettre sur Cloudflare.
- [ ] Installer en local : Docker, `uv`, `gh`, Claude Code.

---

## Phase 1 — Socle du projet (M0)

**Prompt Claude Code :**
```
Lis CLAUDE.md, docs/02_TRD.md (§3, §4, §8), docs/06_SECURITY.md (§3.4, §3.5, §4) et docs/07_TESTING.md (§4).
Crée le socle du projet SANS logique métier :
- pyproject.toml géré par uv (Python 3.12), dépendances du TRD, groupes dev/test.
- Arborescence src/atlas/ du TRD §4 avec __init__.py.
- core/config.py (pydantic-settings, refuse de démarrer si config invalide → ATLAS-CFG-001).
- core/logging.py (structlog JSON + masquage des secrets), core/telemetry.py (OpenTelemetry, désactivable).
- core/errors.py : Enum ErrorCode avec TOUT le catalogue de docs/08_OBSERVABILITY.md §3 (code, sévérité, titre, cause, action), classe AtlasError, handler RFC 9457.
- API FastAPI minimale : /health, /ready, middlewares request-id/trace-id + en-têtes de sécurité.
- docker/Dockerfile.api multi-stage non-root + docker/compose.yaml (postgis 16, redis, api, jaeger).
- .pre-commit-config.yaml (ruff, mypy, gitleaks), .gitignore, .env.example, SECURITY.md.
- .github/workflows/ci.yml et security.yml selon docs/07_TESTING.md §4 (actions épinglées par SHA, permissions minimales).
- Tests : config invalide, format des erreurs, en-têtes de sécurité, /health, /ready dégradé, aucun secret dans les logs, chaque code du catalogue a cause+action.
Montre-moi le plan avant d'écrire, puis implémente, lance les tests et corrige jusqu'au vert.
```

**Définition de « terminé » :** `docker compose up` démarre tout ; `uv run pytest` vert ; CI verte ; `trivy` sans HIGH ; `/ready` renvoie le détail des checks.

---

## Phase 2 — Base de données (M1)

**Prompt :**
```
Lis docs/05_BACKEND_SCHEMA.md en entier.
Implémente le schéma avec SQLAlchemy 2 + Alembic : schémas, rôles (script SQL séparé, mots de passe via variables), extensions, enums, tables, index, vues, GRANT, triggers search_vector (unaccent FR+EN) et updated_at.
Crée les seeds : 54 pays (fichier seeds/countries.yaml), 14 régions du Sénégal, taxonomie catégories/tags + table de correspondance OSM et Wikidata.
Tests d'intégration avec testcontainers (postgis) selon docs/07_TESTING.md §3.3 : upgrade/downgrade, permissions des rôles (atlas_api ne lit pas core.places, ne peut rien écrire), audit.log immuable.
```

**DoD :** migrations aller-retour OK ; tests de permissions verts ; `seeds` idempotents.

---

## Phase 3 — Ingestion Wikidata + OSM (M1)

**Prompt :**
```
Lis docs/02_TRD.md §5 et §10, docs/03_APP_FLOW.md Flux A, docs/05_BACKEND_SCHEMA.md §6, §8, §11, docs/06_SECURITY.md §3.7.
Implémente :
1. ingest/http.py : client httpx avec User-Agent obligatoire, liste blanche + garde SSRF (IP privées, metadata), retries tenacity respectant Retry-After, tailles max, codes ATLAS-ING-2xx / ATLAS-SEC-301.
2. Adaptateur wikidata : requête SPARQL paginée des lieux touristiques au Sénégal (pays Q-ID du Sénégal à vérifier sur Wikidata ; classes : attraction touristique, monument, musée, site patrimoine, parc national, plage, mosquée/église notable…), libellés FR/EN, coordonnées, image Commons, site web.
3. Adaptateur osm : téléchargement Geofabrik senegal-and-gambia + vérif md5 + pyosmium, filtre tourism=*, historic=*, natural=beach, leisure=nature_reserve, puis découpage au polygone du Sénégal.
4. normalize/ + règles qualité ATLAS-DQ-1xx → rejets dans ingest.rejects avec raison détaillée.
5. match/ : QID puis distance < 150 m + similarité de nom (rapidfuzz, accents normalisés) ≥ 0,85.
6. runner.py : verrou advisory, run/run_sources/compteurs, checkpoints, idempotence, statut succeeded/partial/failed, protection ATLAS-DQ-201.
7. CLI : `uv run atlas ingest --country SN --source wikidata,osm [--dry-run] [--fixture <fichier>]` (--fixture rejoue une réponse enregistrée, utilisé pour diagnostiquer).
Tests : fixtures enregistrées (respx), contrats, idempotence (2 runs = 0 doublon), reprise après interruption, SSRF, chaque code DQ.
```

**DoD :** un run local sur le Sénégal produit ≥ 200 lieux en `draft`/`published`, rejets expliqués, durée < 15 min, relance = 0 doublon.

---

## Phase 4 — Wikivoyage + Commons + provenance (M2)

**Prompt :**
```
Lis docs/09_DATA_GOVERNANCE.md en entier et docs/05_BACKEND_SCHEMA.md §5-7.
Ajoute les adaptateurs :
- wikivoyage_fr / wikivoyage_en : pages des villes du Sénégal via l'API MediaWiki, extraction des modèles de listing (voir/faire/manger…) et des sections « Aller », « Comprendre » ; assainissement nh3 ; licence CC-BY-SA-4.0 ; rattachement aux lieux via wikidata= quand présent sinon matching.
- commons : métadonnées des images (auteur, licence, URL de licence, miniature) via l'API imageinfo/extmetadata ; rejet des licences de la liste noire (ATLAS-DQ-103).
- Remplissage de core.field_provenance pour chaque champ écrit.
- Score qualité (docs/05 §11) et passage draft → published.
- Tests data_quality de docs/07_TESTING.md §3.6.
```

**DoD :** ≥ 300 lieux publiés ; 100 % des champs avec licence ; ≥ 60 % avec image ; tests DQ verts.

---

## Phase 5 — API publique + clés (M3)

**Prompt :**
```
Lis docs/02_TRD.md §6, docs/03_APP_FLOW.md Flux B, docs/06_SECURITY.md §2 et §3.1-3.3.
Implémente tous les endpoints V1 avec :
- schémas de sortie Pydantic explicites (jamais d'ORM sérialisé directement), champ attribution,
- auth X-API-Key (HMAC + pepper, compare_digest, cache Redis 60 s), quotas Redis (minute/jour) avec Retry-After,
- pagination curseur, lang=fr|en avec repli, ETag/304, Cache-Control,
- recherche websearch_to_tsquery + pg_trgm, nearby ST_DWithin borné à 50 km,
- CLI de gestion des clés : `atlas keys create|revoke|list`,
- docs Scalar sur /docs, OpenAPI 3.1 avec exemples et tous les codes d'erreur.
Tests : docs/07_TESTING.md §3.4 et §3.5 en entier + schemathesis (aucune 500).
```

**DoD :** p95 < 300 ms sur k6 local ; schemathesis 0 erreur ; ZAP baseline sans HIGH.

---

## Phase 6 — Observabilité + back-office (M4)

**Prompt :**
```
Lis docs/08_OBSERVABILITY.md et docs/04_UI_UX.md §4.
- Instrumente : métriques §4 (OpenTelemetry), spans sur HTTP sortant, DB, étapes du runner ; Sentry avec release=git_sha.
- Back-office FastAPI + Jinja2 + HTMX + Pico.css sur un sous-app monté /admin, protégé par vérification du JWT Cloudflare Access (audience configurable) + CSRF : tableau de bord, runs, détail run (tableau par source + raison principale + top rejets + bouton relancer qui déclenche le workflow GitHub via API), catalogue d'erreurs, lieux avec provenance, clés API, journal d'audit.
- Alerting : un module notify (webhook Discord + email) appelé en fin de run selon les règles §5, message avec code + phrase claire + lien.
- Fournis dashboards Grafana en JSON dans ops/grafana/ et règles d'alertes dans ops/alerts/.
Tests : rendu des pages, authz admin, CSRF, échappement XSS, contenu des messages d'alerte.
```

**DoD :** un run cassé volontairement (fixture modifiée) produit une alerte Discord avec `ATLAS-ING-203` et un lien vers le run qui explique la cause.

---

## Phase 7 — Enrichissement IA + contributions (M5)

**Prompt :**
```
Lis docs/06_SECURITY.md §3.8, docs/09_DATA_GOVERNANCE.md §5, docs/03_APP_FLOW.md Flux C et D.
1. ingest/enrich : interface LLMProvider (none/ollama/anthropic), prompt versionné prompts/v1.md, sortie JSON stricte (summary, did_you_know, tips, tags parmi la taxonomie), validation → ATLAS-LLM-002, détection d'injection → ATLAS-LLM-003, licence héritée, n'enrichit que si le contenu source a changé (hash).
2. POST /v1/contributions : Turnstile, rate limit, extra=forbid, liste blanche domaines médias, double opt-in email, chiffrement email, purges planifiées (90 j emails, 30 j IP).
3. Écran de modération (approuver/rejeter avec code ATLAS-MOD/fusionner) + audit.
Tests : docs/07_TESTING.md §3.7 + abus contributions + purge RGPD.
```

**DoD :** ≥ 90 % des lieux avec FR+EN ; jeu d'injection de prompt passé ; une contribution de test traverse tout le flux.

---

## Phase 8 — Site public SEO (M5)

**Prompt :**
```
Lis docs/04_UI_UX.md §1-3.
Crée site/ avec Astro (SSG) : pages pays/ville/lieu FR et EN générées depuis l'API au build, JSON-LD (TouristDestination, TouristAttraction, BreadcrumbList, ImageObject avec licence), hreflang, canonical, sitemaps, robots.txt, RSS, page sources-et-licences, formulaire de contribution, pages légales, security.txt.
Carte MapLibre chargée au clic. Polices auto-hébergées. Aucun cookie.
Workflow : build + déploiement Cloudflare Pages après chaque run réussi.
Tests Playwright : SEO (title unique, canonical, hreflang, JSON-LD valide), axe-core, Lighthouse CI ≥ 90.
```

---

## Phase 9 — Mise en production & durcissement (M6)

- [ ] Workflow `deploy.yml` : build signé (cosign) + SBOM → staging Cloud Run → migrations (job séparé, rôle owner) → smoke → approbation manuelle → prod → smoke → rollback auto.
- [ ] Workflow `ingest.yml` : cron lundi 03:17 UTC + `workflow_dispatch` avec paramètre `source`.
- [ ] Workflow `canary.yml` (contrats des sources, hebdo mercredi) + `backup.yml` (dump chiffré sur R2 + **test de restauration** mensuel).
- [ ] Cloudflare : WAF managé, règle de rate limit, Access sur `admin.`, Turnstile, cache des GET `/v1/*`.
- [ ] Sondes uptime + page de statut.
- [ ] Revue sécurité finale avec le skill `security-review` + ZAP API scan sur staging.
- [ ] Runbooks rédigés (`docs/runbooks/`).
- [ ] Afrika Odyssey : script `export_level_data.py` consomme l'API (Flux F).

---

## Migration vers un autre cloud (procédure type, < 1 jour)

1. `pg_dump` (format custom) depuis l'ancienne base → `pg_restore` dans la nouvelle (PostGIS activé) → recréer les 3 rôles + GRANT (script versionné).
2. Pousser la même image Docker sur le nouveau registre / service (Render, Scaleway, AWS ECS, VPS + Caddy).
3. Recopier les secrets dans le nouveau Secret Manager.
4. Tests smoke sur la nouvelle URL.
5. Bascule DNS Cloudflare (TTL court la veille) → zéro changement côté clients.
6. Garder l'ancien environnement 7 jours en lecture seule.

## Budget

| Poste | MVP | V2 (5–10 pays, trafic modéré) |
|---|---|---|
| Hébergement API (Cloud Run) | 0 € | 0–10 € |
| Base Postgres | 0 € | 0–19 € |
| Redis, Cloudflare, Sentry, Grafana, uptime | 0 € | 0 € |
| LLM | 0 € (Ollama) ou ~2–5 € (Haiku, une fois) | ~5 €/mois |
| Domaine | ~10 €/an | ~10 €/an |
