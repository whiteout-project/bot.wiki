# 📜 Alliance History

Alliance History keeps a running record of how your members change over time and lets you look back at any of it whenever you want. The bot tracks four things for every member and saves each change:

* 🔥 **Furnace level** - when a member's Furnace (FC) level is updated.
* ✏️ **Nickname** - when a member is renamed.
* ⬆️ **Power** - when a member's total power goes up or down.
* 📊 **Combat Power** - when a member's combat power changes.

You never write history entries yourself. Whenever one of these values changes - because you edited it, or because a screenshot brought in new numbers - the bot records the old value, the new value, and the date on its own.

---

## 🧭 Where to find it

Run `/settings`, pick the alliance you want, and click **📜 History**. (It sits right next to **📊 Power Rankings** in the alliance menu.)

You'll land on a screen with four history buttons plus a way back:

* 🔥 **Furnace Changes**
* ✏️ **Nickname Changes**
* ⬆️ **Power Changes**
* 📊 **Combat Power Changes**
* 🔙 **Back to Hub**

Pick whichever history you want to look at.

---

## 🔎 Where the numbers come from

The history fills itself in from things you and your admins are already doing:

* **Furnace and Nickname** changes are recorded when a member is edited - through **Edit** or **Bulk Edit** on the member list, or by importing a spreadsheet with Name and Furnace columns. Rename a member or bump their level and the change is written to history straight away.
* **Power and Combat Power** changes come from the **power screenshots** your admins upload (the same screenshot flow used for Power Rankings). When a new power number replaces an older one, the bot records the change and works out the percentage difference.

⚠️ The gift code service stopped handing out player names and furnace levels, so the bot can no longer notice those changes on its own - it only knows what you tell it. Keep names and levels up to date on the member list and your furnace and nickname history keeps building as before. Power history is unaffected, since it has always come from screenshots.

Because Combat Power is only visible in-game during **Foundry registration** (roughly once every two weeks), expect its history to update far less often than the others - that's normal.

---

## 🔥 Furnace Changes and ✏️ Nickname Changes

These two work the same way. After you open one of them you can look at the history in a few ways:

* **Pick a member** from the dropdown to see that one person's full change history, newest first.
* **🔍 Search by ID** if you know the member's game ID and don't want to scroll.
* **🕐 Last 24 Hours**, **📅 Last 7 Days**, or **🗓️ Custom** to see *everyone* who changed in that time window at once.

For **Custom**, type a time frame like `24h` (hours), `3d` (days), or `2mo` (months).

A member's furnace history shows each step as `old level ➜ new level` with the date. A nickname history shows `old name ➜ new name` with the date.

💡 Renaming the placeholder names new members arrive with (`Player 12345678`) counts as a nickname change, so expect a burst of entries the first time you name a fresh roster.

---

## ⬆️ Power Changes and 📊 Combat Power Changes

Open **Power Changes** (or **Combat Power Changes**) and pick a member from the dropdown. You'll see that member's power history, newest first, with each change shown as:

> `120.5M ➜ 134.0M`  ⬆️ +11%

Each entry tells you the old number, the new number, and how much it moved as a percentage. Big numbers are shortened for easy reading (for example `134.0M` for 134 million, `1.2B` for 1.2 billion).

### What the badges mean

The same little badges appear everywhere power changes are shown:

| Badge | Meaning |
|---|---|
| ⬆️ **+X%** | Power went **up** by X percent since the last recorded number |
| ⬇️ **-X%** | Power went **down** by X percent |
| ➡️ **0%** | No change from the previous number |
| 🆕 | First power number we've recorded for this member (nothing to compare to yet) |

---

## 👀 Where else you'll see the change percentage

You don't have to open the history view to notice power changes - the percentage shows up in two more places automatically:

* **Right after you upload a power screenshot.** When the bot applies the new numbers, the result it shows lists each member with their ⬆️/⬇️ percentage next to them, so you can see at a glance who grew and who dropped since last time.
* **In 📊 Power Rankings.** Each member's line carries a small badge showing their most recent change, so the rankings double as a quick "who's moving" board.

---

## 📢 Posting history to a channel

Any single-member history you open has a **📢 Post to Channel** button. Use it to drop that history into a chosen channel so the whole alliance (or your leadership channel) can see it - handy for celebrating a big jump or reviewing someone's progress together. Pick the channel from the list and the bot posts it for you.

---

## 🔙 Getting around

* **🔙 Back** always takes you one step back (for example, from a member's history back to the member list).
* **🔙 Back to Hub** jumps straight back to the alliance menu.

You're never left on a dead-end screen - there's always a way back.

---

## ❓ Quick answers

* **A member shows 🆕 instead of a percentage.** That just means it's the first power number we've stored for them. The next time their power is updated, you'll get a real percentage.
* **Combat Power history looks empty or stale.** Combat Power only updates during Foundry registration (about every two weeks), so it changes much less often than the others.
* **Furnace and nickname history stopped filling in.** Those now come from your own edits rather than an automatic refresh. Update members through **Edit**, **Bulk Edit**, or a spreadsheet import on the member list and the entries appear again.
* **The percentage looks huge.** Power changes are compared to the *previous recorded* number. If there was a long gap between updates, a single jump can be large - that's expected.

---

_See also: **[Alliances](Alliances)** for editing members and keeping names and levels current._