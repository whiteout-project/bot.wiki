# ⚠️ Common Issues

This is for failures before or outside the Discord menus: the bot won't start, won't connect, won't update, or the host is misbehaving. If a feature misbehaves in a running bot, the router below points you at its page.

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

The console doesn't show everything. Any line starting with `[ERROR]`, `[WARNING]`, `[INFO]`, `[SYNC]`, `[ORPHAN CHECK]`, `[AUTO-DISABLE]`, `[MONITOR]` or `[RapidOCR]` goes into `log/bot.txt` instead. A feature can fail silently on screen while the reason sits in the log file. Read the log before you conclude nothing happened.

💡 To ask for help, run `/settings`, open **Maintenance**, press **Request Support**, then **Gather Logs**. The bot packs the recent logs and your system details into one zip you can attach. See [Support Tickets](Support-Tickets).

---

## 🚫 The bot won't start

**"The error I'm getting doesn't match anything on this page."**
* Check which bot you're running first. At startup it prints a box reading `Whiteout Survival Bot (Python)` with the version underneath. The version is also in `/settings`, **Maintenance**, **Check for Updates**, next to the newest one available.
* A crash that mentions `playwright` comes from a different project. This bot doesn't use it.
* Whiteout Survival and Kingshot are separate bots with separate game APIs. Their files can't be swapped, and a Kingshot player ID entered into the Whiteout Survival bot comes back as Failed. Run the bot built for your game, with that game's IDs.
* Forks published by other people, the Relo and Patch versions among them, are not maintained and are not what these pages describe. Install from the official releases: [Local Installation](Local-Installation) or [Docker Installation](Docker-Installation).

**"`Python 3.11+ is required (running 3.10.6)`"**
* The minimum is Python 3.11. The upgrade steps the bot prints mention Python 3.13 as a suggestion, but 3.11 or 3.12 is fine.
* If you install a newer Python, delete the `bot_venv` folder and start the bot again. The old folder still points at the old Python.

**"`To continue, run the bot with the venv Python`"**
* Normal on Windows, and only happens once. The bot creates its `bot_venv` folder, prints the command and exits. Run the command it printed to carry on.

**"`A virtual environment exists but you're not using it.`"**
* Also Windows, and it repeats on every start until you switch. Once `bot_venv` exists, every start has to use the Python inside it: `bot_venv\Scripts\python.exe main.py`.
* This is why an update on Windows takes two manual starts. See **Updates, restarts and data** below.

**"`Virtual Environment Required`"**
* You started the bot on Linux with `--no-venv`, outside a container. That installs the dependencies into the system Python and can break other software on the machine. To accept that, add `--break-system-packages` alongside `--no-venv`.
* Usually it's better to drop `--no-venv` and let the bot use its own `bot_venv` folder.

**"`Virtual Environment Failed`"**
* Creating `bot_venv` failed, and the reason is printed under the heading. Run `python -m venv bot_venv` by hand in the bot's folder to see the full error. Some Linux distributions ship Python without the piece that builds virtual environments.

**"`Virtual Environment Corrupted`"**
* The `bot_venv` folder exists but the Python inside it is gone, usually after a Python upgrade or a partial delete. Delete `bot_venv` completely and start the bot again to rebuild it.

**"`Visual C++ Redistributable (x64) not found`"**
* Windows only. The bot runs normally, but screenshot reading breaks: [Attendance OCR](Attendance-OCR) and [Bear Tracking](Bear-Tracking) can't read uploads. The message mentions gift code redemption, but redemption is unaffected.
* Install [the latest Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) in both the 32 and 64 bit variants, then start the bot again.
* Or switch screenshot reading to the [external service](https://github.com/whiteout-project/ocr-service): `/settings`, **Maintenance**, **External OCR Service**.

**"`Dependencies failed`" with "`No space left on device`"**
* On some hosts the temporary folder is a small separate area of a few hundred MB, apart from your disk quota. The bot works around this by putting the installer's temporary files in a `.pip-tmp` folder next to itself.
* If you still see this message, the volume the bot lives on is out of room. Free space there and start again.

**"`Could not install onnxruntime`" or "`Could not install rapidocr`"**
* A warning, not a failure. These packages are only for screenshot reading, and everything else works. [Attendance OCR](Attendance-OCR) and [Bear Tracking](Bear-Tracking) won't read uploads until they install, or until you switch on the **External OCR Service** under **Maintenance**.

**"`OpenCV headless switch failed`"**
* On a slim Linux image, the image library behind screenshot reading expects desktop graphics libraries (`libGL.so.1`) that aren't there, and OCR switches itself off. The bot tries to swap in the version that needs no graphics libraries at startup. This message means the swap failed.
* Run the command the bot prints: `pip uninstall -y opencv-python opencv-contrib-python && pip install opencv-python-headless`. If OCR is off and you're not sure why, check whether `log/rapidocr.txt` names `libGL.so.1`.

**"`Open-file limit is only 256, which can make the database intermittently unreadable`"**
* Linux and macOS only. The host lets the bot open too few files at once, and the databases fail at random with `unable to open database file`. macOS defaults to 256. That's too low.
* Run `ulimit -n 4096` in the terminal you start the bot from, then start the bot in that same terminal.

**"`Invalid bot token.`"**
* The bot only asks `Enter the bot token:` when `bot_token.txt` doesn't exist, and it saves what you type without checking it. A typo stays saved, and every start fails the same way with no prompt to correct it.
* Delete `bot_token.txt` and start the bot again to get the prompt back. Paste the token, don't retype it.
* In Docker the token comes from the `DISCORD_BOT_TOKEN` line in your compose file. It overwrites `bot_token.txt` on every start. Fix it there. A container that prints `please set DISCORD_BOT_TOKEN` and stops has an empty value.
* [Creating a Discord Application](Creating-a-Discord-Application) shows where to copy a fresh token from.

---

## 🔇 The bot starts but does nothing in Discord

**"`Privileged intents not enabled.`"**
* Turn on **MESSAGE CONTENT INTENT** in the Discord Developer Portal under your application's **Bot** tab, save, and start the bot again. The bot doesn't need Server Members or Presence.
* [Creating a Discord Application](Creating-a-Discord-Application) has the screenshots, from step 5 onward.

**"The bot is online, but `/settings` is not in the command list."**
* Commands are registered globally with Discord on each start, and the console confirms it with `Slash commands synced with Discord`. Discord can take up to an hour to show a new global command everywhere. Reloading your Discord client refreshes the list.
* If it's still missing after that, the bot was most likely invited without the `applications.commands` scope. That scope lets an app add slash commands to a server. Build a fresh invite link with both `bot` and `applications.commands` ticked under **Scopes**, following [Creating a Discord Application](Creating-a-Discord-Application) from step 7, and invite the bot again. It keeps everything it already has.

**"`I need Administrator permissions to function`"**
* `/settings` checks the bot's own role in the server you ran it in. Open your server settings, go to **Roles**, find the bot's role and turn on **Administrator**.
* Inviting the bot as an administrator isn't enough on its own. Another role or a later permission change can take it away again.

**"You do not have permission to access this menu."**
* Your Discord account isn't on the bot's admin list. The first person to run `/settings` becomes the Global Admin, and everyone after that has to be added by an admin.
* [Permissions](Permissions) explains the tiers and who can add whom.

**"`29/30 modules loaded`"**
* One or more feature modules failed to load, and those features are missing from the menus. The failing module and its error are listed underneath. This usually follows an update that didn't finish installing.
* Run `python main.py --repair` to reinstall the bot's files, keeping your databases. Afterwards, the **Dependencies** line in [Bot Health](Bot-Health) tells you whether the packages finished installing.

**"`discord.errors.HTTPException: 429 Too Many Requests`" / "`Rate limit triggered: 429 API request failed, backing off for 39.2 seconds`"**
* Discord counts requests per IP address, not per bot. On free or shared bot hosting, every bot on that machine shares one address and one allowance.
* A back-off line now and then is harmless. The bot waits and carries on.
* Constant 429s, to the point where the bot stops answering commands, mean the address is too busy. Move the bot to a quieter machine on that host, or to a VPS with an address of its own (a rented server you don't share with other people's bots).
* Re-inviting the bot or resetting its token doesn't help. Discord is limiting the address, not the bot.

---

## 🧭 A feature isn't working

If the bot is running and the menus open, the answer lives on the feature's own page.

| What you're seeing | Where to look |
|---|---|
| Screenshots are ignored, read wrongly, slowly, or the bot runs out of memory | [Attendance OCR](Attendance-OCR), [Bear Tracking](Bear-Tracking) |
| The bot can't reach the External OCR Service, or the service returns an error | [OCR Service common issues](https://github.com/whiteout-project/ocr-service/wiki/Common-Issues) |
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
* The bot asks `Do you want to update? (y/n):` in its console before installing. As a background service, or anywhere nobody can answer, it skips the update and starts on the old version.
* Start it with `--autoupdate` to install without asking. Containers always install without asking. See [Maintenance](Maintenance).

**"`Bot stopped. To restart, run:`"**
* Windows doesn't relaunch the bot by itself, whether the restart came from **Restart Bot** in [Bot Health](Bot-Health) or from an update. It prints the exact command and stops. Run that command on the machine.
* An update on Windows needs two manual starts: one to install the new version, and another after the install finishes and the bot stops again. Only press **Update & Restart** on Windows if you can reach that machine. See [Maintenance](Maintenance).

**"Every notification is posted twice, and the alliance checks run twice."**
* Two copies of the bot are running on the same token. Discord allows it and the bot can't detect it. Both copies run the whole schedule and both try to answer every button press. The console shows `400 Bad Request (error code: 40060): Interaction has already been acknowledged` when the second copy arrives too late.
* Toggling or rebuilding the notification, or restarting one copy, won't help. The other copy keeps running its own schedule.
* Count them first. On Windows, `tasklist /FI "IMAGENAME eq python.exe"`. On Linux, `ps aux | grep main.py`. More than one line for the bot confirms it.
* Then stop all of them and start one. On Linux, `pkill -f python`. On Windows, or any machine you run yourself, restart the whole system rather than the bot, because the stray copy is usually one you've lost track of. On a hosting panel, restart the server.
* ⚠️ `pkill -f python` stops every Python program on that machine, not only the bot.
* If it survives that, the other copy is on a machine or panel you can't see. Reset the token in your application's **Bot** tab in the Discord Developer Portal and put the new one into the copy you want to keep. Every other copy loses its connection. In Docker the new token goes on the `DISCORD_BOT_TOKEN` line of your compose file. See [Creating a Discord Application](Creating-a-Discord-Application).

**"The bot is broken after an update and I want my data back."**
* Before it touches any file, the update copies the whole `db` folder to a `db.bak` folder beside it. That's your data from just before the update, and it's the only recovery path the update gives you.
* To use it: stop the bot, rename `db` to something else, rename `db.bak` to `db`, and start the bot again.
* ⚠️ There is only ever one `db.bak`, and the next update overwrites it. If an update went badly, copy that folder somewhere safe before you try anything else.
* [Backups](Backups) covers the proper backups. They go back further and can be sent to your DMs.

**"Backups and logs disappear whenever I rebuild the container."**
* The bot's Docker setup mounts only the `db` folder to the host. The `backups` and `log` folders live inside the container and are wiped when it's rebuilt or replaced.
* Add mounts for both alongside the existing `db` line in your `docker-compose.yml`, pointing at folders on the host. Until then, **Create Backup - Send to DM** is your only durable backup, because that copy lands in Discord. See [Backups](Backups).

---

If none of this matches what you're seeing, run **Gather Logs** and bring the zip to the community [Discord](https://discord.gg/apYByj6K2m). The file answers most of the first questions a helper would ask.
