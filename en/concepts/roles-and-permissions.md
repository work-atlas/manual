---
description: The five WorkAtlas roles and what each one can do.
---

# Roles and permissions

Every user has **one role**. The role decides which pages they see and what they may change. Owners set roles on the
[Users](../administration/users.md) page.

| Role | In short | Typical person |
|---|---|---|
| **Owner** | Everything, including users and settings | the boss, the account holder |
| **Manager** | Plans work, edits master data | operations or facility manager, dispatcher |
| **Agronomist** | Plans work, edits fields and crops | agronomist, crop planner |
| **Worker** | Sees work orders, records work, ticks checklists | field crew, cleaner, mechanic, driver |
| **Viewer** | Read only | accountant, client, auditor |

## What each role can do

| | Owner | Manager | Agronomist | Worker | Viewer |
|---|:-:|:-:|:-:|:-:|:-:|
| See the map, areas, assets, work orders, schedules | ✅ | ✅ | ✅ | ✅ | ✅ |
| Start work, tick checklists, add proof, record work and materials, complete | ✅ | ✅ | ✅ | ✅ | — |
| Enter meter readings | ✅ | ✅ | ✅ | ✅ | — |
| Create and plan work orders and schedules | ✅ | ✅ | ✅ | — | — |
| Draw and edit areas, add assets | ✅ | ✅ | ✅ | — | — |
| Workers, materials, reports, dictionaries | ✅ | ✅ | ✅ | — | — |
| Organization settings and users | ✅ | — | — | — | — |

{% hint style="info" %}
*Manager* and *Agronomist* have the same permissions today. The two names simply help you describe who is who in your team.
{% endhint %}

## Tips

* Give people the **smallest role that lets them do their job**. A cleaner needs *Worker*, not *Manager*.
* Keep **at least two owners**, so someone can always manage users if one person is away.
* Users and workers are not the same thing: a worker can do work without ever signing in. When a worker *does* sign in,
  link their user account to their worker card, so everyone knows which account belongs to whom — see [Workers](../guides/workers.md).
* Everyone who can sign in sees all work orders of the organization, not only their own.
