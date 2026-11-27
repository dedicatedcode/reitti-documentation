---
title: "Map Extensions"
description: "Build declarative map layers for Reitti with a remote manifest and HTTP endpoints"
tags: ["extensions", "map"]
---

Map extensions add custom layers to Reitti's map without changing Reitti itself. An extension is a remote JSON
manifest plus one or more HTTP endpoints that return data in a supported format. Reitti fetches the manifest and data
server-side, validates them, and renders the result with deck.gl.

Extensions are registered once by an administrator and can then be enabled per user from the map's
**Extension Layers** control.

!!! tip "Building with an LLM"
    Download the [LLM authoring guide](https://github.com/dedicatedcode/reitti-documentation/blob/main/llm.txt) and give
    it to your assistant. It contains a complete minimal example and the contract gotchas.

## What is supported

| Feature | Status |
|---------|--------|
| Static layers over HTTP | Supported |
| Polling layers over HTTP | Supported |
| Viewport-aware polling | Supported |
| `PathLayer`, `PolygonLayer`, `IconLayer`, `BitmapLayer`, `ScenegraphLayer` | Supported |
| JSON, GeoJSON, GPX, and image payloads | Supported |
| Bearer-token authentication | Supported |
| Streaming layers, WebSocket, SSE | Parsed but not loaded |

Streaming layers and non-HTTP protocols are reported as **unsupported** in the extension settings and are skipped. A
manifest can contain a mix of supported and unsupported layers.

## Core concepts

- **Manifest** — A JSON document describing the extension and its layers.
- **Layer** — One toggleable map layer. Each layer has a type, renderer, data format, endpoint, assets, and mapping.
- **Renderer** — The deck.gl layer used for drawing: `IconLayer`, `ScenegraphLayer`, `PathLayer`, `PolygonLayer`, or
  `BitmapLayer`.
- **Assets** — Icons, 3D models, colors, widths, and label settings used by the renderer.
- **Mapping** — Declarative field names that tell Reitti where to find coordinates, headings, labels, colors, model
  names, and popup details in each entity.
- **Placement** — Where the layer sits in the map stack: below 3D buildings, above buildings, below Reitti's rendered
  paths, or on top. See [Layer placement](manifest-reference.md#layer-placement).

## How loading works

1. An administrator opens **Settings > Map Extensions** and registers a manifest URL, optionally with a bearer token.
2. Reitti fetches the manifest from the Reitti server, not from the browser.
3. Reitti validates the manifest, resolves relative URLs, and stores it with the encryption-protected token.
4. The map page periodically loads the extension catalogue from Reitti.
5. A user enables individual layers in the **Extension Layers** control. The preference is stored in that browser.
6. The browser requests layer data from Reitti's proxy endpoints.
7. Reitti fetches the upstream endpoint, applies caching and validation, and returns the data to the browser.
8. The browser renders the layer with deck.gl and, for entity layers, animates between polls. Polling pauses while the
   browser tab is hidden and refreshes immediately when the tab becomes visible again.

```text
User's browser
    │  /api/v1/extensions/... (Reitti auth)
    ▼
Reitti server ── GET manifest, data, assets ──► Extension host
    │
    └── validated and cached response
```

When a map tab becomes visible again, Reitti requests fresh data immediately. Entity layers continue from their last
rendered position and use the optional `previous*` fields from the payload to catch up smoothly after longer absences;
see [Tab visibility and resume](data-contract.md#tab-visibility-and-resume).

This proxy model has several consequences:

- The extension host only needs to be reachable from the Reitti server.
- CORS is not required.
- The extension's bearer token never reaches the browser.
- Reitti can enforce URL, host, size, timeout, and content-type checks.
- Reitti can cache identical viewport/date requests.

## Registration and permissions

Only administrators can register, edit, refresh, enable, disable, or delete extensions. The settings page accepts:

- **Base URL or manifest URL** — Enter a host and port or a directory; Reitti appends `/reitti-extension.json`
  unless the path already ends in `.json`. A missing scheme is treated as `http://`. Redirects are not followed.
- **Bearer token** — Optional. Reitti encrypts it at rest and sends it only to the manifest's origin.

Registered extensions are enabled globally after registration. Individual users still need to enable each layer in
the map's **Extension Layers** control; layer preferences are stored per browser in local storage.

Open map pages reload the extension catalogue every 60 seconds. Manifest changes are not fetched automatically:
use **Refresh** in the settings after changing a manifest, or update the registration.

## What Reitti sends

Reitti sends only what the layer needs:

- HTTP `GET` requests.
- An `Accept` header matching the layer format.
- `Cache-Control: no-cache`.
- An optional `Authorization: Bearer <token>` for same-origin endpoints.
- A `date` query parameter when the map has a selected date.
- `bbox`, `zoom`, `width`, and `height` for viewport-aware polling layers.

It does not send user identities, user API tokens, stored location data, or browser cookies. See the
[data contract](data-contract.md) for the exact parameters and expected responses.

!!! warning "Trust"
    An extension sees which map area and date a user is viewing. Only register extensions you trust.

## Layer placement and ordering

Layers can declare where they belong in the map stack. For example, a transit layer can request
`"placement": "behind-buildings"` so vehicles are occluded by 3D buildings, while a base overlay can use
`"placement": "below-paths"` to stay beneath Reitti's own trip paths.

See [Layer placement](manifest-reference.md#layer-placement) for the available values, fallbacks, and `zIndex`
ordering.

## Next steps

- [Available extensions](available-extensions.md) — first-party extensions you can run today.
- [Create an extension](creating-an-extension.md) — build a minimal manifest and data endpoint.
- [LLM authoring guide](https://github.com/dedicatedcode/reitti-documentation/blob/main/llm.txt) — zero-to-layer guide, minimal example, and contract gotchas.
- [Manifest reference](manifest-reference.md) — every manifest, layer, asset, and mapping key.
- [Data contract](data-contract.md) — request parameters, payload formats, and animation behaviour.
- [Examples](examples.md) — complete manifests for each renderer.
- [Security and limits](security-and-limits.md) — host allow-lists, tokens, size limits, and troubleshooting.
