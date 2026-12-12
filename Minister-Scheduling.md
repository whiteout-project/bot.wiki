# 🏛️ Minister Scheduling

Minister Scheduling is the booking sheet for your state's minister positions. Players sign up for a 30-minute slot from a button under the schedule post, or your leaders book them in. The bot keeps a live schedule in a Discord channel for each day, so the whole state sees the running order.

Ministers are temporary in-game appointments: six positions a state hands to individual players for a while, each granting a buff. They matter most during State versus State (SvS) Prep Week, when the right buff lets a player turn a stockpile of speedups into points.

The bot keeps three separate schedules, labeled Construction Day, Research Day and Troops Training Day after the activity that earns points under each buff. Map each schedule onto whichever day your state decides to push. The in-game appointment itself is made by the President, or the Vice President if that minister is currently appointed, at each player's booked time.

Sign-ups never add anyone to an alliance or change alliance membership, and leaders can't add players to alliances through scheduling either. That stays with `/register`, the ID channel and the Alliances menu. See [Member Registration](Member-Registration).

---

## 🧭 Where to find it

Run `/settings` and open **🏛️ Minister Scheduling**:

* **Construction Day** / **Research Day** / **Troops Training Day** - book players into that day's slots yourself.
* **Leaders' Panel** - run sign-ups: applications, the draft schedule, closing days and the Google Sheet import.
* **Channel Setup** - choose the channel for each day's post and the channel for the change log.
* **Event Archive** - save and browse past SvS schedules and their change history (Global Admin only).
* **Settings** - sign-up settings, booked players' names, time-slot style and more.
* **Main Menu** - return to the top-level settings menu.

---

## 🛠️ Setting it up

1. **🏠 Open the menu in the server you want to run this from _(required)_** The first server where you open Minister Scheduling becomes the bound server. All minister menus and posts live there. To move to a different server, a Global Admin uses **Settings -> Delete Server ID** first.
2. **📢 Set your channels _(required)_** Press **Channel Setup** and set all four: **Construction Channel**, **Research Channel** and **Training Channel** each hold that day's post, and **Log Channel** receives a note for every change: a player booking, moving or canceling a slot, an application sent, changed or withdrawn, a leader's edit, a published schedule and each Google Sheet import. Any admin can do this. Booking is blocked until the day's channel and the Log Channel both exist.
3. **📝 Choose how players sign up _(recommended)_** Open **Settings -> Sign-ups** and pick the **Mode**. See **Sign-up modes** below. Global Admin only.
4. **🛡️ Give your leaders a panel _(recommended)_** In **Settings -> Sign-ups**, pick the **Leaders Channel**. The bot posts the leaders' panel there. Optionally pick a **Leader Role** so members with that role can use the panel too. Discord's channel permissions decide who can see the panel, so use a channel only your leaders can read.
5. **⏱️ Pick your time-slot style _(optional)_** Under **Settings -> Time Slot Mode** you can switch between Standard slots (on the hour and half-hour) and Offset slots that end exactly at the daily reset. Standard is the default. Global Admin only.

⚠️ Minister Scheduling is tied to one server at a time. In any other server, the bot tells you to switch back, or to run Delete Server ID and start again in the new server.

Leaders pick which day of Prep Week each post is for on its [day screen](#the-day-screen). The dates come from the SvS rotation in [Notifications](Notifications). If they're off for your state, correct them there with **Event Rotation**.

---

## 📝 Sign-up modes

| Mode | What players get |
|---|---|
| **Off** | Leaders book every slot. The day posts have no sign-up button. |
| **First come, first served** | A **Sign up** button. Players pick a free time and it is theirs at once. |
| **Apply** | An **Apply** button. Players apply with the times they are online. Leaders hand out the slots. |

A new setup starts on **First come, first served** as soon as you set the first day channel. An install that already had minister channels before sign-ups existed starts on **Off**, so leader-only booking carries on until you switch.

Changing the mode asks for a confirmation and keeps all bookings and applications. Leaders can still book, move and remove players in every mode, including Off.

---

## 📋 The day post

Each day channel holds one post that the bot keeps up to date. If someone deletes it, the bot posts it again on the next change.

* **Title** - the day and, once leaders have picked it, its date, for example `Troops Training Day · Thu 13 Nov`.
* **Header** - when sign-ups close, shown in each reader's own time, and how many slots are taken, like `31 of 48 taken`. In Apply mode it shows how many players applied instead.
* **How to sign up** - one line telling players which button to tap. It's left out when the mode is Off.
* **Four blocks** - 00:00–05:45, 06:00–11:45, 12:00–17:45 and 18:00–23:45, all in UTC. Each line shows the time, the alliance tag and the name, like `14:15` [ABC] Ann. When a booked player has no tag, their alliance name shows instead. Free slots show `open`. Player IDs never appear on the post. The blocks sit one under the other, so every line has the full width and long names don't wrap.
* **Sign up** or **Apply** - the green button, depending on the mode. Once sign-ups close it stays on the post, greyed out, as **Sign-ups closed**.
* **My Slot** - shows the player their own booking or application, privately, with buttons to change or cancel it.

In Apply mode the blocks stay empty until a leader presses **Publish**. After that they show the assigned slots.

### When sign-ups close

Each day closes when it starts, at 00:00 UTC on that day. A day without a date stays open until a leader closes it or the battle starts. To close earlier, set **Settings -> Sign-ups -> Close Time** to a number of hours before the day starts, from 0 to 72. Leaders can also close a day early from the leaders' panel.

Once a day is closed, players can't sign up, change or cancel. A day closed by a leader can be reopened. A day can't be reopened once its close time has passed or the battle has started.

---

## 🙋 What players do

Every reply is private, so only the player sees it.

**The first time.** One pop-up asks for the player ID, the alliance tag (exactly 3 letters or digits) and the in-game name. The bot remembers the ID for that Discord account. With **Open Registration** off, only IDs in the bot's member list and players a leader added by hand can sign up. Anyone else is told to ask a leader to add them. A player who leaves the alliance and drops out of the member list can't sign up any more, even with their Discord account linked. Slots they already hold stay until a leader removes them. The name is only needed when the bot doesn't know the player yet. It looks the name up with [Player Sync](Player-Sync) when that's set up, and asks again only if the box was left empty and no name was found.

**After that.** A player whose tag and name the bot already knows goes straight to the time picker or the application form, with no extra pop-up. **Change Tag** on the time picker and on the **My Slot** screens updates the tag, including on slots already booked.

Tags are case-sensitive. `SIR`, `SiR` and `sir` count as three different alliances.

**First come, first served.**

1. Tap **Sign up**.
2. Pick a six-hour block, then a free time. The time the player held most often in recent archived SvS is picked for them when it's free.
3. Tap **Book** to book it. The confirmation offers **Change Time**, **Cancel My Slot** and **Change Tag**.

If two players go for the same time, the second one sees "That time was just taken" and gets the fresh list.

**Apply.**

1. Tap **Apply**. One pop-up opens with everything in it. A first-time player fills in their details first and taps **Continue** to reach it.
2. Pick **Online from** and **Online until** in whole UTC hours. A window can run past midnight, for example 20:00 to 03:00.
3. Fill in the day's fields in the same pop-up, like speedups in days, and send it.
4. The confirmation shows the answers, plus **Edit Application**, **Withdraw** and **Change Tag**. **Edit Application** reopens the pop-up with the answers filled in.

If something in the pop-up isn't right, like the same hour twice or a word where a number belongs, the bot says what to fix and **Try again** reopens it with everything kept.

If a player changes their hours after publishing and their slot falls outside the new hours, the slot is freed and the day screen lists them under **Needs a new slot**.

---

## 🛡️ Leaders' panel

The panel sits in the **Leaders Channel** and also opens from **Leaders' Panel** in the menu. Bot admins and members with the **Leader Role** can use it. Everyone else gets "Only leaders can use this". Each button opens a screen only the person who pressed it can see, so several leaders can work at once.

* **Construction Day** / **Research Day** / **Troops Training Day** - open that day's screen.
* **Start New Cycle** - save this SvS to the Event Archive and clear every day for the next one. Only Global Admins and Server Admins can use it.
* **Sheet Settings** - link a Google Sheet and map its columns. See **Google Sheet import** below.
* **Import Now** - read the sheet right away. Shown once a sheet is linked.
* **Sheet Problems** - rows from the sheet the bot couldn't import, with the reason. Shown once a sheet is linked.

If someone deletes the panel by hand, the bot posts it again within a few minutes. To remove the panel for good, untick the channel in the **Leaders Channel** picker under **Settings -> Sign-ups**. That clears the setting and deletes the panel.

### The day screen

The top shows the date, the mode, whether sign-ups are open, and how many players applied, are assigned and are in the draft. Which buttons appear depends on the mode.

* **Day list** - pick which day of Prep Week this is, from Day 1 to Day 5. The choice is cleared when a new cycle starts.
* **Applications** - everyone who applied, highest rank-by value first, with their hours, field values and, when Player Sync has them, furnace level and power. Filter by alliance tag. Apply mode only.
* **Suggest Schedule** - fills the draft from the applications. Players go in rank order, ties to whoever applied first, each into the free slot in their hours closest to their usual time. Locked slots stay put. Anyone who didn't fit is listed under **Didn't fit**. Apply mode only.
* **Edit Slots** - pick a block and a slot, then act on it. See below.
* **Fill Day** - replace the whole day at once with a list of player IDs. See below.
* **Publish** - puts the players from the draft into their slots on the public day post. Until then, the draft is visible to leaders only. Apply mode only.
* **Close Sign-ups** / **Reopen Sign-ups** - stop or restart sign-ups for this day. Not shown when the mode is Off.
* **Fields** - choose the numbers players fill in when they apply.
* **Back** - return to the list of days.

### Edit Slots

* **Add Player** - book a free slot for a player by ID, also for players who aren't on Discord. Type the name if the bot doesn't know the ID yet.
* **Move** - give the picked player a free time.
* **Swap** - swap the picked player with another booked player.
* **Remove** - take the picked player off this day.
* **Lock** / **Unlock** - keep an applicant's slot when you run Suggest Schedule again.
* **Move Discord Link** - link a player ID to another Discord account, for example after a player changed accounts. You need the new account's Discord user ID: turn on Developer Mode in Discord's User Settings under Advanced, then right-click the member and copy their User ID.

In Apply mode, changes to players already on the public post show at once. Applicants who aren't published yet are marked draft and see their slot after **Publish**. In the other modes every change goes straight onto the post.

### Fill Day

For leaders who already planned the day elsewhere, like in a spreadsheet. Press **Fill Day** and paste the player IDs in slot order. The pop-up says which time the first ID gets, and each next ID takes the next slot. Put one ID per line, or separate them with commas or spaces. A line with just `-` leaves that slot free.

Fill Day replaces the whole day: whoever isn't in the list loses their slot, locked slots included. When the day already has players, a private confirmation first says how many lose their slot and how many move to a new time. The public day post changes right away in every mode. In Apply mode the draft is set to match, so a later **Publish** keeps the filled schedule.

Every ID must belong to a player the bot knows: someone in the member list, or a player added once with **Add Player**. If any entry is wrong, nothing changes. The bot lists every problem, like a word instead of an ID, an ID that's in the list twice or more IDs than the day has slots, and **Try Again** reopens the pop-up with your list still in it.

The Log Channel gets one entry for the whole fill, listing each slot and who lost theirs. Players placed outside the hours they applied with are listed on the day screen afterwards, so you can move them if needed.

---

## 🧮 Custom fields

Fields are the numbers players fill in when they apply, set per day under **Fields** on the day screen. Each day starts with one field: Construction speedups, Research speedups or Training speedups, counted in days.

* **Add Preset** - add a common field: Construction, Research, Training or General speedups, Fire Crystals, Refined Fire Crystals or Fire Crystal Shards.
* **Add Custom** - add a field with your own name and an optional hint, like "count".
* **Remove** - take a field away. Removing every field brings back the default one.
* **Rank By** - pick the field that ranks players. The biggest number comes first in **Applications** and **Suggest Schedule**.

A day can have at most 3 fields. A Discord pop-up holds 5 boxes, and the two hour pickers take two of them, so the whole application fits in one pop-up.

Players can type amounts like `120`, `1.5k` or `2m`. A dot is always a decimal point, so `1.234` means 1.2. A comma is a thousands separator only when exactly three digits follow it, so `1,234` means 1234 and `1,5` means 1.5.

### 📈 Advanced Scoring

On the Troops Training Day, **Advanced Scoring** under **Fields** ranks players by the SvS training points they will earn instead of a single number. Players fill in three fields:

* **Training speedups** - in days.
* **Troop tier** - `10` to train T10, or `9 to 10` to promote T9 to T10.
* **Training speed %** - their own troop training speed bonus.

The bot works out the points from these, counting the minister seat and the training buff every slot holder gets. **Applications**, **Suggest Schedule** and sheet imports use the points. While Advanced Scoring is on, these three fields stay as they are, and **Add Preset**, **Add Custom**, **Remove** and **Rank By** are grayed out.

---

## 🗓️ Event cycle and archive

Each SvS is one cycle. At the end of a cycle, the schedule is saved to the Event Archive and every booking and application is cleared, so the posts are empty for the next SvS. **Settings -> Sign-ups -> Auto-Cycle** decides when that happens:

* **On** - at 00:00 UTC on the Sunday after the battle, the bot saves this week's schedule to the Event Archive and clears it for the next SvS. The archive is named after the battle Saturday, like `SvS 2026-11-21`.
* **Off** - nothing happens until a Global Admin or Server Admin presses **Start New Cycle** on the leaders' panel.

New setups start with Auto-Cycle on. Installs that had minister channels before sign-ups existed start with it off.

A Global Admin or Server Admin can press **Start New Cycle** at any time. Started early in the week, the new cycle is still the same SvS week. With Auto-Cycle on, the Sunday archive then saves a second archive with the same name.

A Global Admin can also save from **Event Archive -> Save Current Schedule**. **Yes, Clear All** starts the new cycle as well. If that happens after the battle and the leader picks **No, Keep Appointments**, the cycle stays on that week until a Global Admin or Server Admin presses **Start New Cycle**.

Past cycles are only in the Event Archive. A saved archive lets you review each day (**View Construction**, **View Research**, **View Training**), see its **View Change History**, re-post any day's list to a channel with **Post to Channel**, or remove it with **Delete Archive**.

---

## 📄 Google Sheet import

For states that already collect sign-ups with a Google Form. The bot reads the form's response sheet and adds new answers as normal sign-ups. It only reads the sheet and never changes it.

1. **🔗 Share the sheet _(required)_** In Google Sheets, share the response sheet as "Anyone with the link can view", or publish it to the web. Anyone with the link can see the names and IDs in the sheet.
2. **📎 Link it _(required)_** On the leaders' panel, press **Sheet Settings**, then **Set Link**, and paste the sheet's link from your browser's address bar.
3. **🧩 Map the columns _(required)_** Each dropdown picks the sheet column for one detail: **Player ID**, **Name**, **Alliance tag**, **Day**, **Available from**, **Available until**, **Timestamp**, and one per custom field. In First come, first served mode there's also **Time slot**. Pick **Not in the sheet** for anything the form doesn't ask. Use **Previous** and **Next** for more columns. The **Preview** shows the first rows as the bot reads them.

**Player ID**, **Day** and **Timestamp** are required. In Apply mode, **Available from** and **Available until** are too. The Timestamp column is the one Google Forms fills in by itself, and the bot uses it to tell new answers from old ones.

How the import works:

* While sign-ups are on, the bot reads the sheet every 5 minutes. **Import Now** reads it right away.
* A Day answer can name several days, like a checkbox question, and gives one sign-up per day. The bot recognizes the words construction, research and training in it.
* Times like `14:00`, `14` or `2 PM` work. The bot reads every time in the sheet as UTC, including the Timestamp column. On a sheet set to a US timezone, answers sent in the first hours after the Sunday archive can be skipped as older than the cycle. Players there can send the form again.
* In First come, first served mode, a row books its **Time slot**. If that's taken, it gets the first free slot within its hours when those are mapped. An import never bumps an existing booking.
* The bot reads each form answer once. A later answer from the same player for the same day replaces the earlier one. Deleting a row from the sheet doesn't remove the sign-up.
* Only answers sent after the current cycle started are imported. **Import Now** then adds how many answers were skipped, for example "3 answers were sent before this cycle started, so they were skipped." Answers for a closed day are skipped too.
* A timestamp needs a colon in its time, like `13:05`. One like `13h05` ends up in Sheet Problems.
* On an old sheet where every answer falls on days 1 to 12 of the month, the bot can read the dates with day and month swapped. Clearing old answers from the sheet avoids it.

**Change Link** uses a different sheet, and **Remove Sheet** stops the import. Sign-ups that were already imported stay.

### Sheet Problems

Rows the bot couldn't import are listed by name, ID and day, for example `Phatty (12345), Research Day: not in the member list`. When any row is `not in the member list`, the list also says "Not in the member list: turn on Open Registration in Sign-ups to allow them."

| Reason | What it means |
|---|---|
| `ID isn't a number` | The Player ID cell is empty or holds something other than digits. |
| `not in the member list` | Open Registration is off and the ID isn't in the bot's member list. |
| `unreadable timestamp` | The Timestamp cell is empty or isn't a date and time, for example a time without a colon like `13h05`. |
| `bad tag` | The alliance tag isn't exactly 3 letters or digits. |
| `unreadable time` | An hour or time slot can't be read, isn't a slot in your time-slot style, or the row has no time to book. In Apply mode it also means the hours are missing or start and end on the same hour. |
| `unreadable number` | A custom field answer isn't a number. |
| `unknown day` | The Day answer doesn't name Construction, Research or Training. |
| `slot taken` | First come, first served only. The chosen time and every slot in the player's hours are taken. |

---

## 🗂️ Booking a player from the menu

From the hub, press the day you want. A player who already holds a slot that day is marked with a calendar icon. The controls:

* **Select a user** (dropdown) - pick the player you want to book, then choose an available time on the next screen.
* **Filter** - search the player list by name or partial ID when the roster is long.
* **Clear** - remove the current filter and show everyone again.
* **List** - show the full booking list for this day, just for you.
* **Back** - return to the hub.

This list holds the players in your alliances. For a player who isn't, use **Add Player** in **Edit Slots** on the leaders' panel. If the player already has a booking, the time screen also shows a **Clear Reservation** button to free their slot.

The same actions are available as commands: `/minister_add` books a slot, `/minister_remove` cancels one, `/minister_list` shows a day's schedule, and `/minister_clear_all` wipes a whole day after a confirmation. See [Commands](Commands).

---

## ⚙️ Settings reference

Open the hub's **Settings** button.

| Setting | Who | Description |
|---|---|---|
| **Update Names** | Admin | Set the names shown for booked players, entered one `id, name` per line. If you use [Player Sync](Player-Sync) with Auto Sync on and the Name field set, names are filled in on each sync. |
| **Time Slot Mode** | Global Admin | Switch between Standard slots (00:00, 00:30, 01:00...) and Offset slots (00:00, 00:15, 00:45... ending at the daily reset). Existing bookings and draft slots move to the matching new slots. If two bookings would land in the same new slot, the mode stays as it is and the bot lists those pairs so you can sort them out first. |
| **Sign-ups** | Global Admin | The sign-up settings below. |
| **Delete All Reservations** | Global Admin | Clear every booking for one chosen day after a confirmation. The old list is logged first. |
| **Clear Channels** | Global Admin | Remove one or all channel configurations and delete the posted messages. Booking records are kept. |
| **Delete Server ID** | Global Admin | Unbind the current server so you can set Minister Scheduling up in a different server. |

Under **Sign-ups**:

| Setting | Description |
|---|---|
| **Mode** | Off, First come, first served, or Apply. See **Sign-up modes**. |
| **Leaders Channel** | Where the leaders' panel is posted. |
| **Leader Role** | Optional. Members with this role can use the leaders' panel besides bot admins. |
| **Open Registration** | On lets any player ID sign up. Off only lets IDs in the bot's member list and players a leader added by hand sign up. Default Off. |
| **Auto-Cycle** | On or Off. See **Event cycle and archive**. |
| **Close Time** | Hours before a day starts that sign-ups close, 0 to 72. Default 0, when the day starts. Needs the day to be picked. |

---

## ❓ Tips & troubleshooting

**"The Sign up button does nothing."**
* If Discord says "This interaction failed", the bot didn't answer in time. That happens while the bot is offline or restarting. Try again once it's back online.
* A greyed-out **Sign-ups closed** button means the day is closed, by the close time or by a leader.
* If the bot is online and the button still doesn't answer, ask in the community [Discord](https://discord.gg/apYByj6K2m).

**"A player says their ID is linked to someone else."**
* Each player ID can belong to one Discord account. If the player switched accounts, or someone else typed their ID, a leader opens **Edit Slots** on that day's screen, presses **Move Discord Link** and enters the player ID and the player's new Discord user ID.

**"The sheet import shows Sheet Problems."**
* Check the reason in the table above. The bot reads each form answer once, so fixing a cell in the sheet isn't picked up. Ask the player to edit their form answer or send the form again. You can also add them by hand with **Add Player** in **Edit Slots**.
* If rows show `not in the member list`, the players aren't in the bot's member list and **Open Registration** is off. Turn it on under **Settings -> Sign-ups**, or add the players to an alliance first.

**"Old form answers aren't imported."**
* Only answers sent after the current cycle started are imported, and **Import Now** says how many were skipped. Ask those players to send the form again.

**"Reopen Sign-ups is greyed out."**
* The day's close time has passed or the battle has started. If the day's date is wrong, pick the right one on the day screen. Otherwise, the day can't be reopened. Book the remaining players with **Edit Slots**.

**"The day post shows the wrong date, or none."**
* If one day is wrong, pick the right one on its day screen. If all of them are wrong, the dates follow the SvS rotation in [Notifications](Notifications). Correct it there with **Event Rotation**, and the posts follow on their next update.

**"The bot won't let me book, it says it can't find the channel."**
* Open **Channel Setup** and set the Construction, Research, Training and Log channels, then try again.

**"The menu says it must be used in a specific server."**
* Use the menu in the server it was first set up in. To move it, have a Global Admin open **Settings -> Delete Server ID**, then reopen Minister Scheduling in the new server.

**"The bot won't switch the time-slot style."**
* Two bookings would end up in the same slot in the new style. Move or remove one booking from each listed pair, then switch modes again.

---

_See also: **[Player Sync](Player-Sync)** for automatic names, **[Notifications](Notifications)** for the SvS dates, **[Member Registration](Member-Registration)** for adding players to alliances, and **[Commands](Commands)** for the minister slash commands._
