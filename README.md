# Tomorrow.io

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Tomorrow.io is a Boston-based weather intelligence platform combining a global proprietary numerical weather model, a constellation of microsatellite weather radars, and a developer-facing v4 REST API. The platform exposes 60+ hyperlocal data layers — core weather, air quality, pollen, solar, soil, fire, flood, lightning, maritime, aviation, road — together with map tiles, severe-weather event detection, routable forecast queries, climate normals, historical archive access, customer-defined locations, named insights, and threshold-based webhook alerts. Used by airlines, on-demand logistics platforms, agriculture, energy, and the US Air Force, Tomorrow.io's API is designed for ETA-aware route planning, geofenced alerting, agentic workflows, and large-scale operational decisioning under weather risk.

**Areas:** Weather · Forecast · Climate · Risk Management · Air Quality · Pollen · Lightning · Severe Weather · Maps · Routing · Satellite · Microsatellites

## Tomorrow.io on APIs.io

Everything profiled for Tomorrow.io is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/tomorrow-io/](https://apis.io/providers/tomorrow-io/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [Tomorrow.io Historical Weather API](https://apis.io/apis/tomorrow-io/tomorrow-io-historical-api/) — Retrieve historical weather observations and monthly climate normals for any point or polygon on Earth using the same field catalog as the realtime and…
- [Tomorrow.io Events API](https://apis.io/apis/tomorrow-io/tomorrow-io-events-api/) — Retrieve severe weather events, fires, floods, lightning swarms, and custom vector events affecting a point or geometry.
- [Tomorrow.io Weather on Routes API](https://apis.io/apis/tomorrow-io/tomorrow-io-route-api/) — Retrieve weather along an arbitrary polyline of waypoints at the times each segment is expected to be traversed — powers route optimization, logistics…
- [Tomorrow.io Locations API](https://apis.io/apis/tomorrow-io/tomorrow-io-locations-api/) — Manage saved locations (points, polygons, lines) referenced by ``locationId`` across the Tomorrow.io APIs, with tag-based cohorts for fleet, customer, or…
- [Tomorrow.io Alerts API](https://apis.io/apis/tomorrow-io/tomorrow-io-alerts-api/) — Create and manage threshold-based weather alerts that evaluate Tomorrow.io data layers against custom rules for linked locations and deliver notifications…
- [Tomorrow.io Insights API](https://apis.io/apis/tomorrow-io/tomorrow-io-insights-api/) — Define and manage reusable Insights — named rules combining Tomorrow.io data layers, operators, and thresholds — that power the Events and Alerts APIs.
- [Tomorrow.io Forecast API](https://apis.io/apis/tomorrow-io/tomorrow-io-forecast-api/) — 1h / 1d step weather forecast for the next 14 days.
- [Tomorrow.io Maps API](https://apis.io/apis/tomorrow-io/tomorrow-io-maps-api/) — Web Mercator tile service for weather layers.
- [Tomorrow.io Realtime API](https://apis.io/apis/tomorrow-io/tomorrow-io-realtime-api/) — Current weather conditions for a point or location.
- [Tomorrow.io Timelines API](https://apis.io/apis/tomorrow-io/tomorrow-io-timelines-api/) — Flexible timeline retrieval across any combination of fields and timesteps.
- [Tomorrow.io Climate API](https://apis.io/apis/tomorrow-io/tomorrow-io-climate-api/) — 30-year climate normals for a location.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (12)

Multi-step workflows that chain operations into a business task.

- [Tomorrow.io Alert Threshold Tuning](https://apis.io/arazzos/tomorrow-io/tomorrow-io-alert-threshold-tuning-workflow/)
- [Tomorrow.io Decommission a Monitored Location](https://apis.io/arazzos/tomorrow-io/tomorrow-io-decommission-location-workflow/)
- [Tomorrow.io Historical and Climate Normals Analysis](https://apis.io/arazzos/tomorrow-io/tomorrow-io-historical-and-normals-analysis-workflow/)
- [Tomorrow.io Insight-Driven Alert Setup](https://apis.io/arazzos/tomorrow-io/tomorrow-io-insight-driven-alert-setup-workflow/)
- [Tomorrow.io Insight-Scoped Event Query](https://apis.io/arazzos/tomorrow-io/tomorrow-io-insight-scoped-event-query-workflow/)
- [Tomorrow.io Location Severe Weather Events](https://apis.io/arazzos/tomorrow-io/tomorrow-io-location-severe-weather-events-workflow/)
- [Tomorrow.io Map Tile Precipitation Overlay](https://apis.io/arazzos/tomorrow-io/tomorrow-io-map-tile-precipitation-overlay-workflow/)
- [Tomorrow.io Realtime Snapshot then Timelines Deep Dive](https://apis.io/arazzos/tomorrow-io/tomorrow-io-realtime-then-timelines-deep-dive-workflow/)
- [Tomorrow.io Realtime vs Climate Normals Benchmark](https://apis.io/arazzos/tomorrow-io/tomorrow-io-realtime-vs-climate-normals-workflow/)
- [Tomorrow.io Route Weather Hazard Scan](https://apis.io/arazzos/tomorrow-io/tomorrow-io-route-weather-hazard-scan-workflow/)
- [Tomorrow.io Saved Location Realtime and Forecast](https://apis.io/arazzos/tomorrow-io/tomorrow-io-saved-location-realtime-forecast-workflow/)
- [Tomorrow.io Tag and Monitor a Location Cohort](https://apis.io/arazzos/tomorrow-io/tomorrow-io-tag-location-cohort-workflow/)

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Tomorrow Io Webhooks](https://apis.io/asyncapis/tomorrow-io/tomorrow-io-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [tomorrow-io](https://apis.io/servers/tomorrow-io/tomorrow-io/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Tomorrow.io Agentic Access](https://apis.io/agentic-access/tomorrow-io/tomorrow-io-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [Tomorrow.io Alert](https://apis.io/schemas/tomorrow-io/tomorrow-io-alert/)
- [ClimateNormalsRequest](https://apis.io/schemas/tomorrow-io/tomorrow-io-climate-normals-request/)
- [ClimateNormalsResponse](https://apis.io/schemas/tomorrow-io/tomorrow-io-climate-normals-response/)
- [Tomorrow.io Event](https://apis.io/schemas/tomorrow-io/tomorrow-io-event/)
- [HistoricalRequest](https://apis.io/schemas/tomorrow-io/tomorrow-io-historical-request/)
- [HistoricalResponse](https://apis.io/schemas/tomorrow-io/tomorrow-io-historical-response/)
- [Tomorrow.io Insight](https://apis.io/schemas/tomorrow-io/tomorrow-io-insight/)
- [Tomorrow.io Location](https://apis.io/schemas/tomorrow-io/tomorrow-io-location/)
- [RouteRequest](https://apis.io/schemas/tomorrow-io/tomorrow-io-route-request/)
- [RouteResponse](https://apis.io/schemas/tomorrow-io/tomorrow-io-route-response/)
- [Tomorrow.io Weather Values](https://apis.io/schemas/tomorrow-io/tomorrow-io-weather-values/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Tomorrow.io Weather Values Structure](https://apis.io/json-structure/tomorrow-io/tomorrow-io-weather-values-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Tomorrow Io Context](https://apis.io/jsonld/tomorrow-io/tomorrow-io-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Tomorrow.io Vocabulary](https://apis.io/vocabularies/tomorrow-io/tomorrow-io-vocabulary/)

#### Examples (5)

Example requests and responses.

- [Tomorrow.io Alert Example](https://apis.io/examples/tomorrow-io/tomorrow-io-alert-example/)
- [Tomorrow.io Events Example](https://apis.io/examples/tomorrow-io/tomorrow-io-events-example/)
- [Tomorrow.io Realtime Example](https://apis.io/examples/tomorrow-io/tomorrow-io-realtime-example/)
- [Tomorrow.io Route Example](https://apis.io/examples/tomorrow-io/tomorrow-io-route-example/)
- [Tomorrow.io Timelines Example](https://apis.io/examples/tomorrow-io/tomorrow-io-timelines-example/)

#### Collections (20)

Postman and Open Collection request collections.

- [Tomorrow.io Alerts API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-alerts-api/)
- [Tomorrow.io Alerts Events API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-events-api/)
- [Tomorrow.io Alerts Forecast API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-forecast-api/)
- [Tomorrow.io Alerts Historical API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-historical-api/)
- [Tomorrow.io Alerts Insights API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-insights-api/)
- [Tomorrow.io Alerts Locations API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-locations-api/)
- [Tomorrow.io Weather Maps API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-map-tiles-api/)
- [Tomorrow.io Alerts Maps API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-maps-api/)
- [Tomorrow.io Alerts Realtime API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-realtime-api/)
- [Tomorrow.io Alerts Route API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-route-api/)
- [Tomorrow.io Alerts Timelines API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-timelines-api/)
- [Tomorrow.io Weather API](https://apis.io/collections/tomorrow-io/open-tomorrow-io-weather-api/)
- [Tomorrow.io Alerts API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-alerts-api/)
- [Tomorrow.io Events API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-events-api/)
- [Tomorrow.io Historical Weather API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-historical-api/)
- [Tomorrow.io Insights API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-insights-api/)
- [Tomorrow.io Locations API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-locations-api/)
- [Tomorrow.io Weather Maps API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-map-tiles-api/)
- [Tomorrow.io Weather on Routes API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-route-api/)
- [Tomorrow.io Weather API](https://apis.io/collections/tomorrow-io/postman-tomorrow-io-weather-api/)

#### Overlays (11)

OpenAPI overlays, including conversational phrasing for each operation.

- [Tomorrow.io Alerts Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-alerts-api-phrasing-overlay/)
- [Tomorrow.io Climate Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-climate-api-phrasing-overlay/)
- [Tomorrow.io Events Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-events-api-phrasing-overlay/)
- [Tomorrow.io Forecast Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-forecast-api-phrasing-overlay/)
- [Tomorrow.io Historical Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-historical-api-phrasing-overlay/)
- [Tomorrow.io Insights Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-insights-api-phrasing-overlay/)
- [Tomorrow.io Locations Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-locations-api-phrasing-overlay/)
- [Tomorrow.io Maps Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-maps-api-phrasing-overlay/)
- [Tomorrow.io Realtime Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-realtime-api-phrasing-overlay/)
- [Tomorrow.io Route Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-route-api-phrasing-overlay/)
- [Tomorrow.io Timelines Api Phrasing Overlay](https://apis.io/overlays/tomorrow-io/tomorrow-io-timelines-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Tomorrow.io — jsonschema rules](https://apis.io/rules/tomorrow-io/tomorrow-io-jsonschema-spectral-rules/)
- [Tomorrow.io API Rules](https://apis.io/rules/tomorrow-io/tomorrow-io-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Tomorrow.io Authentication](https://apis.io/security/tomorrow-io/tomorrow-io-authentication/)
- [Tomorrow.io Domain Security](https://apis.io/security/tomorrow-io/tomorrow-io-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Tomorrow.io Plans Pricing](https://apis.io/plans/tomorrow-io/tomorrow-io-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Tomorrow.io Rate Limits](https://apis.io/rate-limits/tomorrow-io/tomorrow-io-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Tomorrow.io Finops](https://apis.io/finops/tomorrow-io/tomorrow-io-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.tomorrow.io/)
- [Documentation](https://docs.tomorrow.io)
- [Getting started](https://docs.tomorrow.io/reference/getting-started)
- [API reference](https://docs.tomorrow.io/reference/welcome)
- [Pricing](https://www.tomorrow.io/pricing/)
- [Sign up](https://app.tomorrow.io/signup)
- [Support](https://support.tomorrow.io)
- [Changelog](https://docs.tomorrow.io/reference/release-notes)
- [Blog](https://www.tomorrow.io/blog/)
- [Terms of service](https://www.tomorrow.io/legal/tos/)
- [Privacy policy](https://www.tomorrow.io/legal/privacy-policy/)
- [GitHub](https://github.com/Tomorrow-IO-API)
- [Status](https://status.tomorrow.io/)

## API Evangelist rating

**Kin Score 56.9** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 68.0 |
| Contract governance | 27.3 |
| Operational transparency | 26.2 |
| Developer ergonomics | 82.1 |
| Access clarity | 48.9 |

**Agent readiness 39.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/tomorrow-io/](https://apis.io/providers/tomorrow-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Tomorrow.io: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/tomorrow-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
