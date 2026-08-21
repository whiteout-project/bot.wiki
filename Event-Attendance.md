# 📋 Event Attendance

Event Attendance is the bot's memory for who showed up. Every time your alliance runs a Foundry Battle, a Canyon Clash, a Bear Trap or any other event, the bot can keep a tidy record of who took part, how many points they scored, and who quietly sat it out. Over time that turns into something no spreadsheet-by-hand ever manages to stay on top of: a fair, up-to-date picture of who carries the alliance and who keeps registering and then not turning up.

You can build those records two ways: let the bot read your in-game event screenshots for you, or mark people present and absent by hand. Either way they all land in the same place, so your reports, your per-player history, and your no-show ranking see everything at once. The screenshot-reading side has its own page, linked at the bottom.

---

## 🧭 Where to find it

Run `/settings` and open **Attendance**, then pick an alliance from the dropdown (the buttons below stay greyed out until you do). The buttons are:

* **Mark Attendance** - create a new event or open an existing one to mark people present or absent by hand.
* **View Attendance** - pick a saved event and pull its attendance report, ready to export or post to a channel.
* **Player History** - look one player up and see everything they have taken part in, plus their current power.
* **Screenshot Upload** - set up the channels where people post in-game event screenshots for the bot to read (this opens the Attendance OCR side, covered on its own page).
* **No-Shows** - rank the alliance by how often people registered for Foundry or Canyon Clash and then did not show, and excuse individual absences.
* **Settings** - your personal report preferences (report style and sort order).

---

## 🛠️ Setting it up

There is almost nothing to set up. Event Attendance works the moment you open it. You just need somewhere for the records to come from.

1. **Pick an alliance _(required)_.** Open the hub and choose the alliance you are working on from the dropdown. Everything below acts on that alliance until you switch.
2. **Decide how records get created.** The easy route is **Screenshot Upload**: register an upload channel once and the bot reads your event mails automatically. The manual route is **Mark Attendance**, where you tick people off yourself. You can mix both, since they feed the same records.
3. **Set your report preferences _(optional)_.** Under **Settings** you can choose whether reports come out as plain text or as a visual table image, and how players are sorted. These are per-admin preferences, so each admin can have their own.

💡 If you want the hands-off screenshot route, head to the Attendance OCR page (linked at the bottom) for the one-time channel setup. Turning the heavy screenshot-reading over to the shared external service is a Global-Admin-only choice and is covered there too.

---

## ⚙️ How it works

An **event** (the bot also calls it a session) is one thing that happened on one date, like "Foundry Battle, Legion 1, last Saturday". Every event holds a row per player with their status and, for scored events, their points. Here is the shape of it:

1. **An event is opened.** Either the bot creates one when it reads your screenshots, or you create one by hand with a name, a date, and an event type.
2. **People get a status.** Each member is Present, Absent, or Not Recorded. For Foundry and Canyon Clash the bot also knows who *registered* (signed up in game), which is what makes a genuine no-show measurable: you registered and then did not score.
3. **Points are captured.** Scored events store each player's points, so your reports can rank by contribution, not just attendance.
4. **A power snapshot is taken.** For events that show it, the bot records each player's power and combat power at the time, so history can show how strong they were then and now.
5. **Everything pools together.** Records from screenshots and records you marked by hand sit side by side. Reports, Player History, and No-Shows all read the same pool, so nothing is counted twice and nothing is missed.

Some events are owned by another part of the bot. A **Bear Trap** event that came from a Bear Trap submission is managed on the Bear side, and an event captured from screenshots is edited back in the Screenshot Upload review screen. The bot tells you this and points you to the right place if you try to edit one by hand.

---

## 🙋 Using it day to day

### Marking attendance by hand

Press **Mark Attendance** and you will see this alliance's existing events, newest first, or an empty screen if there are none yet. From here:

* Pick an existing event from the dropdown to reopen and adjust it, or
* Press **New Session** to start a fresh one.

A new event asks for two things in a small form: a **Session Name** and an optional **Event Date/Time (UTC)** (leave the date blank to use the current time). Then you choose the **Event Type** from the dropdown: **Foundry**, **Canyon Clash**, **Crazy Joe**, **Bear Trap**, **Castle Battle**, **Frostdragon Tyrant**, or **Other**. Foundry and Canyon Clash then ask which legion this was, **Legion 1** or **Legion 2**.

That drops you on the marking screen, a list of the alliance's members. Tick people in the dropdown (it pages 25 at a time, and **Filter** lets you jump to a name or ID), then use the buttons:

* **Present** - marks everyone you ticked as present and asks for their points in one box (points are optional and default to 0; you can type shorthand like `4.3K` or `2.5M`).
* **Absent** - marks everyone you ticked as absent.
* **Clear** - unticks your current selection so you can start again.
* **Edit Event** - change the event's name, type, legion, or date after the fact.
* **View Summary** - a quick present/absent/not-recorded tally of what you have marked so far.
* **Finish Attendance** - saves the event.

You do not have to mark everyone in one sitting. Reopen the event later and carry on.

### Looking one player up (Player History)

Press **Player History**, then search or pick a player. This is the one place that looks people up by their in-game ID rather than by who is currently in the alliance, so members who left or transferred still show up. They are simply tagged **former**. Their page shows their current power and combat power (with how long ago each was measured), a short per-event-type summary (for Foundry and Canyon Clash it reads as an attendance ratio like "12/15", for other events as a plain count), and a dated timeline of every event they took part in with points and rank. A dropdown lets you filter the timeline to a single event type. It is the fastest way to settle "does this person actually turn up?" before a promotion or a cut.

### Ranking the no-shows

Press **No-Shows** for a league table of the people who registered for Foundry or Canyon Clash and then did not score, ranked worst first. Each line shows their no-shows, how many they attended, how many were excused, and their no-show rate. The buttons at the top let you retune the view:

* **Event: Both / Foundry / Canyon Clash** - cycle which event the ranking covers.
* **Window: 90d / 30d / All** - cycle the time span it looks back over.
* **Export CSV** - the bot sends the full ranking to you as a CSV file in your DMs.

Only players with at least 3 tracked events appear, so a single missed event does not brand a newcomer. Pick a player from the dropdown to open their absences one by one, where you can **Excuse** an absence (with an optional reason, like "told us in advance") or **Un-excuse** one. Excused absences still show but stop counting against their no-show total, so a genuine emergency does not drag someone down the table unfairly.

### Reports (View Attendance)

Press **View Attendance**, pick a saved event, and the bot builds its attendance report: the roster with each player's status and points, ordered by your chosen sort. Depending on your **Settings** it comes out as plain text or as a clean table image. From the report you can:

* **Export** - download the data as **CSV**, **TSV**, or **HTML**.
* **Post to Channel** - drop the report into a channel for everyone to see.

Screenshot-captured events show up in this same list automatically. Once the bot has read and you have confirmed an upload, its participation is reportable exactly like attendance you marked by hand.

---

## ⚙️ Settings reference

These live under the hub's **Settings** button and are personal to each admin, not per-alliance.

| Setting | Who | Description |
|---|---|---|
| **Report Type** | Admin | Choose **Text Reports** (fast, works everywhere) or **Matplotlib Reports** (a visual table image). Matplotlib only offers itself if the host machine has it installed. |
| **Sort Order** | Admin | How players are ordered in reports: **By Points** (highest first), **Name A-Z** (present then absent), **Name A-Z (All)** (everyone alphabetically), or **Last Attended First**. |

---

## ❓ Tips & troubleshooting

**"The per-alliance buttons are greyed out."**
* You have not picked an alliance yet. Choose one from the dropdown at the top of the hub and the buttons wake up. If the dropdown is empty, you are not set as an admin for any alliance. Ask a Global Admin to add you, or reach out on our [Discord](https://discord.gg/apYByj6K2m) if that looks wrong.

**"I tried to edit an event and the bot sent me somewhere else."**
* That event is owned by another part of the bot. If it came from an uploaded screenshot, re-open it from the Screenshot Upload review screen (re-upload any screenshot from the same event, legion, and date). If it came from a Bear Trap submission, change it on the Bear side (Bear Damage review or records) and the attendance event updates itself. This is normal: those events carry richer data than the by-hand screen can show.

**"A former member is still in my No-Shows list and Player History."**
* On purpose. No-Shows and Player History look people up by their in-game ID, not by who is in the alliance right now, so someone who left or transferred still shows against the events they actually took part in. They are tagged **former** so you can tell at a glance.

**"Someone had a real reason to miss an event but the ranking punishes them."**
* Open **No-Shows**, pick the player, and press **Excuse** on that specific absence (you can add a short reason). The absence stays on record but no longer counts toward their no-show total. Change your mind later with **Un-excuse**.

**"No-Shows says a player has no entries, but I know they missed events."**
* The ranking only counts Foundry and Canyon Clash, and only players with at least 3 tracked events in the chosen window. Widen the **Window** to **All**, make sure the **Event** filter includes the right event, and remember it only flags true no-shows (people who *registered* and then did not score). Someone who never registered is not a no-show.

**"My report came out as plain text and I wanted the nice table."**
* Open **Settings -> Report Type** and choose **Matplotlib Reports**. If that option refuses, the host machine does not have Matplotlib installed, so text is the only style available there.

**"Points look wrong or are all zero on an event I marked by hand."**
* Points are optional when you mark people present, so if you skipped the points box they default to 0. Reopen the event with **Mark Attendance**, select the players, and mark them Present again with the correct points.

---

_See also: **[Attendance OCR](Attendance-OCR)** for the screenshot upload and read pipeline that fills these records in for you._
