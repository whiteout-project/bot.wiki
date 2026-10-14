# 🏛️ Minister Scheduling

Minister Scheduling is the booking sheet for your state's minister positions. Your admins book a player into each 30-minute slot and the bot posts a live schedule to a Discord channel, so the whole state sees the running order and organizers can hand the best slots to whoever will score the most.

Ministers are temporary in-game appointments: six positions a state hands to individual players for a while, each granting a buff. They matter most during State versus State (SvS) Prep Week, when the right buff lets a player turn a stockpile of speedups into points, so the limited slots get heavily contested.

The bot keeps three separate schedules, labeled Construction Day, Research Day and Troops Training Day after the activity that earns points under each buff. Prep Week has more point days than that, so map each schedule onto whichever day your state decides to push. The bot only tracks the bookings, logs every change, and can archive a finished schedule for the next round. The in-game appointment itself is still made by the President, or the Vice President if that minister is currently appointed, at each player's booked time.

---

## 🧭 Where to find it

Run `/settings` and open **🏛️ Minister Scheduling**. You will land on the Minister Scheduling hub, with these buttons:

* **Construction Day** - open the booking sheet for Construction Day and manage who sits in each time slot.
* **Research Day** - open the booking sheet for Research Day.
* **Troops Training Day** - open the booking sheet for Troops Training Day.
* **Channel Setup** - choose which channels show each day's slots and which channel receives the change log.
* **Event Archive** - save and browse past SvS schedules and their change history (Global Admin only).
* **Settings** - update booked players' names, clear reservations, switch time-slot styles and more.
* **Main Menu** - return to the top-level settings menu.

---

## 🛠️ Setting it up

Setup is a one-time job, mostly done in Channel Setup. Do these steps in order.

1. **Open the menu in the server you want to run this from _(required)_.** The very first server where you open Minister Scheduling becomes the bound server, and from then on all minister menus and the posted schedules live there. If you ever need to move to a different server, a Global Admin uses **Settings -> Delete Server ID** first (see below).
2. **Configure your channels in Channel Setup _(required)_.** Press **Channel Setup** and set all four: **Construction Channel**, **Research Channel** and **Training Channel** each hold the live schedule for that day, and **Log Channel** receives a note every time someone is added, moved or removed. Any admin can do this. Booking is blocked until the relevant day channel and the Log Channel both exist, so set all four before you start.
3. **Pick your time-slot style if the default does not suit you _(optional)_.** Global Admin only. Under **Settings -> Time Slot Mode** you can switch between Standard slots (on the hour and half-hour) and Offset slots that end exactly at the daily reset. Standard is the default and is fine for most states.
4. **Choose what the posted list shows _(optional)_.** Global Admin only. Under **Settings -> Schedule List Type** you decide whether the channel message lists only free slots, only booked slots, or the full schedule. The default is free slots only.

⚠️ Minister Scheduling is tied to one server at a time. If you try to use the menu in a different server than the one it was set up in, the bot will tell you to switch back, or to run Delete Server ID and start again in the new server.

---

## ⚙️ How it works

1. **One shared schedule per day.** Each of the three days has 48 half-hour slots covering a full 24 hours, and each slot holds exactly one player. Booked slots are marked so an admin can see at a glance who already has a turn.
2. **Booking and moving.** When an admin books a player, the bot checks the slot is free first. If it is already taken the booking is refused and the existing one is left untouched, so nobody gets bumped by accident. Booking a player who already has a slot that day simply moves them to the new time instead of doubling them up.
3. **The channel message updates itself.** Every add, move or removal rewrites the live schedule message in that day's channel, so the posted list is always current without anyone re-posting it.
4. **Everything is logged.** Each change is announced in the Log Channel and recorded in a change history you can review later, showing who made the change and when. The log messages show the player's picture when [Player Sync](Player-Sync) has synced one. Otherwise they show a default image.
5. **It schedules, it does not appoint.** The bot maintains and posts the sign-up list only. It never assigns Discord roles, appoints titles in-game, or sends reminder pings.
6. **Archiving resets the sheet.** When a SvS wraps up, a Global Admin can snapshot the whole schedule into an archive and then clear the live sheet in one step, ready for the next round, while the archive keeps a permanent copy.

---

## 🙋 Using it day to day

### Booking a player into a slot
From the hub, press the day you want (**Construction Day**, **Research Day** or **Troops Training Day**). A player who already holds a slot that day is marked with a calendar icon. The controls:

* **Select a user** (dropdown) - pick the player you want to book, then choose an available time on the next screen.
* **Filter** - search the player list by name or partial ID when the roster is long.
* **Clear** - remove the current filter and show everyone again.
* **List** - pop up the full current booking list for this day, just for you.
* **Back** - return to the hub.
* Page arrows appear when there are more players than fit on one page.

After you pick a player you choose an available time slot. If that player already has a booking, the time screen also shows a **Clear Reservation** button to free their slot, and picking a different time moves their booking instead of adding a second one.

### Reading the posted schedule
Each day channel carries one message that the bot keeps up to date. Depending on your Schedule List Type it shows the free slots, the booked slots, or the full running order with player name, alliance and ID next to each time. No one needs to refresh it by hand.

### Slash-command shortcuts
The same actions are available as commands for admins who prefer typing: `/minister_add` books a slot, `/minister_remove` cancels one, `/minister_list` shows a day's schedule, and `/minister_clear_all` wipes a whole day after a confirmation. They do the same thing as the menu, so use whichever you find quicker.

### Archiving a finished SvS (Global Admin only)
Press **Event Archive** to open the archive hub, with **Save Current Schedule**, **View Archives** and **Current Change History**. When you press **Save Current Schedule** you name the snapshot (it defaults to the date), and the bot then asks whether to clear the live sheet for the next SvS with **Yes, Clear All** or **No, Keep Appointments**. Opening a saved archive later lets you review each day (**View Construction**, **View Research**, **View Training**), see its **View Change History**, re-post any day's list to a channel with **Post to Channel**, or remove it with **Delete Archive**.

---

## ⚙️ Settings reference

Open the hub's **Settings** button.

| Setting | Who | Description |
|---|---|---|
| **Update Names** | Admin | Refresh the names shown for booked players, entered one `id, name` per line. Handy when a nickname has changed. If you use [Player Sync](Player-Sync) with Auto Sync on and the Name field set, names are filled in on each sync. |
| **Schedule List Type** | Global Admin | Choose whether the posted channel message shows only available slots, only booked slots, or the full schedule. |
| **Time Slot Mode** | Global Admin | Switch between Standard slots (00:00, 00:30, 01:00...) and Offset slots (00:00, 00:15, 00:45... ending at the daily reset). Existing bookings are moved to the matching new slots automatically. If two bookings would land in the same new slot, the mode stays as it is. The bot lists those pairs so you can sort them out first. |
| **Delete All Reservations** | Global Admin | Clear every booking for one chosen day after a confirmation. The old list is logged first. |
| **Clear Channels** | Global Admin | Remove one or all channel configurations and delete the posted messages. Booking records are kept, only the channel setup is cleared. |
| **Delete Server ID** | Global Admin | Unbind the current server so you can set Minister Scheduling up in a different server. |

---

## ❓ Tips & troubleshooting

**"The bot won't let me book, it says it can't find the channel."**
* The day you are booking needs both its own channel and the Log Channel configured first. Open **Channel Setup** and set the Construction, Research, Training and Log channels, then try again. Booking is intentionally blocked until those exist so the schedule always has somewhere to post. If every channel is set and it still refuses, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The menu says it must be used in a specific server."**
* Minister Scheduling is tied to the first server it was set up in. Use the menu in that server, or if you genuinely want to move it, have a Global Admin open **Settings -> Delete Server ID**, then reopen Minister Scheduling in the new server to bind it there.

**"Does the bot appoint the minister titles in-game or ping people at their slot?"**
* No. The bot keeps the sign-up list and posts it to your channels, nothing more. It does not appoint titles inside the game, it does not hand out Discord roles, and it does not send reminders. In-game, the President, or the Vice President if that minister is currently appointed, reads the schedule and appoints each player at their booked time.

**"Two players want the same time slot."**
* Each slot holds one person. If you try to book a time that is already taken the bot refuses and keeps the existing booking, so nobody is bumped by accident. Give the second player a different open slot, or move the first player's booking to another time to free it up.

**"A booked player's name looks wrong or out of date in the list."**
* Open **Settings -> Update Names**, pick the day, and correct the names in the `id, name` box. This is useful right after someone changes their in-game nickname.

**"The channel list only shows free slots, but I want to see the whole running order."**
* That is the Schedule List Type setting. A Global Admin can open **Settings -> Schedule List Type** and switch it to **All** (or **Booked**). The change takes effect the next time someone is added or removed.

**"SvS is over. How do I reset for the next one?"**
* Open **Event Archive -> Save Current Schedule** to keep a permanent copy, then choose **Yes, Clear All** when prompted. That empties all three days at once so you start the next prep week with a clean sheet, and the finished schedule stays safe in the archive.

**"I changed the time-slot style and my bookings look different."**
* That is expected. Switching Time Slot Mode moves every existing booking to the closest slot in the new style so nothing is lost, and the move is logged. If you did not mean to change it, switch the mode back and the bookings shift back accordingly.

**"The bot won't switch the time-slot style."**
* Two bookings would end up in the same slot in the new style. The bot keeps the current mode and lists each pair with their old times and the new time. Move or remove one booking from each pair, then switch modes again.
