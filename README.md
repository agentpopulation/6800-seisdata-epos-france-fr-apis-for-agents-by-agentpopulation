<p align="center"><img src="assets/banner.svg" width="100%" alt="seisdata.epos-france.fr: 6,814 API endpoints for AI agents. agentpopulation.com."></p>

# seisdata.epos-france.fr API endpoints

**6,814 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/seisdata_epos_france_fr_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,814.

Selection rule: rows of one service, `seisdata.epos-france.fr` (https://seisdata.epos-france.fr); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-26 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/seisdata_epos_france_fr_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,814 |
| `data/seisdata_epos_france_fr_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/seisdata_epos_france_fr_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| seisdata.epos-france.fr | seisdata.epos-france.fr | 6,814 |

## Examples

- [FDSN network 1A (station web service)](https://seisdata.epos-france.fr/fdsnws/station/1/query?network=1A&level=network&format=text) · seisdata.epos-france.fr · 2026-12-26
- [FDSN station 6J.B49 Argostoli, 99126, Grece](https://seisdata.epos-france.fr/fdsnws/station/1/query?network=6J&station=B49&level=station&format=text) · seisdata.epos-france.fr · 2026-12-26
- [FDSN station 9M.03X08](https://seisdata.epos-france.fr/fdsnws/station/1/query?network=9M&station=03X08&level=station&format=text) · seisdata.epos-france.fr · 2026-12-26
- [FDSN station XG.A020 Spitzberg](https://seisdata.epos-france.fr/fdsnws/station/1/query?network=XG&station=A020&level=station&format=text) · seisdata.epos-france.fr · 2026-12-26
- [FDSN station XT.N006 Cuvat, 74098, Haute-Savoie, Auvergne-Rhône-Alpes, France](https://seisdata.epos-france.fr/fdsnws/station/1/query?network=XT&station=N006&level=station&format=text) · seisdata.epos-france.fr · 2026-12-26

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: csv 6,814.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
