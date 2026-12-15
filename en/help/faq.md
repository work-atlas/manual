---
description: Answers to common questions and quick fixes.
---

# FAQ and troubleshooting

## Signing in

<details>

<summary>I didn't get the confirmation or invitation e-mail.</summary>

Look in your spam or junk folder first. A confirmation link from the registration form is valid for 24 hours; after a
few minutes you can send the form again. For an invitation, ask an owner to open **Settings → Users** and click
**Reset password** for you — you'll get a fresh link.

</details>

<details>

<summary>The sign-in page says my e-mail belongs to several organizations.</summary>

Open your organization's own address, `https://<organization-id>.workatlas.com`, and sign in there.

</details>

<details>

<summary>I see a countdown after a few wrong passwords.</summary>

That's protection against password guessing. Wait until the countdown ends, or use **Forgot password?**.

</details>

<details>

<summary>I registered, but I can't sign in again the next day.</summary>

After registration you were signed in automatically, but you haven't set a password yet. Use **Forgot password?** on the
sign-in page to set one — see [Create your organization](../getting-started/create-your-organization.md).

</details>

## Pages and permissions

<details>

<summary>A colleague sees a menu item that I don't.</summary>

The menu depends on your role. Workers and viewers don't see Reports, Workers, Materials or Settings. Ask an owner if you
need more — see [Roles and permissions](../concepts/roles-and-permissions.md).

</details>

<details>

<summary>I can't find "Seasons and crops".</summary>

It appears only when the *Agriculture* field of work is enabled in [Organization settings](../administration/organization-settings.md).

</details>

<details>

<summary>A type I need is missing from the list.</summary>

Either its field of work is not enabled, or the type is archived. Check [Organization settings](../administration/organization-settings.md)
and [Dictionaries](../administration/dictionaries.md) (tick **Show archived**).

</details>

## Map and import

<details>

<summary>My imported areas appear in the wrong place (or in the ocean).</summary>

The file isn't in WGS 84 (EPSG:4326). Export it again from your GIS program in WGS 84 and import once more.

</details>

<details>

<summary>My Shapefile is refused.</summary>

Upload it as **one `.zip` file** that contains at least the `.shp` and `.dbf` files of the layer.

</details>

<details>

<summary>The Split button is missing.</summary>

Split works on areas with a surface (polygons). Lines and points cannot be split. You also need the Owner, Manager or
Agronomist role.

</details>

## Work orders

<details>

<summary>"Complete" is refused.</summary>

Check three things: every **required checklist item** is answered; if the type **requires proof**, at least one photo or
document is attached; and **someone did the work**. See [Complete](../guides/work-orders.md#complete).

</details>

<details>

<summary>My schedule didn't create any work orders.</summary>

* Is the schedule **paused**? Click **Resume**.
* WorkAtlas checks every hour — give it a little time after saving.
* Work orders are created only **Create days ahead** in advance, and past dates are never filled in.
* For a **meter schedule**, the first reading is only the starting point; a work order comes when a later reading passes the interval.

</details>

## Files

<details>

<summary>My photo or document won't upload.</summary>

Each file may be at most **10 MB**. Photos must be JPEG, PNG, WebP or GIF; for anything else, use **Add document**.

</details>
