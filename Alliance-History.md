# 📜 Alliance History

Alliance History keeps a record of how your members change over time. The bot tracks four things for every member and saves each change:

* 🔥 **Furnace level** - when a member's Furnace (FC) level is updated.
* ✏️ **Nickname** - when a member is renamed.
* ⬆️ **Power** - when a member's total power goes up or down.
* 📊 **Combat Power** - when a member's combat power changes.

You never write history entries yourself. Whether a value changes because you edited it, a screenshot brought in new numbers, or [Player Sync](Player-Sync) found a new value, the bot records the old value, the new value, and the date.

---

## 🧭 Where to find it

Run `/settings`, pick the alliance you want, and click **📜 History**, with these buttons:

* 🔥 **Furnace Changes** - furnace level history, for one member or for everyone who changed in a time window.
* ✏️ **Nickname Changes** - rename history, for one member or for everyone who changed in a time window.
* ⬆️ **Power Changes** - a member's total power over time.
* 📊 **Combat Power Changes** - a member's combat power over time.
* 🔙 **Back to Hub** - return to the alliance hub.

---

## 🔎 Where the numbers come from

* **Furnace and Nickname** changes are recorded when a member is edited: through **Edit** or **Bulk Edit** on the member list, or by importing a spreadsheet with Name and Furnace columns.
* **Power and Combat Power** changes come from the **screenshots** your admins upload, or from numbers entered with **Edit**, **Bulk Edit**, or a spreadsheet import with Power and Combat Power columns. **[Attendance OCR](Attendance-OCR)** handles Power Rankings snapshots as well as Foundry and Canyon registration mails. The bot also works out the percentage difference.
* **Player Sync** records name, furnace level and power changes on each run, as long as [Player Sync](Player-Sync) is set up with those fields. Combat Power isn't part of it.

⚠️ Without Player Sync, the bot only knows the names and furnace levels you give it. Keep them up to date on the member list and your furnace and nickname history keeps building.

Combat Power is only visible in-game during **Foundry registration** (roughly once every two weeks). Expect its history to update far less often than the others.

---

## 🔥 Furnace Changes and ✏️ Nickname Changes

Both work the same way:

* **Pick a member** from the dropdown to see that one person's full change history, newest first.
* **🔍 Search by ID** if you know the member's game ID and don't want to scroll.
* **🕐 Last 24 Hours**, **📅 Last 7 Days**, or **🗓️ Custom** to see *everyone* who changed in that time window at once.

For **Custom**, type a time frame like `24h` (hours), `3d` (days), or `2mo` (months).

Each entry shows `old level ➜ new level` or `old name ➜ new name` with the date. For a member with more than 25 changes, you see the latest 25.

💡 Renaming the placeholder names new members arrive with (`Player 12345678`) counts as a nickname change. Expect a burst of entries the first time you name a fresh roster.

---

## ⬆️ Power Changes and 📊 Combat Power Changes

**Power Changes** shows a member's total power over time, **Combat Power Changes** the fighting-strength part of it. Pick a member from the dropdown to see their history, newest first. Each entry reads as the old number, an arrow, the new number, and a badge:

`120.5M ➜ 134.0M`  ⬆️ +11%

Here too, you see the latest 25 changes.

The badge is the percentage move since the previous recorded number: ⬆️ up, ⬇️ down, ➡️ unchanged, and 🆕 for the first number on file. See **[Power Change Tracking](Power-Change-Tracking)** for how the numbers are collected and where else the badges appear.

Any single-member history has a **📢 Post to Channel** button to drop that history into a chosen channel, for example your alliance or leadership channel.

---

## ❓ Tips & troubleshooting

* **A member shows 🆕 instead of a percentage.** It's the first power number the bot has stored for them. The next update gives a real percentage.
* **The percentage looks huge.** Power changes are compared to the *previous recorded* number. After a long gap between updates, a single jump can be large.
* **A member's history is empty.** History only lists changes. A member who was added and never edited (and whose power hasn't been picked up twice yet) has nothing to show. If a change you definitely made is missing, ask on our [Discord](https://discord.gg/apYByj6K2m).

---

_See also: **[Alliances](Alliances)** for editing members and keeping names and levels current, **[Player Sync](Player-Sync)** for updating them from an API, **[Power Change Tracking](Power-Change-Tracking)** for how power changes are collected and read, and **[Attendance OCR](Attendance-OCR)** for the screenshot uploads that fill in power and combat power._
