# Klinforge — Community

**Healthcare APIs für Devs & AI-Agenten.**  
REST + MCP, EU-only, DACH-fokussiert.

## Links

- **Dokumentation:** [docs.klinforge.de](https://docs.klinforge.de)
- **API Explorer:** [api.klinforge.de/v1/docs](https://api.klinforge.de/v1/docs)
- **Landing:** [klinforge.de](https://klinforge.de)

## Bugs melden & Features anfragen

Nutze den [Issues-Tab](https://github.com/klinforge/community/issues) für:

- 🐛 **Bug Reports** — Fehler in der API, falsche Responses, Dokumentationsfehler
- 💡 **Feature Requests** — neue Endpunkte, Erweiterungen bestehender APIs
- 📋 **Fragen** — Integration, Auth, Rate Limits, Datenmodelle

**Bitte kein Code oder API-Keys in Issues posten.**

## API-Übersicht

| API | Endpunkt | Beschreibung |
|-----|----------|-------------|
| PROM-Scoring | `POST /v1/proms/score` | PHQ-9, GAD-7, NIHSS, Barthel, mRS, KOOS u.v.m. |
| PROM Discovery | `GET /v1/proms/` | Liste aller verfügbaren Instrumente + Felddefinitionen |
| ICD-10-GM Suche | `GET /v1/codes/icd` | Fuzzy-Suche, Abrechnungshinweise EBM/GOÄ |
| OPS Suche | `GET /v1/codes/ops` | Procedural codes, Billing hints |
| Citation Resolver | `POST /v1/citations/resolve` | DOI, PMID, arXiv, APA, Vancouver, NLM |
| AI-Textanalyse | `POST /v1/text/ai-score` | KI-Erkennungswahrscheinlichkeit |
| AI-Humanizer | `POST /v1/text/humanize` | Stiloptimierung für menschlicheres Schreiben |
| Klinische Extraktion | `POST /v1/clinical/extract` | Komorbiditäten, CCI-Score aus Freitext |
| GEO-Score | `POST /v1/localiq/geo-score` | Praxis-SEO + Schema.org Analyse |

## Frühzugang

Frühzugangsliste auf [klinforge.de](https://klinforge.de).

---

*Klinforge ist in aktiver Entwicklung. Breaking Changes nur in neuen API-Versionen (`/v2/...`) mit 12-monatiger Übergangszeit.*
