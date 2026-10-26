# 🔧 Maintenance

Maintenance is the bot's own upkeep menu. It is where you install a new version of the bot, choose the status line Discord shows next to its name, move screenshot reading off your own machine, and reach the backup, health and support tools.

Updating is the main reason to come here. The bot compares itself against the project's latest published release, shows you what changed, and installs it for you.

⚠️ Most of this menu is **Global Admin** only. Other admins can open it, but **Check for Updates**, **Backup System**, **Bot Health**, **Bot Presence** and the **External OCR Service** toggle stay grayed out for them. **Leave a Server** is grayed out for everyone except the bot owner.

---

## 🧭 Where to find it

Run `/settings` and press **Maintenance**, with these buttons:

* **Check for Updates** - see whether a newer version of the bot is out, and install it.
* **Backup System** - create, download and clean up backups of the bot's data, covered in [Backups](Backups). There is no restore button; putting a backup back is done by hand, following the readme inside the backup zip.
* **Bot Health** - the status dashboard, cleanup and restart tools, covered in [Bot Health](Bot-Health).
* **Bot Presence** - set the activity status shown next to the bot's name in Discord.
* **Request Support** - ask the project for help with a problem, covered in [Support Tickets](Support-Tickets).
* **About Project** - project links, credits and how to contribute.
* **External OCR Service: On** / **External OCR Service: Off** - switch screenshot reading between your own machine and an outside service.
* **Leave a Server** - see every Discord server the bot is in and make it leave one.
* **Main Menu** - return to the main settings menu.

---

## ⚙️ How it works

An update is never installed while the bot is running, because a program cannot safely rewrite the files it is currently using. Pressing **Update & Restart** stops the bot, and the new version installs during the next start.

1. **It compares versions.** The bot reads the version it is running against the newest release the project has published. A release that is older than what you already have is ignored.
2. **It backs itself up first.** Before a single file is touched, the bot copies its whole `db` folder (all your alliances, members and history) to a `db.bak` folder beside it. It then sets aside a small set of files as it installs: each `cogs` file whose contents actually changed is copied to `cogs.bak`, the old `main.py` is kept as `main.py.bak`, and the old `requirements.txt` as `requirements.old`. Nothing else in the release is backed up, so anything you changed outside `cogs` is overwritten.
3. **It downloads and installs the release.** New dependencies the version needs are installed, ones it no longer uses are removed, and the bot's program files are replaced with the new ones. Your bot token file and the contents of the `db` folder are deliberately skipped, so your login and your data stay exactly as they were.
4. **It records the new version and starts again.** The bot restarts one final time and comes back online running the new version, so seeing it start twice is normal.

---

## 🙋 Using it day to day

### Check for Updates

Press **Check for Updates** and the bot answers in a private message, listing **Current Version**, **Latest Version** and a **Status**.

**Up to Date** means there is nothing to do. **Update Available** adds a **Release Notes** summary of what changed and an **Update & Restart** button. Press that button and the bot goes offline. What happens next depends on where it runs. In a container, or on any host started with `--autoupdate`, it installs the new version as it starts and comes back on its own, usually within a minute or two. Allow longer when a release brings new dependencies with it. On any other host the bot asks `Do you want to update? (y/n):` in its console and waits for an answer, so the update only installs once somebody types `y`. If that console cannot be typed into, the bot skips the update and comes back on the old version.

⚠️ On a Windows host the bot does not restart itself. It stops, and someone with access to the machine has to start it again with `python main.py` for the update to install. It then stops a second time once the install finishes, so start it again to bring the updated bot online. Only use **Update & Restart** on Windows if you can get to that machine.

### Bot Presence

**Bot Presence** controls the small activity line Discord shows under the bot's name. Pick a type from the **Activity type** dropdown and it applies to the bot straight away.

| Activity type | How it appears in Discord |
|---|---|
| **Playing** | Playing, followed by your text |
| **Streaming** | Streaming, followed by your text, with the bot's name linked to your channel |
| **Listening to** | Listening to, followed by your text |
| **Watching** | Watching, followed by your text |
| **Competing in** | Competing in, followed by your text |
| **Custom** | Your text on its own, with no word in front of it. Discord does not show custom status for bots, so this usually has no visible effect. Pick another type if the line stays blank. |

Press **Edit Text** to set the wording in the **Activity text** box. If the type is **Streaming** the button reads **Edit Text / URL** instead and the form gains a **Stream URL (Twitch or YouTube)** box, which is required and only accepts a Twitch or YouTube address. **Back** returns you to Maintenance.

### External OCR Service

The button label tells you the current state: **External OCR Service: On** means screenshot reading is handed to an outside service, **Off** means the bot reads screenshots on its own machine. Pressing it opens an **OCR Service URL** box, pre-filled with the free shared service. Save it to switch on, clear it and save to go back to reading locally. This covers both Attendance and Bear Tracking screenshots, and [Attendance OCR](Attendance-OCR) explains when it is worth using.

### Leave a Server

**Leave a Server** lists every Discord server the bot is in, with its member count and how many of your alliances are linked to it. Only the bot owner can open it.

This is the way to remove the bot from a server you are no longer a member of. Discord itself has no button for that. Pick the server from **Pick a server to leave** and confirm in the small private dialog. The bot leaves right away.

Alliances and member data from that server stay in the bot's database. Its scheduled notifications are paused, just like when the bot is kicked. To bring the bot back, someone with Manage Server permission there has to invite it again.

The server you are using the menu in is not in the pick list. To remove the bot from that one, kick it from the server's member list.

### About Project

**About Project** opens a card with links to this wiki, the project's code repository, the community Discord and a donation link, along with a short note on contributing. Any admin can open it, and it is a quick way to find the right place to report a bug.

---

## ❓ Tips & troubleshooting

**"I pressed Update & Restart and the bot never came back."**
* If the bot runs on Windows, it will not relaunch itself. It has to be started by hand on that machine, twice: once to install the update, and once more afterwards to run it. On other hosts, look at the bot's console output. A failed update almost always fails while installing dependencies, and the reason is printed there.

**"The update will not install no matter how often I try it."**
* Work through these on the host in order, from the lightest to the heaviest, and stop as soon as the bot comes back on the new version.
* Start the bot with `python main.py --repair`. It downloads the newest release again and writes every file back over the top, which is what an install that stopped partway needs. Your `db` folder, your `bot_token.txt` and your `version` file are skipped, so no data or settings are lost.
* If that changes nothing, stop the bot, delete the `bot_venv` folder, and start it again. The bot builds a fresh one and reinstalls the dependencies into it, which clears out a virtual environment that was left broken by a half-finished install. On Windows this takes two starts, because the first one creates the folder and stops.
* As a last resort, replace the files by hand. Download the latest release from the [releases page](https://github.com/whiteout-project/bot/releases) and unzip it. Stop the bot, copy the release's `cogs` folder, `main.py` and `requirements.txt` over your own, then delete your `version` file so the bot installs the release cleanly on the next start. Start the bot again.
* ⚠️ When replacing files by hand, leave `db`, `bot_token.txt`, `backups` and `log` exactly where they are. Those four hold your data, your login and your history, and the release does not contain them.

**"The bot restarted, but it's still on the old version."**
* The update installs during startup, and on a host that is not a container the bot asks for a yes or no in its console before installing. Started in the background with nobody to answer, it skips the update and carries on with the old version. Start it with `--autoupdate` so it installs without asking. Bots running in a container always install without asking.

**"Check for Updates says it failed to check."**
* The bot could not reach the service that lists releases. That is usually a passing network problem or a busy moment on your host's connection, so wait a few minutes and press it again. If it keeps failing while the rest of the bot works fine, ask on our [Discord](https://discord.gg/apYByj6K2m).

**"It says Up to Date, but I know a newer version exists."**
* Test builds report themselves as current, because they already run ahead of the newest finished release. If yours is a normal install, the **Current Version** shown is what the bot last wrote down for itself. A version that never changes after an update points at an install that stopped partway, so run the update again and watch the console.

**"Something broke right after an update."**
* Your databases are copied to a `db.bak` folder beside the bot's own files, every `cogs` file the update changed is set aside in `cogs.bak`, and the previous `main.py` is kept as `main.py.bak`. The rest of the release is overwritten without a copy. Start with **Bot Health**, where the **Dependencies** line tells you whether the new version's dependencies finished installing, and a full restart lets startup finish the job.

**"I picked Streaming but the bot still shows as Playing."**
* Discord only shows the streaming status when the activity carries a working Twitch or YouTube link. Open **Edit Text / URL** and put a real channel address in **Stream URL (Twitch or YouTube)**.
