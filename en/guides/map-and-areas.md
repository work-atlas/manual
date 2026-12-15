---
description: Draw, import, reshape, split and merge your areas on the WorkAtlas map.
---

# Map and areas

The map is where WorkAtlas begins. Every field, building or road segment you put here becomes an **area** that work
orders, assets and schedules can point to.

{% hint style="info" %}
**🎬 Video placeholder · VID-04 — Your first areas on the map** (about 3 min)

Draws a field, imports a set of fields from a file, edits a boundary, splits one field and merges two others.
{% endhint %}

<details>

<summary>Video scenario and voice-over · VID-04</summary>

**Goal:** the viewer can put their own areas on the map, both by drawing and by importing.
**Audience:** owners, managers, agronomists.
**Demo data:** *Green Valley Farms*, Agriculture enabled, no areas yet. A file `green-valley-fields.geojson` with 8
field polygons and a property `name`. Satellite basemap over open farmland.

| # | Time | On screen | Caption |
|---|------|-----------|---------|
| 1 | 0:00–0:10 | Empty map, satellite basemap | Start with the map |
| 2 | 0:10–0:45 | Find the farm, click **Draw area**, click the corners of a field, click the first point to finish; dialog: name *North 1*, domain Agriculture, type *Field*, Save | Draw an area |
| 3 | 0:45–1:20 | Click **Import**, choose the GeoJSON file, "8 features", type *Field*, name from field `name`, **Import 8 features** | Import from a file |
| 4 | 1:20–1:45 | Select *North 1*, **Edit boundary**, drag a corner, **Save boundary** | Reshape |
| 5 | 1:45–2:15 | Select *South 2*, **Split**, draw a line across, double-click; two areas appear | Split |
| 6 | 2:15–2:40 | Shift-click two neighbouring fields, **Merge into "East 1"** | Merge |
| 7 | 2:40–2:55 | Colour by → Status, then Type; Labels on; total hectares in the panel | See it your way |
| 8 | 2:55–3:00 | Zoomed-out view of all fields | Done |

**Voice-over (text-to-speech, read in order):**

1. Let's put your farm on the map. Switch to the satellite view, so you can see your fields from above.
2. Click Draw area, then click each corner of the field. To finish, click the first point again. Give the area a name and a type, and save. Your first field is on the map!
3. Have your fields in a file already? Click Import and choose a GeoJSON, KML, or a zipped Shapefile. Pick the area type, choose which column holds the names, and import them all at once.
4. Need to fix a border? Select the area, click Edit boundary, drag the corners where they belong, and save.
5. One field became two? Select it, click Split, and draw a line right across it. Double-click to finish. WorkAtlas creates two areas and keeps the history.
6. And the other way round: hold Shift and click two neighbouring areas, then merge them into one.
7. Finally, colour the map by type, by status, or, for farms, by crop. Turn on labels, and see the total size of your selection.
8. Great job. Your map is ready for work.

</details>

## Look around the map

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-06-01** — `map-toolbar-annotated.png`

**Shows:** the Map page with numbered call-outs on the toolbar: (1) Domain, (2) Season (agriculture only), (3) Colour by,
(4) Labels, (5) Basemap: Streets / Satellite, (6) Find, (7) Draw area, (8) Import. The details panel of one selected
field is open on the right.

**Capture notes:** 1600 × 900 px, owner account, Green Valley Farms with 12 fields.
{% endhint %}

* **Basemap** — switch between **Streets** and **Satellite**.
* **Colour by** — colour areas by **Type**, **Status** or, with Agriculture, by **Crop** of the chosen **Season**.
* **Labels** — show area names on the map (with crop colouring, the crop name too).
* **Find** — type part of a name to find an area quickly.
* **Domain** — when several fields of work are enabled, show the areas of one of them.

Click an area to **select** it. The panel shows its name, type and size, with the buttons **Zoom**, **Details**,
**Edit boundary** and **Split**. Hold **Shift** or **Ctrl** and click to select several areas — the panel then shows
how many are selected and their **total size**.

## Draw a new area

1. Click **Draw area**.
2. Click on the map to place the corners. Click the first point again (or double-click) to finish.
3. In the dialog, enter a **name**, pick the **domain** and the **type**, and save.

WorkAtlas calculates the size automatically: hectares for land, metres for lines such as road segments.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-06-02** — `map-draw-area.png`

**Shows:** drawing in progress — four corners of a field placed on the satellite basemap, the hint "Click to place
points, click the first point (or double-click) to finish." visible.

**Capture notes:** zoom in so the field fills about half of the screen.
{% endhint %}

## Import areas from a file

Already have your boundaries from another system, a GPS device or a GIS program? Import them.

1. Click **Import** and choose your file:
   * **GeoJSON** (`.geojson`, `.json`)
   * **KML** (`.kml`)
   * **Shapefile** — as one `.zip` containing at least the `.shp` and `.dbf` files
2. WorkAtlas reads the file and shows how many features it found.
3. Pick the **domain** and the **area type** for all of them.
4. In **Name from field**, choose the column that holds the area names.
5. Click **Import _N_ features**.

{% hint style="info" %}
Coordinates must be in **WGS 84** (EPSG:4326) — the usual latitude/longitude. If your GIS program uses a different
projection, export the file in WGS 84 first.
{% endhint %}

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-06-03** — `map-import-dialog.png`

**Shows:** the "Import areas" dialog after choosing `green-valley-fields.geojson`: "8 features", domain Agriculture,
area type Field, name from field `name`, the button "Import 8 features".

**Capture notes:** crop to the dialog.
{% endhint %}

If a few features cannot be imported (for example, a broken shape), WorkAtlas imports the rest and tells you how many failed and why.

## Change a boundary

1. Select the area and click **Edit boundary**.
2. Drag the corner points. Drag the small middle points to add new corners.
3. Click **Save boundary** — or **Cancel** to throw the changes away.

## Split an area

1. Select the area and click **Split**.
2. Draw a line **across the whole area**. Double-click to finish.
3. WorkAtlas replaces the area with the new parts.

To stop without splitting, click **Cancel split**.

## Merge areas

1. Hold **Shift** (or **Ctrl**) and click the areas you want to merge.
2. Click **Merge into "…"**. The first area you selected keeps its name; the others are merged into it.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-06-04** — `map-merge.png`

**Shows:** two neighbouring fields selected (highlighted), the panel "2 areas selected", the total in hectares and the
button "Merge into “East 1”".

**Capture notes:** satellite basemap, labels on.
{% endhint %}

## Area details

Click **Details** in the map panel, or open **Resources → Areas** and click an area. Here you can:

* change the **name**, **code**, **external id** (for example, the ID in a land registry), **type**, **status**,
  **address** and **notes**;
* add **photos and documents** (up to 10 MB each) — photos appear right in the page, documents are downloaded;
* see the **boundary history**: every version of the shape, how it came about (*Drawn*, *Edited*, *Imported*, *Split*,
  *Merged*), by whom and when;
* for Agriculture fields: see the **crop history** season by season.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-06-05** — `area-details.png`

**Shows:** the details of field *North 1*: form fields filled in, two photos, one PDF document, the boundary history
with three rows (Drawn, Edited, Split) and the crop history with two seasons.

**Capture notes:** 1280 × 1000 px, scroll so the boundary history is visible.
{% endhint %}

## Areas list

**Resources → Areas** shows all areas as a table with name, code, type, size and status. Filter by **domain**, **type**
and **status**, or **search** by name. The button **Draw or import on the map** takes you back to the map.

{% hint style="success" %}
**Archive instead of delete.** Set an area's status to **Archived** when you no longer use it. Old work orders keep
pointing to it, but it no longer gets in the way.
{% endhint %}

