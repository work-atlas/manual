---
description: Keep your machines, vehicles and equipment in WorkAtlas, and record meter readings.
---

# Assets and meters

An **asset** is anything you look after or work with: a tractor, a delivery van, a pump, an electricity meter,
a fire extinguisher, an elevator. Keeping them in WorkAtlas means every work order knows *what* was used or serviced —
and you build up a history for each asset over time.

{% hint style="info" %}
**🎬 Video placeholder · VID-05 — Assets and meter readings** (about 1 min 45 s)

Creates a van, adds a photo and a document, and enters an odometer reading that triggers a service work order.
{% endhint %}

<details>

<summary>Video scenario and voice-over · VID-05</summary>

**Goal:** the viewer can add an asset and record a meter reading.
**Audience:** fleet and facility managers, workers who enter readings.
**Demo data:** *Northwind Facilities*, Fleet maintenance enabled. A meter schedule "Service every 15 000 km" already exists
for van `AA 1234 BC`, last service at 30 000 km.

| # | Time | On screen | Caption |
|---|------|-----------|---------|
| 1 | 0:00–0:10 | Resources → Assets, the list | Your assets |
| 2 | 0:10–0:40 | **New asset**: domain Fleet maintenance, type *Van*, name *Delivery van 3*, code `AA 1234 BC`, manufacturer, model, serial number, installed on; Save | Add an asset |
| 3 | 0:40–1:00 | Add a photo of the van and a PDF of the registration certificate | Photos and documents |
| 4 | 1:00–1:25 | Meter reading: meter *Odometer*, value 45 200, Save; "Reading saved" | Enter a reading |
| 5 | 1:25–1:45 | Work orders list: a new *Scheduled service* work order for the van | Service planned for you |

**Voice-over (text-to-speech, read in order):**

1. Here are all your assets: vehicles, machines and equipment, in one list.
2. Click New asset. Choose the type, give it a name, and enter the code, like the licence plate or the inventory number. Manufacturer, model and serial number help your mechanics later.
3. Once it is saved, add a photo and any documents, for example the registration certificate.
4. Now the clever part. Enter a meter reading, here the odometer at forty five thousand two hundred kilometres.
5. Because the van is due for its fifteen thousand kilometre service, WorkAtlas has already created the service work order. Nobody had to remember it.

</details>

## Add an asset

1. Open **Resources → Assets** and click **New asset**.
2. Choose the **domain** and the **type** (for example *Van*, *Tractor*, *Fire extinguisher*).
3. Fill in what you know:

| Field | Example | Note |
|---|---|---|
| **Name** | Delivery van 3 | required |
| **Code / plate** | AA 1234 BC | licence plate or inventory number |
| **Status** | Active | *Active*, *Maintenance* or *Retired* |
| **Serial number** | WDB9066331S123456 | |
| **Manufacturer** / **Model** | Mercedes-Benz / Sprinter | |
| **Installed on** | 2024-03-15 | when it was put into service |

4. Click **Save**. Now you can add **photos and documents**.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-07-01** — `asset-form.png`

**Shows:** the asset dialog for *Delivery van 3* filled in as in the table above, with one photo of a white van and
one PDF document attached.

**Capture notes:** crop to the dialog, 900 × 1000 px.
{% endhint %}

{% hint style="info" %}
Photos and documents may be up to **10 MB** each. Photos (JPEG, PNG, WebP, GIF) are shown right on the page; documents
of any kind are downloaded when you open them.
{% endhint %}

## Find assets

The **Assets** list can be filtered by **domain**, **type** and **status**, and you can **search** by name, code or serial number.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-07-02** — `assets-list.png`

**Shows:** the assets list with about 10 rows of mixed types (vans, a tractor, two extinguishers), with status badges
in different colours.

**Capture notes:** 1600 × 800 px.
{% endhint %}

## Record a meter reading

Many assets have a meter: a vehicle's **odometer**, a machine's **engine hours**, a utility meter for **electricity (kWh)**,
**water (m³)**, **gas (m³)** or **heat (GJ)**.

1. Open the asset.
2. In **Meter reading**, choose the **meter** and enter the **value** (and a unit, if you like).
3. Save.

Workers can enter readings too — that is often the easiest way: the driver reads the odometer at the end of the day.

{% hint style="success" %}
**Service that plans itself.** If a [meter schedule](schedules.md#meter-schedules) is set up for this asset, a reading
that reaches the next interval (for example every 15 000 km) automatically creates the service work order.
{% endhint %}

## Status: Active, Maintenance, Retired

* **Active** — in use.
* **Maintenance** — temporarily out of use, being repaired or serviced.
* **Retired** — no longer used. It stays on old work orders, so your history stays complete.
