# Africa Atlas — kit de démarrage Claude Code

API ouverte des lieux, monuments et conseils de voyage en Afrique. MVP : **Sénégal**. Premier client : **Afrika Odyssey**.

## Contenu du kit

```
africa-atlas/
├── README.md                      ← ce fichier
├── CLAUDE.md                      ← contexte lu automatiquement par Claude Code à chaque session
├── .claude/
│   ├── settings.json              ← permissions (secrets protégés) + formatage auto après édition
│   └── skills/
│       ├── add-data-source/       ← ajouter une source proprement (légal, SSRF, tests, codes)
│       ├── add-api-endpoint/      ← ajouter un endpoint sécurisé et testé
│       ├── diagnose-failure/      ← trouver POURQUOI ça ne marche pas (code, run_id, trace_id)
│       └── security-review/       ← revue OWASP d'un diff
└── docs/
    ├── 01_PRD.md                  ← quoi et pourquoi, KPI, user stories
    ├── 02_TRD.md                  ← architecture, stack, API, config, portabilité
    ├── 03_APP_FLOW.md             ← flux ingestion / API / contributions / modération / incident
    ├── 04_UI_UX.md                ← site public SEO, formulaire, back-office
    ├── 05_BACKEND_SCHEMA.md       ← schéma SQL complet, rôles, règles qualité
    ├── 06_SECURITY.md             ← menaces, OWASP API Top 10, DevSecOps, incident
    ├── 07_TESTING.md              ← pyramide, outils, cas de test, CI
    ├── 08_OBSERVABILITY.md        ← logs, métriques, traces, alertes, catalogue des codes d'erreur
    ├── 09_DATA_GOVERNANCE.md      ← licences, RGPD, IA, partenariats
    └── 10_IMPLEMENTATION_PLAN.md  ← phases 0 → 9 avec prompts prêts à coller
```

## Ordre d'utilisation

1. Lis le **PRD** (15 min) et ajuste les KPI si besoin.
2. Fais la **Phase 0** du plan d'implémentation (comptes gratuits, repo, domaine).
3. Copie tout ce dossier à la racine du repo, ouvre Claude Code dedans.
4. Pour chaque phase : colle le prompt de la phase → valide le plan proposé → laisse implémenter → vérifie la « Définition de terminé » → commit/PR.
5. Quand quelque chose casse : `/diagnose-failure ATLAS-ING-203 run 142` (ou le code / trace_id reçu dans l'alerte).
6. Avant chaque mise en prod : `/security-review`.

## Les 3 idées clés du design

- **Provenance champ par champ** : chaque info sait d'où elle vient, sous quelle licence, quand. → légalité + confiance.
- **Codes de raison partout** : chaque erreur et chaque rejet a un code `ATLAS-XXX-NNN` avec cause probable et action. → diagnostic en minutes.
- **Tout en standards ouverts + Docker** : Postgres/PostGIS, OpenTelemetry, S3-compatible. → changement de cloud en moins d'une journée, coût 0 € au départ.
