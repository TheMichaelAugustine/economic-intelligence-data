# Economic Intelligence Data

## The data foundation for reading Economic Life

Economic Intelligence requires more than operator records. It requires a disciplined way to represent the external economy, connect external conditions to operator activity and preserve the source, date and freshness of every reading.

This repository documents the public-safe data architecture behind Juliana’s Economic Intelligence work.

## The Economic Data Layer

The Economic Data Layer holds external readings with:

- Named primitive.
- Source institution or provider.
- Geography.
- As-of date.
- Observation window.
- Publication lag.
- Freshness limit.
- Confirmation status.
- Provenance.

External readings are reference data. They are not operator events. Sense joins them to operator activity at read time.

## Initial source registry

| Code | Data | Source |
| --- | --- | --- |
| S1 | Consumer prices by category | National Bureau of Statistics CPI |
| S2 | Selected food prices and state averages | National Bureau of Statistics Food Prices Watch |
| S3 | Official dollar rate | Central Bank of Nigeria NFEM / official rate publications |
| S4 | Supporting official-rate cross-check | Frankfurter mirror of official rates |
| S5 | Monetary Policy Rate | Central Bank of Nigeria Monetary Policy Committee |
| S6 | CPI category weights and structure | National Bureau of Statistics |
| S7 | Release calendars | NBS and CBN calendars |
| S8 | Parallel dollar rate | Named private market source, subject to access and licensing |

Source access, licensing and freshness must be confirmed before a reading becomes active in production.

## Repository map

- [Economic primitives](docs/economic-primitives.md)
- [Source registry](docs/source-registry.md)
- [Freshness and stale-data rules](docs/freshness-rules.md)
- [Provenance model](docs/provenance.md)
- [Reference-data lifecycle](docs/reference-data-lifecycle.md)
- [External intelligence classes](docs/external-intelligence.md)
- [Data governance](docs/data-governance.md)
- [Sample schemas](schemas/)

This repository contains documentation and synthetic examples. It does not publish credentials, paid API keys, restricted datasets or personal data.
