# 01 — PRD · Africa Atlas

> **Product Requirements Document** — version 1.0 — décembre 2026
> Périmètre : MVP Sénégal → extension continentale

---

## 1. Vision

**Africa Atlas** est une API ouverte et une base de connaissances touristiques sur l'Afrique : pays, régions, villes, monuments, lieux incontournables, activités, conseils pratiques et photos libres de droits.

Elle **agrège, dédoublonne, enrichit et met à jour automatiquement** des sources ouvertes (Wikidata, OpenStreetMap, Wikivoyage, Wikimedia Commons), complétées par des **contributions volontaires et modérées** (offices de tourisme, créateurs de contenu voyage partenaires).

**Phrase pitch** : *« Le condensé de tous les offices de tourisme d'Afrique, en une seule API propre, sourcée et à jour. »*

## 2. Problème

| Constat | Conséquence |
|---|---|
| L'information touristique africaine est éparpillée (sites d'offices, Wikipedia, réseaux sociaux, blogs) | Un développeur ou un voyageur doit croiser 10 sources |
| Les API existantes sont soit payantes (Google Places), soit génériques (OSM brut), soit peu fournies sur l'Afrique | Pas de produit « prêt à l'emploi » pour l'Afrique |
| Les données sont souvent périmées ou sans source | Pas de confiance, pas de traçabilité des licences |

## 3. Utilisateurs cibles (personas)

1. **Rigobert, développeur d'Afrika Odyssey** (client n°1) — veut des monuments réels, des faits « le saviez-vous ? » et des photos libres pour ses niveaux.
2. **Dev indépendant / startup** — construit une app de voyage, un bot, un site ; veut une API simple, gratuite au départ, documentée.
3. **Office de tourisme / créateur de contenu partenaire** — veut proposer ses lieux et conseils et gagner en visibilité.
4. **Administrateur (Rigobert)** — veut voir l'état des ingestions, *pourquoi* quelque chose a échoué, modérer les contributions.

## 4. Objectifs et indicateurs de succès (MVP)

| Objectif | KPI | Cible MVP |
|---|---|---|
| Couverture Sénégal | Nb de lieux publiés | ≥ 300 lieux, 14 régions, ≥ 30 villes |
| Qualité | % de lieux avec coordonnées + catégorie + 1 description FR + 1 description EN | ≥ 90 % |
| Visuel | % de lieux avec au moins 1 image Commons | ≥ 60 % |
| Fraîcheur | Âge max d'une donnée source | ≤ 7 jours |
| Fiabilité | Taux de succès des runs d'ingestion | ≥ 95 % sur 30 jours |
| Performance | p95 latence API | < 300 ms |
| Traçabilité | % de champs avec source + licence | 100 % |
| Sécurité | Vulnérabilités critiques/hautes ouvertes | 0 |

## 5. Périmètre fonctionnel

### 5.1 MVP (V1 — Sénégal)

- **F1 — Ingestion automatique** hebdomadaire : Wikidata, OSM (extrait Geofabrik), Wikivoyage FR/EN, Wikimedia Commons.
- **F2 — Normalisation & dédoublonnage** autour de l'identifiant Wikidata (QID) + rapprochement géographique.
- **F3 — Enrichissement IA** (optionnel, désactivable) : résumé FR/EN, tags (« coucher de soleil », « famille », « gratuit »), conseils pratiques — toujours marqué `generated_by=llm` avec sources.
- **F4 — API REST publique en lecture** : pays, régions, villes, lieux, recherche texte, recherche par proximité, filtres par catégorie/tag, médias.
- **F5 — Clés API** gratuites avec quotas.
- **F6 — Formulaire de contribution** (lieu, conseil, lien vers un post/vidéo) avec captcha, consentement licence, file de modération.
- **F7 — Back-office admin** : runs d'ingestion, rejets avec **code de raison**, modération, gestion des clés.
- **F8 — Documentation API** interactive (OpenAPI) + pages publiques SEO-friendly.
- **F9 — Monitoring** : santé, métriques, alertes, traçage de bout en bout.

### 5.2 Hors périmètre MVP (V2+)

- Autres pays (V2 : Maroc, Côte d'Ivoire, Kenya, Afrique du Sud, Tanzanie…).
- Réservations, prix temps réel, hôtels avec disponibilité.
- Comptes utilisateurs publics / avis notés.
- Application mobile grand public.
- Niveau payant de l'API.
- Copie de contenus Instagram/TikTok (**interdit**, voir `09_DATA_GOVERNANCE.md`).

## 6. User stories prioritaires (MoSCoW)

| ID | En tant que… | je veux… | afin de… | Priorité |
|---|---|---|---|---|
| US-01 | dev | lister les villes d'un pays | construire un menu de navigation | Must |
| US-02 | dev | obtenir les lieux d'une ville filtrés par catégorie | afficher « que voir à Saint-Louis » | Must |
| US-03 | dev | chercher les lieux à moins de X km d'un point | proposer « autour de moi » | Must |
| US-04 | dev | récupérer les photos d'un lieu avec auteur et licence | les afficher légalement | Must |
| US-05 | dev | avoir chaque champ en FR et EN | faire une app bilingue | Must |
| US-06 | admin | voir pourquoi un run d'ingestion a échoué | corriger vite | Must |
| US-07 | admin | voir la liste des enregistrements rejetés et leur raison | améliorer la qualité | Must |
| US-08 | partenaire | proposer un lieu ou un conseil | enrichir l'atlas | Should |
| US-09 | admin | approuver/rejeter une contribution | garder la qualité | Should |
| US-10 | dev | obtenir une clé API en self-service | démarrer sans friction | Should |
| US-11 | dev | savoir d'où vient chaque info (source, licence, date) | respecter les licences | Must |
| US-12 | visiteur web | trouver une page « Que faire à Dakar » sur Google | découvrir l'atlas | Could |

## 7. Exigences non fonctionnelles (résumé — détail dans le TRD)

- **Sécurité** : OWASP API Top 10 couvert, secrets jamais dans le code, moindre privilège DB.
- **Portabilité** : tout tourne dans Docker ; aucune dépendance propriétaire non remplaçable (Postgres standard, S3-compatible, OpenTelemetry).
- **Coût** : 0 €/mois en MVP (offres gratuites), < 20 €/mois en V2.
- **Légal** : 100 % des contenus avec licence compatible et attribution ; RGPD pour les contributeurs.
- **Accessibilité** : back-office et pages publiques WCAG 2.1 AA.
- **Observabilité** : toute erreur porte un **code de raison** documenté + un `trace_id`.

## 8. Risques

| Risque | Proba | Impact | Mitigation |
|---|---|---|---|
| Couverture faible des petites villes | Haute | Moyen | Contributions partenaires, prioriser les villes bien couvertes |
| Changement de format d'une source | Moyenne | Haut | Contrats de schéma, tests sur fixtures, alerte `ATLAS-ING-2xx` |
| Violation de licence (CC BY-SA) | Moyenne | Haut | Provenance par champ, tests bloquants « licence non nulle » |
| Abus de l'API (scraping massif) | Moyenne | Moyen | Clés + quotas + WAF Cloudflare |
| Spam dans les contributions | Haute | Moyen | Captcha Turnstile, modération obligatoire, rate limit |
| Injection de prompt via textes ingérés | Moyenne | Moyen | Textes traités comme données, sortie LLM validée par schéma |
| Fin d'une offre gratuite d'hébergement | Moyenne | Moyen | Docker + Postgres standard = migration en < 1 jour |

## 9. Jalons

| Jalon | Contenu | Durée indicative |
|---|---|---|
| M0 | Socle repo, CI, sécurité, Docker | 1 semaine |
| M1 | Ingestion Wikidata + OSM, schéma DB | 1–2 semaines |
| M2 | Wikivoyage + Commons + dédoublonnage | 1–2 semaines |
| M3 | API publique + clés + docs | 1 semaine |
| M4 | Observabilité + back-office | 1 semaine |
| M5 | Enrichissement IA + contributions | 1–2 semaines |
| M6 | Durcissement sécurité, tests de charge, mise en prod | 1 semaine |

## 10. Définition de « terminé » (MVP)

- Tous les KPI de la section 4 atteints.
- CI verte : lint, typage, tests (couverture ≥ 85 %), scans sécurité sans alerte haute.
- Runbook d'incident rédigé ; chaque code d'erreur du catalogue a une action corrective.
- Afrika Odyssey consomme l'API pour au moins 1 niveau « Sénégal ».
