# Installation and runtime prerequisites

## Current scope

The four GeoNetwork patterns are design-stage. The current CI checks syntax and fixtures; it does not launch GeoNetwork or Elasticsearch. There is no verified local quickstart and no Compose deployment manifest in this repository.

## Required software

- GeoNetwork 4.4.12 Jetty bundle (the version described by the cookbook).
- Java 21 runtime.
- Elasticsearch only for the index-pairing pattern. The cookbook does not establish a verified GeoNetwork/Elasticsearch compatibility matrix; do not infer one from separate fleet observations.
- Bash or PowerShell for the documented HTTP/API passes.
- A disposable local instance and synthetic-only catalog for any future write test.

Obtain GeoNetwork from the official [GeoNetwork downloads and documentation](https://geonetwork-opensource.org/). Verify the release's supported Java runtime in its release-specific documentation before installing. Install Java 21 from a trusted OS/vendor package source and verify:

```bash
java -version
```

On Windows PowerShell use the same command.

## Elasticsearch pairing

Follow the separate [Elasticsearch cookbook](https://github.com/ZQM-Computing/elasticsearch-cookbook) for its isolated single-node requirements. Do not start the pairing pattern until the exact GeoNetwork and Elasticsearch versions, API endpoints, index mappings, and security configuration have been validated together on a disposable environment.

## Validation and safety

No install or service-start command is claimed here because this repository does not yet contain a reproducible deployment definition. Before promoting a pattern, add a pinned deployment manifest, health checks, API read-back, and cleanup instructions. Never post the synthetic record to a shared/public catalog. Do not expose an unauthenticated service or disable security on a reachable interface.

**Status: prerequisites documented; runtime installation and GeoNetwork/Elasticsearch integration unverified.**
