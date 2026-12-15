---
description: The few building blocks of WorkAtlas and how they fit together.
---

# How WorkAtlas works

WorkAtlas has only a handful of building blocks. Once you know them, every screen makes sense.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-04-01** — `concepts-diagram.png`

**Shows:** a simple friendly diagram. In the centre *Work order*. Around it, connected with arrows: *Area* ("where"),
*Assets* ("with what"), *Workers* ("who"), *Materials* ("what is used"), *Work order type* ("what kind of work,
with checklist"). Above it *Schedule* with an arrow "creates" pointing to *Work order*. Everything sits inside a big
rounded box labelled *Your organization*.

**Capture notes:** illustration, not a screenshot. Use the WorkAtlas colours, 1600 × 900 px.
{% endhint %}

## Organization

Your **organization** is your private space. It has a name, a logo and the **fields of work** it has enabled
(see [Fields of work](fields-of-work.md)). All the people, areas and work orders below belong to exactly one organization.

## Areas — *where*

An **area** is a place where work happens: a field, an orchard, a building, a floor, a room, a road segment, a depot,
a safety zone… An area can have a shape on the map (a polygon, a line for roads, or a point), but it doesn't have to.

* WorkAtlas calculates the size for you — hectares for land, metres for roads.
* Every change of a boundary is kept in the **boundary history**: who drew, edited, imported, split or merged it, and when.

→ [Map and areas](../guides/map-and-areas.md)

## Assets — *with what*

An **asset** is a thing you look after or work with: a tractor, a van, a pump, a meter, a fire extinguisher, an
elevator. Assets have a code (inventory number or licence plate), a status (*Active*, *Maintenance*, *Retired*),
photos, documents and — when they have one — **meter readings** such as an odometer or engine hours.

→ [Assets and meters](../guides/assets-and-meters.md)

## Work orders — *what, when and who*

A **work order** is one piece of work: *Spray field North 3*, *Clean floor 2*, *Oil change for van AA 1234*.
It has:

* a **work order type**, which brings a colour, a default duration and a **checklist**;
* an **area** and, if needed, **assets**;
* **planned workers** and, later, the workers who **actually** did it, with hours;
* **materials** with planned and used quantities;
* **photos and documents** as proof;
* a **status**: *Planned* → *In progress* → *Done* (or *Cancelled*).

→ [Work orders](../guides/work-orders.md)

## Schedules — *again and again*

A **schedule** creates work orders for you. Either by the **calendar** (every Monday, on the 1st of each month,
once a year) or by a **meter** (every 10 000 km, every 250 engine hours). The created work orders are normal work
orders — you can still change or cancel each one.

→ [Schedules](../guides/schedules.md)

## Workers and materials — *who and what is used*

**Workers** are the people who do the work: your staff or a contractor's staff. A worker can be linked to a user
account, but doesn't have to be. **Materials** are things that get used up: fuel, seed, fertiliser, detergent, asphalt,
with a unit and a price.

→ [Workers](../guides/workers.md) · [Materials](../guides/materials.md)

## Types and dictionaries

You don't have to start from an empty page. Every field of work comes with ready-made **types** — about 120 in total —
for areas, assets and work orders. Rename them, recolour them, add your own checklist, or archive the ones you don't
need.

→ [Dictionaries](../administration/dictionaries.md)

## Users and roles

**Users** are people who can sign in. Each user has one **role** that decides what they may see and change.

→ [Roles and permissions](roles-and-permissions.md)
