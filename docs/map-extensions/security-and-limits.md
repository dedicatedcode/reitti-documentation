---
title: "Security and Limits"
description: "Host allow-lists, bearer tokens, payload limits, and troubleshooting for map extensions"
tags: [ "extensions", "map", "security" ]
---

Map extensions are fetched by the Reitti server and can see the map viewport and selected date. Reitti applies several
protections, but an extension is still a remote service you choose to trust.

## Registration permissions

- Only administrators can access **Settings > Map Extensions**.
- Any authenticated user can view enabled extensions and request their proxied data.
- A disabled extension is absent from the catalogue and cannot be proxied.
- Deleting an extension registration also removes its proxied resources.

## URL restrictions

Manifest, layer, icon, model, and image URLs must be:

- Absolute `http://` or `https://` URLs after relative resolution.
- No longer than 2048 characters.
- Free of credentials in the URL.
- Free of fragments.
- Without control characters.

The Map Extensions settings form accepts a base URL (`https://example.com`, `host:8090`, or a directory) and
appends `/reitti-extension.json` unless the path already ends in `.json`. A missing scheme is treated as `http://`.
The stored manifest URL is always absolute; registrations that already contain a full manifest URL keep working.

Redirects are not followed. A manifest URL that returns a `3xx` response is rejected; use the final URL instead.
TLS certificates must be trusted by the Reitti server's JVM.

## Allowed hosts

Reitti blocks URLs whose hostname resolves to a loopback, private, link-local, multicast, unique-local, or other
non-public address. This is an SSRF protection.

To allow a private or local host, add its **hostname** to `reitti.extensions.allowed-hosts`:

```properties
reitti.extensions.allowed-hosts=localhost,my-extension,192.168.2.200
```

In Docker Compose:

```yaml
environment:
  REITTI_EXTENSIONS_ALLOWED_HOSTS: localhost,my-extension,192.168.2.200
```

Rules:

- Use hostnames only, without a scheme, port, or path.
- Matching is case-insensitive.
- `localhost:8090` does not match `localhost`.
- Allow-listing bypasses the private-address check for that hostname. It does not bypass URL validation, content-type
  checks, timeouts, or size limits.
- A public hostname that resolves to a private address is blocked unless the hostname itself is allow-listed.

When Reitti runs in Docker, the extension hostname must be resolvable from the Reitti container. Service names on the
same Compose network work; `localhost` refers to the Reitti container itself.

## Bearer tokens

A registration can include one optional bearer token.

- Tokens are encrypted at rest with AES-GCM.
- Tokens are write-only in the settings UI and are never displayed.
- The token is sent as `Authorization: Bearer <token>` only when the target has the same scheme, host, and effective
  port as the manifest URL.
- Assets or data hosted on another origin are fetched without the token.
- Changing the manifest origin on an existing registration clears the stored token unless a new one is supplied.

If the extension needs authentication on multiple origins, use a public endpoint or a separate mechanism. Reitti
cannot configure arbitrary per-origin headers.

## Payload and timeout limits

| Setting                                | Default    | Description                        |
|----------------------------------------|------------|------------------------------------|
| `reitti.extensions.connect-timeout-ms` | `5000`     | TCP connection timeout.            |
| `reitti.extensions.request-timeout-ms` | `10000`    | Complete upstream request timeout. |
| `reitti.extensions.manifest-max-bytes` | `1048576`  | Maximum manifest body.             |
| `reitti.extensions.data-max-bytes`     | `5242880`  | Maximum layer data body.           |
| `reitti.extensions.asset-max-bytes`    | `10485760` | Maximum asset body.                |

Environment-variable equivalents use Spring Boot's relaxed binding, for example:

```yaml
environment:
  REITTI_EXTENSIONS_CONNECT_TIMEOUT_MS: 5000
  REITTI_EXTENSIONS_REQUEST_TIMEOUT_MS: 10000
  REITTI_EXTENSIONS_MANIFEST_MAX_BYTES: 1048576
  REITTI_EXTENSIONS_DATA_MAX_BYTES: 5242880
  REITTI_EXTENSIONS_ASSET_MAX_BYTES: 10485760
```

## Manifest sanitization

`assets` and `mapping` are passed to the browser, but Reitti sanitizes them first:

- Property names containing sensitive concepts such as `endpoint`, `url`, `uri`, `token`, `secret`, `password`,
  `authorization`, `cookie`, `headers`, or `header` are removed.
- Remote URLs are only allowed in declared asset fields: `assets.iconUrl`, `assets.modelUrl`,
  `assets.trainModelUrl`, `assets.imageUrl`, and `assets.models.<name>.modelUrl`.
- Other strings that look like remote URLs are rejected.
- Metadata is limited to 8 levels of nesting, 1000 entries per object, and 2048 characters per string.

This prevents a manifest from turning arbitrary mapping strings into server-side fetches.

## Content-type and body validation

- Manifests must be JSON.
- Layer data must match the declared format: JSON, GeoJSON, GPX/XML, or an image.
- Assets must be an image, `model/gltf-binary`, `model/gltf+json`, or `application/octet-stream`.
- Missing content types are rejected.
- Bodies larger than the configured limit are rejected before they reach the browser.
- Browser responses include `X-Content-Type-Options: nosniff` and a restrictive content-security policy.

## Privacy

An extension receives:

- The map viewport (`bbox`, `zoom`, `width`, `height`) for viewport-aware layers.
- The selected map date.
- The optional bearer token configured for that extension.

It does not receive the user's identity, Reitti API token, stored locations, or browser cookies. Still, the viewport
and date reveal which area and day a user is inspecting. Only register extensions whose operator you trust.

## Troubleshooting

| Problem                                                       | Cause and fix                                                                                      |
|---------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| "The extension host resolves to a private or local address"   | Add the hostname to `reitti.extensions.allowed-hosts`.                                             |
| "The extension upstream could not be reached"                 | Check DNS and network access from the Reitti server.                                               |
| "The extension upstream returned HTTP 3xx"                    | Redirects are disabled. Use the final URL.                                                         |
| "The extension upstream returned an unsupported content type" | Return the correct `Content-Type` header.                                                          |
| `413` / "response is too large"                               | Reduce the payload or raise `reitti.extensions.data-max-bytes`.                                    |
| `504` / timeout                                               | Make the endpoint respond within `reitti.extensions.request-timeout-ms`.                           |
| `401` / `403`                                                 | Check the bearer token and whether the endpoint is on the manifest's origin.                       |
| Extension is healthy but the layer is empty                   | Check `dataPath`, `coordinateField`, `minZoom`, and stale filtering.                               |
| Entities jump or freeze after switching tabs                  | Provide `idField` and the `previous*` fields, and return current positions on refresh.             |
| Layer is always above buildings                               | Use `placement: "behind-buildings"` and a style with 3D building extrusions.                       |
| Layer is hidden behind everything                             | Check `zIndex` and whether `below-paths` or `behind-buildings` is intentional.                     |
| Changes to the manifest do not appear                         | Use **Refresh** in the extension settings. Manifests are not polled automatically.                 |
| Extension appears with unsupported layers                     | The layer uses `streaming`, `websocket`, or `sse`; only static and polling HTTP layers are loaded. |
