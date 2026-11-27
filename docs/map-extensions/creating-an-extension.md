---
title: "Creating an Extension"
description: "Build and register a minimal Reitti map extension"
tags: [ "extensions", "map" ]
---

This walkthrough creates a small polling extension that returns vehicle-like entities. It is intentionally generic;
the same steps apply to tracks, polygons, raster overlays, and 3D models.

## 1. Choose the layer model

| Requirement                                                           | Layer type | Poll trigger |
|-----------------------------------------------------------------------|------------|--------------|
| Data changes over time and should refresh regularly                   | `polling`  | `interval`   |
| Data is expensive and only needed while the user looks at an area     | `polling`  | `viewport`   |
| Data changes over time and should also refresh while the map is still | `polling`  | `both`       |
| Data is fixed for a day or a session                                  | `static`   | n/a          |

Use `static` for GeoJSON overlays, route geometry, and raster images. Use `polling` for live entities, measurements,
and anything that changes while the map is open.

## 2. Serve a manifest

The manifest must be reachable from the Reitti server and must not redirect. It must return
`Content-Type: application/json`. By convention, serve it at `/reitti-extension.json`; the settings
form appends that name when you enter a base URL. A different path works when you register the full
manifest URL ending in `.json`.

A minimal polling extension:

```json
{
  "id": "example-vehicles",
  "name": "Example Vehicles",
  "version": "1.0.0",
  "description": "Example polling layer with icons",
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
      "minZoom": 10,
      "staleAfterMs": 60000,
      "assets": {
        "iconUrl": "https://example.com/vehicle.svg",
        "iconSize": 36,
        "labelMinZoom": 13
      },
      "mapping": {
        "idField": "id",
        "coordinateField": [
          "lon",
          "lat"
        ],
        "headingField": "bearing",
        "labelField": "label"
      }
    }
  ]
}
```

All URLs may be relative to the manifest URL. Absolute URLs are clearer while developing.

## 3. Implement the data endpoint

The browser never calls this endpoint directly. Reitti does, and then proxies the response.

Example response for the manifest above:

```json
{
  "vehicles": [
    {
      "id": "vehicle-1",
      "lon": 13.405,
      "lat": 52.518,
      "bearing": 87,
      "label": "M4"
    }
  ]
}
```

Requirements:

- Return HTTP `2xx`.
- Return a supported `Content-Type`.
- Keep the body within the configured data limit (5 MiB by default).
- Respond within the request timeout (10 seconds by default).
- Do not rely on cookies or redirects.
- If the map sends a `date` parameter, return data for that date or an empty collection.
- If the layer is viewport-aware, use `bbox` and `zoom` to reduce the payload.

Reitti adds the request parameters to the endpoint. Existing query parameters are preserved. If the endpoint already
contains a key such as `bbox`, Reitti will not add its own copy of that key.

## 4. Register the extension

1. Open **Settings > Map Extensions** as an administrator.
2. Enter the extension base URL, for example `https://example.com` or `http://overlay-extension:8090`.
   Reitti appends `/reitti-extension.json` unless the path already ends in `.json`, so a full manifest URL
   also works. If you omit the scheme, `http://` is assumed.
3. Add a bearer token if your endpoint requires one.
4. Save the registration.
5. Check that the extension appears as **Healthy** and that no layers are listed as unsupported.
6. Open the map and enable the layer under **Extension Layers**.

Reitti fetches the manifest immediately during registration. If the fetch fails, the registration is rejected.

## 5. Allow private or local hosts

By default, Reitti refuses manifest, data, and asset URLs that resolve to loopback, private, link-local, or other
non-public addresses. This prevents server-side request forgery.

To allow a local development service, add its **hostname** to `reitti.extensions.allowed-hosts`:

```properties
reitti.extensions.allowed-hosts=localhost,my-extension
```

In Docker Compose:

```yaml
environment:
  REITTI_EXTENSIONS_ALLOWED_HOSTS: localhost,my-extension
```

Use hostnames only. Do not include a scheme, port, or path. `localhost:8090` will not match.

If Reitti runs in a container, the extension must be reachable by a container name or address that Reitti can resolve;
`localhost` inside the Reitti container refers to Reitti itself.

## 6. Test the manifest and endpoint

Test the manifest from the Reitti host:

```bash
curl -i https://example.com/reitti-extension.json
```

Test the data endpoint with the parameters Reitti will add:

```bash
curl -i \
  -H 'Accept: application/json' \
  'https://example.com/api/vehicles?bbox=13.2,52.35,13.65,52.65&zoom=12&width=1280&height=720&date=2026-11-23'
```

Then open the layer and watch the browser network panel. Requests should go to
`/api/v1/extensions/{id}/layers/{layerId}/data`, not directly to the extension host.

## 7. Update the manifest

Manifest changes are not polled automatically. After editing a manifest:

1. Open **Settings > Map Extensions**.
2. Use **Refresh** for the registration.
3. Reload the map page or wait for the catalogue refresh.

Changing a layer's manifest entry changes its signature. Reitti stops the old layer controller and creates a new one.
The `version` field is informational and is not used for update detection, but keeping it accurate helps debugging.

## 8. Place the layer correctly

By default, extension layers render above Reitti's own map content. Use `placement` when that is wrong:

```json
{
  "placement": "behind-buildings",
  "zIndex": -10
}
```

Common choices:

- `behind-buildings` for street-level vehicles and objects that should be occluded by 3D buildings.
- `above-buildings` for overlays that should sit above buildings but below map labels.
- `below-paths` for base overlays that should stay beneath Reitti's trip paths.
- `top` for normal overlays (default).

Use `zIndex` to order multiple extension layers within the same placement. See
[Layer placement](manifest-reference.md#layer-placement).

## Common problems

| Symptom                                                               | Likely cause                                                                           |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| Registration fails with "host resolves to a private or local address" | Add the hostname to `reitti.extensions.allowed-hosts`.                                 |
| Registration fails with HTTP 3xx                                      | Redirects are not followed. Use the final manifest URL.                                |
| Manifest rejected as invalid JSON                                     | The endpoint must return `application/json`, not HTML.                                 |
| Layer shows a content-type error                                      | JSON, GeoJSON, GPX, and image responses need the matching `Content-Type`.              |
| Layer is empty                                                        | Check `dataPath`, `coordinateField`, and whether `minZoom` hides it.                   |
| Entities jump or freeze after switching tabs                          | Provide `idField` and the `previous*` fields, and return current positions on refresh. |
| Icons or models are missing                                           | Every declared asset URL must be reachable and use an accepted content type.           |
| Layer appears above buildings                                         | Use `placement: "behind-buildings"` and a map style with 3D building extrusions.       |
| Extension shows as stale                                              | The latest poll failed or no poll succeeded within `staleAfterMs`.                     |
