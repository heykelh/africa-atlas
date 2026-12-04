# 09 — Gouvernance des données, licences & RGPD · Africa Atlas

> Ce document protège le projet juridiquement. Je ne suis pas juriste : faire valider par un professionnel avant toute monétisation.

---

## 1. Registre des sources

| Source | Données utilisées | Licence | Obligations | Compatible usage commercial |
|---|---|---|---|---|
| Wikidata | Identifiants, coordonnées, classes, liens | CC0 1.0 | Aucune (citation appréciée) | Oui |
| OpenStreetMap (Geofabrik) | Lieux, horaires, sites web, catégories | ODbL 1.0 | Attribution « © les contributeurs d'OpenStreetMap » ; **base dérivée publiée = ODbL (share-alike sur la base)** | Oui, avec attribution + share-alike de la base dérivée |
| Wikivoyage FR/EN | Textes, listings (voir/faire/manger…) | CC BY-SA 4.0 (3.0 pour anciennes révisions) | Attribution + lien + **même licence pour les textes dérivés** | Oui, sous CC BY-SA |
| Wikimedia Commons | Images (non recopiées, URL + crédit) | Variable par fichier (CC0, CC BY, CC BY-SA…) | Auteur + licence + lien affichés **à côté de l'image** | Selon fichier ; exclure `NC`/`ND` et fichiers « non libres » |
| GeoNames | Hiérarchie, population | CC BY 4.0 | Attribution | Oui |
| Contributions | Lieux, conseils | CC BY-SA 4.0 (accepté explicitement) | Créditer le contributeur s'il le souhaite | Oui |
| Liens médias (YouTube/Instagram/TikTok) | **URL seulement**, affichage via oEmbed officiel | Contenu reste à son auteur | Ne rien copier (ni image, ni texte, ni vidéo) | — (simple lien) |

### Conséquences de design

- **Provenance champ par champ** (`core.field_provenance`) : chaque valeur sait d'où elle vient et sous quelle licence.
- **Licence d'un texte généré par LLM** = licence la plus contraignante de ses sources (si Wikivoyage → CC BY-SA 4.0).
- **Endpoint `/v1/meta/sources`** + page `/sources-et-licences/` + champ `attribution` dans chaque réponse.
- **Liste noire de licences** dans le code : `CC-BY-NC*`, `CC-BY-ND*`, `fair use`, `copyrighted` → rejet `ATLAS-DQ-103`.
- **Export open data** de la base dérivée sous ODbL (obligation OSM) + textes sous CC BY-SA.

## 2. Ce qui est interdit (et pourquoi)

| Interdit | Raison | Alternative propre |
|---|---|---|
| Scraper Instagram, TikTok, Facebook | CGU des plateformes, droit d'auteur, données personnelles | Liens + oEmbed ; partenariats volontaires |
| Copier des photos Google Maps / TripAdvisor / blogs | Droit d'auteur | Wikimedia Commons, photos de partenaires avec licence écrite |
| Copier les textes de sites d'offices de tourisme | Droit d'auteur | Demander un partenariat / licence ; ou reformuler à partir de faits (les faits ne sont pas protégés, la formulation oui) |
| Stocker des visages identifiables issus de contributions sans consentement | Droit à l'image, RGPD | Modération + consigne « pas de personnes identifiables » |

## 3. Partenariats (offices de tourisme, créateurs de contenu)

- **Convention simple** (modèle `docs/legal/partenariat.md`) : le partenaire accorde une licence CC BY-SA 4.0 (ou licence non exclusive spécifique) sur les textes/photos qu'il soumet ; Africa Atlas s'engage à le créditer avec un lien.
- Champ `partner_id` sur les contributions → page « Partenaires » et badge « Conseil vérifié par [partenaire] ».
- Créateurs de contenu : on référence **leurs** vidéos (lien) → trafic vers eux ; ils peuvent proposer leurs « spots » en texte.

## 4. RGPD

| Donnée personnelle | Où | Base légale | Durée | Protection |
|---|---|---|---|---|
| Email contributeur | `contrib.email_encrypted` | Consentement | 90 jours puis suppression | Chiffré (clé dans Secret Manager) + hash pour dédoublonnage |
| Nom affiché (facultatif) | `contrib.contributor_name` | Consentement | Tant que la contribution est publiée | Retirable sur demande |
| IP | `contrib.ip_hash` uniquement | Intérêt légitime (anti-abus) | 30 jours | Hachée avec pepper, jamais en clair |
| Email propriétaire clé API | `auth.api_keys.owner_email_hash` + stockage chiffré séparé | Contrat (fourniture du service) | Durée de la clé + 1 an | Chiffré |
| Logs (IP de requêtes API) | Cloudflare / Loki | Intérêt légitime (sécurité) | 30 jours | IP tronquée dans nos logs |

- **Registre des traitements** : `docs/legal/registre-traitements.md`.
- **Droits** : accès / rectification / suppression via un email dédié ; procédure documentée, délai ≤ 30 jours.
- **Sous-traitants** (à lister dans la politique de confidentialité) : hébergeur API, base managée, Cloudflare, Sentry, Grafana Cloud, fournisseur LLM éventuel. Vérifier les clauses de transfert hors UE ; privilégier les régions UE.
- **Pas de cookies de traçage** sur le site public → pas de bannière nécessaire (mesure d'audience : Cloudflare Web Analytics, sans cookie).
- **Envoi au LLM** : uniquement des textes publics de sources ouvertes, **jamais** de données personnelles de contributeurs.

## 5. Gouvernance IA (AI Act — usage à risque minimal)

- Transparence : tout texte généré porte `generated_by: "llm"` dans l'API et la mention « Résumé généré automatiquement à partir de [sources] » sur le site.
- Traçabilité : modèle, version du prompt, date, sources d'entrée.
- Contrôle humain : échantillon relu, bouton « signaler une erreur » sur chaque page lieu.
- Évaluation : jeu de 50 lieux de référence avec résumés relus → score de fidélité suivi à chaque changement de prompt/modèle.

## 6. Qualité & cycle de vie d'un lieu

```
draft ──(score ≥ 60 et règles OK)──► published ──(absent de toutes les sources 3 runs de suite)──► unpublished
  │                                       │
  └──(doublon confirmé)──► merged          └──(signalement validé / demande légale)──► unpublished (+ audit)
```

- **Pas de suppression physique** des lieux (traçabilité) sauf obligation légale.
- Un lieu disparu d'OSM n'est pas dépublié au premier run (évite les faux positifs) mais après 3 absences.

## 7. Rôles

| Rôle | Responsabilités |
|---|---|
| Propriétaire de données (toi) | Choix des sources, validation des licences, arbitrages qualité |
| Modérateur (toi, puis bénévoles) | Contributions, signalements |
| Système (pipeline) | Application automatique des règles, journalisation |
