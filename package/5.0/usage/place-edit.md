---
title: "Place Editor"
description: "Edit places, draw boundaries, manage No-Visit Zones and restore suppressed visits"
weight: 20
tags: ["usage"]
---

The Place Editor is the central tool to manage your significant places. You can edit place details and polygon
boundaries, find places quickly, create **No-Visit Zones**, and review **suppressed visits**.

### Accessing the Place Editor

#### Method 1: From the Timeline
1. Select a place in your timeline
2. Hover over the selected place
3. Click the **Edit** icon (pencil symbol) that appears

#### Method 2: Through Settings
1. Navigate to **Settings**
2. Select **Places** from the menu
3. Find the place you want to modify
4. Click the **Edit** button next to the place

#### Method 3: From Visit Sensitivity
|since|v5.5.0|.version-badge|

1. Navigate to **Settings > Visit Sensitivity**
2. Click the **Open Place Editor** button

### Finding Places
|since|v5.5.0|.version-badge|

Use the search field in the top left corner of the editor to find a place by its name. Selecting a search result
focuses the place on the map, so you can edit it right away.

![Place Editor with place search](../img/place-editor-search.png)

### Editable Fields

When editing a place, you can modify the following fields:

- **Name**: The display name for the place
- **Address**: Street address information
- **City**: City name
- **Country**: Select from available countries
- **Category**: Choose a category for the place

These fields describe the place **now**. Saving the form updates the period that is valid at the current time
(and the place's current state in lists, statistics and the map). Older periods are edited in the
[Name History](#name-history) panel, which only appears when a place has more than one period.

### Reverse Geocoding a Place
![Reverse Geocoding a place](../img/edit-place-reverse-geocoding.png)

When a place is selected, press the **Geocode** button to reverse geocode the place with all configured reverse
geocoders (see [Reverse Geocoding](../configurations/reverse-geocoding.md)). The results are displayed in a list grouped
by reverse geocoder, so you can compare what each service found for the place's location.

Press **Apply** on a result to use that result for the place. Reitti applies the name, address, city, country and
category, stores the OSM object identity and — when the geocoder provides one — its name history (see
[Name History](#name-history)). Applying a result is not a custom rename: it replaces the values of the period
that is valid now with the geocoder's values. The form reloads with the applied values, which you can still
adjust and save.

Results that carry a history timeline are marked with a badge such as **5 historical versions**. The badge is
shown for geocoders that support historical data (currently Paikka with a history-enabled dataset) and helps you
pick a result whose timeline you want to keep.

#### Loading a boundary from a result

When a geocoder returns a boundary polygon for a result, the result shows a **Load Boundary** button next to
**Apply**. Pressing it replaces the place's polygon with the boundary the geocoder found for that result — for
example the administrative outline of a region or municipality, which is often more accurate than a hand-drawn
polygon. The boundary is loaded into the polygon editor without saving, so you can review it on the map and adjust
it before pressing **Save**.

Currently only Paikka returns boundaries (see [Reverse Geocoding](../configurations/reverse-geocoding.md)). Results
from other geocoders, or results without a polygon, do not show the button.

### Name History
|since|v5.14.0|.version-badge|

When a place has more than one name, category or address period, a **Name history (N entries)** link appears under
the **Category** field. It opens a dedicated panel next to the form.

![Place name history panel](../img/edit-place-name-history.png)

Each row shows one period:

- **Validity** — `2015-03-01 - 2020-06-12`, `since 2020-06-12`, or `all time` when the period is open on both ends
- **Name**, **category** and, when known, the address of that period
- **custom** for periods you created, **overridden** for periods that are covered by one of your custom periods

#### Editing a period

Open **Customise** on a row to edit the name, address, city, country and category of exactly that period. Saving
creates a custom period with the validity of the underlying period; the default values are whatever the geocoder
reported. Press **Reset** next to **Save** to remove a custom period again and fall back to the imported name.

A period that is already covered by a custom period is shown greyed out and cannot be edited, because a second
custom period for the same time range would overlap. Reset the custom period first if you want to change your mind.

#### How it connects to the rest of Reitti

- The current period **is** the place you see in the form. Saving the form updates it, and editing the newest
  period updates the form — both views always show the same name, category, address and city.
- Older periods only affect how the past is displayed.
- Timeline entries, the map tooltip and the visit dialogs show the name and category that were valid at the **end
  of the selected date range**, not the name at the moment of the visit. This keeps a day consistent with itself.
- A custom name for the whole place (created before the history feature existed, or when a place is re-created)
  is stored as a custom period covering the current time range.

#### Loading history for existing places

History arrives with geocoding. Places that were geocoded before you enabled historical data have no timeline
yet, and Reitti does not fetch it on its own. Use **Settings > Places > Load Place History** to queue a background
job that fetches the name history for all places that do not have it yet. Progress is shown in
**Settings > Job Status**.

Places without any history look and behave exactly as before: no link, no panel, just the form fields.

### Polygon Boundaries
![Showing the polygon boundaries of a place](../img/edit-place.png)

Instead of drawing a polygon by hand, you can load the boundary that a geocoder returned for the place — see
[Loading a boundary from a result](#loading-a-boundary-from-a-result).

#### Adding Polygon Boundaries
1. Click on the map to add points
2. Each click creates a vertex in the polygon
3. The polygon will automatically close when you add at least 3 points

#### Modifying Polygon Boundaries
- Click on an existing point to remove it
- Continue clicking to add new points as needed

#### Polygon Management Buttons
- **Clear Polygon**: Removes all polygon points but keeps the boundary data
- **Remove Polygon**: Completely drops all boundary information

### Geocoding History
![Reverse Geocoding History for a place](../img/edit-place-geocoding-responses.png)
#### Viewing Past Responses
1. Click **"View Geocoding Response"** to open the geocoding drawer
2. The drawer displays all past reverse geocoding responses with:
   - **JSON**: The raw response data
   - **Provider**: Which geocoding service was used
   - **Status**: Success/failure status
   - **Timestamp**: When the geocoding occurred

### Boundary Change Warnings
![Edit Places Warning Messages](../img/edit-place-warning.png)
When you make significant changes to polygon boundaries, Reitti will:

1. Detect potential conflicts with existing places
2. Calculate the impact of the changes
3. Present a warning dialog showing:
   - Number of days that will need recalculation
   - Number of places that will be dropped

### Saving Changes

After making your edits:
1. Review all changes carefully
2. Pay special attention to any boundary change warnings
3. Click **Save** to apply changes
4. Click **Cancel** to discard changes and exit

### Important Notes

- Boundary changes can significantly affect visit detection and place merging
- Polygon boundaries are used for accurate visit detection
- Consider the impact of boundary changes on historical data before saving

### No-Visit Zones
|since|v5.5.0|.version-badge|

A **No-Visit Zone** is a drawn area in which Reitti never creates visits. When the location points inside the zone are
processed, the affected time ranges and locations are marked as suppressed, so no visits are created there. Trips and
paths through the area are not affected.

#### Creating a Zone

1. Press **Add Zone**
2. Draw a polygon on the map by clicking its vertices
3. Press **Finish** when the polygon is complete
4. Give the zone a name
5. Press **Save**

Creating a zone starts a recalculation job that recalculates all location points affected by the new zone.

![Drawing a No-Visit Zone](../img/no-visit-zones.png)

#### Modifying a Zone

- **Move**: Click a zone to select it, then move it to a new position
- **Delete**: Remove the zone

Both actions trigger a recalculation job for all points affected by the change.

### Suppressed Visits
|since|v5.5.0|.version-badge|

Deleting a visit in the timeline (see [Main View](main-view.md)) is a *temporal deletion*: Reitti marks the place and
time range of that visit as suppressed instead of removing the underlying data. Recalculations of that time range will
not recreate the visit.

The Place Editor lists all suppressed visits of your account. Press **Restore** on a suppressed visit to undo the
suppression, so visit detection creates the visit again during the next recalculation.

![Suppressed visits list](../img/suppressed-visits.png)

### Monitoring Recalculations

Every action in the Place Editor that changes visit detection — creating, moving, or deleting a zone, and restoring a
suppressed visit — triggers a recalculation job. You can monitor the progress of all jobs under
**Settings > Job Status**. Once the jobs are done, the timeline displays your data with the new information.