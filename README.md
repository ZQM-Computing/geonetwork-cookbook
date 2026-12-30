# GeoNetwork Cookbook — design and validate spatial metadata catalog workflows

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **GeoNetwork cookbook** for spatial metadata catalogs, harvesting, and CSW search. Patterns are drawn from the ZQM fleet's GeoNetwork 4.4.12 installs (Jetty bundle, port 8082) on all three Windows nodes (as of Oct 2026; verify against the current fleet), including its Elasticsearch index pairing on Node-3 and Node-4. It is intended for Data managers and catalog builders who publish discoverable metadata for geospatial assets. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Data managers and catalog builders who publish discoverable metadata for geospatial assets.

## Status

**Status:** Active, public — four design-stage examples with shell/fixture contracts. CI validates syntax, fixture structure, and HTTP failure handling; GeoNetwork/Elasticsearch endpoint behavior remains unverified on the fleet.

**What this repository is:** GeoNetwork patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- GeoNetwork 4.4.12 (Jetty bundle)
- Java 21 runtime
- Elasticsearch for the index pass (see elasticsearch-cookbook)

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four patterns retain explicit validation gates. Pattern 01's record-create/read-back sequence is design-only: the GeoNetwork 4.4.12 API path, `uuidProcessing` behavior, and ISO schema URL still require confirmation against a live instance. The current CI checks shell syntax, JSON/XML fixtures, and HTTP safety contracts; it does not run GeoNetwork or Elasticsearch. Review [pattern 01](examples/01-record-create/README.md) and its evidence requirements first. Do not post the synthetic record to a shared or public catalog until the endpoint and cleanup behavior have been verified on a disposable instance.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-record-create](examples/01-record-create/README.md) | Written; API validation pending | Creating and validating ISO metadata records |
| 02 | [02-harvest](examples/02-harvest/README.md) | Setup/list only; run/status pending | Harvesting remote catalogs on a schedule |
| 03 | [03-csw-search](examples/03-csw-search/README.md) | Written; endpoint validation pending | CSW search patterns for clients |
| 04 | [04-es-index](examples/04-es-index/README.md) | Written; mapping validation pending | The GeoNetwork → Elasticsearch indices: gn-records, gn-features, gn-searchlogs |

### Repository layout

```text
geonetwork-cookbook/
├── examples/          # four design-stage patterns with explicit runtime gates
├── tests/             # fixture and HTTP safety contracts
└── .github/workflows/ # shell/XML/JSON/contract CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The configured workflow checks shell syntax, parses the harvester JSON fixture and XML examples, and runs fixture/HTTP-safety contract tests. It does not start GeoNetwork 4.4.12 or Elasticsearch, execute metadata create/read-back, validate CSW responses, run harvest jobs, or inspect live index mappings. Pattern 01 remains design-only, and its endpoint/UUID behavior and schema URL require live validation. The other patterns retain their separate API, scheduler, and mapping gates.

### Additional validation notes

The configured workflow checks shell syntax, parses the harvester JSON fixture and XML examples, and runs fixture/HTTP-safety contract tests. It does not start GeoNetwork 4.4.12 or Elasticsearch, execute metadata create/read-back, validate CSW responses, run harvest jobs, or inspect live index mappings. Pattern 01 remains design-only, and its endpoint/UUID behavior and schema URL require live validation. The other patterns retain their separate API, scheduler, and mapping gates.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The synthetic ISO 19139 record uses a bounding box around the null-island area and explicitly describes a fictional dataset; it is not a real place or spatial observation. Confirm the record's declared CRS and axis order in the XML and target GeoNetwork configuration before using the pattern for real metadata. For each real record, preserve the source dataset's actual CRS, bounding-box convention, units, and vertical datum where relevant. Metadata coordinates describe the referenced resource; they do not reproject that resource.

### Additional coordinate-semantics notes

The synthetic ISO 19139 record uses a bounding box around the null-island area and explicitly describes a fictional dataset; it is not a real place or spatial observation. Confirm the record's declared CRS and axis order in the XML and target GeoNetwork configuration before using the pattern for real metadata. For each real record, preserve the source dataset's actual CRS, bounding-box convention, units, and vertical datum where relevant. Metadata coordinates describe the referenced resource; they do not reproject that resource.

## Data provenance and licensing

### Data provenance and licensing

Pattern 01's record is synthetic, with a fictional dataset identity and a title that explicitly says not to publish. It must never be mistaken for a real catalog entry. The other examples are design-stage and do not prove real metadata ingestion or harvesting. For real records, retain dataset owner/provider, source license, dates, lineage, quality statement, access constraints, and responsible contact. Repository code and fixtures are MIT-licensed; GeoNetwork, Elasticsearch, schemas, and described datasets retain their own terms.

### Additional provenance and licensing notes

Pattern 01's record is synthetic, with a fictional dataset identity and a title that explicitly says not to publish. It must never be mistaken for a real catalog entry. The other examples are design-stage and do not prove real metadata ingestion or harvesting. For real records, retain dataset owner/provider, source license, dates, lineage, quality statement, access constraints, and responsible contact. Repository code and fixtures are MIT-licensed; GeoNetwork, Elasticsearch, schemas, and described datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

No catalog-scale performance evidence is established. The repository does not benchmark metadata ingest, CSW query latency, harvest scheduling, Elasticsearch indexing, index consistency, or concurrent catalog users. The small synthetic record and fixture tests are not representative of production metadata volumes. Measure index growth, reindex behavior, harvest frequency, and query load on a disposable environment before operational deployment.

### Additional performance limits

No catalog-scale performance evidence is established. The repository does not benchmark metadata ingest, CSW query latency, harvest scheduling, Elasticsearch indexing, index consistency, or concurrent catalog users. The small synthetic record and fixture tests are not representative of production metadata volumes. Measure index growth, reindex behavior, harvest frequency, and query load on a disposable environment before operational deployment.

## Security

### Security

Use a dedicated GeoNetwork account with only the editor/API permissions required by the specific pattern. The example intentionally uses placeholders; do not embed real admin credentials or default passwords in scripts, fixtures, URLs, or logs. Restrict management/API endpoints to trusted networks, apply TLS and service-level authorization, and review metadata for private locations, restricted datasets, and sensitive contacts before publication. Confirm whether an insert can replace an existing UUID before using any replace behavior; use a disposable catalog for validation.

### Additional security notes

Use a dedicated GeoNetwork account with only the editor/API permissions required by the specific pattern. The example intentionally uses placeholders; do not embed real admin credentials or default passwords in scripts, fixtures, URLs, or logs. Restrict management/API endpoints to trusted networks, apply TLS and service-level authorization, and review metadata for private locations, restricted datasets, and sensitive contacts before publication. Confirm whether an insert can replace an existing UUID before using any replace behavior; use a disposable catalog for validation.

## Relationships

### Relationships

- **Search index relationship:** [Elasticsearch cookbook](https://github.com/ZQM-Computing/elasticsearch-cookbook) documents index mappings and queries; the GeoNetwork-to-Elasticsearch behavior in this repository is not yet validated.
- **Catalog metadata concepts:** [STAC cookbook](https://github.com/ZQM-Computing/stac-cookbook) covers a distinct spatiotemporal catalog format; it is a conceptual comparison, not a runtime dependency.
- **OGC publishing:** [GeoServer cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) covers service publication; no automated data flow is established.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [elasticsearch-cookbook](https://github.com/ZQM-Computing/elasticsearch-cookbook) — Single-node search indices, mappings, and queries
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC catalog creation, item validation, search API, bulk ops
- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services

### Additional repository relationships

- **Search index relationship:** [Elasticsearch cookbook](https://github.com/ZQM-Computing/elasticsearch-cookbook) documents index mappings and queries; the GeoNetwork-to-Elasticsearch behavior in this repository is not yet validated.
- **Catalog metadata concepts:** [STAC cookbook](https://github.com/ZQM-Computing/stac-cookbook) covers a distinct spatiotemporal catalog format; it is a conceptual comparison, not a runtime dependency.
- **OGC publishing:** [GeoServer cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) covers service publication; no automated data flow is established.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented fleet target is GeoNetwork 4.4.12 with Java 21 and an Elasticsearch pairing recorded on Node-3/Node-4 as of October 2026; verify those versions and topology before use. Python 3.14 is configured for the static workflow. Keep API paths, schema locations, UUID behavior, and index mappings marked unverified until live evidence is recorded.

### Roadmap

- Validate record create/read-back and CSW query response schemas against GeoNetwork 4.4.12.
- Confirm harvester run/status endpoint spellings before adding automated run commands.
- Verify Elasticsearch mappings and the Node-3/Node-4 index scope before asserting index-level behavior.

### Additional maintenance notes

Maintained independently by ZQM Computing. The documented fleet target is GeoNetwork 4.4.12 with Java 21 and an Elasticsearch pairing recorded on Node-3/Node-4 as of October 2026; verify those versions and topology before use. Python 3.14 is configured for the static workflow. Keep API paths, schema locations, UUID behavior, and index mappings marked unverified until live evidence is recorded.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software, schemas, and datasets retain their own terms.

### Additional license notes

MIT — see [LICENSE](LICENSE). Third-party software, schemas, and datasets retain their own terms.
