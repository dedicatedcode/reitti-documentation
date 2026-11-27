---
title: "Manifest Reference"
description: "Complete reference for the Reitti map extension manifest, layer, asset, and mapping keys"
tags: [ "extensions", "map", "reference" ]
---

This page describes every key Reitti currently understands. Unknown keys are ignored, but they are not part of the
public contract and may change or conflict with future keys.

## Manifest object

```json
{
  "$schema": "https://reitti.dev/schemas/extension-manifest.v1.json",
  "id": "example-extension",
  "name": "Example Extension",
  "version": "1.0.0",
  "description": "What this extension shows",
  "icon": "https://example.com/icon.png",
  "layers": []
}
```

| Key           | Required | Type   | Rules                                                                                      |
|---------------|----------|--------|--------------------------------------------------------------------------------------------|
| `$schema`     | no       | string | Optional schema hint. Reitti does not fetch it.                                            |
| `id`          | yes      | string | 1–64 characters matching `[A-Za-z0-9][A-Za-z0-9_-]*`. Must be unique across registrations. |
| `name`        | yes      | string | Display name, 1–256 characters.                                                            |
| `version`     | yes      | string | Informational version, 1–64 characters.                                                    |
| `description` | no       | string | Up to 1000 characters.                                                                     |
| `icon`        | no       | URL    | Absolute or manifest-relative HTTP(S) URL. Fetched through Reitti's asset proxy.           |
| `layers`      | yes      | array  | At most 50 layer objects.                                                                  |

`manifest.icon` is shown next to the extension in the map controls and extension settings. It does not replace a
layer's `assets.iconUrl`.

## Layer object

```json
{
  "id": "vehicles",
  "name": "Vehicles",
  "description": "Live vehicle positions",
  "type": "polling",
  "protocol": "http",
  "endpoint": "https://example.com/vehicles",
  "pollIntervalMs": 15000,
  "pollTrigger": "both",
  "renderer": "IconLayer",
  "format": "json",
  "dataPath": "vehicles",
  "minZoom": 10,
  "staleAfterMs": 60000,
  "placement": "below-paths",
  "zIndex": 0,
  "assets": {},
  "mapping": {}
}
```

| Key              | Required     | Type    | Rules                                                                                                         |
|------------------|--------------|---------|---------------------------------------------------------------------------------------------------------------|
| `id`             | yes          | string  | 1–64 characters matching `[A-Za-z0-9][A-Za-z0-9_-]*`. Must be unique within the manifest, case-insensitively. |
| `name`           | no           | string  | Display name, 1–256 characters. Defaults to `id`.                                                             |
| `description`    | no           | string  | Tooltip text, up to 1000 characters.                                                                          |
| `type`           | yes          | enum    | `static`, `polling`, or `streaming`. `streaming` is parsed but not loaded.                                    |
| `protocol`       | yes          | enum    | `http`, `websocket`, or `sse`. Only `http` layers are loaded.                                                 |
| `endpoint`       | yes          | URL     | Absolute or manifest-relative HTTP(S) URL, up to 2048 characters.                                             |
| `pollIntervalMs` | polling only | integer | 1000–86400000. Defaults to `30000`. Invalid on `static` layers.                                               |
| `pollTrigger`    | no           | enum    | `interval`, `viewport`, or `both`. Defaults to `interval`. Only meaningful for polling layers.                |
| `renderer`       | yes          | enum    | `IconLayer`, `ScenegraphLayer`, `PathLayer`, `PolygonLayer`, or `BitmapLayer`.                                |
| `format`         | no           | enum    | `json`, `geojson`, `gpx`, or `image`. Defaults to `json`. Must match the renderer.                            |
| `dataPath`       | no           | string  | Dot/bracket path to the entity array for `IconLayer` and `ScenegraphLayer`. Up to 256 characters.             |
| `minZoom`        | no           | integer | 0–30. The layer is hidden below this zoom. Defaults to no layer-level floor.                                  |
| `staleAfterMs`   | no           | integer | 1000–86400000. Stale-data handling for polling layers.                                                        |
| `placement`      | no           | enum    | `behind-buildings`, `above-buildings`, `below-paths`, or `top`. Defaults to `top`.                            |
| `zIndex`         | no           | integer | −10000 to 10000. Defaults to `0`. Orders layers within the same placement.                                    |
| `assets`         | no           | object  | Renderer-specific appearance. See below.                                                                      |
| `mapping`        | no           | object  | Declarative entity fields. See below.                                                                         |

## Layer types and polling

### `static`

A static layer is fetched when it is enabled, when the selected date changes, and after a page reload. It is not
polled on an interval. Static payloads are cached in the browser for the current page session and by Reitti's proxy for
five minutes.

Static layers still receive the `date` query parameter when the map has a selected date. Return an empty payload for
dates you do not support.

Static layers do not retry automatically after a failed request. Toggle the layer or reload the page to retry.

### `polling`

Polling layers fetch an initial payload and then follow `pollTrigger`:

| `pollTrigger` | Behaviour                                                                                                      |
|---------------|----------------------------------------------------------------------------------------------------------------|
| `interval`    | Fetch immediately, then every `pollIntervalMs`. No viewport parameters are sent.                               |
| `viewport`    | Fetch immediately, then after map movement or resize (150 ms debounce) and when the date changes. No interval. |
| `both`        | Combine interval polling with viewport-triggered refreshes.                                                    |

`interval` is the default. `viewport` is useful for large datasets that should only be requested for the current
screen. `both` keeps a layer fresh while the user is not moving the map.

Failed polling requests are retried with exponential backoff, capped at 60 seconds. HTTP `401`, `403`, `404`, and `410`
also cause the browser to refresh the extension catalogue.

Polling pauses while the browser tab is hidden. When the tab becomes visible again, Reitti refreshes immediately and
resynchronises entity layers from their last rendered position or, after a longer absence, from the optional
previous-position fields. See [Tab visibility and resume](data-contract.md#tab-visibility-and-resume).

## Renderer and format combinations

| Renderer          | Supported formats        | Recommended use                                                  |
|-------------------|--------------------------|------------------------------------------------------------------|
| `IconLayer`       | `json`, `geojson`, `gpx` | `json` with `dataPath` to an entity array.                       |
| `ScenegraphLayer` | `json`                   | `json` with `dataPath` to an entity array and `assets.modelUrl`. |
| `PathLayer`       | `geojson`, `json`, `gpx` | `geojson` or `gpx` for line geometry.                            |
| `PolygonLayer`    | `geojson`, `json`        | `geojson` for polygon geometry.                                  |
| `BitmapLayer`     | `image`                  | A georeferenced image with `assets.bounds`.                      |

`PathLayer` and `PolygonLayer` interpret `json` and `geojson` payloads as GeoJSON. `dataPath` is ignored for those
renderers. GPX is parsed into paths; it is practical for `PathLayer` but does not produce polygons for
`PolygonLayer`.

## Layer placement

`placement` controls where an extension layer sits relative to Reitti's map and its own rendered paths. `zIndex`
orders extension layers within the same placement. Lower `zIndex` values render further back; ties are resolved by
extension ID and layer ID.

The typical effective stack, from bottom to top:

```text
base map and roads
  behind-buildings
3D buildings
  above-buildings
map labels
  below-paths
Reitti paths, trips, and markers
  top
```

| Value              | Position                                                        | Mechanism                                                                                                                                      |
|--------------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `behind-buildings` | Below 3D building extrusions                                    | Interleaved deck.gl layer before the first building layer. Its position relative to roads and other layers depends on the style's layer order. |
| `above-buildings`  | Above 3D buildings, below the next style layer (usually labels) | Interleaved layer after the last building layer and before the next layer.                                                                     |
| `below-paths`      | Above map labels, below Reitti's core layers                    | Deck layer inserted after terrain and before Reitti's paths.                                                                                   |
| `top`              | Above all Reitti layers                                         | Deck layer appended last. This is the default.                                                                                                 |

Placement applies to every deck.gl layer generated by the extension layer, including model groups and labels.

`behind-buildings` keeps depth testing enabled, so 3D buildings occlude the layer. The other placements render
without depth testing against the base map, so they remain visible above buildings; layer order still decides whether
they sit below or above Reitti's paths.

When terrain is enabled, extension layers are draped onto the terrain height so ground-level models, icons, paths, and
labels remain above the terrain mesh. `behind-buildings` still respects building depth testing.

### Style fallbacks

Building placements depend on the active map style:

- If the style has no `fill-extrusion` layer whose ID or source layer contains `building`, `behind-buildings` falls
  back to `above-buildings`.
- If there is no symbol layer to anchor `above-buildings`, it falls back to `top`.
- Raster map styles have no building or symbol layers, so both building placements fall back to `top`.
- If Reitti cannot use an interleaved deck.gl overlay, building placements fall back to `top`.

`behind-buildings` only has a visible occlusion effect in 3D with a style that renders 3D buildings. In 2D it behaves
like a normal lower layer.

## Asset keys

`assets` is renderer-specific. Unknown keys are preserved but ignored by the renderer.

### Labels and icons

| Key            | Type   | Default         | Used by                               |
|----------------|--------|-----------------|---------------------------------------|
| `iconUrl`      | URL    | manifest `icon` | `IconLayer`; fallback icon for icons. |
| `iconWidth`    | number | `48`            | Icon texture width.                   |
| `iconHeight`   | number | `48`            | Icon texture height.                  |
| `anchorY`      | number | `24`            | Icon anchor offset.                   |
| `iconSize`     | number | `32`            | Icon size in CSS pixels.              |
| `color`        | color  | white           | `IconLayer` tint color.               |
| `labelMinZoom` | number | `12`            | Minimum zoom for labels.              |
| `labelSize`    | number | `12`            | Label text size in CSS pixels.        |
| `labelColor`   | color  | white           | Default label color.                  |
| `labelOffsetY` | number | `10`            | Extra vertical label offset.          |

Label settings apply whenever `mapping.labelField` is set, regardless of renderer.

### Scenegraph models

`ScenegraphLayer` requires `assets.modelUrl`. The model URL is the default fallback for entity model names that do not
match a `models` entry.

| Key           | Type        | Default     | Description                                     |
|---------------|-------------|-------------|-------------------------------------------------|
| `modelUrl`    | URL         | required    | Default GLB model.                              |
| `scale`       | number      | `1`         | Model scale multiplier.                         |
| `modelScale`  | `[x, y, z]` | `[1, 1, 1]` | Per-axis scale passed to deck.gl.               |
| `translation` | `[x, y, z]` | `[0, 0, 0]` | Model translation.                              |
| `models`      | object      | none        | Map of entity model names to model definitions. |

Each `models.<name>` entry accepts:

| Key                  | Type        | Default               | Description                                                             |
|----------------------|-------------|-----------------------|-------------------------------------------------------------------------|
| `modelUrl`           | URL         | none                  | GLB URL for this model. Required when the entry is selected.            |
| `scale`              | number      | `assets.scale`        | Model scale multiplier.                                                 |
| `scaleReferenceZoom` | number      | none                  | Zoom at which the model uses its base scale. Enables zoom compensation. |
| `maxZoomScale`       | number      | `192`                 | Upper bound for zoom compensation.                                      |
| `zoomScaleExponent`  | number      | `1`                   | Zoom compensation curve.                                                |
| `minZoom`            | integer     | none                  | Hide this model below this zoom.                                        |
| `labelMinZoom`       | number      | `assets.labelMinZoom` | Hide labels for this model below this zoom.                             |
| `modelScale`         | `[x, y, z]` | `assets.modelScale`   | Per-axis scale.                                                         |
| `translation`        | `[x, y, z]` | `assets.translation`  | Model translation.                                                      |

The entity's `mapping.modelField` selects `assets.models[value]`. If there is no match, `assets.models.default` is
used, then the `assets` object itself. Models point along glTF `-Z`; Reitti maps that convention to clockwise bearings.

### Path and polygon styling

| Key         | Type   | Default               | Used by                                                  |
|-------------|--------|-----------------------|----------------------------------------------------------|
| `lineColor` | color  | `[38, 139, 210, 220]` | `PathLayer` and `PolygonLayer`.                          |
| `lineWidth` | number | `3` / `2`             | Line width in pixels. Paths default to 3, polygons to 2. |
| `fillColor` | color  | `[38, 139, 210, 70]`  | `PolygonLayer` fill.                                     |

These values are defaults. Individual GeoJSON features can override `lineColor`, `fillColor`, and `lineWidth` through
their `properties`; see the [data contract](data-contract.md#per-feature-styling). GPX payloads always use the layer
defaults.

### Bitmap styling

| Key       | Type                         | Default  | Description                     |
|-----------|------------------------------|----------|---------------------------------|
| `bounds`  | `[west, south, east, north]` | required | Geographic bounds of the image. |
| `opacity` | number                       | `0.8`    | Image opacity.                  |

## Mapping keys

`mapping` tells Reitti which fields in each entity to use. Field values support dot and bracket paths, for example
`position.lon` or `positions[0].lat`.

| Key                       | Type                   | Default          | Description                                                                             |
|---------------------------|------------------------|------------------|-----------------------------------------------------------------------------------------|
| `idField`                 | string                 | index            | Stable entity ID used for animation and popup selection. Strongly recommended.          |
| `coordinateField`         | array                  | `["lon", "lat"]` | Two or three field paths: longitude, latitude, optional altitude.                       |
| `headingField`            | string                 | none             | Clockwise degrees from north.                                                           |
| `labelField`              | string                 | none             | Text shown in labels above `labelMinZoom`.                                              |
| `labelColorField`         | string                 | none             | Per-entity label color.                                                                 |
| `modelField`              | string                 | none             | Selects an entry from `assets.models` for `ScenegraphLayer`.                            |
| `colorField`              | string                 | none             | Tint color for `ScenegraphLayer`.                                                       |
| `previousCoordinateField` | `[lonField, latField]` | none             | Previous position used to seed interpolation for new entities and after tab resume.     |
| `previousHeadingField`    | string                 | none             | Previous heading used to seed interpolation for new entities and after tab resume.      |
| `previousTimestampField`  | string                 | none             | Previous position timestamp. Controls the first animation duration and resume catch-up. |

### Entity details

`mapping.details` configures the popup shown when an entity is clicked.

```json
{
  "details": {
    "titleFields": [
      "line",
      "headsign"
    ],
    "titleSeparator": " — ",
    "status": {
      "field": "positionSource",
      "values": {
        "live": {
          "label": "Live"
        },
        "estimated": {
          "label": "Estimated"
        }
      }
    },
    "rows": [
      {
        "label": "Next stop",
        "field": "nextStopName",
        "timeField": "nextArrival"
      },
      {
        "label": "Delay",
        "field": "delayText"
      },
      {
        "label": "Operator",
        "field": "operator"
      }
    ]
  }
}
```

| Key                | Type   | Default                       | Description                                       |
|--------------------|--------|-------------------------------|---------------------------------------------------|
| `titleFields`      | array  | `[labelField]` or `[idField]` | Fields joined for the popup title.                |
| `titleSeparator`   | string | `" — "`                       | Separator between title fields.                   |
| `status.field`     | string | none                          | Field whose raw value selects a status badge.     |
| `status.values`    | object | none                          | Raw value → `{ "label": "..." }` mapping.         |
| `rows`             | array  | `[]`                          | Additional popup rows.                            |
| `rows[].label`     | string | required                      | Row label.                                        |
| `rows[].field`     | string | required                      | Row value field.                                  |
| `rows[].timeField` | string | none                          | Optional time value appended after the row value. |

Rows with missing or empty values are omitted. Time values are shown in the browser's local time.

## Coordinate, heading, and color conventions

- Coordinates are WGS84 longitude/latitude. An optional third coordinate is treated as altitude.
- Headings are clockwise degrees from north.
- Colors are `[r, g, b]` or `[r, g, b, a]` arrays with channels from 0 to 255.
- `mapping.colorField` additionally accepts `#rrggbb` and `#rrggbbaa` strings. Other color fields should use arrays.

## Path syntax

`dataPath`, `coordinateField`, and the detail fields use the same simple path reader:

- `vehicles` — object property.
- `$.vehicles` — optional leading `$.` is ignored.
- `groups[0].items` — numeric array index in brackets.
- `position.lat` — nested object property.

## Validation and limits

| Item                        | Limit            |
|-----------------------------|------------------|
| Manifest body               | 1 MiB            |
| Layers per manifest         | 50               |
| Extension name              | 256 characters   |
| Version                     | 64 characters    |
| Description                 | 1000 characters  |
| Layer name                  | 256 characters   |
| Layer description           | 1000 characters  |
| Endpoint URL                | 2048 characters  |
| Icon / asset URL            | 2048 characters  |
| `dataPath`                  | 256 characters   |
| `pollIntervalMs`            | 1000–86400000 ms |
| `staleAfterMs`              | 1000–86400000 ms |
| `minZoom`                   | 0–30             |
| `zIndex`                    | −10000–10000     |
| Metadata nesting            | 8 levels         |
| Metadata entries per object | 1000             |
| Metadata string             | 2048 characters  |

Extension IDs, layer IDs, and model IDs share the same pattern: a letter or digit followed by letters, digits,
underscores, or hyphens, up to 64 characters.

## Stale data

For polling layers, Reitti can hide data that has expired:

- If `staleAfterMs` is set, entities with an `updatedAt` timestamp older than the cutoff are filtered out on every
  refresh. Entities without `updatedAt` are kept.
- If no successful poll occurs within `staleAfterMs`, the browser clears the layer and shows it as expired.
- For `interval` and `both` layers, the default stale timeout is `max(90 seconds, 3 × pollIntervalMs)`.
- For `viewport`-only layers, the stale timeout is only active when `staleAfterMs` is set.

`updatedAt` is a fixed top-level entity field. It is not configurable through `mapping`.

## Output-only fields

`unsupportedLayers` appears in the stored manifest and in the admin settings, but extension authors do not set it.
Reitti populates it with layer IDs that use streaming or non-HTTP protocols.
