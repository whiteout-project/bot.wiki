# 📜 Alliance History

Alliance History keeps a running record of how your members change over time and lets you look back at any of it whenever you want. The bot tracks four things for every member and saves each change:

* 🔥 **Furnace level** - when a member's Furnace (FC) level is updated.
* ✏️ **Nickname** - when a member is renamed.
* ⬆️ **Power** - when a member's total power goes up or down.
* 📊 **Combat Power** - when a member's combat power changes.

You never write history entries yourself. A value can change because you edited it, because a screenshot brought in new numbers, or because [Player Sync](Player-Sync) found a new value. Whichever it is, the bot records the old value, the new value, and the date on its own.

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

The history fills itself in from things you and your admins are already doing:

* **Furnace and Nickname** changes are recorded when a member is edited: through **Edit** or **Bulk Edit** on the member list, or by importing a spreadsheet with Name and Furnace columns. Rename a member or bump their level and the change is written to history straight away.
* **Power and Combat Power** changes come from the **screenshots** your admins upload, or from numbers entered by hand with **Edit**, **Bulk Edit**, or a spreadsheet import with Power and Combat Power columns. See **[Attendance OCR](Attendance-OCR)**, which handles Power Rankings snapshots as well as Foundry and Canyon registration mails. When a new power number replaces an older one, the bot records the change and works out the percentage difference.
* **Player Sync** records name, furnace level and power changes on each run, as long as [Player Sync](Player-Sync) is set up with those fields. Combat Power isn't part of it.

⚠️ Without Player Sync, the bot only knows the names and furnace levels you give it. It records a change when you edit one. Keep names and levels up to date on the member list (through **Edit**, **Bulk Edit**, or a spreadsheet import) and your furnace and nickname history keeps building.

Because Combat Power is only visible in-game during **Foundry registration** (roughly once every two weeks), expect its history to update far less often than the others. That's normal, not a fault.

---

## 🔥 Furnace Changes and ✏️ Nickname Changes

Both work the same way:

* **Pick a member** from the dropdown to see that one person's full change history, newest first.
* **🔍 Search by ID** if you know the member's game ID and don't want to scroll.
* **🕐 Last 24 Hours**, **📅 Last 7 Days**, or **🗓️ Custom** to see *everyone* who changed in that time window at once.

For **Custom**, type a time frame like `24h` (hours), `3d` (days), or `2mo` (months).

A member's furnace history shows each step as `old level ➜ new level` with the date. A nickname history shows `old name ➜ new name` with the date. If a member has more than 25 changes, you see the latest 25. The screen tells you when that happens.

💡 Renaming the placeholder names new members arrive with (`Player 12345678`) counts as a nickname change, so expect a burst of entries the first time you name a fresh roster.

---

## ⬆️ Power Changes and 📊 Combat Power Changes

**Power Changes** shows a member's total power over time, **Combat Power Changes** the fighting-strength part of it. Open either one, pick a member from the dropdown, and you'll see that member's history newest first, each entry reading as the old number, an arrow, the new number, and a badge:

`120.5M ➜ 134.0M`  ⬆️ +11%

Here too, you see the latest 25 changes for a member who has more.

The badge is the percentage move since the previous recorded number: ⬆️ up, ⬇️ down, ➡️ unchanged, and 🆕 for the first number on file. See **[Power Change Tracking](Power-Change-Tracking)** for how the numbers are collected and where else the badges appear.

Any single-member history you open has a **📢 Post to Channel** button. Use it to drop that history into a chosen channel so the whole alliance (or your leadership channel) can see it.

---

## ❓ Tips & troubleshooting

* **A member shows 🆕 instead of a percentage.** It's the first power number the bot has stored for them. The next time their power is updated, you'll get a real percentage.
* **The percentage looks huge.** Power changes are compared to the *previous recorded* number. If there was a long gap between updates, a single jump can be large, and that's expected.
* **A member's history is empty.** History only lists changes, so a member who was added and never edited (and whose power hasn't been picked up twice yet) has nothing to show. If a change you definitely made is missing, ask on our [Discord](https://discord.gg/apYByj6K2m).

---

_See also: **[Alliances](Alliances)** for editing members and keeping names and levels current, **[Player Sync](Player-Sync)** for updating them from an API, **[Power Change Tracking](Power-Change-Tracking)** for how power changes are collected and read, and **[Attendance OCR](Attendance-OCR)** for the screenshot uploads that fill in power and combat power._
