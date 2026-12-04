---
name: add-api-endpoint
description: Ajouter ou modifier un endpoint de l'API publique Africa Atlas avec authentification, validation, limites, schéma de sortie, documentation OpenAPI, codes d'erreur et tests de sécurité.
---

# Ajouter un endpoint API

## Checklist de conception
- [ ] Chemin sous `/v1/`, nom au pluriel, slug ou UUID (`^[a-z0-9-]{1,80}$`).
- [ ] Lecture seule ? → session DB `atlas_api` (vues publiées uniquement).
- [ ] Paramètres bornés : `limit ≤ 100`, rayon ≤ 50 km, `q` 2–100 caractères, `lang ∈ {fr,en}`.
- [ ] Le coût max d'un appel est-il borné (pas de scan complet possible) ?

## Implémentation
1. Modèles **d'entrée** Pydantic (`extra="forbid"`) et **de sortie** dédiés dans `api/v1/schemas/` — ne jamais renvoyer un objet ORM ; ne jamais exposer `raw_payload`, hashes, emails, champs internes.
2. Dépendances : `require_api_key` (sauf `/meta`, `/health`), `rate_limit`, `get_lang`, `pagination`.
3. Requêtes via repository ; SQL paramétré ; recherche avec `websearch_to_tsquery`.
4. Inclure `attribution` (sources + licences agrégées) dans la réponse.
5. `ETag` + `Cache-Control: public, max-age=3600` pour les GET.
6. Erreurs : uniquement `AtlasError(ErrorCode.…)` → Problem Details ; documenter chaque réponse d'erreur possible dans `responses=` de la route.
7. OpenAPI : `summary`, `description` FR, exemples de requête/réponse réalistes (lieux du Sénégal).

## Tests obligatoires (`tests/api/test_<ressource>.py`)
- 200 nominal + validation contre l'OpenAPI.
- 401 sans clé / clé révoquée ; 429 au-delà du quota avec `Retry-After`.
- 422 pour chaque paramètre hors bornes ; 404 ressource inconnue ou non publiée.
- Aucun champ interne dans la réponse (test générique `assert_no_internal_fields`).
- Injection (`' OR 1=1--`, `%00`, unicode bizarre) → jamais 500.
- Pagination : 3 pages sans doublon ni trou.
- Repli de langue.
- Performance : requête expliquée (`EXPLAIN`) utilisant un index (test d'intégration).

## Finir
- `uv run pytest tests/api -q` + schemathesis sur la route → 0 erreur 500.
- Mettre à jour le tableau des endpoints dans `docs/02_TRD.md` §6.
