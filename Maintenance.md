# 🔧 Maintenance

Maintenance is the bot's own upkeep menu. Here you install a new version of the bot, choose the status line Discord shows next to its name, move screenshot reading off your own machine, and reach the backup, health and support tools.

⚠️ Most of this menu is **Global Admin** only. Other admins can open it, but **Check for Updates**, **Backup System**, **Bot Health**, **Bot Presence** and the **External OCR Service** toggle stay grayed out for them. **Leave a Server** is grayed out for everyone except the bot owner.

---

## 🧭 Where to find it

Run `/settings` and press **Maintenance**:

* **Check for Updates** - see whether a newer version of the bot is out, and install it.
* **Backup System** - create, download and clean up backups of the bot's data, covered in [Backups](Backups). There is no restore button. You put a backup back by hand, following the readme inside the backup zip.
* **Bot Health** - the status dashboard, cleanup and restart tools, covered in [Bot Health](Bot-Health).
* **Bot Presence** - set the activity status shown next to the bot's name in Discord.
* **Request Support** - ask the project for help with a problem, covered in [Support Tickets](Support-Tickets).
* **About Project** - project links, credits and how to contribute.
* **External OCR Service: On** / **External OCR Service: Off** - switch screenshot reading between your own machine and an outside service.
* **Leave a Server** - see every Discord server the bot is in and make it leave one.
* **Main Menu** - return to the main settings menu.

---

## ⚙️ How it works

The bot can't safely rewrite its files while running. Pressing **Update & Restart** stops the bot, and the new version installs during the next start.

1. **It compares versions.** The bot checks its version against the newest published release. A release older than yours is ignored.
2. **It backs itself up first.** Before any file is touched, the bot copies its whole `db` folder (all your alliances, members and history) to a `db.bak` folder beside it. As it installs, each `cogs` file whose contents changed is copied to `cogs.bak`, the old `main.py` is kept as `main.py.bak`, and the old `requirements.txt` as `requirements.old`. Nothing else is backed up. Anything you changed outside `cogs` is overwritten.
3. **It downloads and installs the release.** New dependencies are installed, unused ones are removed, and the program files are replaced. Your bot token file and the contents of the `db` folder are skipped. Your login and your data stay as they were.
4. **It starts again.** The bot restarts one final time on the new version. Seeing it start twice is normal.

---

## 🙋 Using it day to day

### Check for Updates

Press **Check for Updates** to see the **Current Version**, **Latest Version** and a **Status**.

**Update Available** adds **Release Notes** and an **Update & Restart** button. Press it and the bot goes offline. In a container, or on any host started with `--autoupdate`, it installs the new version as it starts and comes back on its own, usually within a minute or two. Allow longer when a release brings new dependencies. On any other host the bot asks `Do you want to update? (y/n):` in its console and only installs once somebody types `y`. If that console can't be typed into, the bot skips the update and comes back on the old version.

⚠️ On a Windows host the bot does not restart itself. It stops, and someone with access to the machine has to start it again with `python main.py` for the update to install. It then stops a second time once the install finishes. Start it again to bring the updated bot online. Only use **Update & Restart** on Windows if you can get to that machine.

### Bot Presence

**Bot Presence** controls the activity line Discord shows under the bot's name. Pick a type from the **Activity type** dropdown and it applies straight away.

| Activity type | How it appears in Discord |
|---|---|
| **Playing** | Playing, followed by your text |
| **Streaming** | Streaming, followed by your text, with the bot's name linked to your channel |
| **Listening to** | Listening to, followed by your text |
| **Watching** | Watching, followed by your text |
| **Competing in** | Competing in, followed by your text |
| **Custom** | Your text on its own, with no word in front of it. Discord does not show custom status for bots, so this usually has no visible effect. Pick another type if the line stays blank. |

Press **Edit Text** to set the wording in the **Activity text** box. For **Streaming** the button reads **Edit Text / URL** and the form adds a required **Stream URL (Twitch or YouTube)** box that only accepts a Twitch or YouTube address.

### External OCR Service

**External OCR Service: On** means screenshot reading is handed to an outside service. **Off** means the bot reads screenshots on its own machine. Pressing it opens an **OCR Service URL** box, pre-filled with the free shared [OCR Service](https://github.com/whiteout-project/ocr-service). Save it to switch on. Clear it and save to read locally again. This covers both Attendance and Bear Tracking screenshots. [Attendance OCR](Attendance-OCR) explains when it is worth using. To run your own service, follow the [installation guide](https://github.com/whiteout-project/ocr-service/wiki/Installation).

### Leave a Server

**Leave a Server** lists every Discord server the bot is in, with its member count and how many of your alliances are linked to it. Only the bot owner can open it.

Use it to remove the bot from a server you are no longer a member of. Discord itself has no button for that. Pick the server from **Pick a server to leave** and confirm. The bot leaves right away.

Alliances and member data from that server stay in the bot's database. Its scheduled notifications are paused, just like when the bot is kicked. To bring the bot back, someone with Manage Server permission there has to invite it again.

The server you are using the menu in is not in the pick list. To remove the bot from that one, kick it from the server's member list.

### About Project

**About Project** has links to this wiki, the project's code repository, the community Discord and a donation link, plus a short note on contributing. Any admin can open it.

---

## ❓ Tips & troubleshooting

**"I pressed Update & Restart and the bot never came back."**
* On Windows, start it by hand on that machine, twice (see the warning above). On other hosts, look at the bot's console output. A failed update almost always fails while installing dependencies, and the reason is printed there.

**"The update will not install no matter how often I try it."**
* Work through these on the host in order, and stop as soon as the bot comes back on the new version.
* Start the bot with `python main.py --repair`. It downloads the newest release again and writes every file back over the top. That fixes an install that stopped partway. Your `db` folder, your `bot_token.txt` and your `version` file are skipped. No data or settings are lost.
* If that changes nothing, stop the bot, delete the `bot_venv` folder, and start it again. The bot builds a fresh virtual environment and reinstalls the dependencies. On Windows this takes two starts, because the first one creates the folder and stops.
* As a last resort, replace the files by hand. Download the latest release from the [releases page](https://github.com/whiteout-project/bot/releases) and unzip it. Stop the bot, copy the release's `cogs` folder, `main.py` and `requirements.txt` over your own, then delete your `version` file so the bot installs the release cleanly on the next start. Start the bot again.
* ⚠️ When replacing files by hand, leave `db`, `bot_token.txt`, `backups` and `log` exactly where they are. Those four hold your data, your login and your history, and the release does not contain them.

**"The bot restarted, but it's still on the old version."**
* Outside a container, the bot asks for a yes or no in its console before installing. Started in the background with nobody to answer, it skips the update. Start it with `--autoupdate` so it installs without asking.

**"Check for Updates says it failed to check."**
* The bot couldn't reach the service that lists releases. That is usually a passing network problem. Wait a few minutes and try again. If it keeps failing while the rest of the bot works fine, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"It says Up to Date, but I know a newer version exists."**
* Test builds report themselves as current, because they already run ahead of the newest release. On a normal install, the **Current Version** is what the bot last wrote down for itself. A version that never changes after an update points at an install that stopped partway. Run the update again and watch the console.

**"Something broke right after an update."**
* Your databases are in `db.bak`, changed `cogs` files in `cogs.bak`, and the previous `main.py` in `main.py.bak`, all beside the bot's own files. Start with **Bot Health**: the **Dependencies** line tells you whether the new version's dependencies finished installing, and a full restart lets startup finish the job.

**"I picked Streaming but the bot still shows as Playing."**
* Discord only shows the streaming status when the activity carries a working Twitch or YouTube link. Open **Edit Text / URL** and put a real channel address in **Stream URL (Twitch or YouTube)**.
