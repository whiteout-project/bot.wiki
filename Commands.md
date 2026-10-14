# ⌨️ Commands

The bot adds fifteen slash commands to your server, plus the `/pimp` theme group. One of them, `/settings`, opens the menus that hold nearly every feature. Most of the others are typing shortcuts for jobs you can also click through, and a handful (the player lookup, the channel ID helper, the two registration commands) have no button anywhere and only exist here.

---

## 🧭 Where to find it

Slash commands are typed into the normal message box, in any channel the bot can see. Type `/` and Discord lists the commands available to you; keep typing to filter the list, then pick the one you want and fill in the options it asks for.

Most options suggest values as you type (alliance names, player names, free time slots), so you can usually pick from the list instead of pasting an ID. Options marked optional in the tables below can be left empty.

💡 Discord shows commands to everyone, whether or not they are allowed to run them. The bot checks your permission when you press Enter, so a command appearing in the picker is not a promise that it will work for you.

---

## 📋 Every command

| Command | Description | Who can use it |
|---|---|---|
| `/settings` | Opens the bot's main menu, the way in to every feature. | Any admin |
| `/w` | Shows the profile the bot has stored for an in-game ID. Once Player Sync is set up, admins can also look up other IDs live. | Anyone |
| `/channel` | Tells you the ID number of a channel you pick. | Anyone |
| `/register` | Links a player's in-game ID to their Discord account and adds them to an alliance. | Anyone |
| `/unregister` | Unlinks one of your own in-game IDs from your Discord account. | Anyone |
| `/bear_damage_add` | Creates a bear hunt by hand and opens the review editor so you can enter the players yourself. | Anyone, unless restricted |
| `/bear_damage_view` | Posts the bear damage results for an alliance and trap. | Anyone, unless restricted |
| `/bear_player_history` | Shows one player's bear hunt damage history. | Anyone, unless restricted |
| `/minister_add` | Books a player into a minister time slot. | Any admin |
| `/minister_remove` | Cancels a player's minister booking. | Any admin |
| `/minister_clear_all` | Clears every booking for one minister day, after a confirmation. | Any admin |
| `/minister_list` | Shows a day's schedule, either in full or only the free slots. | Anyone |
| `/minister_archive_save` | Saves the current minister schedule into a named archive. | Global Admin |
| `/minister_archive_list` | Lists the saved minister archives. | Global Admin |
| `/minister_archive_history` | Shows the change history for minister bookings. | Global Admin |

### The `/pimp` theme group

Every theme action also has a command. These do the same jobs as the buttons on the Themes menu, covered in [Themes](Themes).

| Command | Description | Who can use it |
|---|---|---|
| `/pimp menu` | Opens the interactive theme menu, the same one `/settings` reaches. | Any admin |
| `/pimp view` | Shows a theme's icons and settings. | Any admin |
| `/pimp create` | Creates a new theme from the default template. | Any admin |
| `/pimp edit` | Opens the theme editor. | Any admin |
| `/pimp set` | Sets a theme for this server only. | Any admin |
| `/pimp clear` | Drops the server override so the server follows the global theme again. | Any admin |
| `/pimp global` | Sets the global active theme, used by every server without an override. | Global Admin |
| `/pimp export` | Exports a theme as a JSON file. | Any admin |
| `/pimp import` | Imports a theme from a JSON file. | Any admin |
| `/pimp delete` | Deletes a theme. | Any admin |
| `/pimp share` | Shares a theme to the online gallery. | Global Admin |

---

## 🙋 Using it day to day

### `/settings`

`/settings` opens the main menu and takes no options. Everything behind it has its own page: [Alliances](Alliances), [Gift Codes](Gift-Codes), [Bear Tracking](Bear-Tracking), [Attendance OCR](Attendance-OCR), [Notifications](Notifications), [Minister Scheduling](Minister-Scheduling), [Player Sync](Player-Sync), [Permissions](Permissions), [Backups](Backups), [Bot Health](Bot-Health) and the rest.

Non-admins are told they don't have permission. The one exception is a brand-new bot that has no admins at all: the first person to run `/settings` is made the Global Admin on the spot, which is how you get in the first time.

### Looking up a player with `/w`

`/w` takes a single option, **id**, and posts what the bot has on file for that player: their in-game name, ID and state, their alliance, furnace level, power and combat power (each power stamped with when it was last updated), and the Discord account linked to them if there is one. If you use [Player Sync](Player-Sync), it also shows the player's picture and when their data was last synced. Start typing a name or an ID and the suggestions fill in from the players the bot already knows.

The reply is posted in the channel where everyone can see it. If the bot doesn't have an ID on file, it replies that the player isn't in any of your alliances yet. Add the player to an alliance and the command will find them.

If you use Player Sync, admins get one extra. For an ID the bot doesn't have, they get a live lookup from the API, marked **Live lookup** at the bottom. Only admins get it. That way other server members can't use up the API's daily request limit.

### Finding a channel ID with `/channel`

Discord identifies every channel by a long number, and some setup work and most support requests ask for it. `/channel` saves you hunting for it: choose the channel in the **channel** option and the bot replies with the number. The reply is private, so nothing is posted in the channel itself.

### The minister commands

These do the same work as the buttons under **Minister Scheduling**, for admins who would rather type. The full booking workflow, the channel setup they depend on, and what the archives are for are all on the [Minister Scheduling](Minister-Scheduling) page.

| Command | Options |
|---|---|
| `/minister_add` | **appointment_type**, **id** and **time**, all required and all with suggestions as you type. |
| `/minister_remove` | **appointment_type** and **id**, both required. |
| `/minister_clear_all` | **appointment_type**, required. |
| `/minister_list` | **appointment_type** (which schedule to view) and **all_or_available** (the full schedule, or only the free slots), both required. |
| `/minister_archive_save` | **name**, optional. Left empty, the archive is named `SvS` followed by today's date, for example `SvS 2026-08-19`. |
| `/minister_archive_list` | No options. |
| `/minister_archive_history` | **archive_id** (a saved archive to look inside), **appointment_type** and **discord_user** (filter by who made the change), all optional. With all three left empty you get the changes to the current schedule. |

⚠️ `/minister_clear_all` confirms by asking you to reply **Yes** as a normal message in the same channel, within 10 seconds. Anything else, or no reply in time, cancels. Once it goes through, every name on that day's sheet is gone from the schedule. Before deleting anything the bot posts the full schedule to the minister log channel, in an embed titled **Cleared** followed by the day's name, so the names can still be read back from there.

### The bear damage commands

These reach the same data as the **Bear Damage** screens. How hunts are read from screenshots, what the review marks mean and how the charts are built are covered on the [Bear Tracking](Bear-Tracking) page.

| Command | Options |
|---|---|
| `/bear_damage_add` | **alliance** and **hunting_trap** (1-4) required. Slots 1 and 2 are the traps the screenshots show; 3 and 4 are yours for extra or farm-time traps. **rallies**, **total_damage** and **date** optional. The date is UTC in `YYYY-MM-DD` form and defaults to today; the other two can be filled in later in the editor. |
| `/bear_damage_view` | **alliance** and **hunting_trap** required, **from_date** and **to_date** optional, both `YYYY-MM-DD`. |
| `/bear_player_history` | **alliance** and **player** required, **hunting_trap** optional. Leave the trap out and all trap slots are combined. |

`/bear_damage_add` opens the same review editor you get after uploading screenshots, only empty. Add each player with **Add Player**, correct the hunt details with **Edit Hunt** if needed, then **Submit** to save it. That is the way to record a hunt nobody screenshotted.

All three are open to everyone by default. Per alliance, **Uploaders** and **Viewers** under Bear Tracking's **Settings** can narrow them to admins: `/bear_damage_add` follows Uploaders, `/bear_damage_view` and `/bear_player_history` follow Viewers.

### The registration commands

`/register` and `/unregister` are meant for your members rather than your admins, and they are the reason a player can add themselves without an admin typing in their ID. `/register` takes **id** and **alliance** (required) plus **state**, **name** and **level** (optional, and state only matters when an alliance spans several states). `/unregister` takes **id** and unlinks that character from your Discord account without removing the player from the alliance.

`/register` is switched off until a Global Admin turns on Self-Registration, and while it's off it simply answers that registration is currently disabled. The whole picture, including the ID channel alternative, is on the [Member Registration](Member-Registration) page.

---

## ❓ Tips & troubleshooting

**"The commands don't appear when I type a slash."**
* Discord publishes a bot's commands on its own schedule, and after a fresh install or an update that adds a command it can take up to an hour before everyone sees it. Restarting your Discord client sometimes shortens the wait. If they still never appear, the bot was probably invited without permission to add commands: re-invite it using the invite link from the bot's own application page, which includes that permission. Also check the channel itself, since a role can be denied **Use Application Commands** per channel.

**"A command shows in the list but the bot refuses it."**
* You're seeing a permission tier at work. Minister bookings need any admin tier, the three archive commands need **Global Admin**, and `/settings` needs you to be an admin at all. For the bear commands the refusal is per alliance: an admin has set **Uploaders** or **Viewers** to admins only for that alliance. Tiers and who holds them are on the [Permissions](Permissions) page.

**"`/settings` says the bot needs Administrator permissions."**
* The bot checks its own role before opening the menu and stops if it isn't an administrator in that server. Go to your server settings, open **Roles**, find the bot's role and switch on **Administrator**.

**"`/w` says the player isn't in any of my alliances yet."**
* `/w` reports what the bot has stored. An ID has to be added to an alliance before it can show anything. The only live lookup is the admin one through [Player Sync](Player-Sync). If the API doesn't know the player, doesn't answer, or the daily request limit is used up, the reply adds "Player Sync couldn't look them up right now." If the player is in the alliance but the profile looks empty, they were likely added recently and their details have not been filled in yet.

**"A date option was rejected."**
* Dates are typed, not picked, and have to be written as year-month-day with dashes: `2026-07-13`. Anything else comes back as invalid.

**"I cleared a minister day by mistake."**
* There is no undo in the menu, but the names are not lost. The bot posts the schedule as it stood to the minister log channel just before clearing it, under the title **Cleared** followed by the day's name, so you can copy the bookings back from there. If a Global Admin ran `/minister_archive_save` beforehand, that archive holds the same schedule and you can read it back with `/minister_archive_list`.

**"A command answers with an error every time."**
* Try it once more first, since a single failure is often just a slow reply that Discord gave up waiting for. If it keeps happening, check whether the same job works from the `/settings` menus. When both fail, bring it to our [Discord](https://discord.gg/apYByj6K2m) with the command name and what you typed.
