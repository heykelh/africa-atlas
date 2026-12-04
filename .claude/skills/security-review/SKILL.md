---
name: security-review
description: Revue de sécurité d'un diff, d'une PR ou d'un module d'Africa Atlas selon l'OWASP API Top 10 et les règles du projet, avec constats classés par sévérité et correctifs testés.
---

# Revue de sécurité

## Périmètre
Par défaut : `git diff main...HEAD`. Sinon, le module indiqué.

## Lancer les outils d'abord
```bash
uv run ruff check --select S . ; uv run bandit -r src -q
semgrep --config p/owasp-top-ten --config p/python src
uv run pip-audit ; gitleaks detect --no-banner
trivy fs --severity HIGH,CRITICAL .
```

## Puis relire à la main avec cette grille
| Domaine | Questions |
|---|---|
| Injection | SQL construit par concaténation/f-string ? `text()` avec interpolation ? |
| AuthN/AuthZ | Route sans `require_api_key` ou `require_admin` ? Comparaison non constante ? Admin accessible sans JWT Access ? |
| Exposition de données | Objet ORM renvoyé ? Champ interne (`raw_payload`, hash, email, ip) dans un schéma de sortie ? |
| Ressources | Paramètre non borné ? Requête sans `LIMIT` ? Absence de timeout ? |
| SSRF | Appel HTTP hors de `atlas.ingest.http` ? URL fournie par un utilisateur et récupérée côté serveur ? |
| XSS / HTML | Texte externe non passé par `nh3` ? `|safe` dans un template Jinja ? |
| CSRF | POST admin sans token ? |
| Secrets | Valeur sensible en dur, dans un log, un message d'erreur, un test, une fixture ? |
| Erreurs | Stack trace ou SQL renvoyés au client ? `except Exception: pass` ? |
| LLM | Texte source injecté hors bloc délimité ? Sortie non validée ? Outil/réseau donné au modèle ? |
| RGPD | Nouvelle donnée personnelle ? Durée de conservation ? Envoyée à un tiers ? |
| CI/Docker | Action non épinglée par SHA ? Permissions élargies ? Conteneur root ? |

## Rapport
Pour chaque constat : **Sévérité** (Critique/Haute/Moyenne/Basse), **Fichier:ligne**, **Scénario d'attaque concret**, **Correctif**, **Test qui le prouve**.
Corriger les Critiques et Hautes immédiatement (avec test), lister les autres en issues.
Ne jamais « corriger » en désactivant une règle de lint ou un test.
