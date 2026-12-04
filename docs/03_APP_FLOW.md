# 03 — App Flow · Africa Atlas

> Les 5 flux du système : ingestion, lecture API, contribution, modération, incident.

---

## Flux A — Ingestion hebdomadaire (cœur du produit)

```mermaid
flowchart TD
    CRON[GitHub Actions cron<br/>lundi 03:17 UTC] --> START[runner.start<br/>crée ingestion_run status=running<br/>trace_id]
    START --> LOCK{Verrou pg_advisory_lock<br/>libre ?}
    LOCK -- non --> SKIP[status=skipped<br/>ATLAS-ING-001]
    LOCK -- oui --> FETCH[Pour chaque source<br/>fetch RawRecords]
    FETCH --> SCHEMA{Schéma source<br/>conforme ?}
    SCHEMA -- non --> FAILSRC[source failed<br/>ATLAS-ING-2xx<br/>alerte]
    SCHEMA -- oui --> HASH{payload_hash<br/>a changé ?}
    HASH -- non --> UNCH[compteur unchanged++]
    HASH -- oui --> NORM[normalize → domaine]
    NORM --> VALID{Règles qualité<br/>coords dans pays, licence,<br/>nom non vide, catégorie…}
    VALID -- non --> REJ[ingestion_rejects<br/>+ reason_code ATLAS-DQ-xxx<br/>+ payload brut]
    VALID -- oui --> MATCH[match : QID ↔ distance < 150 m<br/>+ similarité nom ≥ 0,85]
    MATCH --> UPSERT[upsert place + place_sources<br/>+ field_provenance]
    UPSERT --> ENR{LLM activé et<br/>contenu modifié ?}
    ENR -- oui --> LLM[enrich → JSON validé<br/>sinon ATLAS-LLM-xxx]
    ENR -- non --> PUB
    LLM --> PUB[publish : status=published<br/>si score qualité ≥ seuil]
    PUB --> END[run status=succeeded / partial / failed<br/>stats + durée]
    FAILSRC --> END
    END --> NOTIF{Échec ou partial<br/>ou rejets > 10 % ?}
    NOTIF -- oui --> ALERT[Alerte email/Discord<br/>avec codes de raison + lien run]
```

**Statuts d'un run** : `running` → `succeeded` (0 erreur source) / `partial` (≥ 1 source KO ou rejets > seuil) / `failed` (aucune source OK ou erreur fatale) / `skipped`.

**Idempotence** : relancer un run ne crée aucun doublon (upsert sur `(source, source_id)` et `wikidata_qid`).

**Reprise** : chaque source enregistre un `checkpoint` (dernier `source_id` ou horodatage) → un run interrompu reprend où il s'est arrêté.

## Flux B — Requête API (lecture)

```mermaid
sequenceDiagram
    participant C as Client
    participant CF as Cloudflare (WAF/cache)
    participant API as FastAPI
    participant R as Redis
    participant DB as Postgres (atlas_api RO)
    C->>CF: GET /v1/places?city=dakar  X-API-Key
    CF-->>C: 200 depuis cache (si HIT)
    CF->>API: (MISS) requête + CF-Connecting-IP
    API->>API: middleware request_id + trace_id + security headers
    API->>R: vérifie clé (cache 60 s) + quota (fenêtre glissante)
    alt clé invalide
        API-->>C: 401 ATLAS-AUTH-001
    else quota dépassé
        API-->>C: 429 ATLAS-RATE-001 + Retry-After
    end
    API->>DB: requête paramétrée (timeout 2 s)
    alt timeout DB
        API-->>C: 503 ATLAS-DB-002 + trace_id
    end
    DB-->>API: lignes
    API->>API: sérialisation Pydantic (schéma de sortie strict)
    API-->>CF: 200 + ETag + Cache-Control
    CF-->>C: 200
```

## Flux C — Contribution publique (partenaire / office de tourisme)

```
[Page /contribuer] → choix du type : Lieu | Conseil | Lien média (YouTube/Instagram/TikTok — lien seulement)
   → champs + géolocalisation sur carte + case licence (CC BY-SA 4.0) + case RGPD + Turnstile
   → POST /v1/contributions
        ├─ Turnstile KO                 → 400 ATLAS-CONTRIB-001
        ├─ Validation KO                → 422 ATLAS-VAL-001 (détail par champ)
        ├─ Rate limit (3/h/IP, 10/j)    → 429 ATLAS-RATE-002
        ├─ URL média hors liste blanche → 422 ATLAS-CONTRIB-003
        └─ OK → contributions(status=pending) + email de confirmation (double opt-in)
                → notification admin
```

## Flux D — Modération (admin)

```
Admin (protégé par Cloudflare Access + rôle) → /admin/moderation
  → liste des contributions pending (triées par ancienneté, score anti-spam)
  → pour chacune : aperçu, carte, doublons potentiels détectés automatiquement
  → [Approuver] → crée/complète place + provenance source=contribution:{id} + audit_log
  → [Rejeter]   → reason_code ATLAS-MOD-xxx (spam, hors sujet, doublon, licence…) + audit_log
  → [Fusionner] → rattache au lieu existant
```

## Flux E — Diagnostic d'incident (« pourquoi ça ne marche pas ? »)

```
1. Alerte reçue (Discord/email) → contient : code de raison, résumé, lien vers le run ou la trace.
2. Ouvrir /admin/runs/{id} → voir par source : statut, compteurs, codes d'erreur agrégés, top 20 rejets.
3. Cliquer un code (ex. ATLAS-ING-203) → fiche du catalogue : cause probable + action corrective.
4. Si erreur API : chercher le trace_id (renvoyé au client) dans Grafana Tempo / Sentry → trace complète.
5. Corriger → relancer le run pour une source :  gh workflow run ingest.yml -f source=wikivoyage_fr
6. Post-mortem si incident > 1 h (modèle dans 08_OBSERVABILITY.md).
```

## Flux F — Consommation par Afrika Odyssey

```
Build du jeu (pas à l'exécution !) → script export_level_data.py
  → GET /v1/cities?country=SN → GET /v1/places?city=…&tag=monument&lang=fr|en
  → génère levels/senegal.json (nom, fait « le saviez-vous », crédits image)
  → embarqué dans le jeu → fonctionne hors ligne, aucune clé API dans le client
```
