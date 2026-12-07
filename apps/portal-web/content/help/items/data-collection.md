---
id: items-data-collection
title: Data collection
seoTitle: "Field data collection deployments with offline sync"
summary: A field deployment that opens a map plus editable layers and forms on a phone or tablet, with offline download, sync, and QR / link share.
category: items/field-and-forms
order: 35
complexity: basic
tags:
  - data-collection
  - item-type
  - field
  - offline
related:
  - items-map
  - items-form
  - items-data-layer
  - reference-item-types
  - coming-from-arcgis-terminology
---

A **data collection** item is a field deployment. Authors bind a
**map**, mark which layers are editable in the field, optionally
bind a custom **form** per layer, and optionally prepare offline
areas. Collectors open the field PWA on a phone or tablet, add and
edit features with or without signal, then sync when they are back
online.

It is **not** Esri Field Maps and **not** Survey123. The portal
ships its own field PWA and form runtime. Survey-style capture
without a map still uses a **form** item (and XLSForm import where
it fits). See **Coming from ArcGIS Online** terminology for the
honest Field Maps / Survey123 mapping.

## What a deployment includes

- **A map**. Layers, basemap, and default viewport the collector
  sees in field mode (`/items/<id>/field`).
- **Editable layers**. Only layers marked editable for field
  deployments appear in Add / edit flows. View-only layers still
  draw.
- **Forms**. By default each editable layer uses a form drawn from
  its schema. Optional per-layer form bindings override that. The
  map tap supplies the location, so a bound form's own location
  question is hidden in the field app. The form still shows it when
  someone fills it in on its own page.
- **One-handed use**. Layers, Locate and the + button (collect) sit
  in one stack in the bottom right corner, in reach of the thumb
  holding the phone. The map scale and credits are in the other
  corner, and Search is at the top left. For the left hand, open the
  **More** menu (the three dots at the top right) and turn on
  **Collect and locate buttons on the left**. The setting is saved on
  that device.
- **Optional offline areas**. Prepared extents and detail levels
  for basemap / tile warm-up on the item page. Feature download for
  offline still happens on the device (see below).

## Opening on a phone

On the data collection item page, **Open field-mode runtime** starts
the PWA on the device you are already using. For handoff from a
desk:

- Scan the **QR code** on the item page (built from the browser's
  public origin plus `/items/<id>/field`).
- Or **copy the link** and send it.

**iPhone:** the browser field app does not keep drafts yet. Finish a
record before you leave the page or reload it, or what you typed is lost.

Collectors must be able to sign in (or already have a session) on
that phone. Sharing the data collection item controls who can open
the deployment; editing still follows each data layer's permissions.

## Adding, editing and deleting features

While a form is open, **Locate** is the only button left on the
map, as in ArcGIS Field Maps; the header and its GPS accuracy strip
stay above it. Pinch to zoom. The form opens over half of the map,
and can be dragged up for a long form.

- **Add**. Tap **+** (pick a feature type first when the deployment
  has more than one). The form opens straight away for a point, a
  line or a polygon. Nothing is placed yet: **Add Point** or **Add
  vertex** puts it where the pin in the middle of the map is.
- **Tap a feature** to open its details: **Zoom to**, **Edit**,
  **Copy** and **Delete**. Delete asks first.
- **Edit** opens the feature's form with the row as the portal holds
  it. Change any field; **Update** sends only the fields you changed
  and the shape, if you moved it, in one save. **Delete** is at the
  foot of the form.
- **Line and polygon vertices** (add and edit). The form's **Shape**
  bar shows how many vertices there are, with the line's length or
  the polygon's area beside it. **Add vertex** puts the next one where
  the pin is, the same way **Update Point** works for a point (so it
  follows GPS after **Locate**), **Update Vertex** moves the last one
  to the pin, and **Undo** (the arrow) removes the last one. The
  shape is drawn on the map as it grows; a line needs 2 vertices and a polygon 3, which closes itself. An edit
  starts from the feature's own vertices and adds to the end. A shape
  with several parts, or a polygon with holes, is kept as it is; change
  it in the map builder.
- **Point position** (point layers, add and edit). A pin stays in
  the middle of the map while the form is open, and the form's
  **Location** shows the point's coordinates, or **Not set** for a
  new point. **Add Point** puts it where the pin is; the button then
  reads **Update Point** and moves the point to the pin again, and
  the placed point is marked on the map; the point never moves by
  itself. The pin goes where the map goes:
  - tap **Locate** on the map and the map, with the pin, follows your
    GPS position (Update Point then uses the fix itself);
  - move the map by hand, or tap a spot, and the pin stays where you
    put it until you tap **Locate** again.
- **Snapping**. New points and vertices snap to
  the nearest vertex, or failing that the nearest edge, of a feature
  already on the map, as in the map builder. The pin's ring turns
  magenta when it would snap. Turn it on or off with **Snap to
  features** in the **⋮** menu; the choice is kept on the device. A
  GPS position is never snapped.
- **Related records**. An edit form lists the rows of each related
  table for that feature. Open a row to update or delete it, or
  **Add** one with its link to the feature filled in (tables, and
  point records placed at your position). **Back** returns to the
  feature's form with its unsaved changes intact. A row tapped in a
  feature's details opens inside that feature's form. Rows still
  waiting to sync open too.
- **Compass**. When the map is turned, the compass button puts north
  back up. When it is already north up, it turns the map with your
  heading, and a second tap goes back to north up. The blue GPS dot
  shows a cone in the direction you face. On iPhone, allow **Motion
  & Orientation** when asked.

All of this works offline: adds, edits and deletes go to the sync
queue (below), and a feature captured offline and deleted before it
synced never reaches the portal.

## Related records

When a layer has related tables (sampling visits under a site,
artifacts under a feature), tap the feature: its details show one card
per related table with the count and the newest three records, newest
first. **See all** lists the rest. The chips at the top of the details
(**Sampling visits 11**, **Attachments 4**) jump straight to each card.

The button under each card is named for what you are adding, such as
**Add sampling visit**; the data layer owner sets that name in
**One record is called** on the related table's settings. The form that opens says which
feature it is for (**For SW-03 Outfall**), and the link is filled in
for you. After **Submit** you are back on the feature, and the button
reads **Add another sampling visit** for a run of several.

Related records are only added from their feature, so a related layer
is not offered under **+**. Records waiting to upload show **unsynced**
and open once they are sent.

The **Attachments** card shows pictures as thumbnails and other files
(a PDF, for example) with an icon and their name.

## GNSS receivers and location details

The field app uses the phone's own location by default. For better
accuracy, connect an external GNSS receiver:

1. Pair the receiver with the phone or computer in its Bluetooth
   settings, or plug in a USB receiver on a computer.
2. In the field app, open the **More** menu and tap **Connect a GNSS
   receiver**, then pick the receiver.
3. The strip under the header shows the fix type, satellites and
   accuracy, for example "RTK fixed · 18 sats · ±0.02 m". When the
   receiver does not send its own error estimate (an NMEA GST
   sentence), the accuracy is a rough figure from HDOP and reads
   "about".

Connecting a receiver needs Chrome on Android, or Chrome or Edge on a
computer. Other browsers, including every browser on iPhone and
iPad, cannot reach a receiver directly. There, use the receiver
maker's app to feed the device's own location (a mock location app
on Android, or the receiver's app on iOS), and the field app picks it
up like any other location.

**Location details on new points.** When a point is collected at the
current location, the app fills these columns if the layer has them,
and leaves them alone otherwise:

| Detail | Column names |
|---|---|
| Latitude, longitude, altitude | `lat`, `lon`, `altitude`, `esrignss_latitude`, `esrignss_longitude`, `esrignss_altitude` and similar |
| Horizontal and vertical accuracy | `h_accuracy`, `v_accuracy`, `esrignss_h_rms`, `esrignss_v_rms` |
| Fix type | `fix_type`, `esrignss_fixtype` (a code in a number column, text in a text column) |
| Satellites | `num_sats`, `esrignss_numsats` |
| PDOP, HDOP, VDOP | `pdop`, `hdop`, `vdop`, `esrignss_pdop`, `esrignss_hdop`, `esrignss_vdop` |
| Correction age and base station | `corr_age`, `station_id`, `esrignss_correctionage`, `esrignss_stationid` |
| Receiver and source | `gnss_receiver`, `position_source_type`, `esrignss_receiver`, `esrignss_positionsourcetype` |
| Fix time | `fix_at`, `esrignss_fixdatetime` |

The `esrignss_` names are the ones ArcGIS Field Maps uses, so a layer
moved from ArcGIS Online keeps filling the same columns. Receiver
details stay empty when the point came from the phone's own location.
A value the form already has is never overwritten.

## Offline: Download and Refresh

In the field runtime **More** menu (and on the Layers sheet):

- **Download for offline** caches editable-layer features (scoped
  to the deployment bbox when configured), bound form schemas, and
  pick lists into IndexedDB on that device.
- **Refresh offline cache** pulls again. When the device already
  has a sync cursor, refresh prefers the data layer **delta** API
  instead of re-downloading every feature. See **Data layer**
  (sync versions).
- Partial downloads surface an honest incomplete warning (missing
  layers, forms, pick lists, or out of storage). Do not assume a
  "Cached" line means every layer landed.

Basemap tiles may still be empty offline if tiles were not warmed;
feature capture and forms are the offline contract today. Remove
from device wipes that deployment's local cache (and warns when
unsynced edits would be lost).

## Sync queue and conflicts

Edits made offline (and online writes that fall back to the queue)
sit in a local queue. When online, the queue badge can **Sync**;
offline it only shows that edits are waiting.

Queued **updates** and **deletes** dry-run with `checkOnly=true`
before the real write. A conflict or schema refusal parks that edit
on the device with the server reason. New creates upload without a
dry-run. Review recent conflicts on the paired
[Data layer](/help/items/data-layer) item (**Layer data** panel):
**Re-apply** or **Dismiss**. That page's **Sync versions and
conflicts** section is the full Re-apply / Dismiss guide.

## What this is not

- Not a Field Maps project import, offline geodatabase replica, or
  ArcGIS Mobile Map Package workflow.
- Not Survey123 Connect / web designer parity; use a **form** item
  for survey-first flows.
- Not a promise that every basemap tile works offline without
  preparing areas and warming tiles.
- Not multi-user CRDT merge on drawings; sync conflicts are
  optimistic-concurrency artifacts you resolve on the layer.

## Related

- **Map** — the deployed composition.
- **Form** — custom bindings and survey-style capture.
- [Data layer](/help/items/data-layer) — sync versions, delta refresh,
  **Layer data** conflict **Re-apply** / **Dismiss**.
- **Item types** — catalog one-liner for this type.
