---
title: "Supporters"
description: "Understand where the Supporters page gets its data and how to configure it"
weight: 8
tags: ["configuration", "supporters"]
---

The **Supporters** page (Settings → Supporters) thanks everyone who supports Reitti — a globe of supporters and an orbit of contributors. The data behind it (names, locations, links) is a hand-maintained file that is corrected from time to time, so Reitti does not ship it as a fixed snapshot.

### Where the data comes from

By default Reitti fetches the supporters data live from the project's static file host:

`https://static.reitti.dev/supporters.json`

- **No background requests:** the file is only fetched when the Supporters page is actually opened. Instances whose owners never open the page make no request at all.
- **Cached and revalidated:** a fetched copy stays in memory and is revalidated with the remote server (`ETag` / `If-None-Match`), so repeated page views are cheap and corrections go live within minutes.
- **Bundled fallback:** when fetching is disabled, fails, or times out, Reitti falls back to a copy that ships inside the image, so the page keeps working fully offline. The bundled copy is also what the page used in older releases.

Reitti sanitizes the remote payload: fields outside the expected schema are ignored and link / avatar URLs that are not `http(s)` are dropped before the data reaches the page.

### Configuration

The settings live under `reitti.supporters.*` in `application.properties` and can be overridden through the matching environment variables when running with Docker.

| Setting | Description | Default |
|:--------|:------------|:--------|
| `reitti.supporters.remote-enabled` | Whether to fetch the supporters data from the remote file. Set to `false` to always use the bundled copy. Docker: `REITTI_SUPPORTERS_REMOTE_ENABLED`. | `true` |
| `reitti.supporters.remote-url` | URL of the remote supporters file, a JSON object with `supporters` and `contributors` arrays. Docker: `REITTI_SUPPORTERS_REMOTE_URL`. | `https://static.reitti.dev/supporters.json` |
| `reitti.supporters.cache-ttl-hours` | How long (in hours) a fetched copy is kept in memory before it is revalidated with the remote server. Set to `0` to revalidate on every page view. Docker: `REITTI_SUPPORTERS_CACHE_TTL_HOURS`. | `6` |
| `reitti.supporters.timeout-seconds` | Connect and read timeout in seconds when fetching the remote file. Docker: `REITTI_SUPPORTERS_TIMEOUT_SECONDS`. | `3` |

For the full list of Docker environment variables, see [Docker Compose Configuration](../infrastructure/docker-config.md#supporters).
