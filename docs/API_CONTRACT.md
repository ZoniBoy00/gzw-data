# GZW Data API response contract

This document describes the stable JSON envelopes exposed by `/api/v1`. The
legacy `/api` prefix currently exposes the same contract, but new integrations
should use the versioned prefix.

For a human-readable endpoint reference, integration examples, and the official
JavaScript/TypeScript client, start at [GZW Data documentation](https://gzw-data.dev/docs/).
The [SDK guide](https://gzw-data.dev/docs/sdk/) covers runtime dataset discovery
and the distinction between live API metadata and compile-time autocomplete.
See [data sources and licensing](../DATA_LICENSE.md) for the distinction
between the MIT-licensed code and third-party data or assets.

Examples below illustrate response shapes; counts and timestamps depend on the
current data snapshot and response time.

## Common response metadata

Successful and error responses include:

- `source`: always `GZW Data API`
- `timestamp`: ISO 8601 timestamp for the response
- `dataVersion`: timestamp of the published scraper snapshot, or `null` when
  no dataset snapshot is available

Data responses also include a `data` property. The shape of `data` depends on
the route.

## Collection responses

Paginated dataset routes return an array in `data` and pagination metadata:

```json
{
  "data": [{ "id": "ak-12", "name": "AK-12" }],
  "count": 1,
  "page": 1,
  "perPage": 50,
  "total": 44,
  "totalPages": 1,
  "source": "GZW Data API",
  "timestamp": "2026-09-20T08:00:00.000Z",
  "dataVersion": "2026-09-14T13:05:54.486874Z"
}
```

- `count` is the number of records in the current response.
- `total` is the number of records after filters and before pagination.
- `totalPages` is calculated from `total` and `perPage`.
- `page` starts at `1`.
- `perPage` defaults to `50` and is capped at `500`.

When pagination is disabled with `all=true`, or when a route returns an
unpaginated collection, the pagination fields are omitted. `data` remains an
array and `count` remains its length.

## Single-record responses

A successful canonical-ID request, or a reviewed legacy alias, returns one object
in `data`, not an array:

```http
GET /api/v1/weapons/ak-12
```

```json
{
  "data": {
    "id": "ak-12",
    "name": "AK-12"
  },
  "source": "GZW Data API",
  "timestamp": "2026-09-20T08:00:00.000Z",
  "dataVersion": "2026-09-14T13:05:54.486874Z"
}
```

Unknown IDs return `404` with `RECORD_NOT_FOUND`. Records preserve their original
source values. An additive `numeric_values` object may expose only unambiguous,
unit-bearing numeric projections, for example `weight: { value: 3.553, unit: "kg" }`;
ambiguous formats and unrecognized units are skipped. When a reviewed legacy ID
is requested, the response contains the record's canonical current `id`. Legacy
aliases are explicit entries in `data/_id_aliases.json`; they are never inferred
from similar names.

## Metadata and schema responses

`GET /api/v1/metadata` returns a dataset registry. Each dataset entry includes
its name, item count, observed fields, and capabilities. Use
`GET /api/v1/metadata/{dataset}` for one dataset, or add `?full=true` for
field types, optionality, nullability, and examples.

`GET /api/v1/schema/{dataset}` returns the machine-readable schema for one
dataset. The schema and OpenAPI document are generated from the same metadata
source as the metadata endpoints.

Example metadata entry:

```json
{
  "name": "weapons",
  "file": "weapons.json",
  "itemCount": 44,
  "fields": ["id", "image", "name"],
  "capabilities": {
    "operations": ["list", "get", "filter", "sort", "paginate"],
    "filters": { "supported": true, "fields": ["id", "image", "name"] },
    "sorting": {
      "supported": true,
      "fields": ["id", "image", "name"],
      "directions": ["asc", "desc"]
    },
    "counts": {
      "supported": true,
      "includesTotal": true,
      "includesPageCount": true
    }
  }
}
```

Clients should use capabilities metadata instead of guessing which fields a
dataset supports. Dataset entries may also include `lastScrapedAt` and
`sourcePages`, where each source page identifies a MediaWiki title and its
revision ID. Metadata responses include `lastFullScrapeAt` when a completed
full-scrape timestamp is available; per-dataset timestamps are authoritative
when datasets were updated at different times.

## Error responses

All HTTP errors use the same envelope and a stable `error.code`:

```json
{
  "error": {
    "code": "DATASET_NOT_FOUND",
    "message": "Dataset data not found",
    "dataset": "does-not-exist",
    "docs": "/api/v1/spec"
  },
  "source": "GZW Data API",
  "timestamp": "2026-09-20T08:00:00.000Z",
  "dataVersion": "2026-09-14T13:05:54.486874Z"
}
```

Common codes include:

- `DATASET_NOT_FOUND` — the requested dataset does not exist.
- `RECORD_NOT_FOUND` — the dataset exists, but the requested ID does not.
- `ENDPOINT_NOT_FOUND` — the route is not supported.
- `INVALID_REQUEST` — query parameters or request data are invalid.
- `METHOD_NOT_ALLOWED` — the route accepts `GET` only, apart from CORS `OPTIONS`.
- `RATE_LIMITED` — the active instance limit was exceeded.
- `INTERNAL_ERROR` — an unexpected server-side error occurred.

Rate-limited responses additionally include `error.retryAfter` in seconds and
the `Retry-After` HTTP header.

## Related and export responses

`GET /api/v1/items/{id}/context` returns an object in `data` containing
`item`, `vendors`, `references`, `referenceCount`, and a note explaining that
references are textual matches from the current datasets, not guaranteed
in-game relationships.

`GET /api/v1/export/{dataset}` returns an array in `data` plus an `export`
object containing `dataset`, `count`, and `maxRecords`. Exports are limited to
500 matching records and include `Content-Disposition` and
`X-Export-Record-Limit` headers.

## Version semantics

- `apiVersion` identifies the public route contract and is currently `v1`.
- `implementationVersion` identifies compatible implementation releases; production currently reports `4.7.0`.
- `dataVersion` identifies the current published scraper snapshot.
- `lastFullScrapeAt` identifies the latest completed full-scrape run, distinct
  from the snapshot timestamp. Per-dataset `lastScrapedAt` values identify when
  individual datasets were last saved by the scraper.

A data refresh changes `dataVersion`, not `apiVersion`. Removing or changing
the meaning or type of a public field requires a new API line, migration notes,
and a compatibility window.

## Optional record fields and retired legacy fields

Apart from `id` and `name`, record fields are optional: they exist only where
the source (the wiki, or GZW Items for values it supplies) provides them. Check
`optional` and `presentCount` in `/metadata` before relying on a field, and read
records defensively.

**Retired legacy fields (December 2026).** The out-of-date game-file datasets
and corrections were retired with scraper 5.0.0 and API 4.7.0, but some of the
values they had merged into wiki datasets stayed in the data as leftovers
because the scraper carries a field forward when a record loses it. The
15 December 2026 refresh dropped the remaining ones once their coverage fell
under the preservation threshold. No source provides them any more, and they
are not coming back:

| Dataset | Dropped fields |
|---|---|
| `magazines` | `caliber`, `size_change_vertical` |
| `stocks` | `weapon_handling`, `size_change_horizontal` |
| `suppressors` | `weapon_handling` |
| `pistol_grips` | `weapon_handling`, `size_change_vertical`, `buy_price` (4 records) |
| `collimators` | `magnification` |
| `scopes` | `weapon_handling` |

`weapon_handling` had already left other datasets in November 2026. The fields
were never part of the stable contract (`_metadata.json` and `_manifest.json`).
A magazine's caliber is still part of its item name.
