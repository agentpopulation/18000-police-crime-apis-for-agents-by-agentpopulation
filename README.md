<p align="center"><img src="assets/banner.svg" width="100%" alt="Police and crime: 18,471 API endpoints for AI agents. agentpopulation.com."></p>

# Police and crime API endpoints

**18,471 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,584 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Police_and_crime_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 18,471.

Selection rule: rows whose title contains one of these words: `police, crime, crimes, incident, incidents`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Police_and_crime_API_Endpoints_AgentPopulation_part01.csv.gz` | 18,471 |
| `data/Police_and_crime_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Police_and_crime_API_Services_AgentPopulation.csv` | 2,584 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization 0MSEUqKaxRlEPj5g | services1.arcgis.com | 1,056 |
| ArcGIS organization 4OouWsRyOft5wqPC | services1.arcgis.com | 697 |
| ArcGIS organization usrsvcs | utility.arcgis.com | 563 |
| NTNU (ArcGIS Online) | services1.arcgis.com | 341 |
| InstantAtlas at ESRI (UK) Limited (ArcGIS Online) | services1.arcgis.com | 281 |
| dadosabertos.camara.leg.br | dadosabertos.camara.leg.br | 264 |
| malegislature.gov | malegislature.gov | 223 |
| ArcGIS organization TXoHpu5c7CJVTI4v | services7.arcgis.com | 196 |
| Geospatial Analysis Lab (GsAL) at USF (ArcGIS Online) | services5.arcgis.com | 187 |
| ArcGIS organization W1uyphp8h2tna3qJ | services5.arcgis.com | 185 |

## Examples

- [Incident](https://fortlauderdale.data.socrata.com/resource/4gb7-f88q.json?$limit=5) · fortlauderdale.data.socrata.com · 2026-12-16
- [Police stations 500m Buffer](https://services5.arcgis.com/xH8UmTNerx1qYfXM/arcgis/rest/services/Police%20stations_500m_Buffer/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization xH8UmTNerx1qYfXM · 2026-12-17
- [Incident signalé - DTSC](https://services5.arcgis.com/ttRUNaWIrkxVsI8J/arcgis/rest/services/Incident_signale_DGAOT/FeatureServer/11/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization ttRUNaWIrkxVsI8J · 2026-12-19
- ['Military Police$'](https://services2.arcgis.com/TSIJRCUq2X813XVI/arcgis/rest/services/finance_WFL1/FeatureServer/54/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization TSIJRCUq2X813XVI · 2026-12-20
- [OpenData/OPENDATA\_Emergency\_Services / Police](https://arcgisweb.welland.ca/serverprod/rest/services/OpenData/OPENDATA_Emergency_Services/MapServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · arcgisweb.welland.ca · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 17,670, xml 391, csv 306, geojson 104.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
