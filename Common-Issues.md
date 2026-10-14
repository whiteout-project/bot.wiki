# ⚠️ Common Issues

The failures collected here happen before or outside the Discord menus: the bot won't start, won't connect, won't update, or the host is misbehaving. Anything that goes wrong inside a bot that is already running belongs to that feature's own page, and the router below points you at it.

---

## 📄 Where the logs are

The bot writes its logs into a `log` folder next to `main.py`. Each file grows to 2 MB, then rolls over and keeps one older copy.

| File | Description |
|---|---|
| `bot.txt` | General bot activity, plus everything the console filter catches (see below) |
| `alliance.txt` | Alliance and member operations, including Player Sync |
| `gift.txt` | Gift code handling |
| `redemption.txt` | The outcome of redemption runs |
| `notification.txt` | Reminders and scheduled posts |
| `rapidocr.txt` | Screenshot reading (OCR) and the `onnxruntime` engine behind it |

The console deliberately does not show everything. Any line the bot prints that starts with `[ERROR]`, `[WARNING]`, `[INFO]`, `[SYNC]`, `[ORPHAN CHECK]`, `[AUTO-DISABLE]`, `[MONITOR]` or `[RapidOCR]` goes into `log/bot.txt` instead of the screen. That is why a feature can fail in complete silence while the reason is sitting in the log file. Read the log before you conclude that nothing happened.

💡 You do not have to dig through these by hand to ask for help. Run `/settings`, open **Maintenance**, press **Request Support**, then **Gather Logs**, and the bot packs the recent logs plus your system details into one zip you can attach to a question. See [Support Tickets](Support-Tickets).

---

## 🚫 The bot won't start

**"The error I'm getting doesn't match anything on this page."**
* Check which bot you are actually running before you troubleshoot anything else. At startup it prints a box reading `Whiteout Survival Bot (Python)` with the version underneath. The same version is in `/settings`, **Maintenance**, **Check for Updates**, next to the newest one available.
* A crash that mentions `playwright` comes from a different project. This bot does not use it, so nothing on these pages applies.
* Whiteout Survival and Kingshot are separate bots. Each game has its own API, so the two bots' files cannot be swapped, and a Kingshot player ID entered into the Whiteout Survival bot is sent to the wrong game and comes back as Failed. Run the bot built for your game, with that game's IDs.
* Forks published by other people, the Relo and Patch versions among them, are not maintained and are not what these pages describe. Install from the official releases instead: [Local Installation](Local-Installation) or [Docker Installation](Docker-Installation).

**"`Python 3.11+ is required (running 3.10.6)`"**
* The real minimum is Python 3.11. The upgrade steps the bot prints underneath mention Python 3.13, which is a suggestion and not the requirement, so an install on 3.11 or 3.12 is fine and needs no upgrade.
* If you do install a newer Python, delete the `bot_venv` folder afterwards and start the bot again. The old folder still points at the old Python.

**"`To continue, run the bot with the venv Python`"**
* Normal on Windows, and only happens once. The bot creates its `bot_venv` folder, prints the command, and exits instead of relaunching itself. Run the command it printed and it will carry on with the actual startup.

**"`A virtual environment exists but you're not using it.`"**
* Also Windows, and it repeats on every start until you switch. Once `bot_venv` exists, plain `python main.py` will never start the bot. Every start has to use the copy of Python inside the folder: `bot_venv\Scripts\python.exe main.py`.
* This is why an update on Windows takes two manual starts. See **Updates, restarts and data** below.

**"`Virtual Environment Required`"**
* You started the bot on Linux with `--no-venv`, outside a container. Installing the bot's dependencies then writes them into the system Python, which can break other software on the machine, so the bot refuses unless you say you accept that: add `--break-system-packages` alongside `--no-venv`.
* The better answer is usually to drop `--no-venv` and let the bot use its own `bot_venv` folder.

**"`Virtual Environment Failed`"**
* Creating `bot_venv` itself failed, and the reason is printed on the line under the heading. Run `python -m venv bot_venv` by hand in the bot's folder to see the full error, since some Linux distributions ship Python without the piece that builds virtual environments.

**"`Virtual Environment Corrupted`"**
* The `bot_venv` folder exists but the Python inside it is gone, usually because Python was upgraded or the folder was partly deleted. Delete `bot_venv` completely and start the bot again to rebuild it.

**"`Visual C++ Redistributable (x64) not found`"**
* Windows only, and it does not stop the bot. It starts and runs normally, but screenshot reading is what breaks, so [Attendance OCR](Attendance-OCR) and [Bear Tracking](Bear-Tracking) will not be able to read uploads. The bot's own wording blames gift code redemption, which is out of date. Redemption is unaffected.
* Install [the latest Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) in both the 32 and 64 bit variants, then start the bot again.
* If you would rather not install it, switch screenshot reading to the external service instead: `/settings`, **Maintenance**, **External OCR Service**.

**"`Dependencies failed`" with "`No space left on device`"**
* On some hosts the temporary folder is a small separate area of a few hundred MB, entirely separate from your disk quota, and the larger packages cannot be unpacked in it. The bot works around this by putting the installer's temporary files in a `.pip-tmp` folder next to itself.
* If you still see this message, the volume the bot lives on is genuinely out of room. Free space there and start again.

**"`Could not install onnxruntime`" or "`Could not install rapidocr`"**
* A warning, not a failure. These two packages are only used for screenshot reading, so the bot starts and everything else works. [Attendance OCR](Attendance-OCR) and [Bear Tracking](Bear-Tracking) will not read uploads until they install, or until you switch on the **External OCR Service** under **Maintenance**.

**"`OpenCV headless switch failed`"**
* On a slim Linux image, the image handling library that comes with screenshot reading expects desktop graphics libraries (`libGL.so.1`) that the image does not have, and OCR quietly switches itself off. The bot detects this at startup and replaces that library with the version that needs no graphics libraries, which is what this message means went wrong.
* Run the command the bot prints: `pip uninstall -y opencv-python opencv-contrib-python && pip install opencv-python-headless`. If OCR is off and you are not sure why, `log/rapidocr.txt` will name `libGL.so.1`.

**"`Open-file limit is only 256, which can make the database intermittently unreadable`"**
* Linux and macOS only. The host allows the bot too few files open at once, and the databases then fail at random with `unable to open database file`. macOS defaults to 256, which is too low.
* Raise it in the terminal you start the bot from, with `ulimit -n 4096`, then start the bot in that same terminal.

**"`Invalid bot token.`"**
* The bot only asks `Enter the bot token:` when `bot_token.txt` does not exist, and it saves whatever you type without checking it. A typo is therefore saved permanently, and every start after that reads the same bad token and fails the same way, with no prompt to correct it.
* Delete `bot_token.txt` and start the bot again. You will get the prompt back. Paste the token, do not retype it.
* In Docker the token comes from the `DISCORD_BOT_TOKEN` line in your compose file, which overwrites `bot_token.txt` on every start, so fix it there instead. A container that prints `please set DISCORD_BOT_TOKEN` and stops has an empty value.
* [Creating a Discord Application](Creating-a-Discord-Application) shows where to copy a fresh token from.

---

## 🔇 The bot starts but does nothing in Discord

**"`Privileged intents not enabled.`"**
* Exactly one switch causes this: **MESSAGE CONTENT INTENT**, in the Discord Developer Portal under your application's **Bot** tab. The bot does not ask for Server Members or Presence, so leave those alone. Turn Message Content on, save, and start the bot again.
* [Creating a Discord Application](Creating-a-Discord-Application) has the screenshots, from step 5 onward.

**"The bot is online, but `/settings` is not in the command list."**
* Commands are registered with Discord once per start, and the console confirms it with `Slash commands synced with Discord`. They are registered globally rather than per server, and Discord can take up to an hour to show a newly registered global command everywhere.
* If it is still missing after that, the bot was most likely invited without the `applications.commands` scope, which is the Discord setting that lets an app add slash commands to a server. Build a fresh invite link in the Developer Portal with both `bot` and `applications.commands` ticked under **Scopes**, following [Creating a Discord Application](Creating-a-Discord-Application) from step 7, and invite the bot again with it. It keeps everything it already has.
* Reloading your Discord client refreshes the command list, so you are not looking at a stale one.

**"`I need Administrator permissions to function`"**
* `/settings` checks the bot's own role before it opens anything, in the server you ran the command in. Open your server settings, go to **Roles**, find the bot's role, and turn on **Administrator**.
* Having invited the bot as an administrator is not enough on its own. A role above or below it, or a later permission change, can take it away again.

**"You do not have permission to access this menu."**
* The bot is fine. Your Discord account is not on its admin list. The very first person ever to run `/settings` is added automatically as the Global Admin, and everyone after that has to be added by them.
* [Permissions](Permissions) explains the tiers and who can add whom.

**"`29/30 modules loaded`"**
* One or more of the bot's feature modules failed to load, so those features are simply absent from the menus. The failing module and its error are listed underneath. This usually follows an update that did not finish installing.
* Run `python main.py --repair` to reinstall the bot's files over the top, keeping your databases. [Bot Health](Bot-Health) is worth a look afterwards: the **Dependencies** line tells you whether the packages finished installing.

**"`discord.errors.HTTPException: 429 Too Many Requests`" / "`Rate limit triggered: 429 API request failed, backing off for 39.2 seconds`"**
* Discord counts requests per IP address, not per bot. On free or shared bot hosting your bot shares one address with every other bot on that machine, so their traffic eats the allowance and Discord makes yours wait.
* A back-off line now and then is harmless. The bot waits the seconds it prints, carries on normally, and needs nothing from you.
* Constant 429s, to the point where the bot stops answering commands, mean the address is too busy to work from. Move the bot to a quieter machine on that host, or to a VPS with an address of its own, meaning a rented server you do not share with other people's bots.
* Removing the bot from your Discord server, re-inviting it, or resetting its token achieves nothing here. What Discord is limiting is the address the bot connects from, not the bot.

---

## 🧭 A feature isn't working

The bot is running and the menus open, so the answer lives on the feature's own page.

| What you're seeing | Where to look |
|---|---|
| Screenshots are ignored, read wrongly, slowly, or the bot runs out of memory | [Attendance OCR](Attendance-OCR), [Bear Tracking](Bear-Tracking) |
| Gift codes are not redeeming on their own, or the bot ignores codes posted in the channel | [Gift Codes](Gift-Codes) |
| Members come back as **Failed**, or as no longer in the state on file | [Gift Codes](Gift-Codes), [Member States](Member-States) |
| A member's state is wrong, stuck pending, or a whole group transferred | [Member States](Member-States) |
| Reminders are not posting, times are off by a few hours, or the ping does not work | [Notifications](Notifications) |
| Reminders post twice, or the alliance checks run twice | **Updates, restarts and data** below |
| Players post their IDs in the ID channel and nothing happens, or `/register` does nothing | [Member Registration](Member-Registration), [Alliances](Alliances) |
| A member vanished from the roster, or an ID came back as Failed when adding it | [Alliances](Alliances) |
| Player Sync stopped halfway, some members never update, or the Sync Log channel stays empty | [Player Sync](Player-Sync) |
| You added an admin and nothing changed, or an action is refused as a permission problem | [Permissions](Permissions) |
| A backup failed, you lost the backup password, or you need to put a backup back | [Backups](Backups) |
| Disk or database warnings, or a work queue that is stuck | [Bot Health](Bot-Health) |
| Theme icons show up as a ghost 👻 | [Themes](Themes) |
| The minister menu says it must be used in a specific server, or it cannot find the channel | [Minister Scheduling](Minister-Scheduling) |
| Power percentages are missing, show 🆕, or look impossibly large | [Power Change Tracking](Power-Change-Tracking) |
| Attendance buttons are grayed out, or a report came out as plain text | [Event Attendance](Event-Attendance) |
| You need to collect logs to attach to a support request | [Support Tickets](Support-Tickets) |
| You are not sure which command does what | [Commands](Commands) |

---

## 🔄 Updates, restarts and data

**"`Update skipped`" / "`Non-interactive terminal - run with --autoupdate to install updates automatically`"**
* The bot asks `Do you want to update? (y/n):` in its console before installing. Started as a background service, or anywhere nobody can type an answer, it skips the update rather than hanging, and comes back on the old version.
* Start it with `--autoupdate` and it installs without asking. Containers always install without asking. See [Maintenance](Maintenance).

**"`Bot stopped. To restart, run:`"**
* Windows does not relaunch the bot for itself, whether the restart came from **Restart Bot** in [Bot Health](Bot-Health) or from an update. It prints the exact command and stops. Run that command on the machine and the bot comes back.
* An update on Windows therefore needs two manual starts: one to install the new version, and another once the install finishes and the bot stops a second time. Only press **Update & Restart** on Windows if you can reach that machine. See [Maintenance](Maintenance).

**"Every notification is posted twice, and the alliance checks run twice."**
* Two copies of the bot are running on the same token. Discord permits that and the bot has no way to detect it, so both copies work through the whole schedule and both try to answer every button press. The giveaway in the console is `400 Bad Request (error code: 40060): Interaction has already been acknowledged`. One copy answered first, the other arrived too late.
* Turning the notification off and on, deleting it and building a new one, or restarting one copy will not help. The other copy is still there, running its own schedule.
* Count them first. On Windows, `tasklist /FI "IMAGENAME eq python.exe"`. On Linux, `ps aux | grep main.py`. More than one line for the bot confirms it.
* Then stop all of them and start one. On Linux, `pkill -f python`. On Windows, or any machine you run yourself, restart the whole system rather than the bot, because the stray copy is usually one you have lost track of. On a hosting panel, restart the server.
* ⚠️ `pkill -f python` stops every Python program on that machine, not only the bot.
* If it survives that, the other copy is on a machine or panel you cannot see from here. Open your application's **Bot** tab in the Discord Developer Portal, reset the token, and put the new one into the copy you want to keep. Every other copy loses its connection the moment the old token stops working. In Docker the new token goes on the `DISCORD_BOT_TOKEN` line of your compose file. See [Creating a Discord Application](Creating-a-Discord-Application).

**"The bot is broken after an update and I want my data back."**
* Before it touches a single file, the update copies the whole `db` folder to a `db.bak` folder beside it. That copy is your alliances, members and history from the moment before the update, and it is the only recovery path the update itself gives you.
* To use it: stop the bot, rename `db` to something else, rename `db.bak` to `db`, and start the bot again.
* ⚠️ There is only ever one `db.bak`, and the next update overwrites it. If an update went badly, copy that folder somewhere safe before you try anything else.
* [Backups](Backups) covers the proper backups, which go back further and can be sent to your DMs.

**"Backups and logs disappear whenever I rebuild the container."**
* The bot's Docker setup mounts only the `db` folder out to the host. The `backups` and `log` folders live inside the container, so both are wiped when the container is rebuilt or replaced, which is exactly when you are most likely to want them.
* Add mounts for both alongside the existing `db` line in your `docker-compose.yml`, pointing at folders on the host. Until you do, treat **Create Backup - Send to DM** as your only durable backup, because that copy lands in Discord rather than in the container. See [Backups](Backups).

---

If none of this matches what you are seeing, run **Gather Logs** and bring the zip to the community [Discord](https://discord.gg/apYByj6K2m). The file answers most of the first questions a helper would ask.
