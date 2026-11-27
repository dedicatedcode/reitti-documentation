---
title: "Available Extensions"
description: "First-party map extensions for Reitti"
tags: [ "extensions", "map" ]
---

These first-party map extensions live in the
[reitti-addons](https://github.com/dedicatedcode/reitti-addons) repository. Each one is a standalone service that
connects to Reitti through the extension manifest, so you can run it next to your Reitti instance without changing
Reitti itself.

## Transit positions extension

**Germany Transit** adds live and schedule-estimated buses, trams and trains to the map. The Germany profile combines
the nationwide GTFS.de TripUpdates feed with live vehicle feeds for Berlin and Münster. Vehicles follow regional route
shapes where available and open a detail popup with line, headsign, next stop, delay and operator. Positions derived
from a schedule are predictions, not measured GPS.

**Repository:** [dedicatedcode/reitti-addons — gtfs-rt-extension](https://github.com/dedicatedcode/reitti-addons/tree/main/gtfs-rt-extension)  
**Author:** Daniel Graf · **Licence:** [AGPL-3.0](https://github.com/dedicatedcode/reitti-addons/blob/main/LICENSE)

The bundled vehicle models are CC0 from Grab3D, and the default regional route-shape feed is NAH.SH data under
CC BY 4.0. Details are in the extension's
[attribution file](https://github.com/dedicatedcode/reitti-addons/blob/main/gtfs-rt-extension/ATTRIBUTION.md).

<div class="screenshot-grid">
  <figure>
    <a class="glightbox" data-type="image" data-title="Live vehicle detail popup" href="../../img/extensions/transit-bus.jpg">
      <img src="../../img/extensions/transit-bus.jpg" alt="Reitti map with a live bus and its detail popup" loading="lazy">
    </a>
    <figcaption>Live vehicle details with next stop, delay and operator.</figcaption>
  </figure>
  <figure>
    <a class="glightbox" data-type="image" data-title="Live vehicles across Berlin" href="../../img/extensions/transit-wide.jpg">
      <img src="../../img/extensions/transit-wide.jpg" alt="Reitti map with live buses, trams, metros and trains across Berlin" loading="lazy">
    </a>
    <figcaption>Live buses, trams, metros and trains across Berlin.</figcaption>
  </figure>
</div>

## Overlay extension

**Reitti Overlays** shows time-windowed GPX and GeoJSON overlays on the map. Upload a track, route, event map or plan,
give it a validity window and it appears while it is valid. It supports per-overlay IANA time zones, per-feature colours
and widths, a small admin UI with a map preview, and one stable Reitti layer that filters overlays by date and viewport.

**Repository:** [dedicatedcode/reitti-addons — overlay-extension](https://github.com/dedicatedcode/reitti-addons/tree/main/overlay-extension)  
**Author:** Daniel Graf · **Licence:** [AGPL-3.0](https://github.com/dedicatedcode/reitti-addons/blob/main/LICENSE)

<div class="screenshot-grid">
  <figure>
    <a class="glightbox" data-type="image" data-title="Overlay admin UI" href="../../img/extensions/overlay-admin.jpg">
      <img src="../../img/extensions/overlay-admin.jpg" alt="Overlay extension admin UI with a Berlin Marathon route and editor" loading="lazy">
    </a>
    <figcaption>Import, preview and edit overlays in the included admin UI.</figcaption>
  </figure>
  <figure>
    <a class="glightbox" data-type="image" data-title="Overlays on the Reitti map" href="../../img/extensions/overlay-map.jpg">
      <img src="../../img/extensions/overlay-map.jpg" alt="Monaco Grand Prix overlay rendered on the Reitti map" loading="lazy">
    </a>
    <figcaption>Time-windowed overlays rendered on the Reitti map.</figcaption>
  </figure>
</div>

## Adding an extension

Only administrators can register an extension. Open **Settings > Map Extensions**, add the base URL or manifest URL of
the service, and enable the layers you want in the map's **Extension Layers** control. See
[Map Extensions](index.md) for registration details and
[Creating an Extension](creating-an-extension.md) if you want to build your own.
