---
title: "Data Contract"
description: "What Reitti sends to a map extension and what the extension must return"
tags: [ "extensions", "map", "reference" ]
---

Reitti acts as a server-side proxy between the browser and the extension. The browser never calls the extension host
directly.

## Request flow

For a registered layer, the browser requests:

```text
GET /api/v1/extensions/{registrationId}/layers/{layerId}/data
```

Reitti then calls the layer's `endpoint` with the applicable query parameters and returns the upstream body to the
browser.

Assets are fetched through:

```text
GET /api/v1/extensions/{registrationId}/assets/{assetId}
```

Asset IDs are derived from the resolved asset URLs. Only assets declared in the manifest can be fetched.

## Request headers

| Header          | Value            | Notes                                                                               |
|-----------------|------------------|-------------------------------------------------------------------------------------|
| `Accept`        | Format-dependent | JSON, GeoJSON, GPX/XML, or `image/*`.                                               |
| `Cache-Control` | `no-cache`       | Reitti's own proxy cache still applies.                                             |
| `Authorization` | `Bearer <token>` | Only when a token is configured and the target has the same origin as the manifest. |

Reitti does not send browser cookies, arbitrary custom headers, or the user's Reitti API token.

## Query parameters

| Parameter | When it is sent                                                | Format                                |
|-----------|----------------------------------------------------------------|---------------------------------------|
| `date`    | Whenever the map has a selected date, normally the current day | `YYYY-MM-DD`                          |
| `bbox`    | Polling layers with `pollTrigger` `viewport` or `both`         | `west,south,east,north`, six decimals |
| `zoom`    | Polling layers with `pollTrigger` `viewport` or `both`         | Integer, 0–30                         |
| `width`   | Polling layers with `pollTrigger` `viewport` or `both`         | Integer CSS pixels, 1–4096            |
| `height`  | Polling layers with `pollTrigger` `viewport` or `both`         | Integer CSS pixels, 1–4096            |

`bbox` and `zoom` describe the current map viewport. `width` and `height` describe the map canvas size and can be used
to return resolution-dependent data.

Static layers and `interval` polling layers receive only `date` (when selected). They do not receive viewport
parameters.

### URL merging

Reitti appends parameters to the configured endpoint. If the endpoint already contains a parameter with the same name,
Reitti does not override it. Comparison is case-insensitive.

For example, this endpoint keeps its own `bbox` and still receives `zoom`, `width`, `height`, and `date`:

```text
https://example.com/data?bbox=fixed
```

This lets an extension opt out of viewport handling for a specific parameter. Unknown query parameters are preserved.

## Expected response

Reitti requires:

- HTTP status `2xx`.
- A supported `Content-Type`.
- A body within the configured limit.
- A response within the configured timeout.

| Layer format       | Accepted content types                                                        |
|--------------------|-------------------------------------------------------------------------------|
| `json` / `geojson` | `application/json`, `application/geo+json`, `application/*+json`              |
| `gpx`              | `application/gpx+xml`, `application/xml`, `text/xml`                          |
| `image`            | Any `image/*`                                                                 |
| Manifest           | `application/json`, `application/*+json`                                      |
| Assets             | `image/*`, `model/gltf-binary`, `model/gltf+json`, `application/octet-stream` |

Missing or empty content types are rejected.

Default body limits are 1 MiB for a manifest, 5 MiB for layer data, and 10 MiB for assets. Default timeouts are 5
seconds for connecting and 10 seconds for a complete request.

## JSON payloads

`IconLayer` and `ScenegraphLayer` expect JSON with an array of entities. Use `dataPath` to point at the array:

```json
{
  "vehicles": [
    {
      "id": "vehicle-1",
      "lon": 13.405,
      "lat": 52.518,
      "bearing": 87,
      "label": "M4",
      "model": "tram"
    }
  ]
}
```

With `"dataPath": "vehicles"`, Reitti reads `vehicles`. If the top-level value is already an array, omit `dataPath`.

Each entity is filtered before rendering:

- The configured `coordinateField` values must be present and numeric.
- Longitude must be within −180…180, latitude within −90…90.
- Entities without valid coordinates are dropped.

For polling layers with `staleAfterMs`, entities whose top-level `updatedAt` is older than the cutoff are also
dropped. Entities without `updatedAt` are kept.

## GeoJSON payloads

`PathLayer` and `PolygonLayer` accept a GeoJSON `FeatureCollection`, `Feature`, or bare geometry. `dataPath` is not
used for these renderers.

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Route 1"
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            13.40,
            52.51
          ],
          [
            13.41,
            52.52
          ]
        ]
      }
    }
  ]
}
```

- `LineString` and `MultiLineString` are drawn by `PathLayer`.
- `Polygon` and `MultiPolygon` are drawn by `PolygonLayer`.

### Per-feature styling

`PathLayer` and `PolygonLayer` read optional style values from each feature's `properties`. The layer-level `assets`stay
the default and are used whenever a feature omits a value or supplies an invalid one.

| Property    | Renderer                    | Accepted values                                        |
|-------------|-----------------------------|--------------------------------------------------------|
| `lineColor` | `PathLayer`, `PolygonLayer` | `[r, g, b]`, `[r, g, b, a]`, `#rrggbb`, or `#rrggbbaa` |
| `fillColor` | `PolygonLayer`              | same formats as `lineColor`                            |
| `lineWidth` | `PathLayer`, `PolygonLayer` | number from 0 to 64, in pixels                         |

```json
{
  "type": "Feature",
  "properties": {
    "name": "Access road",
    "lineColor": "#d9a441",
    "lineWidth": 4
  },
  "geometry": {
    "type": "LineString",
    "coordinates": [
      [
        13.40,
        52.51
      ],
      [
        13.41,
        52.52
      ]
    ]
  }
}
```

Features are styled independently, so a single layer can draw tracks in different colours and widths. `IconLayer`,
`ScenegraphLayer`, and `BitmapLayer` keep their existing asset-based styling. GPX payloads have no properties and always
use the layer `assets`.

## GPX payloads

`PathLayer` accepts GPX tracks and routes. `trkseg` and `rte` elements are parsed into paths. At least two points per
segment are required. Optional elevation is preserved.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<gpx version="1.1">
    <trk>
        <trkseg>
            <trkpt lat="52.51" lon="13.40">
                <ele>34</ele>
            </trkpt>
            <trkpt lat="52.52" lon="13.41">
                <ele>36</ele>
            </trkpt>
        </trkseg>
    </trk>
</gpx>
```

## Image payloads

`BitmapLayer` expects image bytes with an `image/*` content type. The manifest must provide
`assets.bounds = [west, south, east, north]`; Reitti cannot infer the georeference from the image.

## Animation and previous positions

`IconLayer` and `ScenegraphLayer` animate between polls.

- Reitti matches entities by `mapping.idField`.
- When an entity was present in the previous render, Reitti interpolates from its previous coordinates and heading to
  the new values over the layer's poll interval.
- When an entity appears for the first time, or when the layer resumes after the browser tab was hidden, Reitti can use
  optional previous-position fields to animate immediately:

```json
{
  "id": "vehicle-1",
  "lon": 13.405,
  "lat": 52.518,
  "bearing": 87,
  "previousLon": 13.401,
  "previousLat": 52.517,
  "previousBearing": 84,
  "previousUpdatedAt": "2026-11-23T08:20:00.000Z"
}
```

The fields are configured in the manifest:

```json
{
  "mapping": {
    "previousCoordinateField": [
      "previousLon",
      "previousLat"
    ],
    "previousHeadingField": "previousBearing",
    "previousTimestampField": "previousUpdatedAt"
  }
}
```

When `previousTimestampField` is present, the first animation duration is derived from the timestamp and clamped
between 500 milliseconds and the layer's poll interval. Without previous-position fields, a newly appearing entity is
shown stationary until the next poll, and a resumed layer snaps to the new position.

### Tab visibility and resume

Browsers pause timers and animation in a hidden tab, so Reitti suspends polling when the map page becomes hidden. On
return it refreshes the layer immediately and resynchronises entities:

- After a short absence, entities continue from their last rendered position and animate to the fresh payload.
- After a longer absence, Reitti uses the payload's previous-position fields to animate from the last server-reported
  position to the current one. This avoids jumping back to stale data and avoids standing still for a full poll
  interval.
- If the payload has no previous-position fields, Reitti snaps to the current position instead.

Provide previous-position fields for time-based data such as vehicles whenever possible; they keep both first
appearances and tab resumes smooth. The same fields are also used to catch up after a visibility pause.

`PathLayer`, `PolygonLayer`, and `BitmapLayer` replace their data immediately and do not interpolate.

## Popups

Clicking an `IconLayer` or `ScenegraphLayer` entity opens the popup configured by `mapping.details`. Popup content is
built from the entity fields; Reitti does not interpret domain-specific values.

The popup can show:

- A title assembled from `details.titleFields`.
- A status badge from `details.status`.
- Additional rows from `details.rows`, optionally with a formatted time.

Entities without an `idField` can still be selected, but selection and animation are less stable when the order of
the array changes.

## Caching

Reitti caches proxied data per extension revision, layer, viewport query, and date:

- Polling layers: `max(1 second, min(pollIntervalMs, 30 seconds))`.
- Static layers: 5 minutes.
- Concurrent identical requests are coalesced into one upstream request.

Browser responses are marked `Cache-Control: no-store`. The browser may still use its own in-memory current data for
animation and stale handling.

## Errors

| Situation                           | Browser receives |
|-------------------------------------|------------------|
| Unknown or disabled extension/layer | `404`            |
| Invalid viewport or date            | `400`            |
| Upstream timeout                    | `504`            |
| Upstream response too large         | `413`            |
| Unsupported upstream content type   | `415`            |
| Other upstream failure              | `502`            |

A `401`, `403`, `404`, or `410` from Reitti's proxy causes the browser to refresh the extension catalogue. This
handles deleted or disabled extensions.

For polling layers, a failed refresh marks the layer as stale if earlier data exists, otherwise as an error. A stale
layer is cleared after its stale timeout. Static layers do not retry automatically.

## What Reitti does not send

Reitti does not send:

- The user's identity or username.
- The user's Reitti API token.
- Stored location history.
- Browser cookies.
- Arbitrary custom headers.

Only the extension-specific bearer token, the map date, and the viewport parameters described above are sent.
