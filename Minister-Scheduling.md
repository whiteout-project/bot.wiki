# 🏛️ Minister Scheduling

Minister Scheduling is the booking sheet for your state's minister positions. Your admins book a player into each 30-minute slot and the bot posts a live schedule to a Discord channel. The whole state sees the running order, and organizers can hand the best slots to whoever will score the most.

Ministers are temporary in-game appointments: six positions a state hands to individual players for a while, each granting a buff. They matter most during State versus State (SvS) Prep Week, when the right buff lets a player turn a stockpile of speedups into points.

The bot keeps three separate schedules, labeled Construction Day, Research Day and Troops Training Day after the activity that earns points under each buff. Prep Week has more point days than that. Map each schedule onto whichever day your state decides to push. The in-game appointment itself is made by the President, or the Vice President if that minister is currently appointed, at each player's booked time.

---

## 🧭 Where to find it

Run `/settings` and open **🏛️ Minister Scheduling**:

* **Construction Day** - open the booking sheet for Construction Day and manage who sits in each time slot.
* **Research Day** - open the booking sheet for Research Day.
* **Troops Training Day** - open the booking sheet for Troops Training Day.
* **Channel Setup** - choose which channels show each day's slots and which channel receives the change log.
* **Event Archive** - save and browse past SvS schedules and their change history (Global Admin only).
* **Settings** - update booked players' names, clear reservations, switch time-slot styles and more.
* **Main Menu** - return to the top-level settings menu.

---

## 🛠️ Setting it up

Do these steps in order.

1. **Open the menu in the server you want to run this from _(required)_.** The first server where you open Minister Scheduling becomes the bound server. All minister menus and posted schedules live there. To move to a different server, a Global Admin uses **Settings -> Delete Server ID** first.
2. **Configure your channels in Channel Setup _(required)_.** Press **Channel Setup** and set all four: **Construction Channel**, **Research Channel** and **Training Channel** each hold the live schedule for that day, and **Log Channel** receives a note every time someone is added, moved or removed. Any admin can do this. Booking is blocked until the day's channel and the Log Channel both exist.
3. **Pick your time-slot style _(optional)_.** Global Admin only. Under **Settings -> Time Slot Mode** you can switch between Standard slots (on the hour and half-hour) and Offset slots that end exactly at the daily reset. Standard is the default and is fine for most states.
4. **Choose what the posted list shows _(optional)_.** Global Admin only. Under **Settings -> Schedule List Type** you decide whether the channel message lists only free slots, only booked slots, or the full schedule. The default is free slots only.

⚠️ Minister Scheduling is tied to one server at a time. In any other server, the bot tells you to switch back, or to run Delete Server ID and start again in the new server.

---

## ⚙️ How it works

1. **One shared schedule per day.** Each of the three days has 48 half-hour slots covering a full 24 hours, and each slot holds exactly one player.
2. **Booking and moving.** If a slot is already taken, the booking is refused and the existing one is left untouched. Nobody gets bumped by accident. Booking a player who already has a slot that day moves them to the new time instead of doubling them up.
3. **The channel message updates itself.** Every add, move or removal rewrites the live schedule message in that day's channel.
4. **Everything is logged.** Each change is announced in the Log Channel and recorded in a change history showing who made the change and when. The log messages show the player's picture when [Player Sync](Player-Sync) has synced one.
5. **It schedules, it does not appoint.** The bot never assigns Discord roles, appoints titles in-game, or sends reminder pings.
6. **Archiving resets the sheet.** When a SvS wraps up, a Global Admin can save the whole schedule into an archive and clear the live sheet in one step. The archive keeps a permanent copy.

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

If the player already has a booking, the time screen also shows a **Clear Reservation** button to free their slot.

### Reading the posted schedule
Each day channel carries one message that the bot keeps up to date. Depending on your Schedule List Type it shows the free slots, the booked slots, or the full running order with player name, alliance and ID next to each time.

### Slash-command shortcuts
The same actions are available as commands: `/minister_add` books a slot, `/minister_remove` cancels one, `/minister_list` shows a day's schedule, and `/minister_clear_all` wipes a whole day after a confirmation. See [Commands](Commands).

### Archiving a finished SvS (Global Admin only)
Press **Event Archive** to open the archive hub, with **Save Current Schedule**, **View Archives** and **Current Change History**. **Save Current Schedule** asks for a name (it defaults to the date), then asks whether to clear the live sheet for the next SvS with **Yes, Clear All** or **No, Keep Appointments**. **Yes, Clear All** empties all three days at once. A saved archive lets you review each day (**View Construction**, **View Research**, **View Training**), see its **View Change History**, re-post any day's list to a channel with **Post to Channel**, or remove it with **Delete Archive**.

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
* Open **Channel Setup** and set the Construction, Research, Training and Log channels, then try again. If every channel is set and it still refuses, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The menu says it must be used in a specific server."**
* Use the menu in the server it was first set up in. To move it, have a Global Admin open **Settings -> Delete Server ID**, then reopen Minister Scheduling in the new server.

**"Two players want the same time slot."**
* Give the second player a different open slot, or move the first player's booking to another time to free it up.

**"A booked player's name looks wrong or out of date in the list."**
* Open **Settings -> Update Names**, pick the day, and correct the names in the `id, name` box.

**"The channel list only shows free slots, but I want to see the whole running order."**
* A Global Admin can open **Settings -> Schedule List Type** and switch it to **All** (or **Booked**). The change takes effect the next time someone is added or removed.

**"I changed the time-slot style and my bookings look different."**
* That is expected. Every booking moves to the closest slot in the new style, and the move is logged. Switch the mode back and the bookings shift back.

**"The bot won't switch the time-slot style."**
* Two bookings would end up in the same slot in the new style. Move or remove one booking from each listed pair, then switch modes again.
