# 📋 Event Attendance

Event Attendance is the bot's record of who showed up. Every time your alliance runs a Foundry Battle, a Canyon Clash, a Bear Trap or any other event, the bot can record who took part, how many points they scored, and who was absent. Over time that shows who carries the alliance and who keeps registering without turning up.

You can let the bot read your in-game event screenshots or mark people present and absent by hand. Both land in the same records. The screenshot side has its own page, linked at the bottom.

---

## 🧭 Where to find it

Run `/settings` and open **Attendance**, then pick an alliance from the dropdown. The buttons stay grayed out until you do.

* **Mark Attendance** - create a new event or open an existing one to mark people present or absent by hand.
* **View Attendance** - pick a saved event and pull its attendance report, ready to export or post to a channel.
* **Player History** - look one player up and see everything they have taken part in, plus their current power.
* **Screenshot Upload** - set up the channels where people post in-game event screenshots for the bot to read (this opens the Attendance OCR side, covered on its own page).
* **No-Shows** - rank the alliance by how often people registered for Foundry or Canyon Clash and then did not show, and excuse individual absences.
* **Settings** - your personal report preferences (report style and sort order).

---

## 🛠️ Setting it up

Event Attendance works the moment you open it. You just need somewhere for the records to come from.

1. **Pick an alliance _(required)_.** Choose the alliance from the hub's dropdown. Everything below acts on that alliance until you switch.
2. **Decide how records get created.** With **Screenshot Upload**, you register an upload channel once and the bot reads your event mails automatically. With **Mark Attendance**, you tick people off yourself. You can mix both.
3. **Set your report preferences _(optional)_.** Under **Settings**, choose plain text or a table image, and how players are sorted. Each admin has their own.

💡 The one-time channel setup for screenshots is on the Attendance OCR page (linked at the bottom). Handing the screenshot reading over to the shared external service is covered there too, and is **Global Admin only**.

---

## ⚙️ How it works

An **event** (the bot also calls it a session) is one thing that happened on one date, like "Foundry Battle, Legion 1, last Saturday". It holds a row per player with their status and, for scored events, their points.

1. **An event is opened.** The bot creates one when it reads your screenshots, or you create one by hand with a name, a date and an event type.
2. **People get a status.** Each member is Present, Absent or Not Recorded. For Foundry and Canyon Clash the bot also knows who *registered* (signed up in game). That makes a real no-show measurable: you registered and then did not score.
3. **Points are captured.** Scored events store each player's points. Reports can rank by contribution.
4. **A power snapshot is taken.** For events that show it, the bot records each player's power and combat power at the time.
5. **Everything pools together.** Reports, Player History and No-Shows all read the same records, from screenshots and by hand alike.

Some events are owned by another part of the bot. A **Bear Trap** event from a Bear Trap submission is managed on the Bear side, and an event captured from screenshots is edited in the Screenshot Upload review screen. If you try to edit one by hand, the bot points you to the right place.

---

## 🙋 Using it day to day

### Marking attendance by hand

Press **Mark Attendance** to see this alliance's events, newest first. Pick one from the dropdown to reopen and adjust it, or press **New Session** to start a fresh one.

A new event asks for a **Session Name** and an optional **Event Date/Time (UTC)**. Leave the date blank to use the current time. Then choose the **Event Type**: **Foundry**, **Canyon Clash**, **Crazy Joe**, **Bear Trap**, **Castle Battle**, **Frostdragon Tyrant** or **Other**. Foundry and Canyon Clash then ask for the legion, **Legion 1** or **Legion 2**.

On the marking screen, tick members in the dropdown (it pages 25 at a time, and **Filter** jumps to a name or ID), then use the buttons:

* **Present** - marks everyone you ticked as present and asks for their points in one box (points are optional and default to 0; you can type shorthand like `4.3K` or `2.5M`).
* **Absent** - marks everyone you ticked as absent.
* **Clear** - unticks your current selection.
* **Edit Event** - change the event's name, type, legion or date.
* **View Summary** - a present/absent/not-recorded tally of what you have marked so far.
* **Finish Attendance** - saves the event.

You can reopen the event later and carry on.

### Looking one player up (Player History)

Press **Player History**, then search or pick a player. This looks people up by their in-game ID, not by who is in the alliance now. Members who left or transferred still show up, tagged **former**. Their page shows their current power and combat power (with how long ago each was measured), a per-event-type summary (an attendance ratio like "12/15" for Foundry and Canyon Clash, a plain count for other events), and a dated timeline of every event with points and rank. A dropdown filters the timeline to one event type.

### Ranking the no-shows

Press **No-Shows** for a table of the people who registered for Foundry or Canyon Clash and then did not score, worst first, with their no-show rate. The buttons at the top retune the view:

* **Event: Both / Foundry / Canyon Clash** - cycle which event the ranking covers.
* **Window: 90d / 30d / All** - cycle the time span it looks back over.
* **Export CSV** - the bot sends the full ranking to you as a CSV file in your DMs.

Only players with at least 3 tracked events appear. A single missed event doesn't brand a newcomer. Pick a player from the dropdown to see their absences, where you can **Excuse** one (with an optional reason, like "told us in advance") or **Un-excuse** it. Excused absences still show but stop counting against their no-show total.

### Reports (View Attendance)

Press **View Attendance** and pick a saved event. The report lists each player's status and points, in your chosen sort, as plain text or a table image depending on your **Settings**. From the report you can:

* **Export** - download the data as **CSV**, **TSV**, or **HTML**.
* **Post to Channel** - drop the report into a channel for everyone to see.

Screenshot-captured events show up in this list once you have confirmed the upload.

---

## ⚙️ Settings reference

These live under the hub's **Settings** button and are personal to each admin, not per-alliance.

| Setting | Who | Description |
|---|---|---|
| **Report Type** | Admin | Choose **Text Reports** (fast, works everywhere) or **Matplotlib Reports** (a visual table image). Matplotlib only offers itself if the host machine has it installed. |
| **Sort Order** | Admin | How players are ordered in reports: **By Points** (highest first), **Name A-Z** (present then absent), **Name A-Z (All)** (everyone alphabetically), or **Last Attended First**. |

---

## ❓ Tips & troubleshooting

**"The per-alliance buttons are grayed out."**
* Pick an alliance from the dropdown at the top of the hub. If the dropdown is empty, you are not set as an admin for any alliance. Ask a Global Admin to add you, or reach out on our [Discord](https://discord.gg/apYByj6K2m) if that looks wrong.

**"I tried to edit an event and the bot sent me somewhere else."**
* That event is owned by another part of the bot. If it came from an uploaded screenshot, reopen it from the Screenshot Upload review screen (re-upload any screenshot from the same event, legion and date). If it came from a Bear Trap submission, change it on the Bear side (Bear Damage review or records) and the attendance event updates itself.

**"No-Shows says a player has no entries, but I know they missed events."**
* Widen the **Window** to **All** and check that the **Event** filter includes the right event. Someone who never registered is not a no-show.

**"My report came out as plain text and I wanted the nice table."**
* Open **Settings -> Report Type** and choose **Matplotlib Reports**. If that option refuses, the host machine doesn't have Matplotlib installed.

**"Points look wrong or are all zero on an event I marked by hand."**
* Points default to 0 if you skipped the points box. Reopen the event with **Mark Attendance**, select the players, and mark them Present again with the correct points.

---

_See also: **[Attendance OCR](Attendance-OCR)** for the screenshot upload and read pipeline that fills these records in for you._
