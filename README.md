# Packrift Freight Readiness Atlas Source Package

This repository is the public source package for the already-live Packrift Freight Readiness Atlas:

https://packrift-freight-readiness-atlas.vercel.app/

The atlas is a static, public-safe freight-readiness reference for Packrift packaging SKUs. It publishes banded freight evidence, delivery buckets, route classes, origin/zone/service rollups, and canonical Packrift product links.

## Contents

- `data/freight-readiness-observations.jsonl`: public freight-readiness observations.
- `data/freight-readiness-skus.csv` and `data/freight-readiness-zones.csv`: public SKU and zone summaries.
- `data/stats.json`: public summary counts and rollups.
- `data/field-dictionary.json` and `data/freight-readiness.schema.json`: field definitions and schema.
- `sku/`, `zones/`, `origins/`, `services/`, and `route-classes/`: static HTML evidence pages.
- `llms.txt`, `agent-manifest.json`, `.well-known/*`, `openapi.json`, `datacite.json`, `datapackage.json`, and `dcat.jsonld`: public machine-readable descriptors.
- `sitemap.xml`, `robots.txt`, `CITATION.cff`, and `checksums.sha256`: discovery, citation, and integrity files.

## Public Counts

- Freight-readiness observations: `932`
- SKU pages: `69`
- Destination-zone pages: `10`
- Origin pages: `5`
- Service pages: `5`
- Route-class pages: `2`
- Public sitemap URLs: `118`
- Live canonical site: `https://packrift-freight-readiness-atlas.vercel.app/`

## Boundary

This source package is a public static snapshot. It is not a live quote, checkout total, carrier commitment, order approval system, delivery promise, or shipping-rate promise. It publishes banded public summaries and omits private commercial inputs, customer/order data, exact destinations, local source files, credentials, tokens, deployment state, and internal action labels.

The package also excludes local generator scripts, local QA receipts, Vercel project state, follow-up submission receipts, live-verification receipts, IndexNow receipts, and local source paths. Those files remain local evidence and are not part of this public source package.

## Count Treatment

For Packrift authority accounting:

- Count this GitHub repository as one verified third-party public source surface after public GitHub readback.
- Count a completed Software Heritage archive as one verified non-GitHub archive/source surface after public archive readback.
- Do not separately count raw file URLs, GitHub API URLs, README URLs, sitemap URLs, static atlas pages, the already-counted Freight Readiness Gateway, the already-counted live Vercel atlas, local files, or duplicate archive/readback URLs.

## Integrity

`checksums.sha256` contains SHA-256 digests for package files. Regenerate it from the repository root with:

```sh
find . -type f ! -path './.git/*' ! -name 'checksums.sha256' -print0 | sort -z | xargs -0 shasum -a 256 > checksums.sha256
```

