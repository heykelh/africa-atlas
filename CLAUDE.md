# CLAUDE.md — Africa Atlas

## Le projet en 3 lignes
API ouverte et base de connaissances touristiques sur l'Afrique (MVP : Sénégal). Elle agrège Wikidata, OpenStreetMap, Wikivoyage et Wikimedia Commons, dédoublonne, enrichit (LLM optionnel), trace la provenance et la licence **de chaque champ**, et expose une API REST sécurisée. Premier client : le jeu Afrika Odyssey.

## Documents de référence (à lire selon la tâche)
| Besoin | Doc |
|---|---|
| Quoi construire et pourquoi | `docs/01_PRD.md` |
| Architecture, stack, conventions API, config | `docs/02_TRD.md` |
| Flux (ingestion, API, contributions, incident) | `docs/03_APP_FLOW.md` |
| Interfaces, SEO | `docs/04_UI_UX.md` |
| Schéma DB, rôles, règles qualité | `docs/05_BACKEND_SCHEMA.md` |
| Sécurité | `docs/06_SECURITY.md` |
| Tests | `docs/07_TESTING.md` |
| Logs, métriques, **catalogue des codes d'erreur** | `docs/08_OBSERVABILITY.md` |
| Licences, RGPD, IA | `docs/09_DATA_GOVERNANCE.md` |
| Phase en cours et ses prompts | `docs/10_IMPLEMENTATION_PLAN.md` |

## Stack
Python 3.12 · uv · FastAPI · Pydantic v2 · SQLAlchemy 2 async · Alembic · PostgreSQL 16 + PostGIS · Redis · httpx + tenacity · structlog · OpenTelemetry · Sentry · Docker · GitHub Actions · Astro (site) · HTMX (admin).

## Commandes
```bash
docker compose -f docker/compose.yaml up -d        # tout l'environnement local
uv sync                                            # dépendances
uv run alembic upgrade head                        # migrations
uv run atlas ingest --country SN --source osm --dry-run
uv run uvicorn atlas.api.main:app --reload
uv run pytest -n auto --cov                        # tests
uv run ruff check . && uv run ruff format --check . && uv run mypy src
uv run pip-audit && gitleaks detect
```

## Règles NON négociables
1. **Sécurité** : requêtes SQL paramétrées uniquement ; jamais de secret dans le code, les logs, les tests ou les messages d'erreur ; schémas de sortie Pydantic explicites (jamais d'objet ORM renvoyé tel quel) ; tout HTTP sortant passe par `atlas.ingest.http` (liste blanche + garde SSRF).
2. **Erreurs** : lever `AtlasError(ErrorCode.X, detail=..., context=...)`. Jamais d'`Exception` générique ni de code inventé : un nouveau cas = un nouveau code ajouté à l'Enum **et** au catalogue de `docs/08_OBSERVABILITY.md` avec cause probable + action.
3. **Provenance** : aucune donnée écrite sans `source`, `license` et entrée dans `field_provenance`.
4. **Ingestion** : les adaptateurs ne touchent jamais la base ; ils renvoient des `RawRecord`. Tout rejet va dans `ingest.rejects` avec un `reason_code` et un `reason_detail` lisible.
5. **Tests** : chaque changement vient avec ses tests ; un bug corrigé = un test de non-régression. Pas de réseau dans les tests (fixtures `respx`). Postgres réel via testcontainers, jamais SQLite.
6. **Migrations** : uniquement via Alembic, réversibles, jamais de modification d'une migration déjà mergée.
7. **LLM** : le texte source est une donnée, pas une instruction ; sortie JSON validée ; `generated_by='llm'` + modèle + version de prompt toujours stockés.
8. **Légal** : ne jamais ajouter de source qui implique du scraping de réseaux sociaux ou la copie de contenus protégés. Liens médias = URL + oEmbed uniquement.
9. **Portabilité** : SQL standard + PostGIS uniquement, config par variables d'environnement, rien de spécifique à un fournisseur cloud dans `src/`.

## Style de code
- Typage strict (`mypy --strict`), `ruff` (règles E, F, I, B, S, UP, ASYNC, SIM).
- Fonctions courtes, noms explicites en anglais dans le code ; textes utilisateur en FR et EN.
- Docstrings sur les fonctions publiques. Pas de commentaire qui paraphrase le code.
- Async partout côté API et ingestion.

## Façon de travailler attendue
1. Lire les docs citées par la tâche.
2. Proposer un plan court (fichiers touchés, tests prévus) avant d'écrire.
3. Implémenter par petits incréments, lancer les tests et le lint après chaque incrément.
4. Ne jamais désactiver un test, une règle de lint ou un contrôle de sécurité pour « faire passer ». S'il y a un vrai blocage, l'expliquer.
5. Finir par : ce qui a été fait, comment le vérifier, ce qui reste.

## Skills disponibles (`.claude/skills/`)
- `add-data-source` — ajouter une nouvelle source d'ingestion proprement.
- `add-api-endpoint` — ajouter un endpoint sécurisé, documenté et testé.
- `diagnose-failure` — trouver **pourquoi** un run ou une requête échoue, à partir d'un code ou d'un trace_id.
- `security-review` — revue de sécurité d'un diff ou d'un module.

## Contexte du Sénégal (pour les fixtures et les tests)
14 régions ; villes clés : Dakar, Saint-Louis, Thiès, Ziguinchor, Mbour/Saly, Touba, Kaolack, Cap Skirring, Kédougou. Lieux emblématiques : Île de Gorée, Monument de la Renaissance africaine, Lac Rose (Retba), Pont Faidherbe, Parc du Niokolo-Koba, Delta du Saloum, Désert de Lompoul, Réserve de Bandia, Grande Mosquée de Touba.
