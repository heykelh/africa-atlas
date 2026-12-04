---
name: add-data-source
description: Ajouter une nouvelle source d'ingestion (adaptateur) à Africa Atlas de façon sûre, légale, testée et observable. À utiliser dès qu'on intègre une nouvelle API, un nouveau dump ou un nouveau pays pour une source existante.
---

# Ajouter une source de données

## 0. Vérification légale (bloquante)
- Identifier la licence exacte (SPDX). Refuser si : NC, ND, « tous droits réservés », CGU interdisant l'extraction, réseaux sociaux.
- Ajouter la source au registre de `docs/09_DATA_GOVERNANCE.md` §1 (données utilisées, licence, obligations).
- Si doute : s'arrêter et demander à l'utilisateur.

## 1. Préparer
- Ajouter la valeur à l'enum `core.source_name` (migration Alembic réversible).
- Ajouter le(s) domaine(s) à `ALLOWED_HOSTS` dans `src/atlas/ingest/http.py` et le noter dans `docs/06_SECURITY.md` §3.7.
- Enregistrer 3 à 5 réponses réelles anonymisées dans `tests/fixtures/sources/<source>/`.

## 2. Écrire l'adaptateur `src/atlas/ingest/sources/<source>.py`
- Implémenter le protocole `SourceAdapter` (`name`, `license`, `fetch`, `schema_version`).
- Utiliser **uniquement** le client de `atlas.ingest.http` (User-Agent, SSRF guard, retries, tailles max).
- Valider chaque réponse brute avec un modèle Pydantic `<Source>Response` ; en cas d'échec → `AtlasError(ErrorCode.ING_SOURCE_SCHEMA_CHANGED)` (ATLAS-ING-203).
- Pagination + checkpoint (`ingest.checkpoints`) pour la reprise.
- Calculer `payload_hash` (SHA-256 du JSON canonique trié).
- Ne JAMAIS écrire en base depuis l'adaptateur.

## 3. Normalisation
- Mapping vers le domaine dans `ingest/normalize/<source>.py` (catégories via la table de correspondance de la taxonomie).
- Assainir tout texte avec `nh3` (aucune balise autorisée sauf liste explicite).
- Appliquer les règles `ATLAS-DQ-1xx` ; tout rejet → `RejectRecord(reason_code, reason_detail lisible, field)`.

## 4. Observabilité
- Span OpenTelemetry `ingest.source.<source>.fetch` avec attributs (pages, éléments, durée).
- Compteurs `atlas.ingest.records{source,outcome}` et `atlas.ingest.rejects{source,reason_code}`.
- Nouveau cas d'erreur ? Ajouter un code au catalogue (Enum + `docs/08_OBSERVABILITY.md`) avec cause + action.

## 5. Tests (obligatoires)
- `tests/contract/test_<source>_contract.py` : fixtures conformes au schéma.
- `tests/unit/test_<source>_normalize.py` : snapshot de normalisation + 1 test par règle DQ touchée.
- `tests/integration/test_<source>_run.py` : run complet sur fixtures, idempotence (2 runs → 0 doublon), reprise au checkpoint.
- `tests/security/` : la source ne peut pas atteindre un hôte hors liste blanche.
- Ajouter 1 élément à `tests/canary_items.yaml` pour le job canari.

## 6. Finir
- Mettre à jour `/v1/meta/sources` et la page sources-et-licences.
- `uv run pytest -n auto && uv run ruff check . && uv run mypy src` → vert.
- Lancer `uv run atlas ingest --country SN --source <source> --dry-run` et résumer : lus / créés / mis à jour / rejetés + top 5 raisons de rejet.
