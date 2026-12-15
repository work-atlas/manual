# WorkAtlas user manual

Source of the WorkAtlas user manual, written for [GitBook](https://www.gitbook.com/) (Git Sync).
This file is for the people who write the manual; it is not published.

> **Naming.** *WorkAtlas* is the product name for customers. Use it everywhere in the manual. *FieldCare* is only the
> internal code name of the repository and must not appear in published pages.

## Layout

```
manual/
  en/   English — the complete manual
  uk/   Ukrainian — empty, waiting for translation
  es/   Spanish — empty, waiting for translation
```

Each language folder is its own GitBook space with its own `.gitbook.yaml`, `README.md` (first page) and `SUMMARY.md`
(table of contents). In GitBook, connect each space with Git Sync to this repository and set the **project directory**
to `en`, `uk` or `es`. Then group the three spaces as language variants of one site.

### Translating

Copy the `en/` pages you translate into `uk/` or `es/` with the **same file names and folders**, translate them, and add
them to that language's `SUMMARY.md`. Keep the placeholder IDs (`IMG-…`, `VID-…`) unchanged, so one media list serves
all languages; screenshots are re-taken in the UI language, videos get a translated voice-over.

## Writing style

* Friendly and direct: talk to the reader as "you", short sentences, one task per section.
* Use the exact UI labels in **bold** (from `fieldcare-app/src/main/resources/vaadin-i18n/translations.properties`).
* Say which roles a page is for when it is not for everybody.
* Only describe what the product really does today. No planned features.
* Demo data: *Green Valley Farms* (`greenvalley`, Agriculture) and *Northwind Facilities* (Cleaning & hygiene,
  Property maintenance, Fleet maintenance). Only use `*.example` e-mail addresses and made-up names.

## Placeholders

Images and videos are not recorded yet. Each one has a placeholder block in the page where it belongs.

**Image placeholder** — a yellow `warning` hint with an ID, the target file name, what it **shows**, and **capture notes**.
When the picture is ready, save it to `en/.gitbook/assets/<file name>` and replace the whole hint block with:

```markdown
<figure><img src="../.gitbook/assets/<file name>" alt="<one-sentence description from 'Shows'>"><figcaption></figcaption></figure>
```

(use `.gitbook/assets/...` without `../` in `en/README.md`).

**Video placeholder** — a blue `info` hint with an ID, title, length and description, followed by an expandable
*Video scenario and voice-over* block with: goal, audience, demo data, a scene table (time, what is on screen, caption)
and the numbered **voice-over** lines. Voice-over lines are plain text written for text-to-speech: read them in order,
one per scene, with a short pause between them. Numbers and abbreviations are spelled out as they should be spoken.
When the video is published, replace the hint with `{% embed url="<video URL>" %}` and keep the scenario block
(it doubles as a transcript) or delete it.

### Media list

| ID | Title / file | Page |
|---|---|---|
| VID-01 | WorkAtlas in two minutes | `en/README.md` |
| VID-02 | Create your organization | `en/getting-started/create-your-organization.md` |
| VID-03 | A quick tour | `en/getting-started/find-your-way-around.md` |
| VID-04 | Your first areas on the map | `en/guides/map-and-areas.md` |
| VID-05 | Assets and meter readings | `en/guides/assets-and-meters.md` |
| VID-06 | A work order from start to finish | `en/guides/work-orders.md` |
| VID-07 | Schedules: work that plans itself | `en/guides/schedules.md` |
| VID-08 | Plan your season | `en/guides/seasons-and-crops.md` |
| VID-09 | Invite your team | `en/administration/users.md` |
| IMG-00-01 | `welcome-map-overview.png` | `en/README.md` |
| IMG-01-01 | `register-form.png` | `en/getting-started/create-your-organization.md` |
| IMG-01-02 | `register-confirm-mail.png` | `en/getting-started/create-your-organization.md` |
| IMG-02-01 | `sign-in-page.png` | `en/getting-started/sign-in.md` |
| IMG-03-01 | `layout-annotated.png` | `en/getting-started/find-your-way-around.md` |
| IMG-03-02 | `user-menu-open.png` | `en/getting-started/find-your-way-around.md` |
| IMG-03-03 | `dark-theme-map.png` | `en/getting-started/find-your-way-around.md` |
| IMG-04-01 | `concepts-diagram.png` | `en/concepts/how-workatlas-works.md` |
| IMG-05-01 | `fields-of-work-icons.png` | `en/concepts/fields-of-work.md` |
| IMG-06-01 | `map-toolbar-annotated.png` | `en/guides/map-and-areas.md` |
| IMG-06-02 | `map-draw-area.png` | `en/guides/map-and-areas.md` |
| IMG-06-03 | `map-import-dialog.png` | `en/guides/map-and-areas.md` |
| IMG-06-04 | `map-merge.png` | `en/guides/map-and-areas.md` |
| IMG-06-05 | `area-details.png` | `en/guides/map-and-areas.md` |
| IMG-07-01 | `asset-form.png` | `en/guides/assets-and-meters.md` |
| IMG-07-02 | `assets-list.png` | `en/guides/assets-and-meters.md` |
| IMG-08-01 | `work-orders-board.png` | `en/guides/work-orders.md` |
| IMG-08-02 | `work-orders-calendar.png` | `en/guides/work-orders.md` |
| IMG-08-03 | `work-order-new.png` | `en/guides/work-orders.md` |
| IMG-08-04 | `work-order-in-progress.png` | `en/guides/work-orders.md` |
| IMG-09-01 | `schedule-calendar-form.png` | `en/guides/schedules.md` |
| IMG-09-02 | `schedule-meter-form.png` | `en/guides/schedules.md` |
| IMG-10-01 | `worker-form.png` | `en/guides/workers.md` |
| IMG-11-01 | `materials-list.png` | `en/guides/materials.md` |
| IMG-12-01 | `season-fields.png` | `en/guides/seasons-and-crops.md` |
| IMG-12-02 | `map-colour-by-crop.png` | `en/guides/seasons-and-crops.md` |
| IMG-13-01 | `report-by-resource.png` | `en/guides/reports.md` |
| IMG-14-01 | `settings-main.png` | `en/administration/organization-settings.md` |
| IMG-15-01 | `users-invite.png` | `en/administration/users.md` |
| IMG-15-02 | `users-list.png` | `en/administration/users.md` |
| IMG-16-01 | `dictionary-job-type.png` | `en/administration/dictionaries.md` |
