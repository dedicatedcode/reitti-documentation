---
title: "Docker Compose Configuration"
description: "Reference of all environment variables available when deploying Reitti with Docker Compose"
weight: 2
tags: [ "configuration" ]
---

## Overview

When running Reitti using Docker Compose, all configuration is provided through environment variables. This page
documents every supported variable, its default value, and a brief description of its purpose.

If you prefer running the containers with plain `docker run` commands instead of Docker Compose, see
[Running without Docker Compose](./docker-without-compose.md).

> **Note:** The OpenID Connect (OIDC) related variables are described in detail on the
> [OpenID Connect](./oidc.md) page. They are listed here for completeness, but
> refer to that page for the full OIDC configuration guide.

---

### Server and Context Path

| Variable         | Description                                                                                                                                                         | Default Value | Example Value                |
|:-----------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:-----------------------------|
| `BASE_PATH`      | Base path used by the embedded servlet container. If you want to serve Reitti behind a reverse proxy under a sub‑path, set this to that sub‑path (e.g., `/reitti`). | `/`           | `/reitti`                    |
| `LOGGING_LEVEL`  | Logging level for application classes (`com.dedicatedcode.reitti`). Choices: `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`.                                             | `INFO`        | `DEBUG`                      |
| `ADVERTISE_URI`  | Public URI of the Reitti instance. Used for external references such as links in emails.                                                                            | *(empty)*     | `https://reitti.example.com` |
| `DANGEROUS_LIFE` | When set to `true`, enables the background data‑management endpoints (clean data, purge, etc.). **Use with caution.**                                               | `false`       | `true`                       |

---

### Application Runtime

| Variable           | Description                                                                                                                                                                                                                                                                              | Default Value | Example Value       |
|:-------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:--------------------|
| `SERVER_PORT`      | Port on which the application server listens.                                                                                                                                                                                                                                            | `8080`        | `8080`              |
| `APP_UID`          | User ID under which the application process runs inside the container.                                                                                                                                                                                                                   | `1000`        | `1000`              |
| `APP_GID`          | Group ID under which the application process runs inside the container.                                                                                                                                                                                                                  | `1000`        | `1000`              |
| `APP_EXTRA_GROUPS` | Comma-separated list of additional group IDs (GIDs) the application process is added to on startup. Missing groups are created automatically. Useful for bind-mounted volumes owned by host groups (e.g. media folders or the Docker socket). Works with or without `APP_UID`/`APP_GID`. | *(empty)*     | `999,101`           |
| `JAVA_OPTS`        | Additional JVM options passed to the Java process.                                                                                                                                                                                                                                       | *(empty)*     | `-Xmx512m -Xms256m` |

---

### PostgreSQL / PostGIS Database

| Variable           | Description                                  | Default Value | Example Value    |
|:-------------------|:---------------------------------------------|:--------------|:-----------------|
| `POSTGIS_HOST`     | Hostname of the PostgreSQL / PostGIS server. | `postgis`     | `db.example.com` |
| `POSTGIS_PORT`     | Database port.                               | `5432`        | `5432`           |
| `POSTGIS_DB`       | Database name.                               | `reittidb`    | `reittidb`       |
| `POSTGIS_USER`     | Database username.                           | `reitti`      | `reitti`         |
| `POSTGIS_PASSWORD` | Database password.                           | `reitti`      | `s3cret!`        |

---

### Redis Cache

| Variable             | Description                                                    | Default Value | Example Value                  |
|:---------------------|:---------------------------------------------------------------|:--------------|:-------------------------------|
| `REDIS_HOST`         | Hostname of the Redis server.                                  | `redis`       | `redis.example.com`            |
| `REDIS_PORT`         | Redis port.                                                    | `6379`        | `6379`                         |
| `REDIS_USERNAME`     | Username for Redis authentication (leave empty if not needed). | *(empty)*     | `default`                      |
| `REDIS_PASSWORD`     | Password for Redis authentication.                             | *(empty)*     | `r3d!s$3cr3t`                  |
| `REDIS_DATABASE`     | Redis database index.                                          | `0`           | `1`                            |
| `REDIS_CACHE_PREFIX` | Prefix added to all cache keys in Redis.                       | *(empty)*     | `reitti:`                      |
| `REDIS_SOCKET`       | If you want to connect to Redis via socket, use this variable  | *(empty)*     | `/run/redis/redis-server.sock` |

---

### Tile Cache

| Variable       | Description                                                                                         | Default               | Example Value               |
|:---------------|:----------------------------------------------------------------------------------------------------|:----------------------|:----------------------------|
| `TILES_CACHE`  | URL of our external tile cache (e.g. a tile‑proxy service). Map tiles are fetched through this URL. | `http://tile-cache`   | `http://tiles.local:8080`   |

---

### Local Authentication

| Variable                   | Description                                                                                                                               | Default Value | Example Value |
|:---------------------------|:------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:--------------|
| `DISABLE_LOCAL_LOGIN`      | When `true`, disables login with username / password and clears existing stored passwords. Use alongside OIDC to enforce SSO-only access. | `false`       | `true`        |
| `LOGIN_MAX_FAILURES`       | Number of failed login attempts before the account is temporarily locked. A successful login resets the counter. Set to a very high value to effectively disable the lockout. | `10`          | `5`           |
| `LOGIN_LOCKOUT_MINUTES`    | How long (in minutes) an account stays locked after reaching `LOGIN_MAX_FAILURES` failed attempts.                                        | `15`          | `30`          |

---

### OpenID Connect (OIDC)

Full configuration details are covered on the [OpenID Connect](./oidc.md) page. The table below lists all OIDC
environment
variables for quick reference.

| Variable                     | Description                                                                                                    | Default Value         | Example Value                      |
|:-----------------------------|:---------------------------------------------------------------------------------------------------------------|:----------------------|:-----------------------------------|
| `OIDC_ENABLED`               | Whether to enable OIDC authentication.                                                                         | `false`               | `true`                             |
| `OIDC_SIGN_UP_ENABLED`       | Whether new users can self‑register via OIDC. When `false`, only existing users can log in.                    | `true`                | `false`                            |
| `OIDC_CLIENT_ID`             | Client ID issued by the OIDC provider.                                                                         | *(empty)*             | `reitti`                           |
| `OIDC_CLIENT_SECRET`         | Client secret issued by the OIDC provider.                                                                     | *(empty)*             | `F0oxfg8b2rp5X97YPS92C2ERxof1oike` |
| `OIDC_ISSUER_URI`            | Issuer URI of the OIDC provider (e.g. `https://accounts.google.com`).                                          | *(empty)*             | `https://auth.example.com`         |
| `OIDC_SCOPE`                 | Comma‑separated list of OIDC scopes requested during authentication.                                           | `openid,profile`      | `openid,profile,email`             |
| `OIDC_AUTHENTICATION_METHOD` | Authentication method used by the OIDC client. Supported: `client_secret_basic`, `client_secret_post`, `none`. | `client_secret_basic` | `client_secret_basic`              |

---

### Data Import / Processing

| Variable                                   | Description                                                                                                                                                                         | Default Value | Example Value |
|:-------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|:--------------|
| `PROCESSING_BATCH_SIZE`                    | Number of location points processed in a single batch during import. Larger values use more memory and speed up processing.                                                         | `10000`       | `50000`       |
| `PROCESSING_MAX_TRIP_DURATION_HOURS`       | Maximum duration (in hours) of a trip between two consecutive visits. If two visits at different places are further apart than this, no trip is created between them.  | `24`          | `12`          |
| `PROCESSING_MAX_UNTRACKED_MERGE_GAP_HOURS`  | Maximum gap (in hours) between two visits at the same place that are still merged when no location points were tracked in between. Prevents long gaps without tracking data from being collapsed into a single visit. | `48`          | `72`          |
| `PLACE_OVERRIDE_MATCH_RADIUS_METERS`        | How far (in meters) a detected place may sit from a stored place override and still be treated as the same place. Absorbs GPS jitter when a place is recreated slightly off its previous centroid, so custom names survive reprocessing. Lower it if overrides are applied to neighbouring places. | `25`          | `40`          |
| `MAX_STATIONARY_SPEED_KMH`                 | Highest speed at which a gap in your data is still read as "you stayed put". Reitti fills such a gap with a stationary cluster, so a long stay is still detected as a visit even when a battery-saving app only reports a point every half hour or so. Raise it if genuine short movements are being turned into visits, lower it if drives are. See [Sparse Data Handling](../configurations/visit-detection.md#sparse-data-handling). | `1.0`         | `2.0`         |
| `MAX_INTERPOLATION_GAP_HOURS`              | Longest gap Reitti fills with interpolated movement points. Gaps where you clearly moved, but which are shorter than this, get a straight line between the two known points. Longer ones are left empty rather than drawn, because the real route is unknown. Lower it if you would rather have empty gaps than straight-line trips. See [Sparse Data Handling](../configurations/visit-detection.md#sparse-data-handling). | `12`          | `6`           |
| `INGESTION_MAX_BATCH_SIZE`                 | Maximum number of raw location points the server will wait before flushing API request from the ingestion endpoint.                                                                  | `100`         | `500`         |
| `INGESTION_MAX_IDLE_TIME`                  | Maximum time (in seconds) the server will wait before flushing a partially filled batch to the database when receiving data via the live mode / batch ingestion API.                 | `5`           | `10`          |
| `OWNTRACKS_RECORDER_IMPORT_SCHEDULE`       | Cron expression for the scheduled pull from an OwnTracks Recorder instance. [Learn more](../integrations/owntracks-recorder.md)                                                                                            | `0 5/10 * * * *` | `0 0 */2 * * *` |
| `INTERVALS_ICU_IMPORT_SCHEDULE`            | Cron expression for the scheduled pull of new activities from intervals.icu. Defaults to once per hour, because an activity only reaches intervals.icu after the device sync has run. [Learn more](../integrations/intervals-icu.md) | `0 0 * * * *` | `0 0 */2 * * *` |
| `INTERVALS_ICU_MAX_ACTIVITIES_PER_RUN`     | Maximum number of activities imported per intervals.icu sync run. Anything beyond this is picked up by the following runs, so lowering it is safe. Set to `-1` for no limit.             | `25`          | `50`           |
| `INTERVALS_ICU_HISTORY_EARLIEST_DATE`      | Date that a historical intervals.icu import walks back to, as an ISO date (`YYYY-MM-DD`). intervals.icu offers no way to ask for the oldest activity, so the history always starts at this date. | `2010-01-01`  | `2018-01-01`   |
| `INTERVALS_ICU_SLICE_DELAY_SECONDS`        | Pause in seconds between two slices of a historical intervals.icu import. Keeps the import below the 10 requests per second per IP limit enforced by intervals.icu.                    | `2`           | `5`            |

---

### Optional Features

| Variable                    | Description                                                                                                                                                                                                                                                  | Default Value                 | Example Value                 |
|:----------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------|:------------------------------|
| `SPATIAL_COVERAGE`          | Enables H3-based spatial coverage analysis. Calculates H3 hex cells for every location point and downloads a global administrative boundary database. Requires additional disk space and processing time. [Learn more](../configurations/spatial-coverage.md) | `false`                       | `true`                        |
| `SPATIAL_COVERAGE_LOCATION` | Filesystem path where the H3 boundary database and calculated H3 cells are stored. [Learn more](../configurations/spatial-coverage.md)                                                                                                                        | `/data/h3`                    | `/data/h3`                    |
| `PANORAMAX_BASE_URL`        | Base URL of the Panoramax API used for the street-level imagery on the map. Set to an empty value to disable the integration entirely. [Learn more](../usage/main-view.md#street-photos-layer-panoramax)                                                     | `https://api.panoramax.xyz/api` | `https://api.panoramax.xyz/api` |

---

### Supporters

| Variable | Description | Default Value | Example Value |
|:---------|:------------|:--------------|:--------------|
| `REITTI_SUPPORTERS_REMOTE_ENABLED` | Whether the Supporters page data is fetched from a remote static file so corrections ship without a release. When `false`, the copy bundled with the image is used. [Learn more](../configurations/supporters.md) | `true` | `true` |
| `REITTI_SUPPORTERS_REMOTE_URL` | URL of the remote supporters file (a JSON object with `supporters` and `contributors` arrays). Points to the official Reitti static domain. | `https://static.reitti.dev/supporters.json` | `https://static.reitti.dev/supporters.json` |
| `REITTI_SUPPORTERS_CACHE_TTL_HOURS` | How long (in hours) a fetched copy is kept in memory before it is revalidated with the remote server via `ETag`. Set to `0` to revalidate on every page view. | `6` | `0` |
| `REITTI_SUPPORTERS_TIMEOUT_SECONDS` | Connect and read timeout in seconds when fetching the remote supporters file. | `3` | `5` |

---

### Notifications

| Variable | Description | Default Value | Example Value |
|:---------|:------------|:--------------|:--------------|
| `REITTI_NOTIFICATIONS_ENABLED` | Master switch for the whole notification system. When `false`, no notifications are created at all. | `true` | `true` |
| `REITTI_NOTIFICATIONS_UPDATE_CHECK_ENABLED` | Enables the daily check for newer Reitti releases, which notifies administrators when a new version is available. [Learn more](../configurations/notifications.md#the-new-version-notification) | `true` | `true` |
| `REITTI_NOTIFICATIONS_UPDATE_CHECK_URL` | URL of the JSON version manifest that returns the latest release. Defaults to the official Reitti static domain; point it at the GitHub releases API or a mirror for air-gapped or mirrored setups. [Learn more](../configurations/notifications.md#server-configuration) | `https://static.reitti.dev/version.json` | `https://api.github.com/repos/dedicatedcode/reitti/releases/latest` |

All other notification settings (check schedule, job notification threshold, and delivery timeouts) only apply when Reitti runs outside Docker and are documented in [Notifications](../configurations/notifications.md#server-configuration). The per-user part of the notification system — the inbox, notification types, and the ntfy and Apprise channels — is configured in the web UI. See [Notifications](../configurations/notifications.md).

---

### Reitti Tile Cache

| Variable       | Description                                                                                         | Default               | Example Value               |
|:---------------|:----------------------------------------------------------------------------------------------------|:----------------------|:----------------------------|
| `RESOLVER_IP`  | Used to set the resolver directive for nginx by hand. If kept empty, the container will calculate this from `/etc/resolv.conf` on startup and will take the first one found. | *(empty)*             | `8.8.8.8`                  |

---

## Example `docker-compose.yml` snippet

The following snippet shows how the environment variables can be placed under the `reitti` service:

```yaml
services:
  reitti:
    image: dedicatedcode/reitti:latest
    environment:
      # Base path & logging
      - BASE_PATH=/
      - LOGGING_LEVEL=INFO
      - ADVERTISE_URI=https://reitti.example.com

      # Application runtime
      - SERVER_PORT=8080
      - APP_UID=1000
      - APP_GID=1000
      - APP_EXTRA_GROUPS=999,101
      - JAVA_OPTS=-Xmx512m

      # Database
      - POSTGIS_HOST=postgis
      - POSTGIS_PORT=5432
      - POSTGIS_DB=reittidb
      - POSTGIS_USER=reitti
      - POSTGIS_PASSWORD=reitti

      # Redis
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - REDIS_DATABASE=0

      # Tile cache
      - TILES_CACHE=http://tile-cache

      # Data management (deletion, purge)
      - DANGEROUS_LIFE=false

      # Ingestion tuning
      - PROCESSING_BATCH_SIZE=10000
      - PROCESSING_MAX_TRIP_DURATION_HOURS=24
      - PROCESSING_MAX_UNTRACKED_MERGE_GAP_HOURS=48
      - PLACE_OVERRIDE_MATCH_RADIUS_METERS=25
      - MAX_STATIONARY_SPEED_KMH=1.0
      - MAX_INTERPOLATION_GAP_HOURS=12
      - INGESTION_MAX_BATCH_SIZE=100
      - INGESTION_MAX_IDLE_TIME=5

      # Scheduled imports from external data stores
      - OWNTRACKS_RECORDER_IMPORT_SCHEDULE=0 5/10 * * * *
      - INTERVALS_ICU_IMPORT_SCHEDULE=0 0 * * * *
      - INTERVALS_ICU_MAX_ACTIVITIES_PER_RUN=25
      - INTERVALS_ICU_HISTORY_EARLIEST_DATE=2010-01-01
      - INTERVALS_ICU_SLICE_DELAY_SECONDS=2

      # Optional features
      - SPATIAL_COVERAGE=false
      - SPATIAL_COVERAGE_LOCATION=/data/h3
      - PANORAMAX_BASE_URL=https://api.panoramax.xyz/api
  tile-cache:
    image: dedicatedcode/reitti-tile-cache:latest
    environment:
      - RESOLVER_IP=8.8.8.8
```

OIDC variables are omitted in the snippet above; see the [OpenID Connect](./oidc.md) page for how to add them.

For a complete working setup, refer to the [quick‑start guide](../index.md) and the provided
`docker-compose.yml` in the repository.
