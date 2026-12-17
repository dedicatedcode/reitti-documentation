---
title: "Home Assistant Integration"
description: "Connect Home Assistant to Reitti and push device tracker positions into your timeline"
tags: ["integrations"]
---

Reitti has no official Home Assistant integration of its own, but location data can be pushed from Home Assistant into
Reitti in a few different ways. Which one fits depends on what you already track where.

### Reitti Tracker

[EdgarM73/reitti-ha-bridge](https://github.com/EdgarM73/reitti-ha-bridge) provides a Home Assistant custom component
called **Reitti Tracker** that pushes the position of a `device_tracker` to Reitti through the OwnTracks ingestion
endpoint. It is a good fit if the Home Assistant Companion App already tracks your phone and you do not want to run a
second tracking app just for Reitti.

**Installation**

1. Add `https://github.com/EdgarM73/reitti-ha-bridge` as a custom repository in the HACS Marketplace, category
   *Integration*, and install **Reitti Tracker**. Alternatively, copy `custom_components/reitti_tracker` into your
   Home Assistant `config/custom_components/` folder manually.
2. Restart Home Assistant.
3. Add the integration under **Settings > Devices & services > Add integration > Reitti Tracker**.

**Configuration**

- **URL**: the address of your Reitti server, for example `https://reitti.example.com`.
- **API token**: create one in Reitti under **Settings > API Tokens**. The token must have a device attached,
  otherwise Reitti answers with HTTP 500 (`Token has no device attached`).
- **Device tracker**: the entity whose position should be forwarded.

The integration sends the current position at a configurable check interval (default 30 seconds) and only reports again
when the position actually changed, so a phone lying still does not produce dozens of duplicate points. A tolerance for
the same position filters out GPS jitter, and an optional maximum inaccuracy drops coarse network-based fixes that
would otherwise scatter the timeline. Points are buffered until Reitti has accepted them, so a short Reitti outage
does not lose data, and a `reitti_tracker.push_now` service sends the current position on demand.

Every report carries latitude, longitude, altitude, accuracy and a timestamp, plus battery level, speed, course and
vertical accuracy when the tracker provides them. The integration also exposes sensors for its status (`ok`,
`unreachable`, `rejected` or `auth_failed`), the last successful push, and the number of buffered points.

### Alternative HACS Integration

A community fork of the [karldonteljames/reitti-HAIntegration](https://github.com/karldonteljames/reitti-HAIntegration)
repository is available at [myakove/reitti-HAIntegration](https://github.com/myakove/reitti-HAIntegration). It comes
with instructions for installation using HACS.

### Using the Ingestion Endpoint Manually

You can also configure Home Assistant to send location data to Reitti's ingestion endpoint directly, without a
dedicated component. For example, a Home Assistant automation can POST a JSON payload to
`/api/v1/ingest/owntracks` whenever a sensor updates. See the [Ingest Data API](../api/ingest.md) for the endpoint,
the required parameters and an example request.

### Troubleshooting

- **Reitti answers with HTTP 500 (`Token has no device attached`).** The API token has no device assigned. Attach a
  device to the token in Reitti under **Settings > API Tokens**.
- **Reitti answers with 401 or 403.** The token is invalid or was revoked. Create a new token and update the
  integration.
- **No points arrive.** Check the integration status sensor, and verify that Home Assistant can reach the Reitti URL
  (including any reverse proxy in between). See [Reverse Proxy](../infrastructure/reverse-proxy.md) for common
  setup issues.

If you run into trouble with one of the community components, reach out on
[GitHub](https://github.com/dedicatedcode/reitti).