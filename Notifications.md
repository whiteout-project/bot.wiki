# 🔔 Notifications

Notifications reminds your alliance about upcoming in-game events (Bear Trap, Foundry Battle, SvS, and more) by posting timed messages in a channel and pinging a role or member ahead of time. You set it up once with a guided wizard, and the bot reminds people before every occurrence after that.

All Notification actions are for bot admins, and all event times are handled in **UTC**.

---

## 🧭 Where to find it

Run `/settings` and open **Notifications**. The main menu is **Notification System**, with these buttons:

* **Setup Wizard** - guided step-by-step setup for all the common events at once.
* **Custom Notification** - create a one-off or custom reminder for anything the wizard doesn't cover.
* **Manage Notifications** - view every notification and edit, enable/disable, or delete it.
* **Schedule Boards** - post a live message that lists upcoming events and updates itself when things change.
* **Event Templates** - customize how each event's reminder looks (title, image, wording).
* **Settings** - whether posted reminders auto-delete, and after how long.
* **Main Menu** - back to the main settings menu.

---

## 🛠️ Setting it up

1. **🧙 Start the wizard _(required)_** Click **Setup Wizard**, then **Start Wizard**.

2. **⚙️ Set the channel and mention _(required)_** Under **Global Settings**, use **Set Channel** to pick where reminders post, and **Set Mention** to choose who gets pinged (**@everyone**, a role, a specific member, or no mention).

3. **⏰ Choose reminder timing and timezone _(optional)_** **Notification Times** picks how far ahead the warnings go out (e.g. **30m, 10m, 5m & Time**, down to **Only Time**, or **Custom Times**). **Timezone** defaults to UTC, but you can set your own (e.g. `America/New_York`, `UTC+2`, `UTC+5:30`). The timezone applies to the Bear Trap and Crazy Joe times you enter. Their time boxes show which timezone they use. All other events always use UTC.

4. **📅 Pick your events _(required)_** On **Step 2: Configure Events**, turn on each event you want and set its time(s), using the event list below as a guide.

5. **✅ Preview and create _(required)_** Review the summary on the **Preview** screen, then click **Create All**. The wizard then offers to create a Schedule Board.

Tip: to change your events later, re-run the wizard on the same channel. It updates the notifications already there instead of making duplicates.

---

## 📅 Events the bot can remind you about

| Event | When it happens | Times you set |
|---|---|---|
| 🐻 **Bear Trap** | On your own schedule (every 2 days, or chosen weekdays) | Two traps per cycle |
| 🤪 **Crazy Joe** | Every 4 weeks, Tuesday and Thursday | One time each day |
| 🏭 **Foundry Battle** | Every 2 weeks, Sunday | Two legions, from set time slots |
| ⚔️ **Canyon Clash** | Every 4 weeks, Saturday | Two legions, from set time slots |
| 🏰 **Fortress Battle** | Weekly, Friday | Pick one or more time slots |
| ⛏️ **Frostfire Mine** | Every 2 weeks, Tuesday | Pick one or more time slots |
| ☀️ **Castle Battle** | Every 4 weeks, Saturday, 12:00 | Teleport Window and Battle Starts phases |
| ⚡ **SvS** | Every 4 weeks, Saturday, 12:00 | Borders Open, Teleport Window, Battle Starts phases |
| 🗡️ **Mercenary Prestige** | Every 3 weeks, over a 3-day window | Up to 5 bosses at any day/time you choose |
| 🔄 **Daily Reset** | Every day, 00:00 | Fixed, nothing to set |

💡 These are the game's global cycles. States don't all run on the same rotation. A cycle that lands correctly for one state can be a week out for another. **Event Rotation** in the wizard corrects that. See troubleshooting below.

---

## ⚙️ How it works

1. **Send the advance warnings.** For each event the bot posts a message at the lead times you chose (for example 30, 10, and 5 minutes before), plus a "time's up" message right at the start, pinging your role or member.

2. **Line up the next one.** After a recurring event fires, the bot schedules the next occurrence. A one-time reminder fires once and then stops.

3. **Tidy up.** Posted reminders can delete themselves after a delay. See **Settings reference** below.

---

## 🙋 Using it day to day

### Creating a one-off reminder

Use **Custom Notification** for anything outside the standard events, such as a special alliance meeting, a limited-time event, or a reminder for a specific date. You pick the date and time, choose a plain message or a rich embed, set the advance warnings and the mention, choose whether it repeats, and pick the channel.

### Managing your notifications

Open **Manage Notifications** to see every reminder. Pick one to:

* **Edit** - change its wording, time, repeat schedule, mention, channel, or reminder timing.
* **Toggle** - turn it on or off without deleting it.
* **Preview** - see exactly what it will post.
* **Change Channel** - move it to a different channel.
* **Delete** - remove it.

### Schedule boards

A **Schedule Board** is a single live message that lists your upcoming events and refreshes itself whenever you add, edit, or remove a notification.

To create one, open **Schedule Boards**, click **Create Board**, choose **Server-Wide Board** (tracks all your notifications) or **Per-Channel Board** (tracks just one channel's), pick which channel's events to track and where to post the board, adjust the options below, then click **Create Board**.

To change one later, use **Manage Boards**, pick the board, and choose **Edit Settings**, **Move Board** (post it in a different channel), **Change Tracking** (follow a different channel's events), **Preview**, or **Delete Board**.

Board options:

| Option | Description |
|---|---|
| 📊 **Max Events** | How many upcoming events to list (1-100, default 15). |
| 🌐 **Timezone** | The timezone the board shows times in (default UTC). |
| 🕐 **User Timezone** | Show times in each viewer's own local time instead of one fixed timezone. |
| 👁️ **Show Disabled** | Also list notifications that are currently turned off. |
| 📌 **Pin Message** | Pin the board message in its channel. |
| 🔁 **Show Repeating** | Include recurring events, not just one-time ones. |
| 🔄 **Hide Daily Reset** | Leave Daily Reset off the board to cut clutter. |

### Customizing how reminders look

**Event Templates** holds each event's default title, description, and image. The wizard applies the matching template when it creates a notification. Edit an event's template once and every notification the wizard makes for that event uses it. You can always **Reset to Default**.

---

## ⚙️ Settings reference

Under the main menu's **Settings** button:

| Setting | Description |
|---|---|
| 🧹 **Auto-Delete** | Whether posted reminder messages delete themselves after a while. |
| ⏱️ **Set Delay** | How long (in minutes) before a reminder auto-deletes. Default is 60. |

You can also override the delete delay for a single notification from its **Advanced Settings → Message Cleanup**.

---

## ❓ Tips & troubleshooting

**"My reminders aren't posting."**
* Open **Manage Notifications** and check the notification is **Enabled** (🟢), that its channel still exists, and that the bot can post in it. If a channel was deleted or the bot lost access, the bot disables the notification and sends admins a direct message with **Re-enable** and **Delete** buttons. Restore the channel first, then re-enable from that message or from **Manage Notifications**. If everything checks out and reminders still never arrive, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"The times are off by a few hours."**
* The wizard's **Timezone** only changes how you enter Bear Trap and Crazy Joe times. For those two, re-check the timezone you entered. Enter every other event's time in UTC.

**"One event is reminding us a week before it actually happens."**
* Correct it with **Event Rotation**, on the wizard's **Step 2: Configure Events** screen. Pick the event from the dropdown and enter a date it really ran on your state in **Reference date (YYYY-MM-DD)**. Every future date for that event shifts to match. Clear the date to go back to the default rotation.
* The date has to fall on the weekday that event normally runs on, because the correction moves in whole weeks. If it doesn't, the bot refuses it and names the weekday it wants.
* Reminders you already created keep their old dates. Carry on through the wizard to **Create All** to put the corrected dates onto them. **Bear Trap** is not in the list because you enter its dates yourself. **Fortress Battle** and **Daily Reset** aren't either: they sit on a fixed weekly and daily schedule.

**"The ping isn't working."**
* The ping appears on the line above the embed. That's normal: embeds can't ping on their own. If nobody is actually pinged, the role usually isn't mentionable, the bot lacks permission to mention it, or the member you picked has left the server.
