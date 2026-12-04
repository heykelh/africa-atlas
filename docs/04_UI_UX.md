# 04 — UI / UX & SEO · Africa Atlas

> Africa Atlas est d'abord une API. Il y a 3 interfaces : le **site public + docs** (SEO), le **formulaire de contribution**, et le **back-office admin**.

---

## 1. Identité visuelle

| Élément | Choix |
|---|---|
| Ton | Chaleureux, fiable, « carnet de voyage » |
| Couleurs | Terre de Sienne `#B5532A` (primaire), Baobab `#3E5C3A`, Sable `#F3E9D7` (fond), Nuit `#1E1B18` (texte), Indigo `#2F4B7C` (liens) — contraste AA vérifié |
| Typo | Titres : *Fraunces* ; texte : *Inter* (auto-hébergées, `font-display: swap`) |
| Motifs | Bandeau discret inspiré des tissus wax/bogolan en SVG (léger, décoratif, `aria-hidden`) |
| Icônes | Lucide (SVG inline) |
| Mode sombre | Oui, via `prefers-color-scheme` |

## 2. Site public (Astro, généré statiquement)

### Arborescence (et URLs SEO)

```
/                                   Accueil : pitch, carte, pays couverts, CTA « Obtenir une clé »
/fr/senegal/                        Page pays : intro, régions, top 10 lieux, carte
/fr/senegal/saint-louis/            Page ville : que voir, que faire, conseils, photos
/fr/senegal/saint-louis/pont-faidherbe/   Page lieu
/en/…                               Miroir anglais
/docs/                              Documentation API (Scalar)
/contribuer/  /en/contribute/       Formulaire
/sources-et-licences/               Attribution complète (obligatoire légalement)
/statut/                            Lien vers la page de statut (uptime)
/confidentialite/  /mentions-legales/
```

### Wireframe page « ville »

```
┌───────────────────────────────────────────────────────────────┐
│ Africa Atlas    Pays ▾   Docs   Contribuer   FR|EN            │
├───────────────────────────────────────────────────────────────┤
│ Accueil › Sénégal › Saint-Louis              (fil d'Ariane)   │
│ # Que faire à Saint-Louis ?                                   │
│ Intro 2-3 phrases (source citée)                              │
│ [Photo Commons — © Auteur, CC BY-SA 4.0]                      │
├──────────────┬────────────────────────────────────────────────┤
│ Filtres      │  Carte (MapLibre + tuiles OSM, chargée au clic)│
│ □ Monuments  ├────────────────────────────────────────────────┤
│ □ Nature     │  Cartes de lieux : photo · nom · catégorie ·   │
│ □ Culture    │  tags · « Idéal pour : coucher de soleil »     │
│ □ Gratuit    │                                                │
├──────────────┴────────────────────────────────────────────────┤
│ Conseils pratiques · Comment y aller · Meilleure saison       │
│ Sources : Wikivoyage (CC BY-SA), OSM (ODbL), Wikidata (CC0)  │
└───────────────────────────────────────────────────────────────┘
```

### SEO « full »

- **Rendu statique** (HTML complet sans JS) → indexation parfaite, Core Web Vitals au vert (LCP < 2,5 s, CLS < 0,1, INP < 200 ms).
- **Balises** : `<title>` unique (« Que faire à Saint-Louis, Sénégal — 32 lieux | Africa Atlas »), meta description, `canonical`, `hreflang` fr/en/x-default, Open Graph + Twitter Card avec image.
- **Données structurées JSON-LD** : `TouristDestination` (ville), `TouristAttraction` / `LandmarksOrHistoricalBuildings` (lieu), `BreadcrumbList`, `ImageObject` avec `license` et `creditText`, `Dataset` pour la page open data.
- **sitemap.xml** (index + un sitemap par pays et langue), `robots.txt`, flux RSS « nouveaux lieux ».
- **Maillage interne** : pays ↔ régions ↔ villes ↔ lieux proches (« À moins de 5 km »).
- **Images** : `srcset`, WebP/AVIF via le service de miniatures Commons, `alt` descriptifs, `loading="lazy"` sauf l'image LCP.
- **Contenu dupliqué** : les textes Wikivoyage sont reformulés/enrichis + liens sources → valeur ajoutée, `canonical` propre.
- **Performance** : 0 JS par défaut, carte en « îlot » chargée au clic, polices auto-hébergées sous-ensemblées.
- **Rebuild** du site après chaque run d'ingestion réussi (webhook → GitHub Actions → déploiement Cloudflare Pages).

## 3. Formulaire de contribution

- Une étape par écran sur mobile (type, localisation, détails, licence et envoi).
- Carte pour placer le point + recherche d'adresse.
- Messages d'erreur **sous le champ concerné**, en clair, avec le code entre parenthèses pour le support : *« Ce lien n'est pas pris en charge. Utilisez un lien YouTube, Instagram ou TikTok. (ATLAS-CONTRIB-003) »*.
- Accessibilité : labels explicites, focus visible, navigable au clavier, `aria-live` pour les erreurs.
- Pas de compte nécessaire ; email uniquement pour la confirmation (double opt-in), supprimé après 90 jours.

## 4. Back-office admin (FastAPI + HTMX + Pico.css)

### Écrans

| Écran | Contenu clé |
|---|---|
| **Tableau de bord** | Santé (API, DB, Redis), dernier run par source (pastille verte/orange/rouge), nb lieux publiés, % qualité, contributions en attente, erreurs API 24 h par code |
| **Runs d'ingestion** | Liste : date, durée, statut, compteurs (fetched / new / updated / unchanged / rejected), codes d'erreur |
| **Détail d'un run** | Par source : statut + **raison** ; histogramme des codes de rejet ; tableau des rejets (payload, règle violée, lien source) ; bouton « Relancer cette source » ; lien trace Grafana |
| **Catalogue d'erreurs** | Chaque code → description, cause probable, action corrective, occurrences sur 30 j |
| **Lieux** | Recherche, fiche avec provenance champ par champ, bouton dépublier |
| **Modération** | File des contributions, doublons potentiels, approuver/rejeter/fusionner avec motif |
| **Clés API** | Créer / révoquer / quotas / consommation |
| **Journal d'audit** | Qui a fait quoi, quand (lecture seule) |

### Wireframe « Détail d'un run »

```
Run #142 · 2026-12-07 03:17 UTC · 11 min 42 s · ⚠ PARTIAL      trace: 4bf92f…  [Voir trace]
┌──────────────┬──────────┬───────┬─────┬─────────┬───────────┬──────────┬─────────────────────────┐
│ Source       │ Statut   │ Lus   │ Nvx │ MAJ     │ Inchangés │ Rejetés  │ Raison principale       │
├──────────────┼──────────┼───────┼─────┼─────────┼───────────┼──────────┼─────────────────────────┤
│ wikidata     │ ✅ OK    │ 812   │ 4   │ 17      │ 779       │ 12       │ ATLAS-DQ-101 (×9)       │
│ osm          │ ✅ OK    │ 2 410 │ 31  │ 88      │ 2 245     │ 46       │ ATLAS-DQ-104 (×40)      │
│ wikivoyage_fr│ ❌ FAIL  │ 0     │ —   │ —       │ —         │ —        │ ATLAS-ING-203 schéma    │
│ commons      │ ✅ OK    │ 530   │ 22  │ 3       │ 505       │ 0        │ —                       │
└──────────────┴──────────┴───────┴─────┴─────────┴───────────┴──────────┴─────────────────────────┘
ATLAS-ING-203 — Le format de réponse de la source a changé (champ "listings" absent).
  Cause probable : modification du modèle Wikivoyage.  Action : mettre à jour l'adaptateur + fixture.  [Relancer]
```

### Règles UX admin

- Toujours afficher **la raison en français clair + le code** ; jamais une stack trace brute (elle est dans Sentry).
- Code couleur doublé d'une icône et d'un texte (accessibilité daltoniens).
- Actions destructrices : confirmation + motif obligatoire + audit.
