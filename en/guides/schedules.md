---
description: Let WorkAtlas create repeating work orders by the calendar or by meter readings.
---

# Schedules

Some work comes back again and again: cleaning every weekday, an extinguisher check every year, an oil change every
15 000 km. Instead of creating these work orders by hand, set up a **schedule** once — WorkAtlas creates the work orders
for you.

{% hint style="info" %}
**🎬 Video placeholder · VID-07 — Schedules: work that plans itself** (about 2 min 30 s)

Creates a weekly calendar schedule with workers and materials, previews the next dates, and creates a meter schedule
for a van's service.
{% endhint %}

<details>

<summary>Video scenario and voice-over · VID-07</summary>

**Goal:** the viewer can set up both kinds of schedules.
**Audience:** managers, dispatchers.
**Demo data:** *Northwind Facilities*, Cleaning & hygiene and Fleet maintenance enabled. Area *Office building A —
Floor 2*, workers *Maria* and *Oksana*, material *Floor detergent* (litres), van `AA 1234 BC` with an odometer.

| # | Time | On screen | Caption |
|---|------|-----------|---------|
| 1 | 0:00–0:10 | Schedule page with an empty list | Schedules |
| 2 | 0:10–0:50 | **New schedule**: title *Daily cleaning — Floor 2*, type *Routine cleaning*, area Floor 2, Calendar, Weekly, every 1 week, Mon–Fri, start time 07:00, duration 90 min, create 7 days ahead | A calendar schedule |
| 3 | 0:50–1:10 | Default workers Maria, Oksana; **Add material** Floor detergent 2 l; Save | Who and what |
| 4 | 1:10–1:25 | **Preview next dates**: a list of the next weekdays | Check the dates |
| 5 | 1:25–1:40 | Work orders → Calendar: the cleaning work orders appear for the next week | Created for you |
| 6 | 1:40–2:15 | **New schedule**: title *Van service*, type *Scheduled service*, Triggered by **Meter reading**, meter asset `AA 1234 BC`, meter Odometer, every 15 000; Save | A meter schedule |
| 7 | 2:15–2:30 | Schedule list: **Pause** on one schedule, then **Resume** | Pause any time |

**Voice-over (text-to-speech, read in order):**

1. This is the schedule page. Every schedule here creates work orders for you, so nobody has to remember them.
2. Let's set up daily cleaning for the second floor. Choose the type and the area, and repeat it weekly, Monday to Friday, at seven in the morning. WorkAtlas creates the work orders seven days ahead.
3. Add the cleaners who usually do it, and the detergent they need. Every new work order gets them automatically.
4. Not sure about the dates? Click Preview next dates and see exactly when the work will happen.
5. And here they are in the calendar, ready for next week.
6. Now a different kind: a meter schedule. Choose the van, the odometer, and an interval of fifteen thousand kilometres. Each time a reading passes the next fifteen thousand, a service work order appears.
7. Going on holiday, or the client is closed for a month? Just pause the schedule, and resume it when you are back.

</details>

## Two kinds of schedules

| | Calendar schedule | Meter schedule |
|---|---|---|
| **Creates work when…** | a date comes up | a meter passes the next interval |
| **Good for** | cleaning, inspections, seasonal work, audits | vehicle service, machine maintenance, meter replacement |
| **Example** | Every weekday at 07:00 | Every 15 000 km, every 250 engine hours |

## Create a calendar schedule

*For owners, managers and agronomists.*

1. Open **Schedule** and click **New schedule**.
2. Enter a **title** and choose the **work order type** (both are required) and the **area**.
3. Keep **Triggered by** on **Calendar** and choose the **frequency**:

| Frequency | Set also | Example |
|---|---|---|
| **Once** | the date | once on 1 June |
| **Daily** | every *n* days | every 2 days |
| **Weekly** | every *n* weeks, which weekdays | every week on Mon, Wed, Fri |
| **Monthly** | every *n* months, day of month | every month on day 1 |
| **Yearly** | every *n* years | every year |

4. Set the **start time** and the **duration (min)**.
5. **Create days ahead** — how many days in advance the work orders should appear, for example 7.
6. **Ends (optional)** — leave empty to repeat for ever.
7. Add what every work order needs: **assets**, **default workers** and **materials** with quantities.
8. **Save**, then click **Preview next dates** to check.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-09-01** — `schedule-calendar-form.png`

**Shows:** the schedule dialog for *Daily cleaning — Floor 2*: Calendar, Weekly, every 1 week, Mon–Fri ticked, start time
07:00, duration 90, create 7 days ahead; default workers Maria and Oksana; material Floor detergent 2 l.

**Capture notes:** crop to the dialog; make sure the weekday buttons are visible.
{% endhint %}

{% hint style="info" %}
**How it runs.** WorkAtlas checks every hour and creates the work orders for the coming days. Times are in your
organization's time zone. Dates in the past are not filled in — a new schedule starts from today.
{% endhint %}

## Meter schedules

1. Click **New schedule**, enter the **title** and **work order type**.
2. Set **Triggered by** to **Meter reading (needs an asset)**.
3. Choose the **meter asset**, the **meter** (for example *Odometer* or *Engine hours*) and **Every (units)**,
   for example `15000`.
4. Add **other assets needed**, **default workers** and **materials**, if any. Save.

From now on, each [meter reading](assets-and-meters.md#record-a-meter-reading) is compared with the last trigger.
When the meter has moved on by the interval, a work order is created. The very first reading is the starting point.

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-09-02** — `schedule-meter-form.png`

**Shows:** the schedule dialog for *Van service*: Triggered by Meter reading, meter asset `AA 1234 BC`, meter Odometer,
every 15 000.

**Capture notes:** crop to the dialog.
{% endhint %}

## Manage schedules

The **Schedule** list shows each schedule in plain words, for example *every week on Mon, Tue, Wed, Thu, Fri* or
*every 15000 (Odometer)*, and how far work orders have already been created (**Generated until**).

* **Edit** — changes apply to work orders created from now on.
* **Pause** / **Resume** — stop creating new work orders for a while.

{% hint style="success" %}
**Created work orders are yours.** A work order made by a schedule is a normal work order, marked *Recurring*.
Move it, reassign it or cancel it — the schedule is not affected.
{% endhint %}
