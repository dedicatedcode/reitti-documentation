---
title: "Examples"
description: "Complete manifest and payload examples for each map extension renderer"
tags: [ "extensions", "map", "examples" ]
---

These examples are intentionally generic. They show the manifest shape and the corresponding payload. Replace the
hostnames, IDs, and data with your own.

## Polling icons

A viewport-aware `IconLayer` that is placed below Reitti's paths.

```json
{
  "id": "example-vehicle-icons",
  "name": "Vehicle Icons",
  "version": "1.0.0",
  "description": "Viewport-aware vehicle icons",
  "icon": "https://example.com/icon.png",
  "layers": [
    {
      "id": "vehicles",
      "name": "Vehicles",
      "type": "polling",
      "protocol": "http",
      "endpoint": "https://example.com/api/vehicles",
      "pollIntervalMs": 15000,
      "pollTrigger": "both",
      "renderer": "IconLayer",
      "format": "json",
      "dataPath": "vehicles",
      "minZoom": 11,
      "staleAfterMs": 60000,
      "placement": "below-paths",
      "zIndex": 10,
      "assets": {
        "iconUrl": "https://example.com/bus.svg",
        "iconSize": 36,
        "labelMinZoom": 13,
        "labelColor": [
          255,
          255,
          255,
          255
        ]
      },
      "mapping": {
        "idField": "id",
        "coordinateField": [
          "lon",
          "lat"
        ],
        "headingField": "bearing",
        "labelField": "label",
        "details": {
          "titleFields": [
            "label",
            "headsign"
          ],
          "titleSeparator": " — ",
          "status": {
            "field": "source",
            "values": {
              "live": {
                "label": "Live"
              }
            }
          },
          "rows": [
            {
              "label": "Next stop",
              "field": "nextStop"
            }
          ]
        }
      }
    }
  ]
}
```

Response:

```json
{
  "vehicles": [
    {
      "id": "vehicle-1",
      "lon": 13.405,
      "lat": 52.518,
      "bearing": 87,
      "label": "M4",
      "headsign": "Hauptbahnhof",
      "source": "live",
      "nextStop": "Alexanderplatz"
    }
  ]
}
```

## 3D models behind buildings

A `ScenegraphLayer` with two models and a tint color. `behind-buildings` makes the models occluded by 3D buildings
when the active map style provides building extrusions.

```json
{
  "id": "example-transit-models",
  "name": "Transit Models",
  "version": "1.0.0",
  "layers": [
    {
      "id": "vehicles",
      "name": "Vehicles",
      "type": "polling",
      "protocol": "http",
      "endpoint": "https://example.com/api/transit",
      "pollIntervalMs": 30000,
      "pollTrigger": "both",
      "renderer": "ScenegraphLayer",
      "format": "json",
      "dataPath": "vehicles",
      "minZoom": 10,
      "placement": "behind-buildings",
      "zIndex": -10,
      "assets": {
        "modelUrl": "https://example.com/bus.glb",
        "scale": 4,
        "labelMinZoom": 13,
        "models": {
          "bus": {
            "modelUrl": "https://example.com/bus.glb",
            "scale": 4,
            "minZoom": 12,
            "scaleReferenceZoom": 14,
            "zoomScaleExponent": 0.8
          },
          "tram": {
            "modelUrl": "https://example.com/tram.glb",
            "scale": 4,
            "minZoom": 12
          },
          "default": {
            "modelUrl": "https://example.com/bus.glb",
            "scale": 4,
            "minZoom": 10
          }
        }
      },
      "mapping": {
        "idField": "id",
        "coordinateField": [
          "lon",
          "lat"
        ],
        "headingField": "bearing",
        "modelField": "model",
        "colorField": "color",
        "labelField": "label",
        "previousCoordinateField": [
          "previousLon",
          "previousLat"
        ],
        "previousHeadingField": "previousBearing",
        "previousTimestampField": "previousUpdatedAt"
      }
    }
  ]
}
```

Response:

```json
{
  "vehicles": [
    {
      "id": "vehicle-1",
      "lon": 13.405,
      "lat": 52.518,
      "bearing": 87,
      "model": "tram",
      "color": [
        213,
        94,
        0,
        255
      ],
      "label": "M4",
      "previousLon": 13.401,
      "previousLat": 52.517,
      "previousBearing": 84,
      "previousUpdatedAt": "2026-11-23T08:20:00.000Z"
    }
  ]
}
```

The `previous*` fields seed the first animation for a new entity and the catch-up animation when the map tab becomes
visible again. See [Animation and previous positions](data-contract.md#animation-and-previous-positions).

## Static paths

A static `PathLayer` for route geometry.

```json
{
  "id": "example-routes",
  "name": "Example Routes",
  "version": "1.0.0",
  "layers": [
    {
      "id": "routes",
      "name": "Routes",
      "type": "static",
      "protocol": "http",
      "endpoint": "https://example.com/routes.geojson",
      "renderer": "PathLayer",
      "format": "geojson",
      "placement": "below-paths",
      "assets": {
        "lineColor": [
          38,
          139,
          210,
          180
        ],
        "lineWidth": 3
      }
    }
  ]
}
```

Response:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Route 1",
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
          ],
          [
            13.42,
            52.53
          ]
        ]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "name": "Route 2",
        "lineColor": [
          38,
          139,
          210,
          200
        ],
        "lineWidth": 2
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [
          [
            13.40,
            52.52
          ],
          [
            13.41,
            52.53
          ],
          [
            13.42,
            52.54
          ]
        ]
      }
    }
  ]
}
```

`properties.lineColor`, `properties.fillColor`, and `properties.lineWidth` style individual features. Features without
them use the layer's `assets` values.

GPX is also supported by `PathLayer`; use `"format": "gpx"` and a `application/gpx+xml` response.

## Static polygons

A static `PolygonLayer` for zones or areas.

```json
{
  "id": "example-zones",
  "name": "Example Zones",
  "version": "1.0.0",
  "layers": [
    {
      "id": "zones",
      "name": "Zones",
      "type": "static",
      "protocol": "http",
      "endpoint": "https://example.com/zones.geojson",
      "renderer": "PolygonLayer",
      "format": "geojson",
      "placement": "below-paths",
      "assets": {
        "fillColor": [
          240,
          173,
          78,
          70
        ],
        "lineColor": [
          240,
          173,
          78,
          220
        ],
        "lineWidth": 2
      }
    }
  ]
}
```

Response:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Zone A"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              13.40,
              52.51
            ],
            [
              13.41,
              52.51
            ],
            [
              13.41,
              52.52
            ],
            [
              13.40,
              52.52
            ],
            [
              13.40,
              52.51
            ]
          ]
        ]
      }
    }
  ]
}
```

## Static bitmap

A georeferenced image overlay.

```json
{
  "id": "example-radar",
  "name": "Example Radar",
  "version": "1.0.0",
  "layers": [
    {
      "id": "radar",
      "name": "Radar",
      "type": "static",
      "protocol": "http",
      "endpoint": "https://example.com/radar.png",
      "renderer": "BitmapLayer",
      "format": "image",
      "placement": "above-buildings",
      "assets": {
        "bounds": [
          5.5,
          47.0,
          15.5,
          55.5
        ],
        "opacity": 0.6
      }
    }
  ]
}
```

The endpoint must return an `image/*` content type. `assets.bounds` is required and uses
`[west, south, east, north]`.

## Multiple layers in one extension

A manifest may contain several layers. Each layer is toggled independently and can use a different placement:

```json
{
  "id": "example-combined",
  "name": "Combined Example",
  "version": "1.0.0",
  "layers": [
    {
      "id": "base-routes",
      "name": "Base routes",
      "type": "static",
      "protocol": "http",
      "endpoint": "https://example.com/routes.geojson",
      "renderer": "PathLayer",
      "format": "geojson",
      "placement": "below-paths",
      "assets": {
        "lineColor": [
          38,
          139,
          210,
          180
        ],
        "lineWidth": 2
      }
    },
    {
      "id": "vehicles",
      "name": "Vehicles",
      "type": "polling",
      "protocol": "http",
      "endpoint": "https://example.com/vehicles",
      "renderer": "IconLayer",
      "format": "json",
      "dataPath": "vehicles",
      "placement": "top",
      "assets": {
        "iconUrl": "https://example.com/bus.svg",
        "iconSize": 32
      },
      "mapping": {
        "idField": "id",
        "coordinateField": [
          "lon",
          "lat"
        ],
        "headingField": "bearing"
      }
    }
  ]
}
```
