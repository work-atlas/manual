---
description: Invite your team, set roles, disable accounts and reset passwords.
---

# Users

*This page is for owners.* Open **Settings → Users**.

Here you decide who can sign in to your organization and what they may do.

{% hint style="info" %}
**🎬 Video placeholder · VID-09 — Invite your team** (about 1 min 30 s)

Invites a new worker, shows the invitation e-mail, changes a role, and disables a user who left.
{% endhint %}

<details>

<summary>Video scenario and voice-over · VID-09</summary>

**Goal:** an owner can manage the team's access alone.
**Audience:** owners.
**Demo data:** *Green Valley Farms*, owner signed in, three existing users. New user `taras@greenvalley.example`.

| # | Time | On screen | Caption |
|---|------|-----------|---------|
| 1 | 0:00–0:10 | Settings → Users, the list | Your team |
| 2 | 0:10–0:35 | **Invite user**: e-mail, first name *Taras*, last name *Kovalenko*, role *Worker* (help text visible); **Send invitation** | Invite |
| 3 | 0:35–0:55 | Taras's mailbox: invitation mail, link, set password page | The invitation |
| 4 | 0:55–1:10 | Back in Users: change another user's role from *Worker* to *Manager*; "Role changed" | Change a role |
| 5 | 1:10–1:25 | **Disable** a user who left; status *Disabled* | Disable |
| 6 | 1:25–1:30 | The list with everyone | Done |

**Voice-over (text-to-speech, read in order):**

1. Here is everyone who can sign in to your organization.
2. To add someone, click Invite user. Enter their e-mail and name, and choose a role. The short help under each role tells you what it allows. Then send the invitation.
3. Taras gets an e-mail with a link. He sets his own password, and he is ready to go.
4. People grow into new jobs. To change a role, just pick a new one in the list.
5. And when someone leaves, disable their account. Their work stays in the history, but they can no longer sign in.
6. That's all it takes to manage your team.

</details>

## Invite a user

1. Click **Invite user**.
2. Enter the **e-mail**, **first name** and **last name**.
3. Choose the **role** (see [Roles and permissions](../concepts/roles-and-permissions.md)).
4. Click **Send invitation**.

The new user gets an e-mail with a link to set their password.

{% hint style="info" %}
**No e-mail set up?** Then WorkAtlas shows a **temporary password** instead. Give it to the new user in person; they must
change it at their first sign-in.
{% endhint %}

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-15-01** — `users-invite.png`

**Shows:** the "Invite user" dialog filled in for Taras Kovalenko, role *Worker* selected, with the five roles and their
help texts visible.

**Capture notes:** crop to the dialog.
{% endhint %}

## Change a role

Pick the new role in the **Role** column of the list. If the user is signed in right now, the new role may only apply after they sign out and in again.

## Disable or enable a user

Click **Disable** to stop someone from signing in — for example when they leave. Their name stays on all the work they
did. Click **Enable** to let them back in.

## Reset a user's password

Click **Reset password**. The user gets an e-mail with a link to choose a new password (or, without e-mail, you get a
temporary password to hand over).

{% hint style="warning" %}
**🖼️ Image placeholder · IMG-15-02** — `users-list.png`

**Shows:** the Users list with five people: name, e-mail, role picker, status (*Active* / *Disabled*), and the buttons
Disable / Enable and Reset password.

**Capture notes:** use demo e-mails only, 1600 × 700 px.
{% endhint %}
