---
description: Adapt area, asset and work order types — with colours, durations and checklists — and keep your crops.
---

# Dictionaries

*This page is for owners, managers and agronomists.* Open **Settings → Dictionaries**.

Dictionaries hold the **types** that give WorkAtlas the words of your trade. Each field of work comes with ready-made
types — rename them, recolour them, add your own, and archive what you don't need.

| Tab | What it holds | Example |
|---|---|---|
| **Area types** | kinds of places | Field, Building, Road segment |
| **Asset types** | kinds of things | Tractor, Van, Fire extinguisher |
| **Work order types** | kinds of work | Spraying, Deep cleaning, Oil change |
| **Crops and varieties** | crops and their varieties (Agriculture only) | Winter wheat → Bohemia |

## Add or edit a type

1. Choose the tab and click **New type** (or click an existing type to edit it).
2. Fill in:
   * **Name** — what everybody sees;
   * **Code** — a short technical code. Leave it empty and WorkAtlas generates it from the name; it can't be changed later;
   * **Colour** — used on the map and on work order cards.
3. For **work order types** also:
   * **Default duration (minutes)** — how long this kind of work usually takes;
   * **Default checklist** — one item per line. It is copied into every new work order of this type.
4. **Save**.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-16-01** — `dictionary-job-type.png`

**Shows:** editing the work order type *Spraying*: name, code `spraying`, colour, default duration 180 minutes, and a
default checklist with three lines: "Check nozzles", "Wind below 5 m/s", "Clean the sprayer".

**Capture notes:** crop to the dialog.
{% endhint %}

{% hint style="info" %}
Changing a type's checklist affects **new** work orders only. Work orders that already exist keep the checklist they got.
{% endhint %}

## Archive a type

Click **Archive**. Archived types stay on existing records but can't be chosen for new ones. Tick **Show archived** to
find them, and **Restore** to use one again.

## Crops and varieties

*Agriculture only.* On the **Crops and varieties** tab:

1. Click **New crop**, enter the name, choose the **category** (cereal, oilseed, legume, root crop, vegetable, fruit,
   forage or other) and a **map colour**.
2. Select the crop and add its **varieties**, optionally with the **producer**.

These crops are what you choose from in [Seasons and crops](../guides/seasons-and-crops.md).
